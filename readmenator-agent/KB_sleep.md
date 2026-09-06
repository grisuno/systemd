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
  - `DISCHARGE_RATE_FILEPATH` (macro, line 17)
  - `BATTERY_DISCHARGE_RATE_HASH_KEY` (macro, line 19)

## src/sleep/battery-capacity.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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
  - `DEFAULT_HIBERNATE_DELAY_USEC_NO_BATTERY` (macro, line 46)

## src/sleep/test-battery-capacity.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `TEST` (function, line 11) `TEST(fetch_batteries_capacity_by_name)`
  - `HASHMAP_FOREACH_KEY` (function, line 21) `HASHMAP_FOREACH_KEY(cap, name, capacity)`
  - `intro` (function, line 38) `static int intro(void)`
