# Subsystem: sleep

## src/sleep/battery-capacity.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CAPACITY_TO_PTR` (function, line 20) `static void *CAPACITY_TO_PTR(int capacity)`
  - `PTR_TO_CAPACITY` (function, line 26) `static int PTR_TO_CAPACITY(void *p)`
  - `siphash24_compress_device_sysattr` (function, line 33) `static int siphash24_compress_device_sysattr(
                sd_device *dev,
                con...`
  - `siphash24_compress_id128` (function, line 55) `static int siphash24_compress_id128(
                int (*getter)(sd_id128_t *ret),
            ...`
  - `system_battery_identifier_hash` (function, line 77) `static uint64_t system_battery_identifier_hash(sd_device *dev)`
  - `battery_discharge_rate_is_valid` (function, line 94) `static bool battery_discharge_rate_is_valid(int battery_discharge_rate)`
  - `get_battery_discharge_rate` (function, line 100) `static int get_battery_discharge_rate(sd_device *dev, int *ret)`
  - `put_battery_discharge_rate` (function, line 161) `static int put_battery_discharge_rate(int estimated_battery_discharge_rate, uint64_t system_hash_...`
  - `fetch_batteries_capacity_by_name` (function, line 184) `int fetch_batteries_capacity_by_name(Hashmap **ret)`
  - `FOREACH_DEVICE` (function, line 198) `FOREACH_DEVICE(e, dev)`
  - `get_capacity_by_name` (function, line 229) `int get_capacity_by_name(Hashmap *capacities_by_name, const char *name)`
  - `estimate_battery_discharge_rate_per_hour` (function, line 244) `int estimate_battery_discharge_rate_per_hour(
                Hashmap *last_capacity,
           ...`
  - `FOREACH_DEVICE` (function, line 261) `FOREACH_DEVICE(e, dev)`
  - `get_total_suspend_interval` (function, line 305) `int get_total_suspend_interval(Hashmap *last_capacity, usec_t *ret)`
  - `FOREACH_DEVICE` (function, line 316) `FOREACH_DEVICE(e, dev)`
  - `battery_trip_point_alarm_exists` (function, line 361) `int battery_trip_point_alarm_exists(void)`
  - `FOREACH_DEVICE` (function, line 369) `FOREACH_DEVICE(e, dev)`
  - `assert` (function, line 22) `assert(capacity >= 0);`
  - `INT_TO_PTR` (function, line 24) `return INT_TO_PTR(capacity + 1);`
  - `siphash24_compress_typesafe` (function, line 71) `siphash24_compress_typesafe(id, state);`
  - `siphash24_init` (function, line 81) `siphash24_init(&state, BATTERY_DISCHARGE_RATE_HASH_KEY.bytes);`
  - `siphash24_finalize` (function, line 89) `return siphash24_finalize(&state);`
  - `log_debug` (function, line 177) `log_debug("Estimated discharge rate %d%% per hour successfully saved to %s", estimated_battery_discharge_rate, DISCHARGE_RATE_FILEPATH);`
  - `log_device_debug_errno` (function, line 210) `log_device_debug_errno(dev, r, "Failed to get POWER_SUPPLY_NAME property, ignoring: %m");`
  - `TAKE_PTR` (function, line 221) `TAKE_PTR(battery_name_copy);`
  - `log_device_debug` (function, line 282) `log_device_debug(dev, "Battery was not discharged during suspension");`
  - `DISCHARGE_RATE_FILEPATH` (macro, line 17) `#define DISCHARGE_RATE_FILEPATH`
  - `BATTERY_DISCHARGE_RATE_HASH_KEY` (macro, line 19) `#define BATTERY_DISCHARGE_RATE_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/battery-util.h`, `src/sleep/battery-capacity.h`, `src/systemd/sd-device.h`

## src/sleep/battery-capacity.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fetch_batteries_capacity_by_name` (function, line 5) `int fetch_batteries_capacity_by_name(Hashmap **ret_current_capacity);`
  - `get_capacity_by_name` (function, line 7) `int get_capacity_by_name(Hashmap *capacities_by_name, const char *name);`
  - `get_total_suspend_interval` (function, line 8) `int get_total_suspend_interval(Hashmap *last_capacity, usec_t *ret);`
  - `estimate_battery_discharge_rate_per_hour` (function, line 10) `int estimate_battery_discharge_rate_per_hour( Hashmap *last_capacity, Hashmap *current_capacity, usec_t before_timestamp, usec_t after_timestamp);`
  - `battery_trip_point_alarm_exists` (function, line 16) `int battery_trip_point_alarm_exists(void);`
- Depends on: `src/basic/hashmap.h`
- Imported by: `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/sleep/test-battery-capacity.c`

