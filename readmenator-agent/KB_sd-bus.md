# Subsystem: sd-bus

## src/libsystemd/sd-bus/bus-common-errors.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-common-errors.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BUS_ERROR_NO_SUCH_UNIT` (macro, line 6) `#define BUS_ERROR_NO_SUCH_UNIT`
  - `BUS_ERROR_NO_SUCH_PROCESS` (macro, line 7) `#define BUS_ERROR_NO_SUCH_PROCESS`
  - `BUS_ERROR_NO_UNIT_FOR_PID` (macro, line 8) `#define BUS_ERROR_NO_UNIT_FOR_PID`
  - `BUS_ERROR_NO_UNIT_FOR_INVOCATION_ID` (macro, line 9) `#define BUS_ERROR_NO_UNIT_FOR_INVOCATION_ID`
  - `BUS_ERROR_UNIT_EXISTS` (macro, line 10) `#define BUS_ERROR_UNIT_EXISTS`
  - `BUS_ERROR_LOAD_FAILED` (macro, line 11) `#define BUS_ERROR_LOAD_FAILED`
  - `BUS_ERROR_BAD_UNIT_SETTING` (macro, line 12) `#define BUS_ERROR_BAD_UNIT_SETTING`
  - `BUS_ERROR_JOB_FAILED` (macro, line 13) `#define BUS_ERROR_JOB_FAILED`
  - `BUS_ERROR_NO_SUCH_JOB` (macro, line 14) `#define BUS_ERROR_NO_SUCH_JOB`
  - `BUS_ERROR_NOT_SUBSCRIBED` (macro, line 15) `#define BUS_ERROR_NOT_SUBSCRIBED`
  - `BUS_ERROR_ALREADY_SUBSCRIBED` (macro, line 16) `#define BUS_ERROR_ALREADY_SUBSCRIBED`
  - `BUS_ERROR_ONLY_BY_DEPENDENCY` (macro, line 17) `#define BUS_ERROR_ONLY_BY_DEPENDENCY`
  - `BUS_ERROR_TRANSACTION_JOBS_CONFLICTING` (macro, line 18) `#define BUS_ERROR_TRANSACTION_JOBS_CONFLICTING`
  - `BUS_ERROR_TRANSACTION_ORDER_IS_CYCLIC` (macro, line 19) `#define BUS_ERROR_TRANSACTION_ORDER_IS_CYCLIC`
  - `BUS_ERROR_TRANSACTION_IS_DESTRUCTIVE` (macro, line 20) `#define BUS_ERROR_TRANSACTION_IS_DESTRUCTIVE`
  - `BUS_ERROR_UNIT_MASKED` (macro, line 21) `#define BUS_ERROR_UNIT_MASKED`
  - `BUS_ERROR_UNIT_GENERATED` (macro, line 22) `#define BUS_ERROR_UNIT_GENERATED`
  - `BUS_ERROR_UNIT_LINKED` (macro, line 23) `#define BUS_ERROR_UNIT_LINKED`
  - `BUS_ERROR_UNIT_BAD_PATH` (macro, line 24) `#define BUS_ERROR_UNIT_BAD_PATH`
  - `BUS_ERROR_JOB_TYPE_NOT_APPLICABLE` (macro, line 25) `#define BUS_ERROR_JOB_TYPE_NOT_APPLICABLE`
  - `BUS_ERROR_CONCURRENCY_LIMIT_REACHED` (macro, line 26) `#define BUS_ERROR_CONCURRENCY_LIMIT_REACHED`
  - `BUS_ERROR_NO_ISOLATION` (macro, line 27) `#define BUS_ERROR_NO_ISOLATION`
  - `BUS_ERROR_SHUTTING_DOWN` (macro, line 28) `#define BUS_ERROR_SHUTTING_DOWN`
  - `BUS_ERROR_SCOPE_NOT_RUNNING` (macro, line 29) `#define BUS_ERROR_SCOPE_NOT_RUNNING`
  - `BUS_ERROR_NO_SUCH_DYNAMIC_USER` (macro, line 30) `#define BUS_ERROR_NO_SUCH_DYNAMIC_USER`
  - `BUS_ERROR_NOT_REFERENCED` (macro, line 31) `#define BUS_ERROR_NOT_REFERENCED`
  - `BUS_ERROR_NOTHING_TO_CLEAN` (macro, line 32) `#define BUS_ERROR_NOTHING_TO_CLEAN`
  - `BUS_ERROR_UNIT_BUSY` (macro, line 33) `#define BUS_ERROR_UNIT_BUSY`
  - `BUS_ERROR_UNIT_INACTIVE` (macro, line 34) `#define BUS_ERROR_UNIT_INACTIVE`
  - `BUS_ERROR_FREEZE_CANCELLED` (macro, line 35) `#define BUS_ERROR_FREEZE_CANCELLED`
  - `BUS_ERROR_FILE_DESCRIPTOR_STORE_DISABLED` (macro, line 36) `#define BUS_ERROR_FILE_DESCRIPTOR_STORE_DISABLED`
  - `BUS_ERROR_FROZEN_BY_PARENT` (macro, line 38) `#define BUS_ERROR_FROZEN_BY_PARENT`
  - `BUS_ERROR_NO_SUCH_MACHINE` (macro, line 40) `#define BUS_ERROR_NO_SUCH_MACHINE`
  - `BUS_ERROR_NO_SUCH_IMAGE` (macro, line 41) `#define BUS_ERROR_NO_SUCH_IMAGE`
  - `BUS_ERROR_NO_MACHINE_FOR_PID` (macro, line 42) `#define BUS_ERROR_NO_MACHINE_FOR_PID`
  - `BUS_ERROR_MACHINE_EXISTS` (macro, line 43) `#define BUS_ERROR_MACHINE_EXISTS`
  - `BUS_ERROR_NO_PRIVATE_NETWORKING` (macro, line 44) `#define BUS_ERROR_NO_PRIVATE_NETWORKING`
  - `BUS_ERROR_NO_SUCH_USER_MAPPING` (macro, line 45) `#define BUS_ERROR_NO_SUCH_USER_MAPPING`
  - `BUS_ERROR_NO_SUCH_GROUP_MAPPING` (macro, line 46) `#define BUS_ERROR_NO_SUCH_GROUP_MAPPING`
  - `BUS_ERROR_NO_SUCH_PORTABLE_IMAGE` (macro, line 48) `#define BUS_ERROR_NO_SUCH_PORTABLE_IMAGE`
  - `BUS_ERROR_BAD_PORTABLE_IMAGE_TYPE` (macro, line 49) `#define BUS_ERROR_BAD_PORTABLE_IMAGE_TYPE`
  - `BUS_ERROR_NO_SUCH_SESSION` (macro, line 51) `#define BUS_ERROR_NO_SUCH_SESSION`
  - `BUS_ERROR_NO_SESSION_FOR_PID` (macro, line 52) `#define BUS_ERROR_NO_SESSION_FOR_PID`
  - `BUS_ERROR_NO_SUCH_USER` (macro, line 53) `#define BUS_ERROR_NO_SUCH_USER`
  - `BUS_ERROR_NO_USER_FOR_PID` (macro, line 54) `#define BUS_ERROR_NO_USER_FOR_PID`
  - `BUS_ERROR_NO_SUCH_SEAT` (macro, line 55) `#define BUS_ERROR_NO_SUCH_SEAT`
  - `BUS_ERROR_SESSION_NOT_ON_SEAT` (macro, line 56) `#define BUS_ERROR_SESSION_NOT_ON_SEAT`
  - `BUS_ERROR_NOT_IN_CONTROL` (macro, line 57) `#define BUS_ERROR_NOT_IN_CONTROL`
  - `BUS_ERROR_DEVICE_IS_TAKEN` (macro, line 58) `#define BUS_ERROR_DEVICE_IS_TAKEN`
  - `BUS_ERROR_DEVICE_NOT_TAKEN` (macro, line 59) `#define BUS_ERROR_DEVICE_NOT_TAKEN`
  - `BUS_ERROR_OPERATION_IN_PROGRESS` (macro, line 60) `#define BUS_ERROR_OPERATION_IN_PROGRESS`
  - `BUS_ERROR_SLEEP_VERB_NOT_SUPPORTED` (macro, line 61) `#define BUS_ERROR_SLEEP_VERB_NOT_SUPPORTED`
  - `BUS_ERROR_SESSION_BUSY` (macro, line 62) `#define BUS_ERROR_SESSION_BUSY`
  - `BUS_ERROR_NOT_YOUR_DEVICE` (macro, line 63) `#define BUS_ERROR_NOT_YOUR_DEVICE`
  - `BUS_ERROR_DESIGNATED_MAINTENANCE_TIME_NOT_SCHEDULED` (macro, line 64) `#define BUS_ERROR_DESIGNATED_MAINTENANCE_TIME_NOT_SCHEDULED`
  - `BUS_ERROR_BLOCKED_BY_INHIBITOR_LOCK` (macro, line 66) `#define BUS_ERROR_BLOCKED_BY_INHIBITOR_LOCK`
  - `BUS_ERROR_AUTOMATIC_TIME_SYNC_ENABLED` (macro, line 68) `#define BUS_ERROR_AUTOMATIC_TIME_SYNC_ENABLED`
  - `BUS_ERROR_NO_NTP_SUPPORT` (macro, line 69) `#define BUS_ERROR_NO_NTP_SUPPORT`
  - `BUS_ERROR_NO_NAME_SERVERS` (macro, line 71) `#define BUS_ERROR_NO_NAME_SERVERS`
  - `BUS_ERROR_INVALID_REPLY` (macro, line 72) `#define BUS_ERROR_INVALID_REPLY`
  - `BUS_ERROR_NO_SUCH_RR` (macro, line 73) `#define BUS_ERROR_NO_SUCH_RR`
  - `BUS_ERROR_CNAME_LOOP` (macro, line 74) `#define BUS_ERROR_CNAME_LOOP`
  - `BUS_ERROR_ABORTED` (macro, line 75) `#define BUS_ERROR_ABORTED`
  - `BUS_ERROR_NO_SUCH_SERVICE` (macro, line 76) `#define BUS_ERROR_NO_SUCH_SERVICE`
  - `BUS_ERROR_INCONSISTENT_SERVICE_RECORDS` (macro, line 77) `#define BUS_ERROR_INCONSISTENT_SERVICE_RECORDS`
  - `BUS_ERROR_DNSSEC_FAILED` (macro, line 78) `#define BUS_ERROR_DNSSEC_FAILED`
  - `BUS_ERROR_NO_TRUST_ANCHOR` (macro, line 79) `#define BUS_ERROR_NO_TRUST_ANCHOR`
  - `BUS_ERROR_RR_TYPE_UNSUPPORTED` (macro, line 80) `#define BUS_ERROR_RR_TYPE_UNSUPPORTED`
  - `BUS_ERROR_NO_SUCH_LINK` (macro, line 81) `#define BUS_ERROR_NO_SUCH_LINK`
  - `BUS_ERROR_LINK_BUSY` (macro, line 82) `#define BUS_ERROR_LINK_BUSY`
  - `BUS_ERROR_NETWORK_DOWN` (macro, line 83) `#define BUS_ERROR_NETWORK_DOWN`
  - `BUS_ERROR_NO_SOURCE` (macro, line 84) `#define BUS_ERROR_NO_SOURCE`
  - `BUS_ERROR_STUB_LOOP` (macro, line 85) `#define BUS_ERROR_STUB_LOOP`
  - `BUS_ERROR_NO_SUCH_DNSSD_SERVICE` (macro, line 86) `#define BUS_ERROR_NO_SUCH_DNSSD_SERVICE`
  - `BUS_ERROR_DNSSD_SERVICE_EXISTS` (macro, line 87) `#define BUS_ERROR_DNSSD_SERVICE_EXISTS`
  - `BUS_ERROR_NO_SUCH_DELEGATE` (macro, line 88) `#define BUS_ERROR_NO_SUCH_DELEGATE`
  - `_BUS_ERROR_DNS` (macro, line 90) `#define _BUS_ERROR_DNS`
  - `BUS_ERROR_DNS_FORMERR` (macro, line 91) `#define BUS_ERROR_DNS_FORMERR`
  - `BUS_ERROR_DNS_SERVFAIL` (macro, line 92) `#define BUS_ERROR_DNS_SERVFAIL`
  - `BUS_ERROR_DNS_NXDOMAIN` (macro, line 93) `#define BUS_ERROR_DNS_NXDOMAIN`
  - `BUS_ERROR_DNS_NOTIMP` (macro, line 94) `#define BUS_ERROR_DNS_NOTIMP`
  - `BUS_ERROR_DNS_REFUSED` (macro, line 95) `#define BUS_ERROR_DNS_REFUSED`
  - `BUS_ERROR_DNS_YXDOMAIN` (macro, line 96) `#define BUS_ERROR_DNS_YXDOMAIN`
  - `BUS_ERROR_DNS_YRRSET` (macro, line 97) `#define BUS_ERROR_DNS_YRRSET`
  - `BUS_ERROR_DNS_NXRRSET` (macro, line 98) `#define BUS_ERROR_DNS_NXRRSET`
  - `BUS_ERROR_DNS_NOTAUTH` (macro, line 99) `#define BUS_ERROR_DNS_NOTAUTH`
  - `BUS_ERROR_DNS_NOTZONE` (macro, line 100) `#define BUS_ERROR_DNS_NOTZONE`
  - `BUS_ERROR_DNS_BADVERS` (macro, line 101) `#define BUS_ERROR_DNS_BADVERS`
  - `BUS_ERROR_DNS_BADKEY` (macro, line 102) `#define BUS_ERROR_DNS_BADKEY`
  - `BUS_ERROR_DNS_BADTIME` (macro, line 103) `#define BUS_ERROR_DNS_BADTIME`
  - `BUS_ERROR_DNS_BADMODE` (macro, line 104) `#define BUS_ERROR_DNS_BADMODE`
  - `BUS_ERROR_DNS_BADNAME` (macro, line 105) `#define BUS_ERROR_DNS_BADNAME`
  - `BUS_ERROR_DNS_BADALG` (macro, line 106) `#define BUS_ERROR_DNS_BADALG`
  - `BUS_ERROR_DNS_BADTRUNC` (macro, line 107) `#define BUS_ERROR_DNS_BADTRUNC`
  - `BUS_ERROR_DNS_BADCOOKIE` (macro, line 108) `#define BUS_ERROR_DNS_BADCOOKIE`
  - `BUS_ERROR_NO_SUCH_TRANSFER` (macro, line 110) `#define BUS_ERROR_NO_SUCH_TRANSFER`
  - `BUS_ERROR_TRANSFER_IN_PROGRESS` (macro, line 111) `#define BUS_ERROR_TRANSFER_IN_PROGRESS`
  - `BUS_ERROR_NO_PRODUCT_UUID` (macro, line 113) `#define BUS_ERROR_NO_PRODUCT_UUID`
  - `BUS_ERROR_NO_HARDWARE_SERIAL` (macro, line 114) `#define BUS_ERROR_NO_HARDWARE_SERIAL`
  - `BUS_ERROR_FIELD_NOT_SET` (macro, line 115) `#define BUS_ERROR_FIELD_NOT_SET`
  - `BUS_ERROR_FILE_IS_PROTECTED` (macro, line 116) `#define BUS_ERROR_FILE_IS_PROTECTED`
  - `BUS_ERROR_READ_ONLY_FILESYSTEM` (macro, line 117) `#define BUS_ERROR_READ_ONLY_FILESYSTEM`
  - `BUS_ERROR_SPEED_METER_INACTIVE` (macro, line 119) `#define BUS_ERROR_SPEED_METER_INACTIVE`
  - `BUS_ERROR_UNMANAGED_INTERFACE` (macro, line 120) `#define BUS_ERROR_UNMANAGED_INTERFACE`
  - `BUS_ERROR_NETWORK_ALREADY_RELOADING` (macro, line 121) `#define BUS_ERROR_NETWORK_ALREADY_RELOADING`
  - `BUS_ERROR_NO_SUCH_HOME` (macro, line 123) `#define BUS_ERROR_NO_SUCH_HOME`
  - `BUS_ERROR_UID_IN_USE` (macro, line 124) `#define BUS_ERROR_UID_IN_USE`
  - `BUS_ERROR_USER_NAME_EXISTS` (macro, line 125) `#define BUS_ERROR_USER_NAME_EXISTS`
  - `BUS_ERROR_HOME_EXISTS` (macro, line 126) `#define BUS_ERROR_HOME_EXISTS`
  - `BUS_ERROR_HOME_ALREADY_ACTIVE` (macro, line 127) `#define BUS_ERROR_HOME_ALREADY_ACTIVE`
  - `BUS_ERROR_HOME_ALREADY_FIXATED` (macro, line 128) `#define BUS_ERROR_HOME_ALREADY_FIXATED`
  - `BUS_ERROR_HOME_UNFIXATED` (macro, line 129) `#define BUS_ERROR_HOME_UNFIXATED`
  - `BUS_ERROR_HOME_NOT_ACTIVE` (macro, line 130) `#define BUS_ERROR_HOME_NOT_ACTIVE`
  - `BUS_ERROR_HOME_ABSENT` (macro, line 131) `#define BUS_ERROR_HOME_ABSENT`
  - `BUS_ERROR_HOME_BUSY` (macro, line 132) `#define BUS_ERROR_HOME_BUSY`
  - `BUS_ERROR_BAD_PASSWORD` (macro, line 133) `#define BUS_ERROR_BAD_PASSWORD`
  - `BUS_ERROR_BAD_RECOVERY_KEY` (macro, line 134) `#define BUS_ERROR_BAD_RECOVERY_KEY`
  - `BUS_ERROR_LOW_PASSWORD_QUALITY` (macro, line 135) `#define BUS_ERROR_LOW_PASSWORD_QUALITY`
  - `BUS_ERROR_BAD_PASSWORD_AND_NO_TOKEN` (macro, line 136) `#define BUS_ERROR_BAD_PASSWORD_AND_NO_TOKEN`
  - `BUS_ERROR_TOKEN_PIN_NEEDED` (macro, line 137) `#define BUS_ERROR_TOKEN_PIN_NEEDED`
  - `BUS_ERROR_TOKEN_PROTECTED_AUTHENTICATION_PATH_NEEDED` (macro, line 138) `#define BUS_ERROR_TOKEN_PROTECTED_AUTHENTICATION_PATH_NEEDED`
  - `BUS_ERROR_TOKEN_USER_PRESENCE_NEEDED` (macro, line 140) `#define BUS_ERROR_TOKEN_USER_PRESENCE_NEEDED`
  - `BUS_ERROR_TOKEN_USER_VERIFICATION_NEEDED` (macro, line 141) `#define BUS_ERROR_TOKEN_USER_VERIFICATION_NEEDED`
  - `BUS_ERROR_TOKEN_ACTION_TIMEOUT` (macro, line 143) `#define BUS_ERROR_TOKEN_ACTION_TIMEOUT`
  - `BUS_ERROR_TOKEN_PIN_LOCKED` (macro, line 144) `#define BUS_ERROR_TOKEN_PIN_LOCKED`
  - `BUS_ERROR_TOKEN_BAD_PIN` (macro, line 145) `#define BUS_ERROR_TOKEN_BAD_PIN`
  - `BUS_ERROR_TOKEN_BAD_PIN_FEW_TRIES_LEFT` (macro, line 146) `#define BUS_ERROR_TOKEN_BAD_PIN_FEW_TRIES_LEFT`
  - `BUS_ERROR_TOKEN_BAD_PIN_ONE_TRY_LEFT` (macro, line 147) `#define BUS_ERROR_TOKEN_BAD_PIN_ONE_TRY_LEFT`
  - `BUS_ERROR_BAD_SIGNATURE` (macro, line 148) `#define BUS_ERROR_BAD_SIGNATURE`
  - `BUS_ERROR_HOME_RECORD_MISMATCH` (macro, line 149) `#define BUS_ERROR_HOME_RECORD_MISMATCH`
  - `BUS_ERROR_HOME_RECORD_DOWNGRADE` (macro, line 150) `#define BUS_ERROR_HOME_RECORD_DOWNGRADE`
  - `BUS_ERROR_HOME_RECORD_SIGNED` (macro, line 151) `#define BUS_ERROR_HOME_RECORD_SIGNED`
  - `BUS_ERROR_BAD_HOME_SIZE` (macro, line 152) `#define BUS_ERROR_BAD_HOME_SIZE`
  - `BUS_ERROR_NO_PRIVATE_KEY` (macro, line 153) `#define BUS_ERROR_NO_PRIVATE_KEY`
  - `BUS_ERROR_HOME_LOCKED` (macro, line 154) `#define BUS_ERROR_HOME_LOCKED`
  - `BUS_ERROR_HOME_NOT_LOCKED` (macro, line 155) `#define BUS_ERROR_HOME_NOT_LOCKED`
  - `BUS_ERROR_NO_DISK_SPACE` (macro, line 156) `#define BUS_ERROR_NO_DISK_SPACE`
  - `BUS_ERROR_TOO_MANY_OPERATIONS` (macro, line 157) `#define BUS_ERROR_TOO_MANY_OPERATIONS`
  - `BUS_ERROR_AUTHENTICATION_LIMIT_HIT` (macro, line 158) `#define BUS_ERROR_AUTHENTICATION_LIMIT_HIT`
  - `BUS_ERROR_HOME_CANT_AUTHENTICATE` (macro, line 159) `#define BUS_ERROR_HOME_CANT_AUTHENTICATE`
  - `BUS_ERROR_HOME_IN_USE` (macro, line 160) `#define BUS_ERROR_HOME_IN_USE`
  - `BUS_ERROR_REBALANCE_NOT_NEEDED` (macro, line 161) `#define BUS_ERROR_REBALANCE_NOT_NEEDED`
  - `BUS_ERROR_HOME_NOT_REFERENCED` (macro, line 162) `#define BUS_ERROR_HOME_NOT_REFERENCED`
  - `BUS_ERROR_NO_SUCH_KEY` (macro, line 163) `#define BUS_ERROR_NO_SUCH_KEY`
  - `BUS_ERROR_UNRECOGNIZED_HOME_FORMAT` (macro, line 164) `#define BUS_ERROR_UNRECOGNIZED_HOME_FORMAT`
  - `BUS_ERROR_NO_UPDATE_CANDIDATE` (macro, line 166) `#define BUS_ERROR_NO_UPDATE_CANDIDATE`
