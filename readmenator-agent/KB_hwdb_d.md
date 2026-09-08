# Subsystem: hwdb.d

## hwdb.d/acpi-update.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `read_table` (function, line 8) `def read_table(filename)`

## hwdb.d/ids_parser.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `klass_grammar` (function, line 25) `def klass_grammar()`
  - `usb_ids_grammar` (function, line 37) `def usb_ids_grammar()`
  - `pci_ids_grammar` (function, line 62) `def pci_ids_grammar()`
  - `sdio_ids_grammar` (function, line 82) `def sdio_ids_grammar()`
  - `oui_grammar` (function, line 98) `def oui_grammar(type)`
  - `header` (function, line 123) `def header(file)`
  - `add_item` (function, line 131) `def add_item(items, key, value)`
  - `usb_vendor_model` (function, line 137) `def usb_vendor_model(p)`
  - `usb_classes` (function, line 163) `def usb_classes(p)`
  - `pci_vendor_model` (function, line 200) `def pci_vendor_model(p)`
  - `pci_classes` (function, line 238) `def pci_classes(p)`
  - `sdio_vendor_model` (function, line 271) `def sdio_vendor_model(p)`
  - `sdio_classes` (function, line 297) `def sdio_classes(p)`
  - `oui` (function, line 319) `def oui(p1, p2, p3)`

## hwdb.d/parse_hwdb.py
- Layer: utility
- Doc: pylint: disable=line-too-long,invalid-name,global-statement,redefined-outer-name pylint: disable=missing-function-docstr
- Language: py
- Symbols:
  - `upperhex_word` (function, line 113) `def upperhex_word(length)`
  - `hwdb_grammar` (function, line 117) `def hwdb_grammar()`
  - `property_grammar` (function, line 143) `def property_grammar()`
  - `error` (function, line 235) `def error(fmt)`
  - `convert_properties` (function, line 240) `def convert_properties(group)`
  - `parse` (function, line 245) `def parse(fname)`
  - `check_matches` (function, line 255) `def check_matches(groups)`
  - `check_one_default` (function, line 286) `def check_one_default(prop, settings)`
  - `check_one_mount_matrix` (function, line 291) `def check_one_mount_matrix(prop, value)`
  - `check_one_keycode` (function, line 305) `def check_one_keycode(value)`
  - `check_wheel_clicks` (function, line 314) `def check_wheel_clicks(properties)`
  - `check_properties` (function, line 323) `def check_properties(groups)`
  - `print_summary` (function, line 349) `def print_summary(fname, groups)`
- Depends on: `src/include/musl/glob.h`