## src/sleep/sleep.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `determine_auto_swap` (function, line 52) `static int determine_auto_swap(sd_device *device)`
  - `write_efi_hibernate_location` (function, line 79) `static int write_efi_hibernate_location(const HibernationDevice *hibernation_device, bool required)`
  - `write_state` (function, line 158) `static int write_state(int fd, char * const *states)`
  - `STRV_FOREACH` (function, line 164) `STRV_FOREACH(state, states)`
  - `write_mode` (function, line 184) `static int write_mode(const char *path, char * const *modes)`
  - `STRV_FOREACH` (function, line 189) `STRV_FOREACH(mode, modes)`
  - `lock_all_homes` (function, line 202) `static int lock_all_homes(void)`
  - `execute` (function, line 235) `static int execute(
                const SleepConfig *sleep_config,
                SleepOperati...`
  - `check_wakeup_type` (function, line 363) `static int check_wakeup_type(void)`
  - `custom_timer_suspend` (function, line 398) `static int custom_timer_suspend(const SleepConfig *sleep_config)`
  - `execute_s2h` (function, line 508) `static int execute_s2h(const SleepConfig *sleep_config)`
  - `help` (function, line 616) `static int help(void)`
  - `parse_argv` (function, line 642) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 688) `static int run(int argc, char *argv[])`
  - `assert` (function, line 61) `assert(device);`
  - `streq` (function, line 75) `return streq(part_designator, "swap");`
  - `SD_JSON_BUILD_PAIR_UUID` (function, line 132) `SD_JSON_BUILD_PAIR_UUID("uuid", uuid), SD_JSON_BUILD_PAIR_UNSIGNED("offset", hibernation_device->offset), SD_JSON_BUILD_PAIR_CONDITION(auto_swap >= 0, "autoSwap", SD_JSON_BUILD_BOOLEAN(auto_swap)), SD`
  - `log_debug` (function, line 150) `log_debug("Set EFI variable HibernateLocation to '%s'.", formatted);`
  - `log_full_errno` (function, line 154) `return log_full_errno(log_level, SYNTHETIC_ERRNO(EOPNOTSUPP), "EFI support not enabled, passing HibernateLocation via EFI variable is not possible.");`
  - `RET_GATHER` (function, line 178) `RET_GATHER(r, log_debug_errno(k, "Failed to write '%s' to /sys/power/state: %m", *state));`
  - `log_error_errno` (function, line 301) `log_error_errno(r, "Failed to write mode to /sys/power/disk: %m");`
  - `log_struct` (function, line 324) `log_struct(LOG_INFO, LOG_MESSAGE_ID(SD_MESSAGE_SLEEP_START_STR), LOG_MESSAGE("Performing sleep operation '%s'...", sleep_operation_to_string(operation)), LOG_ITEM("SLEEP=%s", sleep_operation_to_string`
  - `log_debug_errno` (function, line 430) `log_debug_errno(r, "Failed to estimate suspend interval using previous discharge rate, ignoring: %m");`
  - `timespec_store` (function, line 454) `timespec_store(&ts.it_value, suspend_interval);`
  - `log_notice` (function, line 607) `log_notice("Couldn't hibernate, will try to suspend again.");`
  - `printf` (function, line 624) `printf("%s COMMAND\n\n" "Suspend the system, hibernate the system, or both.\n\n" " -h --help Show this help and exit\n" " --version Print version string and exit\n" "\nCommands:\n" " suspend Suspend t`
  - `version` (function, line 665) `case ARG_VERSION: return version();`
  - `assert_not_reached` (function, line 671) `default: assert_not_reached();`
  - `log_setup` (function, line 693) `log_setup();`
  - `log_notice_errno` (function, line 736) `log_notice_errno(r, "Couldn't hybrid sleep, will try to suspend instead: %m");`
  - `DEFINE_MAIN_FUNCTION` (function, line 758) `DEFINE_MAIN_FUNCTION(run);`
  - `DEFAULT_HIBERNATE_DELAY_USEC_NO_BATTERY` (macro, line 46) `#define DEFAULT_HIBERNATE_DELAY_USEC_NO_BATTERY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/special.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/battery-util.h`, `src/shared/blockdev-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/exec-util.h`, `src/shared/hibernate-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/sleep-config.h`, `src/sleep/battery-capacity.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`

## src/sleep/test-battery-capacity.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(fetch_batteries_capacity_by_name)`
  - `HASHMAP_FOREACH_KEY` (function, line 21) `HASHMAP_FOREACH_KEY(cap, name, capacity)`
  - `intro` (function, line 38) `static int intro(void)`
  - `assert_se` (function, line 15) `assert_se(fetch_batteries_capacity_by_name(&capacity) >= 0);`
  - `log_debug` (function, line 17) `log_debug("fetch_batteries_capacity_by_name: %u entries", hashmap_size(capacity));`
  - `assert` (function, line 22) `assert(cap);`
  - `log_info` (function, line 23) `log_info("Battery %s: capacity = %i", name, get_capacity_by_name(capacity, name));`
  - `DEFINE_TEST_MAIN_WITH_INTRO` (function, line 45) `DEFINE_TEST_MAIN_WITH_INTRO(LOG_DEBUG, intro);`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/shared/tests.h`, `src/sleep/battery-capacity.h`