- Depends on: `src/libsystemd/sd-bus/bus-error.h`
- Imported by: `src/core/dbus-manager.c`, `src/core/dbus-scope.c`, `src/core/dbus-service.c`, `src/core/dbus-unit.c`, `src/core/dbus.c`, `src/core/device.c`, `src/core/manager.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/transaction.c`, `src/core/unit.c`, `src/core/varlink-common.c`, `src/fsck/fsck.c`, `src/home/homectl.c`, `src/home/homed-home-bus.c`, `src/home/homed-home.c`, `src/home/homed-manager-bus.c`, `src/home/homed-manager.c`, `src/home/pam_systemd_home.c`, `src/home/user-record-password-quality.c`, `src/hostname/hostnamectl.c`, `src/hostname/hostnamed.c`, `src/import/importd.c`, `src/libsystemd/sd-bus/bus-common-errors.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/login/logind-dbus.c`, `src/login/logind-seat-dbus.c`, `src/login/logind-session-dbus.c`, `src/login/logind-user.c`, `src/login/pam_systemd.c`, `src/login/test-session-properties.c`, `src/machine/machine-dbus.c`, `src/machine/machinectl.c`, `src/machine/machined-dbus.c`, `src/network/networkd-link-bus.c`, `src/network/networkd-manager-bus.c`, `src/portable/portable.c`, `src/portable/portabled-image-bus.c`, `src/resolve/resolvectl.c`, `src/resolve/resolved-bus.c`, `src/resolve/resolved-link-bus.c`, `src/resolve/test-dnssec-complex.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-util.c`, `src/shared/install.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-util.c`, `src/sysupdate/sysupdated.c`, `src/timedate/timedated.c`

## src/libsystemd/sd-bus/bus-container.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `container_get_leader` (function, line 21) `int container_get_leader(RuntimeScope scope, const char *machine, pid_t *ret)`
  - `bus_container_connect_namespace` (function, line 70) `static int bus_container_connect_namespace(sd_bus *b, int pidnsfd, int mntnsfd, int usernsfd, int...`
  - `bus_container_connect_socket` (function, line 98) `int bus_container_connect_socket(sd_bus *b)`
- Depends on: `src/basic/env-file.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/hostname-util.h`, `src/basic/log.h`, `src/basic/namespace-util.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-container.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-socket.h`, `src/libsystemd/sd-path/path-lookup.h`

## src/libsystemd/sd-bus/bus-container.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `container_get_leader` (function, line 6) `int container_get_leader(RuntimeScope scope, const char *machine, pid_t *ret);`
  - `bus_container_connect_socket` (function, line 8) `int bus_container_connect_socket(sd_bus *b);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-id128/id128-util.c`

