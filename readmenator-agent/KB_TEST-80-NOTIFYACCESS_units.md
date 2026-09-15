# Subsystem: TEST-80-NOTIFYACCESS.units

## test/integration-tests/TEST-80-NOTIFYACCESS/TEST-80-NOTIFYACCESS.units/fdstore-pin.sh
- Layer: data_access
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/integration-tests/TEST-80-NOTIFYACCESS/TEST-80-NOTIFYACCESS.units/reload-timeout.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `sync_in` (function, line 9)
  - `wait_for_signal` (function, line 14)
  - `sighup_handler` (function, line 39)

## test/integration-tests/TEST-80-NOTIFYACCESS/TEST-80-NOTIFYACCESS.units/test.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `sync_in` (function, line 7)
  - `sync_out` (function, line 12)
