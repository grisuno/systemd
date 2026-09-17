# Subsystem: sleep

## src/sleep/battery-capacity.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `CAPACITY_TO_PTR` (function, line 21) `static void *CAPACITY_TO_PTR(int capacity)`
  - `PTR_TO_CAPACITY` (function, line 27) `static int PTR_TO_CAPACITY(void *p)`
  - `siphash24_compress_device_sysattr` (function, line 34) `static int siphash24_compress_device_sysattr(
                sd_device *dev,
                con...`
  - `siphash24_compress_id128` (function, line 56) `static int siphash24_compress_id128(
                int (*getter)(sd_id128_t *ret),
            ...`
  - `system_battery_identifier_hash` (function, line 77) `static uint64_t system_battery_identifier_hash(sd_device *dev)`
  - `battery_discharge_rate_is_valid` (function, line 94) `static bool battery_discharge_rate_is_valid(int battery_discharge_rate)`
  - `get_battery_discharge_rate` (function, line 100) `static int get_battery_discharge_rate(sd_device *dev, int *ret)`
  - `put_battery_discharge_rate` (function, line 161) `static int put_battery_discharge_rate(int estimated_battery_discharge_rate, uint64_t system_hash_...`
  - `fetch_batteries_capacity_by_name` (function, line 184) `int fetch_batteries_capacity_by_name(Hashmap **ret)`
  - `FOREACH_DEVICE` (function, line 199) `FOREACH_DEVICE(e, dev)`
  - `get_capacity_by_name` (function, line 230) `int get_capacity_by_name(Hashmap *capacities_by_name, const char *name)`
  - `estimate_battery_discharge_rate_per_hour` (function, line 244) `int estimate_battery_discharge_rate_per_hour(
                Hashmap *last_capacity,
           ...`
  - `FOREACH_DEVICE` (function, line 262) `FOREACH_DEVICE(e, dev)`
  - `get_total_suspend_interval` (function, line 305) `int get_total_suspend_interval(Hashmap *last_capacity, usec_t *ret)`
  - `FOREACH_DEVICE` (function, line 317) `FOREACH_DEVICE(e, dev)`
  - `battery_trip_point_alarm_exists` (function, line 361) `int battery_trip_point_alarm_exists(void)`
  - `FOREACH_DEVICE` (function, line 370) `FOREACH_DEVICE(e, dev)`
  - `DISCHARGE_RATE_FILEPATH` (macro, line 18) `#define DISCHARGE_RATE_FILEPATH`
  - `BATTERY_DISCHARGE_RATE_HASH_KEY` (macro, line 19) `#define BATTERY_DISCHARGE_RATE_HASH_KEY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/libsystemd/sd-device/device-util.h`, `src/libsystemd/sd-id128/id128-util.h`, `src/shared/battery-util.h`, `src/sleep/battery-capacity.h`, `src/systemd/sd-device.h`

## src/sleep/battery-capacity.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `fetch_batteries_capacity_by_name` (function, line 6) `int fetch_batteries_capacity_by_name(Hashmap **ret_current_capacity);`
  - `get_capacity_by_name` (function, line 7) `int get_capacity_by_name(Hashmap *capacities_by_name, const char *name);`
  - `get_total_suspend_interval` (function, line 9) `int get_total_suspend_interval(Hashmap *last_capacity, usec_t *ret);`
  - `estimate_battery_discharge_rate_per_hour` (function, line 11) `int estimate_battery_discharge_rate_per_hour( Hashmap *last_capacity, Hashmap *current_capacity, usec_t before_timestamp, usec_t after_timestamp);`
  - `battery_trip_point_alarm_exists` (function, line 17) `int battery_trip_point_alarm_exists(void);`
- Depends on: `src/basic/hashmap.h`
- Imported by: `src/sleep/battery-capacity.c`, `src/sleep/sleep.c`, `src/sleep/test-battery-capacity.c`

## src/sleep/sleep.c
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `determine_auto_swap` (function, line 52) `static int determine_auto_swap(sd_device *device)`
  - `write_efi_hibernate_location` (function, line 80) `static int write_efi_hibernate_location(const HibernationDevice *hibernation_device, bool required)`
  - `write_state` (function, line 159) `static int write_state(int fd, char * const *states)`
  - `STRV_FOREACH` (function, line 165) `STRV_FOREACH(state, states)`
  - `write_mode` (function, line 185) `static int write_mode(const char *path, char * const *modes)`
  - `STRV_FOREACH` (function, line 190) `STRV_FOREACH(mode, modes)`
  - `lock_all_homes` (function, line 203) `static int lock_all_homes(void)`
  - `execute` (function, line 236) `static int execute(
                const SleepConfig *sleep_config,
                SleepOperati...`
  - `check_wakeup_type` (function, line 363) `static int check_wakeup_type(void)`
  - `custom_timer_suspend` (function, line 399) `static int custom_timer_suspend(const SleepConfig *sleep_config)`
  - `execute_s2h` (function, line 509) `static int execute_s2h(const SleepConfig *sleep_config)`
  - `help` (function, line 617) `static int help(void)`
  - `parse_argv` (function, line 643) `static int parse_argv(int argc, char *argv[])`
  - `run` (function, line 689) `static int run(int argc, char *argv[])`
  - `DEFAULT_HIBERNATE_DELAY_USEC_NO_BATTERY` (macro, line 47) `#define DEFAULT_HIBERNATE_DELAY_USEC_NO_BATTERY`
- Depends on: `src/basic/alloc-util.h`, `src/basic/constants.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/io-util.h`, `src/basic/log.h`, `src/basic/os-util.h`, `src/basic/special.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/include/musl/getopt.h`, `src/include/musl/stdlib.h`, `src/include/override/fcntl.h`, `src/libsystemd/sd-bus/bus-error.h`, `src/shared/battery-util.h`, `src/shared/blockdev-util.h`, `src/shared/bus-locator.h`, `src/shared/bus-unit-util.h`, `src/shared/bus-util.h`, `src/shared/exec-util.h`, `src/shared/hibernate-util.h`, `src/shared/main-func.h`, `src/shared/pretty-print.h`, `src/shared/sleep-config.h`, `src/sleep/battery-capacity.h`, `src/systemd/sd-bus.h`, `src/systemd/sd-device.h`, `src/systemd/sd-id128.h`, `src/systemd/sd-json.h`, `src/systemd/sd-messages.h`

## src/sleep/test-battery-capacity.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 12) `TEST(fetch_batteries_capacity_by_name)`
  - `HASHMAP_FOREACH_KEY` (function, line 21) `HASHMAP_FOREACH_KEY(cap, name, capacity)`
  - `intro` (function, line 39) `static int intro(void)`
- Depends on: `src/basic/errno-util.h`, `src/basic/hashmap.h`, `src/basic/log.h`, `src/basic/time-util.h`, `src/shared/tests.h`, `src/sleep/battery-capacity.h`