## src/libsystemd/sd-bus/bus-control.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_get_unique_name` (function, line 18) `_public_ int sd_bus_get_unique_name(sd_bus *bus, const char **unique)`
  - `validate_request_name_parameters` (function, line 37) `static int validate_request_name_parameters(
                sd_bus *bus,
                const c...`
  - `sd_bus_request_name` (function, line 75) `_public_ int sd_bus_request_name(
                sd_bus *bus,
                const char *name,
...`
  - `default_request_name_handler` (function, line 129) `static int default_request_name_handler(
                sd_bus_message *m,
                void ...`
  - `sd_bus_request_name_async` (function, line 180) `_public_ int sd_bus_request_name_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `validate_release_name_parameters` (function, line 214) `static int validate_release_name_parameters(
                sd_bus *bus,
                const c...`
  - `sd_bus_release_name` (function, line 237) `_public_ int sd_bus_release_name(
                sd_bus *bus,
                const char *name)`
  - `default_release_name_handler` (function, line 286) `static int default_release_name_handler(
                sd_bus_message *m,
                void ...`
  - `sd_bus_release_name_async` (function, line 330) `_public_ int sd_bus_release_name_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `sd_bus_list_names` (function, line 361) `_public_ int sd_bus_list_names(sd_bus *bus, char ***ret_acquired, char ***ret_activatable)`
  - `sd_bus_get_name_creds` (function, line 423) `_public_ int sd_bus_get_name_creds(
                sd_bus *bus,
                const char *name...`
  - `parse_sockaddr_string` (function, line 797) `static int parse_sockaddr_string(const char *t, char **ret_comm, char **ret_description)`
  - `sd_bus_get_owner_creds` (function, line 839) `_public_ int sd_bus_get_owner_creds(sd_bus *bus, uint64_t mask, sd_bus_creds **ret)`
  - `bus_add_match_internal` (function, line 965) `int bus_add_match_internal(
                sd_bus *bus,
                const char *match,
     ...`
  - `bus_add_match_internal_async` (function, line 1012) `int bus_add_match_internal_async(
                sd_bus *bus,
                sd_bus_slot **ret_...`
  - `bus_remove_match_internal` (function, line 1054) `int bus_remove_match_internal(
                sd_bus *bus,
                const char *match)`
  - `sd_bus_get_name_machine_id` (function, line 1083) `_public_ int sd_bus_get_name_machine_id(sd_bus *bus, const char *name, sd_id128_t *ret)`
  - `append_eavesdrop` (macro, line 960) `#define append_eavesdrop(bus, m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-control.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-control.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_add_match_internal` (function, line 6) `int bus_add_match_internal(sd_bus *bus, const char *match, uint64_t timeout_usec, uint64_t *ret_counter);`
  - `bus_add_match_internal_async` (function, line 7) `int bus_add_match_internal_async(sd_bus *bus, sd_bus_slot **ret, const char *match, sd_bus_message_handler_t callback, void *userdata, uint64_t timeout_usec);`
  - `bus_remove_match_internal` (function, line 9) `int bus_remove_match_internal(sd_bus *bus, const char *match);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-convenience.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_message_send` (function, line 13) `_public_ int sd_bus_message_send(sd_bus_message *m)`
  - `sd_bus_emit_signal_tov` (function, line 21) `_public_ int sd_bus_emit_signal_tov(
                sd_bus *bus,
                const char *des...`
  - `sd_bus_emit_signal_to` (function, line 52) `_public_ int sd_bus_emit_signal_to(
                sd_bus *bus,
                const char *dest...`
  - `sd_bus_emit_signalv` (function, line 70) `_public_ int sd_bus_emit_signalv(
                sd_bus *bus,
                const char *path,
...`
  - `sd_bus_emit_signal` (function, line 80) `_public_ int sd_bus_emit_signal(
                sd_bus *bus,
                const char *path,
 ...`
  - `sd_bus_call_method_asyncv` (function, line 97) `_public_ int sd_bus_call_method_asyncv(
                sd_bus *bus,
                sd_bus_slot ...`
  - `sd_bus_call_method_async` (function, line 131) `_public_ int sd_bus_call_method_async(
                sd_bus *bus,
                sd_bus_slot *...`
  - `sd_bus_call_methodv` (function, line 152) `_public_ int sd_bus_call_methodv(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_call_method` (function, line 190) `_public_ int sd_bus_call_method(
                sd_bus *bus,
                const char *destina...`
  - `sd_bus_reply_method_returnv` (function, line 210) `_public_ int sd_bus_reply_method_returnv(
                sd_bus_message *call,
                c...`
  - `sd_bus_reply_method_return` (function, line 243) `_public_ int sd_bus_reply_method_return(
                sd_bus_message *call,
                co...`
  - `sd_bus_reply_method_error` (function, line 257) `_public_ int sd_bus_reply_method_error(
                sd_bus_message *call,
                con...`
  - `sd_bus_reply_method_errorfv` (function, line 284) `_public_ int sd_bus_reply_method_errorfv(
                sd_bus_message *call,
                c...`
  - `sd_bus_reply_method_errorf` (function, line 309) `_public_ int sd_bus_reply_method_errorf(
                sd_bus_message *call,
                co...`
  - `sd_bus_reply_method_errno` (function, line 325) `_public_ int sd_bus_reply_method_errno(
                sd_bus_message *call,
                int...`
  - `sd_bus_reply_method_errnofv` (function, line 352) `_public_ int sd_bus_reply_method_errnofv(
                sd_bus_message *call,
                i...`
  - `sd_bus_reply_method_errnof` (function, line 377) `_public_ int sd_bus_reply_method_errnof(
                sd_bus_message *call,
                in...`
  - `sd_bus_get_property` (function, line 393) `_public_ int sd_bus_get_property(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_get_property_trivial` (function, line 437) `_public_ int sd_bus_get_property_trivial(
                sd_bus *bus,
                const char...`
  - `sd_bus_get_property_string` (function, line 481) `_public_ int sd_bus_get_property_string(
                sd_bus *bus,
                const char ...`
  - `sd_bus_get_property_strv` (function, line 532) `_public_ int sd_bus_get_property_strv(
                sd_bus *bus,
                const char *d...`
  - `sd_bus_set_propertyv` (function, line 574) `_public_ int sd_bus_set_propertyv(
                sd_bus *bus,
                const char *desti...`
  - `sd_bus_set_property` (function, line 624) `_public_ int sd_bus_set_property(
                sd_bus *bus,
                const char *destin...`
  - `sd_bus_query_sender_creds` (function, line 643) `_public_ int sd_bus_query_sender_creds(sd_bus_message *m, uint64_t mask, sd_bus_creds **ret)`
  - `sd_bus_query_sender_privilege` (function, line 675) `_public_ int sd_bus_query_sender_privilege(sd_bus_message *m, int capability)`
  - `strjoina` (function, line 746) `strjoina(                                               \
                "type='signal'",       ...`
  - `sd_bus_match_signal_async` (function, line 787) `_public_ int sd_bus_match_signal_async(
                sd_bus *bus,
                sd_bus_slot ...`
  - `sd_bus_get_owner_creds` (function, line 671) `* queried via sd_bus_get_owner_creds(). */ return sd_bus_get_owner_creds(m->bus, mask, ret);`
  - `make_expression` (macro, line 745) `#define make_expression(sender, path, interface, member)`
- Depends on: `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-creds.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_creds_done` (function, line 35) `void bus_creds_done(sd_bus_creds *c)`
  - `sd_bus_creds_ref` (function, line 62) `_public_ sd_bus_creds* sd_bus_creds_ref(sd_bus_creds *c)`
  - `sd_bus_creds_unref` (function, line 82) `_public_ sd_bus_creds* sd_bus_creds_unref(sd_bus_creds *c)`
  - `sd_bus_creds_get_mask` (function, line 121) `_public_ uint64_t sd_bus_creds_get_mask(const sd_bus_creds *c)`
  - `sd_bus_creds_get_augmented_mask` (function, line 127) `_public_ uint64_t sd_bus_creds_get_augmented_mask(const sd_bus_creds *c)`
  - `bus_creds_new` (function, line 133) `sd_bus_creds* bus_creds_new(void)`
  - `bus_creds_new_from_pidref` (function, line 149) `static int bus_creds_new_from_pidref(sd_bus_creds **ret, PidRef *pidref, uint64_t mask)`
  - `sd_bus_creds_new_from_pid` (function, line 172) `_public_ int sd_bus_creds_new_from_pid(sd_bus_creds **ret, pid_t pid, uint64_t mask)`
  - `sd_bus_creds_new_from_pidfd` (function, line 187) `_public_ int sd_bus_creds_new_from_pidfd(sd_bus_creds **ret, int pidfd, uint64_t mask)`
  - `sd_bus_creds_get_uid` (function, line 202) `_public_ int sd_bus_creds_get_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_euid` (function, line 213) `_public_ int sd_bus_creds_get_euid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_suid` (function, line 224) `_public_ int sd_bus_creds_get_suid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_fsuid` (function, line 235) `_public_ int sd_bus_creds_get_fsuid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_gid` (function, line 246) `_public_ int sd_bus_creds_get_gid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_egid` (function, line 257) `_public_ int sd_bus_creds_get_egid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_sgid` (function, line 268) `_public_ int sd_bus_creds_get_sgid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_fsgid` (function, line 279) `_public_ int sd_bus_creds_get_fsgid(sd_bus_creds *c, gid_t *ret)`
  - `sd_bus_creds_get_supplementary_gids` (function, line 290) `_public_ int sd_bus_creds_get_supplementary_gids(sd_bus_creds *c, const gid_t **ret)`
  - `sd_bus_creds_get_pid` (function, line 301) `_public_ int sd_bus_creds_get_pid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_pidfd_dup` (function, line 313) `_public_ int sd_bus_creds_get_pidfd_dup(sd_bus_creds *c, int *ret)`
  - `sd_bus_creds_get_ppid` (function, line 330) `_public_ int sd_bus_creds_get_ppid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_tid` (function, line 347) `_public_ int sd_bus_creds_get_tid(sd_bus_creds *c, pid_t *ret)`
  - `sd_bus_creds_get_selinux_context` (function, line 359) `_public_ int sd_bus_creds_get_selinux_context(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_comm` (function, line 370) `_public_ int sd_bus_creds_get_comm(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_tid_comm` (function, line 382) `_public_ int sd_bus_creds_get_tid_comm(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_exe` (function, line 394) `_public_ int sd_bus_creds_get_exe(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_cgroup` (function, line 408) `_public_ int sd_bus_creds_get_cgroup(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_unit` (function, line 420) `_public_ int sd_bus_creds_get_unit(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_user_unit` (function, line 447) `_public_ int sd_bus_creds_get_user_unit(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_slice` (function, line 474) `_public_ int sd_bus_creds_get_slice(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_user_slice` (function, line 501) `_public_ int sd_bus_creds_get_user_slice(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_session` (function, line 528) `_public_ int sd_bus_creds_get_session(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_owner_uid` (function, line 555) `_public_ int sd_bus_creds_get_owner_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_cmdline` (function, line 574) `_public_ int sd_bus_creds_get_cmdline(sd_bus_creds *c, char ***ret)`
  - `sd_bus_creds_get_audit_session_id` (function, line 594) `_public_ int sd_bus_creds_get_audit_session_id(sd_bus_creds *c, uint32_t *ret)`
  - `sd_bus_creds_get_audit_login_uid` (function, line 608) `_public_ int sd_bus_creds_get_audit_login_uid(sd_bus_creds *c, uid_t *ret)`
  - `sd_bus_creds_get_tty` (function, line 622) `_public_ int sd_bus_creds_get_tty(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_unique_name` (function, line 636) `_public_ int sd_bus_creds_get_unique_name(sd_bus_creds *c, const char **ret)`
  - `sd_bus_creds_get_well_known_names` (function, line 647) `_public_ int sd_bus_creds_get_well_known_names(sd_bus_creds *c, char ***ret)`
  - `sd_bus_creds_get_description` (function, line 680) `_public_ int sd_bus_creds_get_description(sd_bus_creds *c, const char **ret)`
  - `has_cap` (function, line 699) `static int has_cap(sd_bus_creds *c, size_t offset, int capability)`
  - `sd_bus_creds_has_effective_cap` (function, line 718) `_public_ int sd_bus_creds_has_effective_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_permitted_cap` (function, line 728) `_public_ int sd_bus_creds_has_permitted_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_inheritable_cap` (function, line 738) `_public_ int sd_bus_creds_has_inheritable_cap(sd_bus_creds *c, int capability)`
  - `sd_bus_creds_has_bounding_cap` (function, line 748) `_public_ int sd_bus_creds_has_bounding_cap(sd_bus_creds *c, int capability)`
  - `parse_caps` (function, line 758) `static int parse_caps(sd_bus_creds *c, unsigned offset, const char *p)`
  - `bus_creds_add_more` (function, line 799) `int bus_creds_add_more(sd_bus_creds *c, uint64_t mask, PidRef *pidref, pid_t tid)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/audit-util.h`, `src/basic/bus-label.h`, `src/basic/capability-util.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/hexdecoct.h`, `src/basic/nulstr-util.h`, `src/basic/parse-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/terminal-util.h`, `src/basic/user-util.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-creds.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-creds.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `sd_bus_creds` (struct, line 6)
  - `allocated` (type_alias, line 5) `typedef struct sd_bus_creds { bool allocated;`
  - `bus_creds_new` (function, line 77) `sd_bus_creds* bus_creds_new(void);`
  - `bus_creds_done` (function, line 79) `void bus_creds_done(sd_bus_creds *c);`
  - `bus_creds_add_more` (function, line 81) `int bus_creds_add_more(sd_bus_creds *c, uint64_t mask, PidRef *pidref, pid_t tid);`
  - `SD_BUS_CREDS_INIT_FIELDS` (macro, line 65) `#define SD_BUS_CREDS_INIT_FIELDS`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-message.h`

## src/libsystemd/sd-bus/bus-dump-json.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `json_transform_array_or_struct` (function, line 14) `static int json_transform_array_or_struct(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_variant` (function, line 46) `static int json_transform_variant(sd_bus_message *m, const char *contents, sd_json_variant **ret)`
  - `json_transform_dict_array` (function, line 64) `static int json_transform_dict_array(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_one` (function, line 117) `static int json_transform_one(sd_bus_message *m, sd_json_variant **ret)`
  - `json_transform_message` (function, line 276) `static int json_transform_message(sd_bus_message *m, const char *type, sd_json_variant **ret)`
  - `sd_bus_message_dump_json` (function, line 294) `_public_ int sd_bus_message_dump_json(sd_bus_message *m, uint64_t flags, sd_json_variant **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-json/json-util.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-dump.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `indent` (function, line 22) `static char* indent(unsigned level, uint64_t flags)`
  - `sd_bus_message_dump` (function, line 40) `_public_ int sd_bus_message_dump(sd_bus_message *m, FILE *f, uint64_t flags)`
  - `dump_capabilities` (function, line 272) `static void dump_capabilities(
                sd_bus_creds *c,
                FILE *f,
        ...`
  - `bus_creds_dump` (function, line 322) `int bus_creds_dump(sd_bus_creds *c, FILE *f, bool terse)`
  - `STRV_FOREACH` (function, line 411) `STRV_FOREACH(i, cmdline)`
  - `STRV_FOREACH` (function, line 475) `STRV_FOREACH(i, well_known)`
  - `pcapng_optlen` (function, line 496) `static uint16_t pcapng_optlen(size_t len)`
  - `pcapng_putopt` (function, line 500) `static void pcapng_putopt(FILE *f, uint16_t code, const void *data, size_t len)`
  - `pcapng_section_header` (function, line 522) `static void pcapng_section_header(FILE *f, const char *os, const char *app)`
  - `pcapng_interface_header` (function, line 555) `static void pcapng_interface_header(FILE *f, size_t snaplen)`
  - `bus_pcap_header` (function, line 575) `int bus_pcap_header(size_t snaplen, const char *os, const char *info, FILE *f)`
  - `bus_message_pcap_frame` (function, line 584) `int bus_message_pcap_frame(sd_bus_message *m, size_t snaplen, FILE *f)`
  - `MESSAGE_FOREACH_PART` (function, line 627) `MESSAGE_FOREACH_PART(part, i, m)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ansi-color.h`, `src/basic/capability-list.h`, `src/basic/capability-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/log.h`, `src/basic/pcapng.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/libsystemd/sd-bus/bus-dump.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-dump.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_creds_dump` (function, line 6) `int bus_creds_dump(sd_bus_creds *c, FILE *f, bool terse);`
  - `bus_pcap_header` (function, line 8) `int bus_pcap_header(size_t snaplen, const char *os, const char *info, FILE *f);`
  - `bus_message_pcap_frame` (function, line 9) `int bus_message_pcap_frame(sd_bus_message *m, size_t snaplen, FILE *f);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/busctl/busctl.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/test-bus-creds.c`, `src/libsystemd/sd-bus/test-bus-peersockaddr.c`

## src/libsystemd/sd-bus/bus-error.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_error_name_to_errno` (function, line 58) `static int bus_error_name_to_errno(const char *name)`
  - `errno_to_bus_error_const` (function, line 107) `static sd_bus_error errno_to_bus_error_const(int error)`
  - `errno_to_bus_error_name_new` (function, line 164) `static int errno_to_bus_error_name_new(int error, char **ret)`
  - `bus_error_is_dirty` (function, line 184) `bool bus_error_is_dirty(sd_bus_error *e)`
  - `sd_bus_error_free` (function, line 191) `_public_ void sd_bus_error_free(sd_bus_error *e)`
  - `sd_bus_error_set` (function, line 203) `_public_ int sd_bus_error_set(sd_bus_error *e, const char *name, const char *message)`
  - `sd_bus_error_setfv` (function, line 229) `_public_ int sd_bus_error_setfv(sd_bus_error *e, const char *name, const char *format, va_list ap)`
  - `sd_bus_error_setf` (function, line 262) `_public_ int sd_bus_error_setf(sd_bus_error *e, const char *name, const char *format, ...)`
  - `sd_bus_error_copy` (function, line 283) `_public_ int sd_bus_error_copy(sd_bus_error *dest, const sd_bus_error *e)`
  - `sd_bus_error_move` (function, line 317) `_public_ int sd_bus_error_move(sd_bus_error *dest, sd_bus_error *e)`
  - `sd_bus_error_set_const` (function, line 339) `_public_ int sd_bus_error_set_const(sd_bus_error *e, const char *name, const char *message)`
  - `sd_bus_error_is_set` (function, line 353) `_public_ int sd_bus_error_is_set(const sd_bus_error *e)`
  - `sd_bus_error_has_name` (function, line 360) `_public_ int sd_bus_error_has_name(const sd_bus_error *e, const char *name)`
  - `sd_bus_error_has_names_sentinel` (function, line 367) `_public_ int sd_bus_error_has_names_sentinel(const sd_bus_error *e, ...)`
  - `sd_bus_error_get_errno` (function, line 382) `_public_ int sd_bus_error_get_errno(const sd_bus_error *e)`
  - `bus_error_strerror` (function, line 389) `static void bus_error_strerror(sd_bus_error *e, int error)`
  - `sd_bus_error_set_errno` (function, line 458) `_public_ int sd_bus_error_set_errno(sd_bus_error *e, int error)`
  - `sd_bus_error_set_errnofv` (function, line 493) `_public_ int sd_bus_error_set_errnofv(sd_bus_error *e, int error, const char *format, va_list ap)`
  - `sd_bus_error_set_errnof` (function, line 554) `_public_ int sd_bus_error_set_errnof(sd_bus_error *e, int error, const char *format, ...)`
  - `_bus_error_message` (function, line 580) `const char* _bus_error_message(const sd_bus_error *e, int error, char buf[static ERRNO_BUF_LEN])`
  - `map_ok` (function, line 592) `static bool map_ok(const sd_bus_error_map *map)`
  - `sd_bus_error_add_map` (function, line 599) `_public_ int sd_bus_error_add_map(const sd_bus_error_map *map)`
  - `__start_SYSTEMD_BUS_ERROR_MAP` (variable, line 51) `extern const sd_bus_error_map __start_SYSTEMD_BUS_ERROR_MAP[];`
  - `__stop_SYSTEMD_BUS_ERROR_MAP` (variable, line 52) `extern const sd_bus_error_map __stop_SYSTEMD_BUS_ERROR_MAP[];`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/string-util.h`, `src/basic/utf8.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-error.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_error_is_dirty` (function, line 9) `bool bus_error_is_dirty(sd_bus_error *e);`
  - `_bus_error_message` (function, line 11) `const char* _bus_error_message(const sd_bus_error *e, int error, char buf[static ERRNO_BUF_LEN]);`
  - `errors` (variable, line 45) `extern const sd_bus_error_map errors[];`
  - `bus_error_message` (macro, line 16) `#define bus_error_message(e, error)`
  - `BUS_ERROR_OOM` (macro, line 18) `#define BUS_ERROR_OOM`
  - `BUS_ERROR_FAILED` (macro, line 19) `#define BUS_ERROR_FAILED`
  - `BUS_ERROR_MAP_ELF_REGISTER` (macro, line 37) `#define BUS_ERROR_MAP_ELF_REGISTER`
  - `BUS_ERROR_MAP_ELF_USE` (macro, line 44) `#define BUS_ERROR_MAP_ELF_USE(errors)`
  - `BUS_ERROR_MAP_END_MARKER` (macro, line 51) `#define BUS_ERROR_MAP_END_MARKER`
- Depends on: `src/basic/errno-util.h`, `src/libsystemd/sd-common/sd-forward.h`, `src/systemd/sd-bus-protocol.h`
- Imported by: `src/analyze/analyze-critical-chain.c`, `src/analyze/analyze-dot.c`, `src/analyze/analyze-dump.c`, `src/analyze/analyze-fdstore.c`, `src/analyze/analyze-malloc.c`, `src/analyze/analyze-plot.c`, `src/analyze/analyze-security.c`, `src/analyze/analyze-service-watchdogs.c`, `src/analyze/analyze-time-data.c`, `src/analyze/analyze-unit-gdb.c`, `src/analyze/analyze-unit-shell.c`, `src/analyze/analyze-verify-util.c`, `src/analyze/analyze.c`, `src/bless-boot/boot-check-no-failures.c`, `src/busctl/busctl.c`, `src/core/automount.c`, `src/core/cgroup.c`, `src/core/dbus.c`, `src/core/load-fragment.c`, `src/core/main.c`, `src/core/manager.c`, `src/core/path.c`, `src/core/service.c`, `src/core/socket.c`, `src/core/timer.c`, `src/core/transaction.c`, `src/core/varlink-manager.c`, `src/coredump/coredump-submit.c`, `src/coredump/coredumpctl.c`, `src/firstboot/firstboot.c`, `src/fsck/fsck.c`, `src/fstab-generator/fstab-generator.c`, `src/home/homectl.c`, `src/home/homed-manager.c`, `src/hostname/hostnamectl.c`, `src/import/importctl.c`, `src/libsystemd/sd-bus/bus-common-errors.c`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-error.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-error.c`, `src/locale/localectl.c`, `src/locale/localed.c`, `src/login/inhibit.c`, `src/login/loginctl.c`, `src/login/logind-action.c`, `src/login/logind-core.c`, `src/login/logind-dbus.c`, `src/login/logind-session.c`, `src/login/logind-user.c`, `src/login/pam_systemd.c`, `src/login/user-runtime-dir.c`, `src/machine/machine.c`, `src/machine/machinectl.c`, `src/mount/mount-tool.c`, `src/mute-console/mute-console.c`, `src/network/networkd-dhcp-common.c`, `src/network/networkd-manager.c`, `src/network/networkd-wwan-bus.c`, `src/nspawn/nspawn-register.c`, `src/nspawn/nspawn.c`, `src/oom/oomctl.c`, `src/portable/portable.c`, `src/portable/portablectl.c`, `src/portable/portabled-bus.c`, `src/resolve/resolvectl.c`, `src/run/run.c`, `src/shared/bus-unit-util.c`, `src/shared/bus-wait-for-units.c`, `src/shared/cgroup-show.c`, `src/shared/journal-util.c`, `src/shared/tests.c`, `src/shared/verb-log-control.c`, `src/sleep/sleep.c`, `src/sulogin-shell/sulogin-shell.c`, `src/systemctl/systemctl-add-dependency.c`, `src/systemctl/systemctl-cancel-job.c`, `src/systemctl/systemctl-clean-or-freeze.c`, `src/systemctl/systemctl-daemon-reload.c`, `src/systemctl/systemctl-enable.c`, `src/systemctl/systemctl-is-active.c`, `src/systemctl/systemctl-is-enabled.c`, `src/systemctl/systemctl-is-system-running.c`, `src/systemctl/systemctl-kill.c`, `src/systemctl/systemctl-list-jobs.c`, `src/systemctl/systemctl-list-unit-files.c`, `src/systemctl/systemctl-list-units.c`, `src/systemctl/systemctl-log-setting.c`, `src/systemctl/systemctl-logind.c`, `src/systemctl/systemctl-mount.c`, `src/systemctl/systemctl-preset-all.c`, `src/systemctl/systemctl-reset-failed.c`, `src/systemctl/systemctl-service-watchdogs.c`, `src/systemctl/systemctl-set-default.c`, `src/systemctl/systemctl-set-environment.c`, `src/systemctl/systemctl-set-property.c`, `src/systemctl/systemctl-show.c`, `src/systemctl/systemctl-start-special.c`, `src/systemctl/systemctl-start-unit.c`, `src/systemctl/systemctl-switch-root.c`, `src/systemctl/systemctl-trivial-method.c`, `src/sysupdate/sysupdate-util.c`, `src/sysupdate/sysupdated.c`, `src/sysupdate/updatectl.c`, `src/timedate/timedatectl.c`, `src/timedate/timedated.c`, `src/udev/udevadm-util.c`, `src/update-utmp/update-utmp.c`, `src/vmspawn/vmspawn-register.c`, `src/vmspawn/vmspawn-scope.c`, `src/vmspawn/vmspawn.c`

## src/libsystemd/sd-bus/bus-forward.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusFilterCallback` (type_alias, line 11) `typedef struct BusFilterCallback BusFilterCallback;`
  - `BusMatchCallback` (type_alias, line 13) `typedef struct BusMatchCallback BusMatchCallback;`
  - `BusMatchComponent` (type_alias, line 15) `typedef struct BusMatchComponent BusMatchComponent;`
  - `BusMatchNode` (type_alias, line 16) `typedef struct BusMatchNode BusMatchNode;`
  - `BusNode` (type_alias, line 19) `typedef struct BusNode BusNode;`
  - `BusNodeCallback` (type_alias, line 21) `typedef struct BusNodeCallback BusNodeCallback;`
  - `BusNodeEnumerator` (type_alias, line 22) `typedef struct BusNodeEnumerator BusNodeEnumerator;`
  - `BusNodeObjectManager` (type_alias, line 23) `typedef struct BusNodeObjectManager BusNodeObjectManager;`
  - `BusNodeVTable` (type_alias, line 24) `typedef struct BusNodeVTable BusNodeVTable;`
  - `BusVTableMember` (type_alias, line 25) `typedef struct BusVTableMember BusVTableMember;`
  - `BusReplyCallback` (type_alias, line 26) `typedef struct BusReplyCallback BusReplyCallback;`
  - `BusMessageBodyPart` (type_alias, line 28) `typedef struct BusMessageBodyPart BusMessageBodyPart;`
  - `BusMessageContainer` (type_alias, line 30) `typedef struct BusMessageContainer BusMessageContainer;`
  - `BusMessageHeader` (type_alias, line 31) `typedef struct BusMessageHeader BusMessageHeader;`
  - `BusIntrospect` (type_alias, line 32) `typedef struct BusIntrospect BusIntrospect;`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-introspect.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/bus-slot.h`

## src/libsystemd/sd-bus/bus-internal.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `object_path_is_valid` (function, line 14) `bool object_path_is_valid(const char *p)`
  - `object_path_startswith` (function, line 52) `char* object_path_startswith(const char *a, const char *b)`
  - `interface_name_is_valid` (function, line 75) `bool interface_name_is_valid(const char *p)`
  - `service_name_is_valid` (function, line 119) `bool service_name_is_valid(const char *p)`
  - `member_name_is_valid` (function, line 160) `bool member_name_is_valid(const char *p)`
  - `complex_pattern_check` (function, line 195) `static bool complex_pattern_check(char c, const char *a, const char *b)`
  - `namespace_complex_pattern` (function, line 217) `bool namespace_complex_pattern(const char *pattern, const char *value)`
  - `path_complex_pattern` (function, line 221) `bool path_complex_pattern(const char *pattern, const char *value)`
  - `simple_pattern_check` (function, line 235) `static bool simple_pattern_check(char c, const char *a, const char *b)`
  - `namespace_simple_pattern` (function, line 257) `bool namespace_simple_pattern(const char *pattern, const char *value)`
  - `path_simple_pattern` (function, line 261) `bool path_simple_pattern(const char *pattern, const char *value)`
  - `bus_message_type_from_string` (function, line 265) `int bus_message_type_from_string(const char *s, uint8_t *u)`
  - `bus_message_type_to_string` (function, line 280) `const char* bus_message_type_to_string(uint8_t u)`
  - `bus_address_escape` (function, line 293) `char* bus_address_escape(const char *v)`
  - `bus_maybe_reply_error` (function, line 318) `int bus_maybe_reply_error(sd_bus_message *m, int r, const sd_bus_error *e)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/escape.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/systemd/sd-bus.h`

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
  - `BusSlotType` (enum, line 96)
  - `BusState` (enum, line 140)
  - `BusAuth` (enum, line 156)
  - `callback` (type_alias, line 19) `typedef struct BusReplyCallback { sd_bus_message_handler_t callback;`
  - `callback` (type_alias, line 26) `typedef struct BusFilterCallback { sd_bus_message_handler_t callback;`
  - `n_ref` (type_alias, line 106) `typedef struct sd_bus_slot { unsigned n_ref;`
  - `n_ref` (type_alias, line 161) `typedef struct sd_bus { unsigned n_ref;`
  - `BUS_IS_OPEN` (function, line 152) `static inline bool BUS_IS_OPEN(BusState state)`
  - `bus_message_type_from_string` (function, line 352) `int bus_message_type_from_string(const char *s, uint8_t *u);`
  - `bus_resolve` (function, line 357) `sd_bus *bus_resolve(sd_bus *bus);`
  - `bus_ensure_running` (function, line 359) `int bus_ensure_running(sd_bus *bus);`
  - `bus_start_running` (function, line 360) `int bus_start_running(sd_bus *bus);`
  - `bus_next_address` (function, line 361) `int bus_next_address(sd_bus *bus);`
  - `bus_seal_synthetic_message` (function, line 363) `int bus_seal_synthetic_message(sd_bus *b, sd_bus_message *m);`
  - `bus_rqueue_make_room` (function, line 365) `int bus_rqueue_make_room(sd_bus *bus);`
  - `bus_origin_changed` (function, line 367) `bool bus_origin_changed(sd_bus *bus);`
  - `bus_address_escape` (function, line 369) `char* bus_address_escape(const char *v);`
  - `bus_attach_io_events` (function, line 371) `int bus_attach_io_events(sd_bus *b);`
  - `bus_attach_inotify_event` (function, line 372) `int bus_attach_inotify_event(sd_bus *b);`
  - `bus_close_inotify_fd` (function, line 374) `void bus_close_inotify_fd(sd_bus *b);`
  - `bus_close_io_fds` (function, line 375) `void bus_close_io_fds(sd_bus *b);`
  - `bus_add_match_full` (function, line 377) `int bus_add_match_full( sd_bus *bus, sd_bus_slot **slot, bool asynchronous, const char *match, sd_bus_message_handler_t callback, sd_bus_message_handler_t install_callback, void *userdata, uint64_t ti`
  - `bus_set_address_user` (function, line 398) `int bus_set_address_user(sd_bus *bus);`
  - `bus_set_address_system_remote` (function, line 399) `int bus_set_address_system_remote(sd_bus *b, const char *host);`
  - `bus_set_address_machine` (function, line 400) `int bus_set_address_machine(sd_bus *b, RuntimeScope runtime_scope, const char *machine);`
  - `bus_maybe_reply_error` (function, line 402) `int bus_maybe_reply_error(sd_bus_message *m, int r, const sd_bus_error *e);`
  - `bus_enter_closing` (function, line 410) `void bus_enter_closing(sd_bus *bus, int exit_code);`
  - `bus_set_state` (function, line 412) `void bus_set_state(sd_bus *bus, BusState state);`
  - `DEFAULT_SYSTEM_BUS_ADDRESS` (macro, line 17) `#define DEFAULT_SYSTEM_BUS_ADDRESS`
  - `DEFAULT_USER_BUS_ADDRESS_FMT` (macro, line 18) `#define DEFAULT_USER_BUS_ADDRESS_FMT`
  - `BUS_DEFAULT_TIMEOUT` (macro, line 314) `#define BUS_DEFAULT_TIMEOUT`
  - `BUS_AUTH_TIMEOUT` (macro, line 318) `#define BUS_AUTH_TIMEOUT`
  - `BUS_WQUEUE_MAX` (macro, line 320) `#define BUS_WQUEUE_MAX`
  - `BUS_RQUEUE_MAX` (macro, line 321) `#define BUS_RQUEUE_MAX`
  - `BUS_MESSAGE_SIZE_MAX` (macro, line 323) `#define BUS_MESSAGE_SIZE_MAX`
  - `BUS_AUTH_SIZE_MAX` (macro, line 324) `#define BUS_AUTH_SIZE_MAX`
  - `BUS_PATH_SIZE_MAX` (macro, line 328) `#define BUS_PATH_SIZE_MAX`
  - `BUS_CONTAINER_DEPTH` (macro, line 330) `#define BUS_CONTAINER_DEPTH`
  - `BUS_ARRAY_MAX_SIZE` (macro, line 333) `#define BUS_ARRAY_MAX_SIZE`
  - `BUS_FDS_MAX` (macro, line 335) `#define BUS_FDS_MAX`
  - `BUS_EXEC_ARGV_MAX` (macro, line 337) `#define BUS_EXEC_ARGV_MAX`
  - `error_name_is_valid` (macro, line 355) `#define error_name_is_valid`
  - `OBJECT_PATH_FOREACH_PREFIX` (macro, line 387) `#define OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `BUS_DONT_DESTROY` (macro, line 394) `#define BUS_DONT_DESTROY(bus)`
  - `bus_assert_return` (macro, line 404) `#define bus_assert_return(expr, r, error)`
- Depends on: `src/basic/constants.h`, `src/basic/list.h`, `src/basic/pidref.h`, `src/basic/runtime-scope.h`, `src/basic/socket-util.h`, `src/libsystemd/sd-bus/bus-forward.h`, `src/libsystemd/sd-bus/bus-kernel.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/systemd/sd-id128.h`
- Imported by: `src/analyze/analyze-malloc.c`, `src/busctl/busctl.c`, `src/core/dbus.c`, `src/core/unit.c`, `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-convenience.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-kernel.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/bus-type.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-address.c`, `src/libsystemd/sd-bus/test-bus-benchmark.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-cleanup.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-bus/test-bus-match.c`, `src/libsystemd/sd-bus/test-bus-objects.c`, `src/libsystemd/sd-bus/test-bus-signature.c`, `src/libsystemd/sd-bus/test-bus-watch-bind.c`, `src/login/pam_systemd.c`, `src/machine/machine.c`, `src/network/networkd-wwan-bus.c`, `src/shared/bus-util.c`, `src/shared/bus-wait-for-jobs.c`, `src/shared/pam-util.c`, `src/stdio-bridge/stdio-bridge.c`, `src/vmspawn/vmspawn.c`

## src/libsystemd/sd-bus/bus-introspect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `introspect_begin` (function, line 72) `int introspect_begin(BusIntrospect *i, bool trusted)`
  - `introspect_write_default_interfaces` (function, line 91) `int introspect_write_default_interfaces(BusIntrospect *i, bool object_manager)`
  - `set_interface_name` (function, line 105) `static int set_interface_name(BusIntrospect *i, const char *interface_name)`
  - `introspect_write_child_nodes` (function, line 121) `int introspect_write_child_nodes(BusIntrospect *i, OrderedSet *s, const char *prefix)`
  - `introspect_write_flags` (function, line 143) `static void introspect_write_flags(BusIntrospect *i, int type, uint64_t flags)`
  - `introspect_write_arguments` (function, line 173) `static int introspect_write_arguments(BusIntrospect *i, const char *signature, const char **names...`
  - `introspect_write_interface` (function, line 205) `int introspect_write_interface(
                BusIntrospect *i,
                const char *int...`
  - `introspect_finish` (function, line 273) `int introspect_finish(BusIntrospect *i, char **ret)`
  - `introspect_done` (function, line 284) `void introspect_done(BusIntrospect *i)`
  - `BUS_INTROSPECT_DOCTYPE` (macro, line 15) `#define BUS_INTROSPECT_DOCTYPE`
  - `BUS_INTROSPECT_INTERFACE_PEER` (macro, line 19) `#define BUS_INTROSPECT_INTERFACE_PEER`
  - `BUS_INTROSPECT_INTERFACE_INTROSPECTABLE` (macro, line 27) `#define BUS_INTROSPECT_INTERFACE_INTROSPECTABLE`
  - `BUS_INTROSPECT_INTERFACE_PROPERTIES` (macro, line 34) `#define BUS_INTROSPECT_INTERFACE_PROPERTIES`
  - `BUS_INTROSPECT_INTERFACE_OBJECT_MANAGER` (macro, line 57) `#define BUS_INTROSPECT_INTERFACE_OBJECT_MANAGER`
- Depends on: `src/basic/memstream-util.h`, `src/basic/ordered-set.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-introspect.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/systemd/sd-bus-vtable.h`

## src/libsystemd/sd-bus/bus-introspect.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusIntrospect` (struct, line 7)
  - `m` (type_alias, line 6) `typedef struct BusIntrospect { MemStream m;`
  - `introspect_begin` (function, line 13) `int introspect_begin(BusIntrospect *i, bool trusted);`
  - `introspect_write_default_interfaces` (function, line 14) `int introspect_write_default_interfaces(BusIntrospect *i, bool object_manager);`
  - `introspect_write_child_nodes` (function, line 15) `int introspect_write_child_nodes(BusIntrospect *i, OrderedSet *s, const char *prefix);`
  - `introspect_write_interface` (function, line 16) `int introspect_write_interface( BusIntrospect *i, const char *interface_name, const sd_bus_vtable *v);`
  - `introspect_finish` (function, line 20) `int introspect_finish(BusIntrospect *i, char **ret);`
  - `introspect_done` (function, line 21) `void introspect_done(BusIntrospect *i);`
- Depends on: `src/basic/memstream-util.h`, `src/libsystemd/sd-bus/bus-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/test-bus-introspect.c`, `src/shared/bus-object.c`

## src/libsystemd/sd-bus/bus-kernel.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `close_and_munmap` (function, line 10) `void close_and_munmap(int fd, void *address, size_t size)`
  - `bus_flush_memfd` (function, line 20) `void bus_flush_memfd(sd_bus *b)`
- Depends on: `src/basic/fd-util.h`, `src/basic/memory-util.h`, `src/include/override/sys/mman.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-kernel.h`

## src/libsystemd/sd-bus/bus-kernel.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `memfd_cache` (struct, line 16)
  - `close_and_munmap` (function, line 23) `void close_and_munmap(int fd, void *address, size_t size);`
  - `bus_flush_memfd` (function, line 24) `void bus_flush_memfd(sd_bus *bus);`
  - `MEMFD_CACHE_MAX` (macro, line 6) `#define MEMFD_CACHE_MAX`
  - `MEMFD_CACHE_ITEM_SIZE_MAX` (macro, line 10) `#define MEMFD_CACHE_ITEM_SIZE_MAX`
  - `MEMFD_MIN_SIZE` (macro, line 14) `#define MEMFD_MIN_SIZE`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-kernel.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-match.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BUS_MATCH_IS_COMPARE` (function, line 53) `static bool BUS_MATCH_IS_COMPARE(BusMatchNodeType t)`
  - `BUS_MATCH_CAN_HASH` (function, line 57) `static bool BUS_MATCH_CAN_HASH(BusMatchNodeType t)`
  - `bus_match_node_free` (function, line 63) `static void bus_match_node_free(BusMatchNode *node)`
  - `bus_match_node_maybe_free` (function, line 105) `static bool bus_match_node_maybe_free(BusMatchNode *node)`
  - `value_node_test` (function, line 121) `static bool value_node_test(
                BusMatchNode *node,
                BusMatchNodeType...`
  - `value_node_same` (function, line 205) `static bool value_node_same(
                BusMatchNode *node,
                BusMatchNodeType...`
  - `bus_match_run` (function, line 240) `int bus_match_run(
                sd_bus *bus,
                BusMatchNode *node,
             ...`
  - `STRV_FOREACH` (function, line 388) `STRV_FOREACH(i, test_strv)`
  - `bus_match_add_compare_value` (function, line 429) `static int bus_match_add_compare_value(
                BusMatchNode *where,
                BusM...`
  - `bus_match_add_leaf` (function, line 541) `static int bus_match_add_leaf(
                BusMatchNode *where,
                BusMatchCallb...`
  - `bus_match_node_type_from_string` (function, line 569) `BusMatchNodeType bus_match_node_type_from_string(const char *k, size_t n)`
  - `match_component_compare` (function, line 694) `static int match_component_compare(const BusMatchComponent *a, const BusMatchComponent *b)`
  - `bus_match_parse_free` (function, line 698) `void bus_match_parse_free(BusMatchComponent *components, size_t n_components)`
  - `bus_match_parse` (function, line 705) `int bus_match_parse(
                const char *match,
                BusMatchComponent **ret_c...`
  - `bus_match_to_string` (function, line 828) `char* bus_match_to_string(BusMatchComponent *components, size_t n_components)`
  - `bus_match_add` (function, line 868) `int bus_match_add(
                BusMatchNode *root,
                BusMatchComponent *compone...`
  - `bus_match_remove` (function, line 892) `int bus_match_remove(
                BusMatchNode *root,
                BusMatchCallback *callb...`
  - `bus_match_free` (function, line 925) `void bus_match_free(BusMatchNode *node)`
  - `bus_match_node_type_to_string` (function, line 946) `const char* bus_match_node_type_to_string(BusMatchNodeType t, char buf[], size_t l)`
  - `bus_match_dump` (function, line 996) `void bus_match_dump(FILE *out, BusMatchNode *node, unsigned level)`
  - `bus_match_get_scope` (function, line 1027) `BusMatchScope bus_match_get_scope(const BusMatchComponent *components, size_t n_components)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/hexdecoct.h`, `src/basic/memstream-util.h`, `src/basic/sort-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-match.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusMatchCallback` (struct, line 31)
  - `BusMatchNode` (struct, line 49)
  - `BusMatchComponent` (struct, line 68)
  - `BusMatchNodeType` (enum, line 6)
  - `BusMatchScope` (enum, line 74)
  - `callback` (type_alias, line 30) `typedef struct BusMatchCallback { sd_bus_message_handler_t callback;`
  - `type` (type_alias, line 48) `typedef struct BusMatchNode { BusMatchNodeType type;`
  - `type` (type_alias, line 67) `typedef struct BusMatchComponent { BusMatchNodeType type;`
  - `bus_match_run` (function, line 80) `int bus_match_run(sd_bus *bus, BusMatchNode *node, sd_bus_message *m);`
  - `bus_match_add` (function, line 82) `int bus_match_add(BusMatchNode *root, BusMatchComponent *components, size_t n_components, BusMatchCallback *callback);`
  - `bus_match_remove` (function, line 83) `int bus_match_remove(BusMatchNode *root, BusMatchCallback *callback);`
  - `bus_match_free` (function, line 85) `void bus_match_free(BusMatchNode *node);`
  - `bus_match_dump` (function, line 87) `void bus_match_dump(FILE *out, BusMatchNode *node, unsigned level);`
  - `bus_match_node_type_to_string` (function, line 89) `const char* bus_match_node_type_to_string(BusMatchNodeType t, char buf[], size_t l);`
  - `bus_match_parse` (function, line 92) `int bus_match_parse(const char *match, BusMatchComponent **ret_components, size_t *ret_n_components);`
  - `bus_match_parse_free` (function, line 93) `void bus_match_parse_free(BusMatchComponent *components, size_t n_components);`
  - `bus_match_to_string` (function, line 94) `char* bus_match_to_string(BusMatchComponent *components, size_t n_components);`
- Depends on: `src/libsystemd/sd-bus/bus-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/fuzz-bus-match.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-match.c`

## src/libsystemd/sd-bus/bus-message.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusTypeStack` (struct, line 1815)
  - `adjust_pointer` (function, line 22) `static void* adjust_pointer(const void *p, void *old_base, size_t sz, void *new_base)`
  - `message_free_part` (function, line 39) `static void message_free_part(sd_bus_message *m, BusMessageBodyPart *part)`
  - `message_reset_parts` (function, line 66) `static void message_reset_parts(sd_bus_message *m)`
  - `message_get_last_container` (function, line 85) `static BusMessageContainer* message_get_last_container(sd_bus_message *m)`
  - `message_free_last_container` (function, line 95) `static void message_free_last_container(sd_bus_message *m)`
  - `message_reset_containers` (function, line 108) `static void message_reset_containers(sd_bus_message *m)`
  - `message_free` (function, line 118) `static sd_bus_message* message_free(sd_bus_message *m)`
  - `message_extend_fields` (function, line 145) `static void* message_extend_fields(sd_bus_message *m, size_t sz, bool add_offset)`
  - `message_append_field_string` (function, line 212) `static int message_append_field_string(
                sd_bus_message *m,
                uint64...`
  - `message_append_field_signature` (function, line 254) `static int message_append_field_signature(
                sd_bus_message *m,
                uin...`
  - `message_append_field_uint32` (function, line 294) `static int message_append_field_uint32(sd_bus_message *m, uint64_t h, uint32_t x)`
  - `message_append_reply_cookie` (function, line 318) `static int message_append_reply_cookie(sd_bus_message *m, uint64_t cookie)`
  - `message_from_header` (function, line 328) `static int message_from_header(
                sd_bus *bus,
                void *buffer,
      ...`
  - `bus_message_from_malloc` (function, line 405) `int bus_message_from_malloc(
                sd_bus *bus,
                void *buffer,
         ...`
  - `sd_bus_message_new` (function, line 453) `_public_ int sd_bus_message_new(
                sd_bus *bus,
                sd_bus_message **re...`
  - `sd_bus_message_new_signal_to` (function, line 485) `_public_ int sd_bus_message_new_signal_to(
                sd_bus *bus,
                sd_bus_me...`
  - `sd_bus_message_new_signal` (function, line 533) `_public_ int sd_bus_message_new_signal(
                sd_bus *bus,
                sd_bus_messa...`
  - `sd_bus_message_new_method_call` (function, line 543) `_public_ int sd_bus_message_new_method_call(
                sd_bus *bus,
                sd_bus_...`
  - `message_new_reply` (function, line 592) `static int message_new_reply(
                sd_bus_message *call,
                uint8_t type,...`
  - `sd_bus_message_new_method_return` (function, line 642) `_public_ int sd_bus_message_new_method_return(
                sd_bus_message *call,
            ...`
  - `sd_bus_message_new_method_error` (function, line 649) `_public_ int sd_bus_message_new_method_error(
                sd_bus_message *call,
             ...`
  - `sd_bus_message_new_method_errorf` (function, line 680) `_public_ int sd_bus_message_new_method_errorf(
                sd_bus_message *call,
            ...`
  - `sd_bus_message_new_method_errno` (function, line 700) `_public_ int sd_bus_message_new_method_errno(
                sd_bus_message *call,
             ...`
  - `sd_bus_message_new_method_errnof` (function, line 716) `_public_ int sd_bus_message_new_method_errnof(
                sd_bus_message *call,
            ...`
  - `bus_message_set_sender_local` (function, line 733) `void bus_message_set_sender_local(sd_bus *bus, sd_bus_message *m)`
  - `bus_message_set_sender_driver` (function, line 742) `void bus_message_set_sender_driver(sd_bus *bus, sd_bus_message *m)`
  - `bus_message_new_synthetic_error` (function, line 751) `int bus_message_new_synthetic_error(
                sd_bus *bus,
                uint64_t cookie...`
  - `sd_bus_message_ref` (function, line 801) `_public_ sd_bus_message* sd_bus_message_ref(sd_bus_message *m)`
  - `sd_bus_message_unref` (function, line 816) `_public_ sd_bus_message* sd_bus_message_unref(sd_bus_message *m)`
  - `bus_message_ref_queued` (function, line 840) `sd_bus_message* bus_message_ref_queued(sd_bus_message *m, sd_bus *bus)`
  - `bus_message_unref_queued` (function, line 857) `sd_bus_message* bus_message_unref_queued(sd_bus_message *m, sd_bus *bus)`
  - `sd_bus_message_get_type` (function, line 875) `_public_ int sd_bus_message_get_type(sd_bus_message *m, uint8_t *ret)`
  - `sd_bus_message_get_cookie` (function, line 883) `_public_ int sd_bus_message_get_cookie(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_reply_cookie` (function, line 897) `_public_ int sd_bus_message_get_reply_cookie(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_expect_reply` (function, line 908) `_public_ int sd_bus_message_get_expect_reply(sd_bus_message *m)`
  - `sd_bus_message_get_auto_start` (function, line 915) `_public_ int sd_bus_message_get_auto_start(sd_bus_message *m)`
  - `sd_bus_message_get_allow_interactive_authorization` (function, line 921) `_public_ int sd_bus_message_get_allow_interactive_authorization(sd_bus_message *m)`
  - `sd_bus_message_get_path` (function, line 928) `_public_ const char* sd_bus_message_get_path(sd_bus_message *m)`
  - `sd_bus_message_get_interface` (function, line 934) `_public_ const char* sd_bus_message_get_interface(sd_bus_message *m)`
  - `sd_bus_message_get_member` (function, line 940) `_public_ const char* sd_bus_message_get_member(sd_bus_message *m)`
  - `sd_bus_message_get_destination` (function, line 946) `_public_ const char* sd_bus_message_get_destination(sd_bus_message *m)`
  - `sd_bus_message_get_sender` (function, line 952) `_public_ const char* sd_bus_message_get_sender(sd_bus_message *m)`
  - `sd_bus_message_get_error` (function, line 958) `_public_ const sd_bus_error* sd_bus_message_get_error(sd_bus_message *m)`
  - `sd_bus_message_get_monotonic_usec` (function, line 967) `_public_ int sd_bus_message_get_monotonic_usec(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_realtime_usec` (function, line 978) `_public_ int sd_bus_message_get_realtime_usec(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_seqnum` (function, line 989) `_public_ int sd_bus_message_get_seqnum(sd_bus_message *m, uint64_t *ret)`
  - `sd_bus_message_get_creds` (function, line 1000) `_public_ sd_bus_creds* sd_bus_message_get_creds(sd_bus_message *m)`
  - `sd_bus_message_is_signal` (function, line 1009) `_public_ int sd_bus_message_is_signal(
                sd_bus_message *m,
                const c...`
  - `sd_bus_message_is_method_call` (function, line 1028) `_public_ int sd_bus_message_is_method_call(
                sd_bus_message *m,
                co...`
  - `sd_bus_message_is_method_error` (function, line 1047) `_public_ int sd_bus_message_is_method_error(sd_bus_message *m, const char *name)`
  - `sd_bus_message_set_expect_reply` (function, line 1059) `_public_ int sd_bus_message_set_expect_reply(sd_bus_message *m, int b)`
  - `sd_bus_message_set_auto_start` (function, line 1069) `_public_ int sd_bus_message_set_auto_start(sd_bus_message *m, int b)`
  - `sd_bus_message_set_allow_interactive_authorization` (function, line 1078) `_public_ int sd_bus_message_set_allow_interactive_authorization(sd_bus_message *m, int b)`
  - `message_append_part` (function, line 1087) `static BusMessageBodyPart* message_append_part(sd_bus_message *m)`
  - `part_zero` (function, line 1117) `static void part_zero(BusMessageBodyPart *part, size_t sz)`
  - `part_make_space` (function, line 1131) `static int part_make_space(
                struct sd_bus_message *m,
                BusMessageB...`
  - `message_extend_containers` (function, line 1168) `static void message_extend_containers(sd_bus_message *m, size_t expand)`
  - `message_extend_body` (function, line 1183) `static void* message_extend_body(
                sd_bus_message *m,
                size_t align...`
  - `message_push_fd` (function, line 1275) `static int message_push_fd(sd_bus_message *m, int fd)`
  - `message_append_basic` (function, line 1302) `int message_append_basic(sd_bus_message *m, char type, const void *p, const void **stored)`
  - `sd_bus_message_append_basic` (function, line 1437) `_public_ int sd_bus_message_append_basic(sd_bus_message *m, char type, const void *p)`
  - `sd_bus_message_append_string_space` (function, line 1441) `_public_ int sd_bus_message_append_string_space(
                sd_bus_message *m,
             ...`
  - `sd_bus_message_append_string_iovec` (function, line 1490) `_public_ int sd_bus_message_append_string_iovec(
                sd_bus_message *m,
             ...`
  - `bus_message_open_array` (function, line 1524) `static int bus_message_open_array(
                sd_bus_message *m,
                BusMessageC...`
  - `bus_message_open_variant` (function, line 1601) `static int bus_message_open_variant(
                sd_bus_message *m,
                BusMessag...`
  - `bus_message_open_struct` (function, line 1651) `static int bus_message_open_struct(
                sd_bus_message *m,
                BusMessage...`
  - `bus_message_open_dict_entry` (function, line 1701) `static int bus_message_open_dict_entry(
                sd_bus_message *m,
                BusMes...`
  - `sd_bus_message_open_container` (function, line 1735) `_public_ int sd_bus_message_open_container(
                sd_bus_message *m,
                ch...`
  - `sd_bus_message_close_container` (function, line 1794) `_public_ int sd_bus_message_close_container(sd_bus_message *m)`
  - `type_stack_push` (function, line 1821) `static int type_stack_push(
                BusTypeStack *stack,
                unsigned max,
  ...`
  - `type_stack_pop` (function, line 1844) `static int type_stack_pop(
                BusTypeStack *stack,
                unsigned max,
   ...`
  - `sd_bus_message_appendv` (function, line 1870) `_public_ int sd_bus_message_appendv(
                sd_bus_message *m,
                const cha...`
  - `sd_bus_message_append` (function, line 2076) `_public_ int sd_bus_message_append(sd_bus_message *m, const char *types, ...)`
  - `sd_bus_message_append_array_space` (function, line 2087) `_public_ int sd_bus_message_append_array_space(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_array` (function, line 2128) `_public_ int sd_bus_message_append_array(
                sd_bus_message *m,
                char...`
  - `sd_bus_message_append_array_iovec` (function, line 2151) `_public_ int sd_bus_message_append_array_iovec(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_array_memfd` (function, line 2187) `_public_ int sd_bus_message_append_array_memfd(
                sd_bus_message *m,
              ...`
  - `sd_bus_message_append_string_memfd` (function, line 2264) `_public_ int sd_bus_message_append_string_memfd(
                sd_bus_message *m,
             ...`
  - `sd_bus_message_append_strv` (function, line 2352) `_public_ int sd_bus_message_append_strv(sd_bus_message *m, char **l)`
  - `STRV_FOREACH` (function, line 2363) `STRV_FOREACH(i, l)`
  - `bus_message_close_header` (function, line 2372) `static int bus_message_close_header(sd_bus_message *m)`
  - `sd_bus_message_seal` (function, line 2385) `_public_ int sd_bus_message_seal(sd_bus_message *m, uint64_t cookie, uint64_t timeout_usec)`
  - `MESSAGE_FOREACH_PART` (function, line 2445) `MESSAGE_FOREACH_PART(part, i, m)
                        if (part->memfd >= 0 &&
                ...`
  - `bus_body_part_map` (function, line 2477) `int bus_body_part_map(BusMessageBodyPart *part)`
  - `bus_body_part_unmap` (function, line 2519) `void bus_body_part_unmap(BusMessageBodyPart *part)`
  - `message_end_of_signature` (function, line 2542) `static bool message_end_of_signature(sd_bus_message *m)`
  - `message_end_of_array` (function, line 2551) `static bool message_end_of_array(sd_bus_message *m, size_t index)`
  - `sd_bus_message_at_end` (function, line 2564) `_public_ int sd_bus_message_at_end(sd_bus_message *m, int complete)`
  - `find_part` (function, line 2580) `static BusMessageBodyPart* find_part(sd_bus_message *m, size_t index, size_t sz, void **ret)`
  - `message_peek_body` (function, line 2622) `static int message_peek_body(
                sd_bus_message *m,
                size_t *rindex,
...`
  - `validate_nul` (function, line 2674) `static bool validate_nul(const char *s, size_t l)`
  - `validate_string` (function, line 2687) `static bool validate_string(const char *s, size_t l)`
  - `validate_signature` (function, line 2699) `static bool validate_signature(const char *s, size_t l)`
  - `validate_object_path` (function, line 2711) `static bool validate_object_path(const char *s, size_t l)`
  - `sd_bus_message_read_basic` (function, line 2722) `_public_ int sd_bus_message_read_basic(sd_bus_message *m, char type, void *ret)`
  - `bus_message_enter_array` (function, line 2862) `static int bus_message_enter_array(
                sd_bus_message *m,
                BusMessage...`
  - `bus_message_enter_variant` (function, line 2916) `static int bus_message_enter_variant(
                sd_bus_message *m,
                BusMessa...`
  - `bus_message_enter_struct` (function, line 2971) `static int bus_message_enter_struct(
                sd_bus_message *m,
                BusMessag...`
  - `bus_message_enter_dict_entry` (function, line 3006) `static int bus_message_enter_dict_entry(
                sd_bus_message *m,
                BusMe...`
  - `sd_bus_message_enter_container` (function, line 3044) `_public_ int sd_bus_message_enter_container(
                sd_bus_message *m,
                c...`
  - `sd_bus_message_exit_container` (function, line 3143) `_public_ int sd_bus_message_exit_container(sd_bus_message *m)`
  - `message_quit_container` (function, line 3170) `static void message_quit_container(sd_bus_message *m)`
  - `sd_bus_message_peek_type` (function, line 3190) `_public_ int sd_bus_message_peek_type(sd_bus_message *m, char *ret_type, const char **ret_contents)`
  - `sd_bus_message_rewind` (function, line 3303) `_public_ int sd_bus_message_rewind(sd_bus_message *m, int complete)`
  - `sd_bus_message_readv` (function, line 3324) `_public_ int sd_bus_message_readv(
                sd_bus_message *m,
                const char ...`
  - `sd_bus_message_read` (function, line 3526) `_public_ int sd_bus_message_read(sd_bus_message *m, const char *types, ...)`
  - `sd_bus_message_skip` (function, line 3537) `_public_ int sd_bus_message_skip(sd_bus_message *m, const char *types)`
  - `sd_bus_message_read_array` (function, line 3699) `_public_ int sd_bus_message_read_array(
                sd_bus_message *m,
                char t...`
  - `message_peek_fields` (function, line 3759) `static int message_peek_fields(
                sd_bus_message *m,
                size_t *rindex...`
  - `message_peek_field_uint32` (function, line 3797) `static int message_peek_field_uint32(
                sd_bus_message *m,
                size_t *...`
  - `message_peek_field_string` (function, line 3819) `static int message_peek_field_string(
                sd_bus_message *m,
                bool (*v...`
  - `message_peek_field_signature` (function, line 3862) `static int message_peek_field_signature(
                sd_bus_message *m,
                size_...`
  - `message_skip_fields` (function, line 3897) `static int message_skip_fields(
                sd_bus_message *m,
                size_t *ri,
  ...`
  - `message_parse_fields` (function, line 4033) `static int message_parse_fields(sd_bus_message *m, bool got_ctrunc)`
  - `sd_bus_message_set_destination` (function, line 4277) `_public_ int sd_bus_message_set_destination(sd_bus_message *m, const char *destination)`
  - `sd_bus_message_set_sender` (function, line 4287) `_public_ int sd_bus_message_set_sender(sd_bus_message *m, const char *sender)`
  - `bus_message_get_blob` (function, line 4297) `int bus_message_get_blob(sd_bus_message *m, void **buffer, size_t *sz)`
  - `sd_bus_message_read_strv_extend` (function, line 4325) `_public_ int sd_bus_message_read_strv_extend(sd_bus_message *m, char ***l)`
  - `sd_bus_message_read_strv` (function, line 4360) `_public_ int sd_bus_message_read_strv(sd_bus_message *m, char ***ret)`
  - `bus_message_get_arg_skip` (function, line 4376) `static int bus_message_get_arg_skip(
                sd_bus_message *m,
                unsigned ...`
  - `bus_message_get_arg` (function, line 4418) `int bus_message_get_arg(sd_bus_message *m, unsigned i, const char **str)`
  - `bus_message_get_arg_strv` (function, line 4435) `int bus_message_get_arg_strv(sd_bus_message *m, unsigned i, char ***strv)`
  - `sd_bus_message_get_errno` (function, line 4455) `_public_ int sd_bus_message_get_errno(sd_bus_message *m)`
  - `sd_bus_message_get_signature` (function, line 4464) `_public_ const char* sd_bus_message_get_signature(sd_bus_message *m, int complete)`
  - `sd_bus_message_is_empty` (function, line 4473) `_public_ int sd_bus_message_is_empty(sd_bus_message *m)`
  - `sd_bus_message_has_signature` (function, line 4479) `_public_ int sd_bus_message_has_signature(sd_bus_message *m, const char *signature)`
  - `sd_bus_message_copy` (function, line 4485) `_public_ int sd_bus_message_copy(sd_bus_message *m, sd_bus_message *source, int all)`
  - `sd_bus_message_verify_type` (function, line 4562) `_public_ int sd_bus_message_verify_type(sd_bus_message *m, char type, const char *contents)`
  - `sd_bus_message_get_bus` (function, line 4587) `_public_ sd_bus* sd_bus_message_get_bus(sd_bus_message *m)`
  - `bus_message_remarshal` (function, line 4593) `int bus_message_remarshal(sd_bus *bus, sd_bus_message **m)`
  - `sd_bus_message_get_priority` (function, line 4682) `_public_ int sd_bus_message_get_priority(sd_bus_message *m, int64_t *ret)`
  - `sd_bus_message_set_priority` (function, line 4697) `_public_ int sd_bus_message_set_priority(sd_bus_message *m, int64_t priority)`
  - `sd_bus_message_sensitive` (function, line 4711) `_public_ int sd_bus_message_sensitive(sd_bus_message *m)`
  - `bus_message_make_log_fields` (function, line 4718) `char** bus_message_make_log_fields(sd_bus_message *m)`
  - `array` (function, line 4205) `* might have truncated the fd array (e.g., due to LSM denials blocking fd passing). In that case, * we also accept fewer fds than declared. Any attempt to actually use a truncated fd will fail later *`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/utf8.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-message.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BusMessageHeader` (struct, line 14)
  - `BusMessageContainer` (struct, line 26)
  - `BusMessageBodyPart` (struct, line 41)
  - `sd_bus_message` (struct, line 56)
  - `endian` (type_alias, line 13) `typedef struct BusMessageHeader { uint8_t endian;`
  - `enclosing` (type_alias, line 25) `typedef struct BusMessageContainer { char enclosing;`
  - `n_ref` (type_alias, line 55) `typedef struct sd_bus_message { /* Caveat: a message can be referenced in two different ways: the main (user-facing) way will also * pin the bus connection object the message is associated with. The secondary way ("queued") is used * when a message is in the read or write queues of the bus connection object, which will not pin the * bus connection object. This is necessary so that we don't have to have a pair of cyclic references * between a message that is queued and its connection: as soon as a message is only referenced by * the connection (by means of being queued) and the connection itself has no other references it * will be freed. */ unsigned n_ref;`
  - `BUS_MESSAGE_NEED_BSWAP` (function, line 135) `static inline bool BUS_MESSAGE_NEED_BSWAP(sd_bus_message *m)`
  - `BUS_MESSAGE_BSWAP16` (function, line 139) `static inline uint16_t BUS_MESSAGE_BSWAP16(sd_bus_message *m, uint16_t u)`
  - `BUS_MESSAGE_BSWAP32` (function, line 143) `static inline uint32_t BUS_MESSAGE_BSWAP32(sd_bus_message *m, uint32_t u)`
  - `BUS_MESSAGE_BSWAP64` (function, line 147) `static inline uint64_t BUS_MESSAGE_BSWAP64(sd_bus_message *m, uint64_t u)`
  - `BUS_MESSAGE_COOKIE` (function, line 151) `static inline uint64_t BUS_MESSAGE_COOKIE(sd_bus_message *m)`
  - `BUS_MESSAGE_SIZE` (function, line 155) `static inline size_t BUS_MESSAGE_SIZE(sd_bus_message *m)`
  - `BUS_MESSAGE_BODY_BEGIN` (function, line 162) `static inline size_t BUS_MESSAGE_BODY_BEGIN(sd_bus_message *m)`
  - `BUS_MESSAGE_FIELDS` (function, line 168) `static inline void* BUS_MESSAGE_FIELDS(sd_bus_message *m)`
  - `bus_message_get_blob` (function, line 172) `int bus_message_get_blob(sd_bus_message *m, void **buffer, size_t *sz);`
  - `bus_message_from_malloc` (function, line 174) `int bus_message_from_malloc( sd_bus *bus, void *buffer, size_t length, int *fds, size_t n_fds, bool got_ctrunc, const char *label, sd_bus_message **ret);`
  - `bus_message_get_arg` (function, line 184) `int bus_message_get_arg(sd_bus_message *m, unsigned i, const char **str);`
  - `bus_message_get_arg_strv` (function, line 185) `int bus_message_get_arg_strv(sd_bus_message *m, unsigned i, char ***strv);`
  - `bus_body_part_map` (function, line 190) `int bus_body_part_map(BusMessageBodyPart *part);`
  - `bus_body_part_unmap` (function, line 191) `void bus_body_part_unmap(BusMessageBodyPart *part);`
  - `bus_message_new_synthetic_error` (function, line 193) `int bus_message_new_synthetic_error(sd_bus *bus, uint64_t cookie, const sd_bus_error *e, sd_bus_message **m);`
  - `bus_message_remarshal` (function, line 195) `int bus_message_remarshal(sd_bus *bus, sd_bus_message **m);`
  - `bus_message_set_sender_driver` (function, line 197) `void bus_message_set_sender_driver(sd_bus *bus, sd_bus_message *m);`
  - `bus_message_set_sender_local` (function, line 198) `void bus_message_set_sender_local(sd_bus *bus, sd_bus_message *m);`
  - `bus_message_ref_queued` (function, line 200) `sd_bus_message* bus_message_ref_queued(sd_bus_message *m, sd_bus *bus);`
  - `bus_message_unref_queued` (function, line 201) `sd_bus_message* bus_message_unref_queued(sd_bus_message *m, sd_bus *bus);`
  - `bus_message_make_log_fields` (function, line 203) `char** bus_message_make_log_fields(sd_bus_message *m);`
  - `MESSAGE_FOREACH_PART` (macro, line 187) `#define MESSAGE_FOREACH_PART(part, i, m)`
- Depends on: `src/basic/memory-util.h`, `src/libsystemd/sd-bus/bus-creds.h`, `src/libsystemd/sd-bus/bus-forward.h`, `src/libsystemd/sd-bus/bus-protocol.h`, `src/systemd/sd-bus-protocol.h`
- Imported by: `src/libsystemd/sd-bus/bus-control.c`, `src/libsystemd/sd-bus/bus-convenience.c`, `src/libsystemd/sd-bus/bus-creds.c`, `src/libsystemd/sd-bus/bus-dump-json.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-internal.c`, `src/libsystemd/sd-bus/bus-match.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/fuzz-bus-message.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-chat.c`, `src/libsystemd/sd-bus/test-bus-cleanup.c`, `src/libsystemd/sd-bus/test-bus-marshal.c`, `src/libsystemd/sd-bus/test-bus-match.c`, `src/libsystemd/sd-bus/test-bus-objects.c`, `src/network/networkd-wwan-bus.c`, `src/shared/bus-polkit.c`

## src/libsystemd/sd-bus/bus-objects.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `sd_bus_vtable_221` (struct, line 1738)
  - `node_vtable_get_userdata` (function, line 20) `static int node_vtable_get_userdata(
                sd_bus *bus,
                const char *pat...`
  - `vtable_method_convert_userdata` (function, line 59) `static void* vtable_method_convert_userdata(const sd_bus_vtable *p, void *u)`
  - `vtable_property_convert_userdata` (function, line 68) `static void* vtable_property_convert_userdata(const sd_bus_vtable *p, void *u)`
  - `vtable_property_get_userdata` (function, line 77) `static int vtable_property_get_userdata(
                sd_bus *bus,
                const char ...`
  - `add_enumerated_to_set` (function, line 102) `static int add_enumerated_to_set(
                sd_bus *bus,
                const char *prefix...`
  - `LIST_FOREACH` (function, line 115) `LIST_FOREACH(enumerators, c, first)`
  - `STRV_FOREACH` (function, line 137) `STRV_FOREACH(k, children)`
  - `add_subtree_to_set` (function, line 174) `static int add_subtree_to_set(
                sd_bus *bus,
                const char *prefix,
 ...`
  - `LIST_FOREACH` (function, line 195) `LIST_FOREACH(siblings, i, n->child)`
  - `get_child_nodes` (function, line 222) `static int get_child_nodes(
                sd_bus *bus,
                const char *prefix,
    ...`
  - `node_callbacks_run` (function, line 250) `static int node_callbacks_run(
                sd_bus *bus,
                sd_bus_message *m,
  ...`
  - `LIST_FOREACH` (function, line 263) `LIST_FOREACH(callbacks, c, first)`
  - `check_access` (function, line 304) `static int check_access(sd_bus *bus, sd_bus_message *m, BusVTableMember *c, sd_bus_error *reterr_...`
  - `method_callbacks_run` (function, line 340) `static int method_callbacks_run(
                sd_bus *bus,
                sd_bus_message *m,
...`
  - `invoke_property_get` (function, line 429) `static int invoke_property_get(
                sd_bus *bus,
                sd_bus_slot *slot,
 ...`
  - `invoke_property_set` (function, line 493) `static int invoke_property_set(
                sd_bus *bus,
                sd_bus_slot *slot,
 ...`
  - `property_get_set_callbacks_run` (function, line 565) `static int property_get_set_callbacks_run(
                sd_bus *bus,
                sd_bus_me...`
  - `vtable_append_one_property` (function, line 696) `static int vtable_append_one_property(
                sd_bus *bus,
                sd_bus_messag...`
  - `vtable_append_all_properties` (function, line 751) `static int vtable_append_all_properties(
                sd_bus *bus,
                sd_bus_mess...`
  - `property_get_all_callbacks_run` (function, line 800) `static int property_get_all_callbacks_run(
                sd_bus *bus,
                sd_bus_me...`
  - `LIST_FOREACH` (function, line 829) `LIST_FOREACH(vtables, c, first)`
  - `bus_node_exists` (function, line 882) `static int bus_node_exists(
                sd_bus *bus,
                BusNode *n,
            ...`
  - `LIST_FOREACH` (function, line 900) `LIST_FOREACH(callbacks, k, n->callbacks)`
  - `LIST_FOREACH` (function, line 907) `LIST_FOREACH(vtables, c, n->vtables)`
  - `introspect_path` (function, line 923) `int introspect_path(
                sd_bus *bus,
                const char *path,
             ...`
  - `LIST_FOREACH` (function, line 960) `LIST_FOREACH(vtables, c, n->vtables)`
  - `process_introspect` (function, line 1006) `static int process_introspect(
                sd_bus *bus,
                sd_bus_message *m,
  ...`
  - `object_manager_serialize_path` (function, line 1045) `static int object_manager_serialize_path(
                sd_bus *bus,
                sd_bus_mes...`
  - `LIST_FOREACH` (function, line 1073) `LIST_FOREACH(vtables, i, n->vtables)`
  - `object_manager_serialize_path_and_fallbacks` (function, line 1186) `static int object_manager_serialize_path_and_fallbacks(
                sd_bus *bus,
            ...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1216) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `process_get_managed_objects` (function, line 1227) `static int process_get_managed_objects(
                sd_bus *bus,
                sd_bus_messa...`
  - `ORDERED_SET_FOREACH` (function, line 1266) `ORDERED_SET_FOREACH(path, s)`
  - `object_find_and_run` (function, line 1286) `static int object_find_and_run(
                sd_bus *bus,
                sd_bus_message *m,
 ...`
  - `bus_process_object` (function, line 1409) `int bus_process_object(sd_bus *bus, sd_bus_message *m)`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1448) `OBJECT_PATH_FOREACH_PREFIX(prefix, m->path)`
  - `bus_node_allocate` (function, line 1487) `static BusNode* bus_node_allocate(sd_bus *bus, const char *path)`
  - `bus_node_gc` (function, line 1541) `void bus_node_gc(sd_bus *b, BusNode *n)`
  - `bus_find_parent_object_manager` (function, line 1564) `static int bus_find_parent_object_manager(sd_bus *bus, BusNode **out, const char *path, bool* pat...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 1586) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `bus_add_object` (function, line 1601) `static int bus_add_object(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
 ...`
  - `sd_bus_add_object` (function, line 1648) `_public_ int sd_bus_add_object(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `sd_bus_add_fallback` (function, line 1658) `_public_ int sd_bus_add_fallback(
                sd_bus *bus,
                sd_bus_slot **ret_...`
  - `vtable_member_hash_func` (function, line 1668) `static void vtable_member_hash_func(const BusVTableMember *m, struct siphash *state)`
  - `vtable_member_compare_func` (function, line 1676) `static int vtable_member_compare_func(const BusVTableMember *x, const BusVTableMember *y)`
  - `names_are_valid` (function, line 1704) `static bool names_are_valid(const char *signature, const char **names, names_flags *flags)`
  - `bus_vtable_has_names` (function, line 1780) `bool bus_vtable_has_names(const sd_bus_vtable *vtable)`
  - `bus_vtable_next` (function, line 1784) `const sd_bus_vtable* bus_vtable_next(const sd_bus_vtable *vtable, const sd_bus_vtable *v)`
  - `add_object_vtable_internal` (function, line 1788) `static int add_object_vtable_internal(
                sd_bus *bus,
                sd_bus_slot *...`
  - `LIST_FOREACH` (function, line 1825) `LIST_FOREACH(vtables, i, n->vtables)`
  - `sd_bus_add_object_vtable` (function, line 1998) `_public_ int sd_bus_add_object_vtable(
                sd_bus *bus,
                sd_bus_slot *...`
  - `sd_bus_add_fallback_vtable` (function, line 2009) `_public_ int sd_bus_add_fallback_vtable(
                sd_bus *bus,
                sd_bus_slot...`
  - `sd_bus_add_node_enumerator` (function, line 2021) `_public_ int sd_bus_add_node_enumerator(
                sd_bus *bus,
                sd_bus_slot...`
  - `emit_properties_changed_on_interface` (function, line 2066) `static int emit_properties_changed_on_interface(
                sd_bus *bus,
                con...`
  - `LIST_FOREACH` (function, line 2108) `LIST_FOREACH(vtables, c, n->vtables)`
  - `STRV_FOREACH` (function, line 2130) `STRV_FOREACH(property, names)`
  - `LIST_FOREACH` (function, line 2210) `LIST_FOREACH(vtables, c, n->vtables)`
  - `STRV_FOREACH` (function, line 2226) `STRV_FOREACH(property, names)`
  - `sd_bus_emit_properties_changed_strv` (function, line 2273) `_public_ int sd_bus_emit_properties_changed_strv(
                sd_bus *bus,
                co...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2317) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_properties_changed` (function, line 2330) `_public_ int sd_bus_emit_properties_changed(
                sd_bus *bus,
                const c...`
  - `object_added_append_all_prefix` (function, line 2362) `static int object_added_append_all_prefix(
                sd_bus *bus,
                sd_bus_me...`
  - `LIST_FOREACH` (function, line 2384) `LIST_FOREACH(vtables, c, n->vtables)`
  - `object_added_append_all` (function, line 2452) `static int object_added_append_all(sd_bus *bus, sd_bus_message *m, const char *path, bool path_ha...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2508) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_object_added` (function, line 2519) `_public_ int sd_bus_emit_object_added(sd_bus *bus, const char *path)`
  - `object_removed_append_all_prefix` (function, line 2584) `static int object_removed_append_all_prefix(
                sd_bus *bus,
                sd_bus_...`
  - `LIST_FOREACH` (function, line 2606) `LIST_FOREACH(vtables, c, n->vtables)`
  - `object_removed_append_all` (function, line 2644) `static int object_removed_append_all(sd_bus *bus, sd_bus_message *m, const char *path, bool path_...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2688) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_object_removed` (function, line 2699) `_public_ int sd_bus_emit_object_removed(sd_bus *bus, const char *path)`
  - `interfaces_added_append_one_prefix` (function, line 2764) `static int interfaces_added_append_one_prefix(
                sd_bus *bus,
                sd_bu...`
  - `LIST_FOREACH` (function, line 2788) `LIST_FOREACH(vtables, c, n->vtables)`
  - `interfaces_added_append_one` (function, line 2831) `static int interfaces_added_append_one(
                sd_bus *bus,
                sd_bus_messa...`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 2858) `OBJECT_PATH_FOREACH_PREFIX(prefix, path)`
  - `sd_bus_emit_interfaces_added_strv` (function, line 2869) `_public_ int sd_bus_emit_interfaces_added_strv(sd_bus *bus, const char *path, char **interfaces)`
  - `STRV_FOREACH` (function, line 2910) `STRV_FOREACH(i, interfaces)`
  - `sd_bus_emit_interfaces_added` (function, line 2941) `_public_ int sd_bus_emit_interfaces_added(sd_bus *bus, const char *path, const char *interface, ...)`
  - `sd_bus_emit_interfaces_removed_strv` (function, line 2964) `_public_ int sd_bus_emit_interfaces_removed_strv(sd_bus *bus, const char *path, char **interfaces)`
  - `sd_bus_emit_interfaces_removed` (function, line 3002) `_public_ int sd_bus_emit_interfaces_removed(sd_bus *bus, const char *path, const char *interface,...`
  - `sd_bus_add_object_manager` (function, line 3025) `_public_ int sd_bus_add_object_manager(sd_bus *bus, sd_bus_slot **ret_slot, const char *path)`
  - `here` (function, line 615) `* here (using the last_iteration check, see below), * should the node tree have changed and we got called * again. We assume that property Get() calls are * ultimately without side-effects or if they `
  - `CAPABILITY_SHIFT` (macro, line 302) `#define CAPABILITY_SHIFT(x)`
  - `VTABLE_ELEMENT_SIZE_221` (macro, line 1766) `#define VTABLE_ELEMENT_SIZE_221`
  - `VTABLE_ELEMENT_SIZE_242` (macro, line 1771) `#define VTABLE_ELEMENT_SIZE_242`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/capability.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-introspect.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/libsystemd/sd-bus/bus-slot.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-objects.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_vtable_next` (function, line 6) `const sd_bus_vtable* bus_vtable_next(const sd_bus_vtable *vtable, const sd_bus_vtable *v);`
  - `bus_vtable_has_names` (function, line 7) `bool bus_vtable_has_names(const sd_bus_vtable *vtable);`
  - `bus_process_object` (function, line 8) `int bus_process_object(sd_bus *bus, sd_bus_message *m);`
  - `bus_node_gc` (function, line 9) `void bus_node_gc(sd_bus *b, BusNode *n);`
  - `introspect_path` (function, line 11) `int introspect_path( sd_bus *bus, const char *path, BusNode *n, bool require_fallback, bool ignore_nodes_modified, bool *found_object, char **ret, sd_bus_error *reterr_error);`
- Depends on: `src/libsystemd/sd-bus/bus-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/sd-bus.c`, `src/libsystemd/sd-bus/test-bus-vtable.c`

## src/libsystemd/sd-bus/bus-protocol.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Imported by: `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-signature.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `signature_element_length_internal` (function, line 8) `static int signature_element_length_internal(
                const char *s,
                bool...`
  - `signature_element_length` (function, line 98) `int signature_element_length(const char *s, size_t *l)`
  - `signature_is_single` (function, line 102) `bool signature_is_single(const char *s, bool allow_dict_entry)`
  - `signature_is_pair` (function, line 116) `bool signature_is_pair(const char *s)`
  - `signature_is_valid` (function, line 127) `bool signature_is_valid(const char *s, bool allow_dict_entry)`
- Depends on: `src/libsystemd/sd-bus/bus-signature.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus-protocol.h`

## src/libsystemd/sd-bus/bus-signature.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `signature_is_single` (function, line 6) `bool signature_is_single(const char *s, bool allow_dict_entry);`
  - `signature_is_pair` (function, line 7) `bool signature_is_pair(const char *s);`
  - `signature_is_valid` (function, line 8) `bool signature_is_valid(const char *s, bool allow_dict_entry);`
  - `signature_element_length` (function, line 10) `int signature_element_length(const char *s, size_t *l);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/busctl/busctl.c`, `src/libsystemd/sd-bus/bus-convenience.c`, `src/libsystemd/sd-bus/bus-introspect.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-signature.c`, `src/libsystemd/sd-bus/test-bus-signature.c`

## src/libsystemd/sd-bus/bus-slot.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_slot_allocate` (function, line 14) `sd_bus_slot *bus_slot_allocate(
                sd_bus *bus,
                bool floating,
     ...`
  - `bus_slot_disconnect` (function, line 43) `void bus_slot_disconnect(sd_bus_slot *slot, bool unref)`
  - `bus_slot_free` (function, line 182) `static sd_bus_slot* bus_slot_free(sd_bus_slot *slot)`
  - `sd_bus_slot_get_bus` (function, line 196) `_public_ sd_bus* sd_bus_slot_get_bus(sd_bus_slot *slot)`
  - `sd_bus_slot_get_userdata` (function, line 202) `_public_ void* sd_bus_slot_get_userdata(sd_bus_slot *slot)`
  - `sd_bus_slot_set_userdata` (function, line 208) `_public_ void* sd_bus_slot_set_userdata(sd_bus_slot *slot, void *userdata)`
  - `sd_bus_slot_set_destroy_callback` (function, line 219) `_public_ int sd_bus_slot_set_destroy_callback(sd_bus_slot *slot, sd_bus_destroy_t callback)`
  - `sd_bus_slot_get_destroy_callback` (function, line 226) `_public_ int sd_bus_slot_get_destroy_callback(sd_bus_slot *slot, sd_bus_destroy_t *ret)`
  - `sd_bus_slot_get_current_message` (function, line 235) `_public_ sd_bus_message* sd_bus_slot_get_current_message(sd_bus_slot *slot)`
  - `sd_bus_slot_get_current_handler` (function, line 245) `_public_ sd_bus_message_handler_t sd_bus_slot_get_current_handler(sd_bus_slot *slot)`
  - `sd_bus_slot_get_current_userdata` (function, line 255) `_public_ void* sd_bus_slot_get_current_userdata(sd_bus_slot *slot)`
  - `sd_bus_slot_get_floating` (function, line 265) `_public_ int sd_bus_slot_get_floating(sd_bus_slot *slot)`
  - `sd_bus_slot_set_floating` (function, line 271) `_public_ int sd_bus_slot_set_floating(sd_bus_slot *slot, int b)`
  - `sd_bus_slot_set_description` (function, line 296) `_public_ int sd_bus_slot_set_description(sd_bus_slot *slot, const char *description)`
  - `sd_bus_slot_get_description` (function, line 302) `_public_ int sd_bus_slot_get_description(sd_bus_slot *slot, const char **ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/prioq.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-control.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/bus-slot.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-slot.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_slot_allocate` (function, line 6) `sd_bus_slot *bus_slot_allocate(sd_bus *bus, bool floating, BusSlotType type, size_t extra, void *userdata);`
  - `bus_slot_disconnect` (function, line 8) `void bus_slot_disconnect(sd_bus_slot *slot, bool unref);`
- Depends on: `src/libsystemd/sd-bus/bus-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-slot.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-socket.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `iovec_advance` (function, line 37) `static void iovec_advance(struct iovec iov[], unsigned *idx, size_t size)`
  - `append_iovec` (function, line 56) `static int append_iovec(sd_bus_message *m, const void *p, size_t sz)`
  - `bus_message_setup_iovec` (function, line 66) `static int bus_message_setup_iovec(sd_bus_message *m)`
  - `MESSAGE_FOREACH_PART` (function, line 94) `MESSAGE_FOREACH_PART(part, i, m)`
  - `bus_socket_auth_needs_write` (function, line 113) `bool bus_socket_auth_needs_write(sd_bus *b)`
  - `bus_socket_auth_verify_client` (function, line 130) `static int bus_socket_auth_verify_client(sd_bus *b)`
  - `line_equals` (function, line 237) `static bool line_equals(const char *s, size_t m, const char *line)`
  - `line_begins` (function, line 247) `static bool line_begins(const char *s, size_t m, const char *word)`
  - `verify_anonymous_token` (function, line 254) `static int verify_anonymous_token(sd_bus *b, const char *p, size_t l)`
  - `verify_external_token` (function, line 281) `static int verify_external_token(sd_bus *b, const char *p, size_t l)`
  - `bus_socket_auth_write` (function, line 322) `static int bus_socket_auth_write(sd_bus *b, const char *t)`
  - `bus_socket_auth_write_ok` (function, line 348) `static int bus_socket_auth_write_ok(sd_bus *b)`
  - `bus_socket_auth_verify_server` (function, line 358) `static int bus_socket_auth_verify_server(sd_bus *b)`
  - `bus_socket_auth_verify` (function, line 487) `static int bus_socket_auth_verify(sd_bus *b)`
  - `bus_socket_write_auth` (function, line 496) `static int bus_socket_write_auth(sd_bus *b)`
  - `bus_process_cmsg` (function, line 558) `static int bus_process_cmsg(sd_bus *bus, struct msghdr *mh, bool allow_fds)`
  - `CMSG_FOREACH` (function, line 569) `CMSG_FOREACH(cmsg, mh)
                if (cmsg->cmsg_level == SOL_SOCKET && cmsg->cmsg_type == S...`
  - `bus_socket_read_auth` (function, line 615) `static int bus_socket_read_auth(sd_bus *b)`
  - `bus_socket_setup` (function, line 694) `void bus_socket_setup(sd_bus *b)`
  - `bus_get_peercred` (function, line 705) `static void bus_get_peercred(sd_bus *b)`
  - `bus_socket_start_auth_client` (function, line 746) `static int bus_socket_start_auth_client(sd_bus *b)`
  - `bus_socket_start_auth` (function, line 783) `int bus_socket_start_auth(sd_bus *b)`
  - `bus_socket_inotify_setup` (function, line 804) `static int bus_socket_inotify_setup(sd_bus *b)`
  - `bind_description` (function, line 981) `static int bind_description(sd_bus *b, int fd, int family)`
  - `connect_as` (function, line 1025) `static int connect_as(int fd, const struct sockaddr *sa, socklen_t salen, uid_t uid, gid_t gid)`
  - `bus_socket_connect` (function, line 1088) `int bus_socket_connect(sd_bus *b)`
  - `bus_socket_exec` (function, line 1173) `int bus_socket_exec(sd_bus *b)`
  - `bus_socket_take_fd` (function, line 1227) `int bus_socket_take_fd(sd_bus *b)`
  - `bus_socket_write_message` (function, line 1235) `int bus_socket_write_message(sd_bus *bus, sd_bus_message *m, size_t *idx)`
  - `bus_socket_read_message_need` (function, line 1295) `static int bus_socket_read_message_need(sd_bus *bus, size_t *need)`
  - `bus_socket_make_message` (function, line 1347) `static int bus_socket_make_message(sd_bus *bus, size_t size)`
  - `bus_socket_read_message` (function, line 1399) `int bus_socket_read_message(sd_bus *bus)`
  - `bus_socket_process_opening` (function, line 1474) `int bus_socket_process_opening(sd_bus *b)`
  - `bus_socket_process_authenticating` (function, line 1501) `int bus_socket_process_authenticating(sd_bus *b)`
  - `bus_socket_process_watch_bind` (function, line 1517) `int bus_socket_process_watch_bind(sd_bus *b)`
  - `SNDBUF_SIZE` (macro, line 35) `#define SNDBUF_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/io-util.h`, `src/basic/iovec-util.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/path-util.h`, `src/basic/process-util.h`, `src/basic/random-util.h`, `src/basic/stdio-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/basic/utf8.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-socket.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-daemon.h`

## src/libsystemd/sd-bus/bus-socket.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_socket_setup` (function, line 6) `void bus_socket_setup(sd_bus *b);`
  - `bus_socket_connect` (function, line 8) `int bus_socket_connect(sd_bus *b);`
  - `bus_socket_exec` (function, line 9) `int bus_socket_exec(sd_bus *b);`
  - `bus_socket_take_fd` (function, line 10) `int bus_socket_take_fd(sd_bus *b);`
  - `bus_socket_start_auth` (function, line 11) `int bus_socket_start_auth(sd_bus *b);`
  - `bus_socket_write_message` (function, line 13) `int bus_socket_write_message(sd_bus *bus, sd_bus_message *m, size_t *idx);`
  - `bus_socket_read_message` (function, line 14) `int bus_socket_read_message(sd_bus *bus);`
  - `bus_socket_process_opening` (function, line 16) `int bus_socket_process_opening(sd_bus *b);`
  - `bus_socket_process_authenticating` (function, line 17) `int bus_socket_process_authenticating(sd_bus *b);`
  - `bus_socket_process_watch_bind` (function, line 18) `int bus_socket_process_watch_bind(sd_bus *b);`
  - `bus_socket_auth_needs_write` (function, line 20) `bool bus_socket_auth_needs_write(sd_bus *b);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-container.c`, `src/libsystemd/sd-bus/bus-socket.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-track.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `BusTrackItem` (struct, line 13)
  - `sd_bus_track` (struct, line 20)
  - `n_ref` (type_alias, line 12) `typedef struct BusTrackItem { unsigned n_ref;`
  - `strjoina` (function, line 39) `strjoina("type='signal',"                       \
                 "sender='org.freedesktop.DBus'...`
  - `bus_track_add_to_queue` (function, line 60) `static void bus_track_add_to_queue(sd_bus_track *track)`
  - `bus_track_remove_from_queue` (function, line 91) `static void bus_track_remove_from_queue(sd_bus_track *track)`
  - `bus_track_remove_name_fully` (function, line 101) `static int bus_track_remove_name_fully(sd_bus_track *track, const char *name)`
  - `sd_bus_track_new` (function, line 119) `_public_ int sd_bus_track_new(
                sd_bus *bus,
                sd_bus_track **ret,
 ...`
  - `track_free` (function, line 152) `static sd_bus_track* track_free(sd_bus_track *track)`
  - `on_name_owner_changed` (function, line 170) `static int on_name_owner_changed(sd_bus_message *message, void *userdata, sd_bus_error *reterr_er...`
  - `name_owner_changed_install_callback` (function, line 186) `static int name_owner_changed_install_callback(sd_bus_message *message, void *userdata, sd_bus_er...`
  - `sd_bus_track_add_name` (function, line 206) `_public_ int sd_bus_track_add_name(sd_bus_track *track, const char *name)`
  - `sd_bus_track_remove_name` (function, line 286) `_public_ int sd_bus_track_remove_name(sd_bus_track *track, const char *name)`
  - `sd_bus_track_count` (function, line 307) `_public_ unsigned sd_bus_track_count(sd_bus_track *track)`
  - `sd_bus_track_contains` (function, line 319) `_public_ const char* sd_bus_track_contains(sd_bus_track *track, const char *name)`
  - `sd_bus_track_first` (function, line 328) `_public_ const char* sd_bus_track_first(sd_bus_track *track)`
  - `sd_bus_track_next` (function, line 341) `_public_ const char* sd_bus_track_next(sd_bus_track *track)`
  - `sd_bus_track_add_sender` (function, line 354) `_public_ int sd_bus_track_add_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_remove_sender` (function, line 370) `_public_ int sd_bus_track_remove_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_get_bus` (function, line 388) `_public_ sd_bus* sd_bus_track_get_bus(sd_bus_track *track)`
  - `bus_track_dispatch` (function, line 394) `void bus_track_dispatch(sd_bus_track *track)`
  - `bus_track_close` (function, line 413) `void bus_track_close(sd_bus_track *track)`
  - `sd_bus_track_get_userdata` (function, line 438) `_public_ void* sd_bus_track_get_userdata(sd_bus_track *track)`
  - `sd_bus_track_set_userdata` (function, line 444) `_public_ void* sd_bus_track_set_userdata(sd_bus_track *track, void *userdata)`
  - `sd_bus_track_set_destroy_callback` (function, line 455) `_public_ int sd_bus_track_set_destroy_callback(sd_bus_track *track, sd_bus_destroy_t callback)`
  - `sd_bus_track_get_destroy_callback` (function, line 462) `_public_ int sd_bus_track_get_destroy_callback(sd_bus_track *track, sd_bus_destroy_t *ret)`
  - `sd_bus_track_set_recursive` (function, line 471) `_public_ int sd_bus_track_set_recursive(sd_bus_track *track, int b)`
  - `sd_bus_track_get_recursive` (function, line 484) `_public_ int sd_bus_track_get_recursive(sd_bus_track *track)`
  - `sd_bus_track_count_sender` (function, line 490) `_public_ int sd_bus_track_count_sender(sd_bus_track *track, sd_bus_message *m)`
  - `sd_bus_track_count_name` (function, line 508) `_public_ int sd_bus_track_count_name(sd_bus_track *track, const char *name)`
  - `MATCH_FOR_NAME` (macro, line 38) `#define MATCH_FOR_NAME(name)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-track.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-track.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `bus_track_dispatch` (function, line 6) `void bus_track_dispatch(sd_bus_track *track);`
  - `bus_track_close` (function, line 7) `void bus_track_close(sd_bus_track *track);`
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/libsystemd/sd-bus/bus-track.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/bus-type.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_type_is_valid` (function, line 8) `bool bus_type_is_valid(char c)`
  - `bus_type_is_basic` (function, line 32) `bool bus_type_is_basic(char c)`
  - `bus_type_is_trivial` (function, line 52) `bool bus_type_is_trivial(char c)`
  - `bus_type_is_container` (function, line 68) `bool bus_type_is_container(char c)`
  - `bus_type_get_alignment` (function, line 79) `int bus_type_get_alignment(char c)`
  - `bus_type_get_size` (function, line 113) `int bus_type_get_size(char c)`
  - `sd_bus_interface_name_is_valid` (function, line 138) `_public_ int sd_bus_interface_name_is_valid(const char *p)`
  - `sd_bus_service_name_is_valid` (function, line 144) `_public_ int sd_bus_service_name_is_valid(const char *p)`
  - `sd_bus_member_name_is_valid` (function, line 150) `_public_ int sd_bus_member_name_is_valid(const char *p)`
  - `sd_bus_object_path_is_valid` (function, line 156) `_public_ int sd_bus_object_path_is_valid(const char *p)`
- Depends on: `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/bus-type.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Depends on: `src/libsystemd/sd-common/sd-forward.h`
- Imported by: `src/busctl/busctl.c`, `src/libsystemd/sd-bus/bus-convenience.c`, `src/libsystemd/sd-bus/bus-dump.c`, `src/libsystemd/sd-bus/bus-message.c`, `src/libsystemd/sd-bus/bus-objects.c`, `src/libsystemd/sd-bus/bus-signature.c`, `src/libsystemd/sd-bus/bus-type.c`, `src/libsystemd/sd-bus/sd-bus.c`

## src/libsystemd/sd-bus/fuzz-bus-match.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 12) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/memstream-util.h`, `src/fuzz/fuzz.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/fuzz-bus-message.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/env-util.h`, `src/basic/memstream-util.h`, `src/fuzz/fuzz.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/sd-bus.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `bus_choose_default` (function, line 76) `static sd_bus** bus_choose_default(int (**bus_open)(sd_bus **))`
  - `bus_resolve` (function, line 121) `sd_bus *bus_resolve(sd_bus *bus)`
  - `bus_close_io_fds` (function, line 134) `void bus_close_io_fds(sd_bus *b)`
  - `bus_close_inotify_fd` (function, line 144) `void bus_close_inotify_fd(sd_bus *b)`
  - `bus_close_fds` (function, line 154) `static void bus_close_fds(sd_bus *b)`
  - `bus_reset_queues` (function, line 162) `static void bus_reset_queues(sd_bus *b)`
  - `bus_free` (function, line 176) `static sd_bus* bus_free(sd_bus *b)`
  - `sd_bus_new` (function, line 245) `_public_ int sd_bus_new(sd_bus **ret)`
  - `sd_bus_set_address` (function, line 284) `_public_ int sd_bus_set_address(sd_bus *bus, const char *address)`
  - `sd_bus_set_fd` (function, line 294) `_public_ int sd_bus_set_fd(sd_bus *bus, int input_fd, int output_fd)`
  - `sd_bus_set_exec` (function, line 307) `_public_ int sd_bus_set_exec(sd_bus *bus, const char *path, char *const *argv)`
  - `sd_bus_set_bus_client` (function, line 329) `_public_ int sd_bus_set_bus_client(sd_bus *bus, int b)`
  - `sd_bus_set_monitor` (function, line 340) `_public_ int sd_bus_set_monitor(sd_bus *bus, int b)`
  - `sd_bus_negotiate_fds` (function, line 350) `_public_ int sd_bus_negotiate_fds(sd_bus *bus, int b)`
  - `sd_bus_negotiate_timestamp` (function, line 360) `_public_ int sd_bus_negotiate_timestamp(sd_bus *bus, int b)`
  - `sd_bus_negotiate_creds` (function, line 373) `_public_ int sd_bus_negotiate_creds(sd_bus *bus, int b, uint64_t mask)`
  - `sd_bus_set_server` (function, line 388) `_public_ int sd_bus_set_server(sd_bus *bus, int b, sd_id128_t server_id)`
  - `sd_bus_set_anonymous` (function, line 400) `_public_ int sd_bus_set_anonymous(sd_bus *bus, int b)`
  - `sd_bus_set_trusted` (function, line 410) `_public_ int sd_bus_set_trusted(sd_bus *bus, int b)`
  - `sd_bus_set_description` (function, line 420) `_public_ int sd_bus_set_description(sd_bus *bus, const char *description)`
  - `sd_bus_set_allow_interactive_authorization` (function, line 429) `_public_ int sd_bus_set_allow_interactive_authorization(sd_bus *bus, int b)`
  - `sd_bus_get_allow_interactive_authorization` (function, line 438) `_public_ int sd_bus_get_allow_interactive_authorization(sd_bus *bus)`
  - `sd_bus_set_watch_bind` (function, line 446) `_public_ int sd_bus_set_watch_bind(sd_bus *bus, int b)`
  - `sd_bus_get_watch_bind` (function, line 456) `_public_ int sd_bus_get_watch_bind(sd_bus *bus)`
  - `sd_bus_set_connected_signal` (function, line 464) `_public_ int sd_bus_set_connected_signal(sd_bus *bus, int b)`
  - `sd_bus_get_connected_signal` (function, line 474) `_public_ int sd_bus_get_connected_signal(sd_bus *bus)`
  - `synthesize_connected_signal` (function, line 482) `static int synthesize_connected_signal(sd_bus *bus)`
  - `bus_set_state` (function, line 526) `void bus_set_state(sd_bus *bus, BusState state)`
  - `hello_callback` (function, line 549) `static int hello_callback(sd_bus_message *reply, void *userdata, sd_bus_error *reterr_error)`
  - `bus_send_hello` (function, line 597) `static int bus_send_hello(sd_bus *bus)`
  - `bus_start_running` (function, line 619) `int bus_start_running(sd_bus *bus)`
  - `ORDERED_HASHMAP_FOREACH` (function, line 632) `ORDERED_HASHMAP_FOREACH(c, bus->reply_callbacks)`
  - `parse_address_key` (function, line 653) `static int parse_address_key(const char **p, const char *key, char **value)`
  - `skip_address_key` (function, line 718) `static void skip_address_key(const char **p)`
  - `parse_unix_address` (function, line 728) `static int parse_unix_address(sd_bus *b, const char **p, char **guid)`
  - `parse_tcp_address` (function, line 821) `static int parse_tcp_address(sd_bus *b, const char **p, char **guid)`
  - `parse_exec_address` (function, line 886) `static int parse_exec_address(sd_bus *b, const char **p, char **guid)`
  - `parse_container_unix_address` (function, line 978) `static int parse_container_unix_address(sd_bus *b, const char **p, char **guid)`
  - `bus_reset_parsed_address` (function, line 1038) `static void bus_reset_parsed_address(sd_bus *b)`
  - `bus_parse_next_address` (function, line 1050) `static int bus_parse_next_address(sd_bus *b)`
  - `bus_start_address` (function, line 1124) `static int bus_start_address(sd_bus *b)`
  - `bus_next_address` (function, line 1172) `int bus_next_address(sd_bus *b)`
  - `bus_start_fd` (function, line 1179) `static int bus_start_fd(sd_bus *b)`
  - `sd_bus_start` (function, line 1221) `_public_ int sd_bus_start(sd_bus *bus)`
  - `sd_bus_open_with_description` (function, line 1249) `_public_ int sd_bus_open_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open` (function, line 1300) `_public_ int sd_bus_open(sd_bus **ret)`
  - `bus_set_address_system` (function, line 1304) `int bus_set_address_system(sd_bus *b)`
  - `sd_bus_open_system_with_description` (function, line 1320) `_public_ int sd_bus_open_system_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open_system` (function, line 1356) `_public_ int sd_bus_open_system(sd_bus **ret)`
  - `bus_set_address_user` (function, line 1360) `int bus_set_address_user(sd_bus *b)`
  - `sd_bus_open_user_with_description` (function, line 1394) `_public_ int sd_bus_open_user_with_description(sd_bus **ret, const char *description)`
  - `sd_bus_open_user` (function, line 1428) `_public_ int sd_bus_open_user(sd_bus **ret)`
  - `bus_set_address_system_remote` (function, line 1432) `int bus_set_address_system_remote(sd_bus *b, const char *host)`
  - `sd_bus_open_system_remote` (function, line 1529) `_public_ int sd_bus_open_system_remote(sd_bus **ret, const char *host)`
  - `bus_set_address_machine` (function, line 1557) `int bus_set_address_machine(sd_bus *b, RuntimeScope runtime_scope, const char *machine)`
  - `machine_spec_is_current_identity` (function, line 1653) `static int machine_spec_is_current_identity(const char *user_and_machine)`
  - `sd_bus_open_system_machine` (function, line 1692) `_public_ int sd_bus_open_system_machine(sd_bus **ret, const char *user_and_machine)`
  - `sd_bus_open_user_machine` (function, line 1727) `_public_ int sd_bus_open_user_machine(sd_bus **ret, const char *user_and_machine)`
  - `sd_bus_close` (function, line 1765) `_public_ void sd_bus_close(sd_bus *bus)`
  - `sd_bus_close_unref` (function, line 1787) `_public_ sd_bus* sd_bus_close_unref(sd_bus *bus)`
  - `sd_bus_flush_close_unref` (function, line 1798) `_public_ sd_bus* sd_bus_flush_close_unref(sd_bus *bus)`
  - `bus_enter_closing` (function, line 1811) `void bus_enter_closing(sd_bus *bus, int exit_code)`
  - `sd_bus_ref` (function, line 1822) `_public_ sd_bus* sd_bus_ref(sd_bus *bus)`
  - `sd_bus_unref` (function, line 1833) `_public_ sd_bus* sd_bus_unref(sd_bus *bus)`
  - `sd_bus_is_open` (function, line 1846) `_public_ int sd_bus_is_open(sd_bus *bus)`
  - `sd_bus_is_ready` (function, line 1856) `_public_ int sd_bus_is_ready(sd_bus *bus)`
  - `sd_bus_can_send` (function, line 1866) `_public_ int sd_bus_can_send(sd_bus *bus, char type)`
  - `sd_bus_get_bus_id` (function, line 1891) `_public_ int sd_bus_get_bus_id(sd_bus *bus, sd_id128_t *ret)`
  - `cookie_inc` (function, line 1909) `static uint64_t cookie_inc(uint64_t cookie)`
  - `next_cookie` (function, line 1919) `static int next_cookie(sd_bus *b)`
  - `bus_seal_message` (function, line 1948) `static int bus_seal_message(sd_bus *b, sd_bus_message *m, usec_t timeout)`
  - `bus_remarshal_message` (function, line 1981) `static int bus_remarshal_message(sd_bus *b, sd_bus_message **m)`
  - `bus_seal_synthetic_message` (function, line 1997) `int bus_seal_synthetic_message(sd_bus *b, sd_bus_message *m)`
  - `bus_write_message` (function, line 2019) `static int bus_write_message(sd_bus *bus, sd_bus_message *m, size_t *idx)`
  - `dispatch_wqueue` (function, line 2048) `static int dispatch_wqueue(sd_bus *bus)`
  - `bus_read_message` (function, line 2085) `static int bus_read_message(sd_bus *bus)`
  - `bus_rqueue_make_room` (function, line 2091) `int bus_rqueue_make_room(sd_bus *bus)`
  - `rqueue_drop_one` (function, line 2103) `static void rqueue_drop_one(sd_bus *bus, size_t i)`
  - `dispatch_rqueue` (function, line 2112) `static int dispatch_rqueue(sd_bus *bus, sd_bus_message **m)`
  - `sd_bus_send` (function, line 2140) `_public_ int sd_bus_send(sd_bus *bus, sd_bus_message *_m, uint64_t *ret_cookie)`
  - `sd_bus_send_to` (function, line 2224) `_public_ int sd_bus_send_to(sd_bus *bus, sd_bus_message *m, const char *destination, uint64_t *re...`
  - `calc_elapse` (function, line 2251) `static usec_t calc_elapse(sd_bus *bus, uint64_t usec)`
  - `timeout_compare` (function, line 2269) `static int timeout_compare(const void *a, const void *b)`
  - `sd_bus_call_async` (function, line 2281) `_public_ int sd_bus_call_async(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `bus_ensure_running` (function, line 2357) `int bus_ensure_running(sd_bus *bus)`
  - `sd_bus_call` (function, line 2383) `_public_ int sd_bus_call(
                sd_bus *bus,
                sd_bus_message *_m,
      ...`
  - `streq` (function, line 2468) `streq(bus->unique_name, incoming->sender))`
  - `sd_bus_get_fd` (function, line 2533) `_public_ int sd_bus_get_fd(sd_bus *bus)`
  - `sd_bus_get_events` (function, line 2551) `_public_ int sd_bus_get_events(sd_bus *bus)`
  - `sd_bus_get_timeout` (function, line 2597) `_public_ int sd_bus_get_timeout(sd_bus *bus, uint64_t *ret)`
  - `process_timeout` (function, line 2654) `static int process_timeout(sd_bus *bus)`
  - `process_hello` (function, line 2723) `static int process_hello(sd_bus *bus, sd_bus_message *m)`
  - `process_reply` (function, line 2744) `static int process_reply(sd_bus *bus, sd_bus_message *m)`
  - `process_filter` (function, line 2827) `static int process_filter(sd_bus *bus, sd_bus_message *m)`
  - `LIST_FOREACH` (function, line 2837) `LIST_FOREACH(callbacks, l, bus->filter_callbacks)`
  - `process_match` (function, line 2874) `static int process_match(sd_bus *bus, sd_bus_message *m)`
  - `process_builtin` (function, line 2892) `static int process_builtin(sd_bus *bus, sd_bus_message *m)`
  - `process_fd_check` (function, line 2943) `static int process_fd_check(sd_bus *bus, sd_bus_message *m)`
  - `process_message` (function, line 2970) `static int process_message(sd_bus *bus, sd_bus_message *m)`
  - `dispatch_track` (function, line 3016) `static int dispatch_track(sd_bus *bus)`
  - `process_running` (function, line 3026) `static int process_running(sd_bus *bus, sd_bus_message **ret)`
  - `bus_exit_now` (function, line 3089) `static int bus_exit_now(sd_bus *bus, sd_event *event)`
  - `process_closing_reply_callback` (function, line 3116) `static int process_closing_reply_callback(sd_bus *bus, BusReplyCallback *c)`
  - `process_closing` (function, line 3170) `static int process_closing(sd_bus *bus, sd_bus_message **ret)`
  - `bus_process_internal` (function, line 3239) `static int bus_process_internal(sd_bus *bus, sd_bus_message **ret)`
  - `sd_bus_process` (function, line 3305) `_public_ int sd_bus_process(sd_bus *bus, sd_bus_message **ret)`
  - `sd_bus_process_priority` (function, line 3309) `_public_ int sd_bus_process_priority(sd_bus *bus, int64_t priority, sd_bus_message **ret)`
  - `bus_poll` (function, line 3313) `static int bus_poll(sd_bus *bus, bool need_more, uint64_t timeout_usec)`
  - `sd_bus_wait` (function, line 3378) `_public_ int sd_bus_wait(sd_bus *bus, uint64_t timeout_usec)`
  - `sd_bus_flush` (function, line 3401) `_public_ int sd_bus_flush(sd_bus *bus)`
  - `sd_bus_add_filter` (function, line 3444) `_public_ int sd_bus_add_filter(
                sd_bus *bus,
                sd_bus_slot **ret_sl...`
  - `add_match_callback` (function, line 3472) `static int add_match_callback(
                sd_bus_message *m,
                void *userdata,...`
  - `bus_add_match_full` (function, line 3538) `int bus_add_match_full(
                sd_bus *bus,
                sd_bus_slot **ret_slot,
    ...`
  - `sd_bus_add_match` (function, line 3623) `_public_ int sd_bus_add_match(
                sd_bus *bus,
                sd_bus_slot **ret_slo...`
  - `sd_bus_add_match_async` (function, line 3633) `_public_ int sd_bus_add_match_async(
                sd_bus *bus,
                sd_bus_slot **r...`
  - `io_callback` (function, line 3644) `static int io_callback(sd_event_source *s, int fd, uint32_t revents, void *userdata)`
  - `time_callback` (function, line 3659) `static int time_callback(sd_event_source *s, uint64_t usec, void *userdata)`
  - `prepare_callback` (function, line 3672) `static int prepare_callback(sd_event_source *s, void *userdata)`
  - `quit_callback` (function, line 3723) `static int quit_callback(sd_event_source *event, void *userdata)`
  - `bus_attach_io_events` (function, line 3736) `int bus_attach_io_events(sd_bus *bus)`
  - `bus_detach_io_events` (function, line 3790) `static void bus_detach_io_events(sd_bus *bus)`
  - `bus_attach_inotify_event` (function, line 3797) `int bus_attach_inotify_event(sd_bus *bus)`
  - `sd_bus_attach_event` (function, line 3826) `_public_ int sd_bus_attach_event(sd_bus *bus, sd_event *event, int priority)`
  - `sd_bus_detach_event` (function, line 3882) `_public_ int sd_bus_detach_event(sd_bus *bus)`
  - `sd_bus_get_event` (function, line 3898) `_public_ sd_event* sd_bus_get_event(sd_bus *bus)`
  - `sd_bus_get_current_message` (function, line 3904) `_public_ sd_bus_message* sd_bus_get_current_message(sd_bus *bus)`
  - `sd_bus_get_current_slot` (function, line 3910) `_public_ sd_bus_slot* sd_bus_get_current_slot(sd_bus *bus)`
  - `sd_bus_get_current_handler` (function, line 3916) `_public_ sd_bus_message_handler_t sd_bus_get_current_handler(sd_bus *bus)`
  - `sd_bus_get_current_userdata` (function, line 3922) `_public_ void* sd_bus_get_current_userdata(sd_bus *bus)`
  - `bus_default` (function, line 3928) `static int bus_default(int (*bus_open)(sd_bus **), sd_bus **default_bus, sd_bus **ret)`
  - `sd_bus_default_system` (function, line 3955) `_public_ int sd_bus_default_system(sd_bus **ret)`
  - `sd_bus_default_user` (function, line 3959) `_public_ int sd_bus_default_user(sd_bus **ret)`
  - `sd_bus_default` (function, line 3963) `_public_ int sd_bus_default(sd_bus **ret)`
  - `sd_bus_get_tid` (function, line 3971) `_public_ int sd_bus_get_tid(sd_bus *b, pid_t *ret)`
  - `sd_bus_path_encode` (function, line 3987) `_public_ int sd_bus_path_encode(const char *prefix, const char *external_id, char **ret)`
  - `sd_bus_path_decode` (function, line 4007) `_public_ int sd_bus_path_decode(const char *path, const char *prefix, char **ret)`
  - `sd_bus_path_encode_many` (function, line 4033) `_public_ int sd_bus_path_encode_many(char **ret, const char *path_template, ...)`
  - `sd_bus_path_decode_many` (function, line 4096) `_public_ int sd_bus_path_decode_many(const char *path, const char *path_template, ...)`
  - `sd_bus_try_close` (function, line 4197) `_public_ int sd_bus_try_close(sd_bus *bus)`
  - `sd_bus_get_description` (function, line 4205) `_public_ int sd_bus_get_description(sd_bus *bus, const char **ret)`
  - `sd_bus_get_scope` (function, line 4221) `_public_ int sd_bus_get_scope(sd_bus *bus, const char **ret)`
  - `sd_bus_get_address` (function, line 4234) `_public_ int sd_bus_get_address(sd_bus *bus, const char **ret)`
  - `sd_bus_get_creds_mask` (function, line 4247) `_public_ int sd_bus_get_creds_mask(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_is_bus_client` (function, line 4257) `_public_ int sd_bus_is_bus_client(sd_bus *bus)`
  - `sd_bus_is_server` (function, line 4265) `_public_ int sd_bus_is_server(sd_bus *bus)`
  - `sd_bus_is_anonymous` (function, line 4273) `_public_ int sd_bus_is_anonymous(sd_bus *bus)`
  - `sd_bus_is_trusted` (function, line 4281) `_public_ int sd_bus_is_trusted(sd_bus *bus)`
  - `sd_bus_is_monitor` (function, line 4289) `_public_ int sd_bus_is_monitor(sd_bus *bus)`
  - `flush_close` (function, line 4297) `static void flush_close(sd_bus *bus)`
  - `sd_bus_default_flush_close` (function, line 4308) `_public_ void sd_bus_default_flush_close(void)`
  - `sd_bus_set_exit_on_disconnect` (function, line 4314) `_public_ int sd_bus_set_exit_on_disconnect(sd_bus *bus, int b)`
  - `sd_bus_get_exit_on_disconnect` (function, line 4327) `_public_ int sd_bus_get_exit_on_disconnect(sd_bus *bus)`
  - `sd_bus_set_sender` (function, line 4334) `_public_ int sd_bus_set_sender(sd_bus *bus, const char *sender)`
  - `sd_bus_get_sender` (function, line 4343) `_public_ int sd_bus_get_sender(sd_bus *bus, const char **ret)`
  - `sd_bus_get_n_queued_read` (function, line 4355) `_public_ int sd_bus_get_n_queued_read(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_get_n_queued_write` (function, line 4365) `_public_ int sd_bus_get_n_queued_write(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_set_method_call_timeout` (function, line 4375) `_public_ int sd_bus_set_method_call_timeout(sd_bus *bus, uint64_t usec)`
  - `sd_bus_get_method_call_timeout` (function, line 4383) `_public_ int sd_bus_get_method_call_timeout(sd_bus *bus, uint64_t *ret)`
  - `sd_bus_set_close_on_exit` (function, line 4408) `_public_ int sd_bus_set_close_on_exit(sd_bus *bus, int b)`
  - `sd_bus_get_close_on_exit` (function, line 4416) `_public_ int sd_bus_get_close_on_exit(sd_bus *bus)`
  - `sd_bus_enqueue_for_read` (function, line 4423) `_public_ int sd_bus_enqueue_for_read(sd_bus *bus, sd_bus_message *m)`
  - `sd_bus_pending_method_calls` (function, line 4447) `_public_ int sd_bus_pending_method_calls(sd_bus *bus)`
  - `SD_BUS_ERROR_MAKE_CONST` (function, line 2677) `&SD_BUS_ERROR_MAKE_CONST(SD_BUS_ERROR_NO_REPLY, "Method call timed out"), &m);`
  - `parameter` (function, line 4111) `* caller must provide an output parameter (char **) via va_arg. If * NULL is passed, the given label is verified, but not returned. * For each matched label, the *decoded* label is stored in the * pas`
  - `log_debug_bus_message` (macro, line 50) `#define log_debug_bus_message(m)`
  - `COOKIE_CYCLED` (macro, line 1907) `#define COOKIE_CYCLED`
- Depends on: `src/basic/af-list.h`, `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/glyph-util.h`, `src/basic/hexdecoct.h`, `src/basic/hostname-util.h`, `src/basic/io-util.h`, `src/basic/log-context.h`, `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/origin-id.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/prioq.h`, `src/basic/set.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/user-util.h`, `src/include/musl/stdlib.h`, `src/libsystemd/sd-bus/bus-container.h`, `src/libsystemd/sd-bus/bus-control.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-kernel.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/bus-protocol.h`, `src/libsystemd/sd-bus/bus-slot.h`, `src/libsystemd/sd-bus/bus-socket.h`, `src/libsystemd/sd-bus/bus-track.h`, `src/libsystemd/sd-bus/bus-type.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/libsystemd/sd-bus/test-bus-address.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_one_address` (function, line 12) `static void test_one_address(sd_bus *b,
                             const char *host,
          ...`
  - `TEST` (function, line 24) `TEST(bus_set_address_system_remote)`
- Depends on: `src/basic/argv-util.h`, `src/basic/log.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-benchmark.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Type` (enum, line 22)
  - `server` (function, line 27) `static void server(sd_bus *b, size_t *result)`
  - `transaction` (function, line 64) `static void transaction(sd_bus *b, size_t sz, const char *server_name)`
  - `client_bisect` (function, line 76) `static void client_bisect(const char *address, const char *server_name)`
  - `client_chart` (function, line 150) `static void client_chart(Type type, const char *address, const char *server_name, int fd)`
  - `main` (function, line 209) `int main(int argc, char *argv[])`
  - `MAX_SIZE` (macro, line 18) `#define MAX_SIZE`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/time-util.h`, `src/include/musl/stdlib.h`, `src/include/override/sched.h`, `src/include/override/sys/wait.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-chat.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `match_callback` (function, line 25) `static int match_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `object_callback` (function, line 33) `static int object_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `server_init` (function, line 52) `static int server_init(sd_bus **ret)`
  - `server` (function, line 105) `static int server(sd_bus *bus)`
  - `client1` (function, line 220) `static void* client1(void *p)`
  - `quit_callback` (function, line 309) `static int quit_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `client2` (function, line 318) `static void* client2(void *p)`
  - `get_inode` (function, line 500) `static ino_t get_inode(int fd)`
  - `get_one_message` (function, line 506) `static int get_one_message(sd_bus *bus, sd_bus_message **m)`
  - `TEST` (function, line 523) `TEST(ctrunc)`
  - `TEST` (function, line 628) `TEST(chat)`
  - `SD_BUS_ERROR_MAKE_CONST` (function, line 211) `&SD_BUS_ERROR_MAKE_CONST(SD_BUS_ERROR_UNKNOWN_METHOD, "Unknown method."));`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/format-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/stat-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-cleanup.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_bus_new` (function, line 14) `static void test_bus_new(void)`
  - `test_bus_fork` (function, line 21) `static void test_bus_fork(void)`
  - `test_bus_open` (function, line 45) `static int test_bus_open(void)`
  - `test_bus_new_method_call` (function, line 63) `static void test_bus_new_method_call(void)`
  - `test_bus_new_signal` (function, line 77) `static void test_bus_new_signal(void)`
  - `main` (function, line 91) `int main(int argc, char **argv)`
- Depends on: `src/basic/process-util.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-creds.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 10) `int main(int argc, char *argv[])`
- Depends on: `src/basic/cgroup-util.h`, `src/basic/errno-util.h`, `src/libsystemd/sd-bus/bus-dump.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-error.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 13) `TEST(error)`
  - `dump_mapping_table` (function, line 130) `static int dump_mapping_table(void)`
  - `TEST` (function, line 150) `TEST(errno_mapping_standard)`
  - `TEST` (function, line 192) `TEST(errno_mapping_custom)`
  - `TEST` (function, line 220) `TEST(sd_bus_error_set_errnof)`
  - `__start_SYSTEMD_BUS_ERROR_MAP` (variable, line 127) `extern const sd_bus_error_map __start_SYSTEMD_BUS_ERROR_MAP[];`
  - `__stop_SYSTEMD_BUS_ERROR_MAP` (variable, line 128) `extern const sd_bus_error_map __stop_SYSTEMD_BUS_ERROR_MAP[];`
- Depends on: `src/basic/alloc-util.h`, `src/basic/errno-list.h`, `src/basic/errno-util.h`, `src/basic/string-util.h`, `src/libsystemd/sd-bus/bus-common-errors.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-introspect.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_manual_introspection_one` (function, line 8) `static void test_manual_introspection_one(const sd_bus_vtable vtable[])`
  - `TEST` (function, line 25) `TEST(manual_introspection)`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-bus/bus-introspect.h`, `src/libsystemd/sd-bus/test-vtable-data.h`, `src/shared/tests.h`

## src/libsystemd/sd-bus/test-bus-marshal.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_bus_path_encode_unique` (function, line 34) `static void test_bus_path_encode_unique(void)`
  - `test_bus_path_encode` (function, line 44) `static void test_bus_path_encode(void)`
  - `test_bus_path_encode_many` (function, line 63) `static void test_bus_path_encode_many(void)`
  - `test_bus_label_escape_one` (function, line 93) `static void test_bus_label_escape_one(const char *a, const char *b)`
  - `get_inode` (function, line 106) `static ino_t get_inode(int fd)`
  - `test_bus_fds_truncated` (function, line 112) `static void test_bus_fds_truncated(void)`
  - `test_bus_label_escape` (function, line 219) `static void test_bus_label_escape(void)`
  - `main` (function, line 229) `int main(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bus-label.h`, `src/basic/escape.h`, `src/basic/fd-util.h`, `src/basic/log.h`, `src/basic/memfd-util.h`, `src/basic/memstream-util.h`, `src/basic/stat-util.h`, `src/core/dbus.h`, `src/fundamental/macro-fundamental.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/shared/bus-util.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-match.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `filter` (function, line 14) `static int filter(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `mask_contains` (function, line 21) `static bool mask_contains(unsigned a[], unsigned n)`
  - `match_add` (function, line 40) `static int match_add(sd_bus_slot *slots, BusMatchNode *root, const char *match, int value)`
  - `test_match_scope` (function, line 60) `static void test_match_scope(const char *match, BusMatchScope scope)`
  - `main` (function, line 70) `int main(int argc, char *argv[])`
  - `assert_se` (function, line 115) `assert_se(mask_contains((unsigned[])`
  - `assert_se` (function, line 124) `assert_se(mask_contains((unsigned[])`
- Depends on: `src/basic/log.h`, `src/basic/memory-util.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-match.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-objects.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `context` (struct, line 14)
  - `something_handler` (function, line 22) `static int something_handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `exit_handler` (function, line 44) `static int exit_handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `get_handler` (function, line 56) `static int get_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `set_handler` (function, line 66) `static int set_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `value_handler` (function, line 83) `static int value_handler(sd_bus *bus, const char *path, const char *interface, const char *proper...`
  - `notify_test` (function, line 97) `static int notify_test(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `notify_test2` (function, line 105) `static int notify_test2(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_interfaces_added` (function, line 113) `static int emit_interfaces_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_interfaces_removed` (function, line 121) `static int emit_interfaces_removed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_object_added` (function, line 129) `static int emit_object_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `emit_object_with_manager_added` (function, line 137) `static int emit_object_with_manager_added(sd_bus_message *m, void *userdata, sd_bus_error *reterr...`
  - `emit_object_removed` (function, line 143) `static int emit_object_removed(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `enumerator_callback` (function, line 179) `static int enumerator_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_b...`
  - `enumerator2_callback` (function, line 187) `static int enumerator2_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `enumerator3_callback` (function, line 195) `static int enumerator3_callback(sd_bus *bus, const char *path, void *userdata, char ***nodes, sd_...`
  - `server` (function, line 210) `static void* server(void *p)`
  - `client` (function, line 268) `static int client(struct context *c)`
  - `main` (function, line 579) `int main(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/strv.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-message.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-peersockaddr.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `gid_list_contained` (function, line 16) `static bool gid_list_contained(const gid_t *a, size_t n, const gid_t *b, size_t m)`
  - `gid_list_same` (function, line 36) `static bool gid_list_same(const gid_t *a, size_t n, const gid_t *b, size_t m)`
  - `server` (function, line 41) `static void* server(void *p)`
  - `client` (function, line 120) `static void* client(void *p)`
  - `TEST` (function, line 138) `TEST(description)`
- Depends on: `src/basic/fd-util.h`, `src/basic/pidref.h`, `src/basic/process-util.h`, `src/basic/socket-util.h`, `src/basic/user-util.h`, `src/libsystemd/sd-bus/bus-dump.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-queue-ref-cycle.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `test_ref_unref` (function, line 8) `static int test_ref_unref(void)`
  - `run` (function, line 45) `static int run(int argc, char *argv[])`
- Depends on: `src/shared/main-func.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-server.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `context` (struct, line 13)
  - `_server` (function, line 23) `static int _server(struct context *c)`
  - `server` (function, line 77) `static void* server(void *p)`
  - `client` (function, line 81) `static int client(struct context *c)`
  - `test_one` (function, line 103) `static int test_one(bool client_negotiate_unix_fds, bool server_negotiate_unix_fds,
             ...`
  - `main` (function, line 139) `int main(int argc, char *argv[])`
- Depends on: `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/string-util.h`, `src/include/override/sys/socket.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-signature.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `main` (function, line 8) `int main(int argc, char *argv[])`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 124) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/")`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 130) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/xxx")`
  - `OBJECT_PATH_FOREACH_PREFIX` (function, line 139) `OBJECT_PATH_FOREACH_PREFIX(prefix, "/xxx/yyy/zzz")`
- Depends on: `src/basic/log.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/libsystemd/sd-bus/bus-signature.h`, `src/shared/tests.h`

## src/libsystemd/sd-bus/test-bus-track.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `track_cb_x` (function, line 14) `static int track_cb_x(sd_bus_track *t, void *userdata)`
  - `track_cb_y` (function, line 28) `static int track_cb_y(sd_bus_track *t, void *userdata)`
  - `track_cb_z` (function, line 42) `static int track_cb_z(sd_bus_track *t, void *userdata)`
  - `track_destroy_z` (function, line 46) `static void track_destroy_z(void *userdata)`
  - `main` (function, line 50) `int main(int argc, char *argv[])`
- Depends on: `src/include/override/sys/socket.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`

## src/libsystemd/sd-bus/test-bus-vtable.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `happy_finder` (function, line 24) `static int happy_finder(sd_bus *bus, const char *path, const char *interface, void *userdata, voi...`
  - `test_vtable` (function, line 37) `static void test_vtable(void)`
  - `main` (function, line 71) `int main(int argc, char **argv)`
  - `DEFAULT_BUS_PATH` (macro, line 19) `#define DEFAULT_BUS_PATH`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/include/musl/stdio.h`, `src/libsystemd/sd-bus/bus-objects.h`, `src/libsystemd/sd-bus/test-vtable-data.h`, `src/systemd/sd-bus-vtable.h`, `src/systemd/sd-bus.h`

## src/libsystemd/sd-bus/test-bus-watch-bind.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `method_foobar` (function, line 24) `static int method_foobar(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `method_exit` (function, line 31) `static int method_exit(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `thread_server` (function, line 47) `static void* thread_server(void *p)`
  - `thread_client1` (function, line 135) `static void* thread_client1(void *p)`
  - `client2_callback` (function, line 157) `static int client2_callback(sd_bus_message *m, void *userdata, sd_bus_error *ret_error)`
  - `thread_client2` (function, line 163) `static void* thread_client2(void *p)`
  - `request_exit` (function, line 189) `static void request_exit(const char *path)`
  - `main` (function, line 204) `int main(int argc, char *argv[])`
- Depends on: `src/basic/alloc-util.h`, `src/basic/fd-util.h`, `src/basic/fs-util.h`, `src/basic/mkdir.h`, `src/basic/path-util.h`, `src/basic/random-util.h`, `src/basic/socket-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/basic/tmpfile-util.h`, `src/libsystemd/sd-bus/bus-internal.h`, `src/shared/rm-rf.h`, `src/shared/tests.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-event.h`, `src/systemd/sd-id128.h`

## src/libsystemd/sd-bus/test-vtable-data.h
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `context` (struct, line 8)
  - `sd_bus_vtable_221` (struct, line 79)
  - `handler` (function, line 15) `static int handler(sd_bus_message *m, void *userdata, sd_bus_error *reterr_error)`
  - `value_handler` (function, line 19) `static int value_handler(sd_bus *bus, const char *path, const char *interface, const char *proper...`
  - `get_handler` (function, line 23) `static int get_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
  - `set_handler` (function, line 27) `static int set_handler(sd_bus *bus, const char *path, const char *interface, const char *property...`
- Depends on: `src/systemd/sd-bus-vtable.h`
- Imported by: `src/libsystemd/sd-bus/test-bus-introspect.c`, `src/libsystemd/sd-bus/test-bus-vtable.c`
