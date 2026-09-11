# Subsystem: tools

## tools/analyze-dump-sort.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=consider-using-with
- Language: py
- Symbols:
  - `sort_dump` (function, line 21) `def sort_dump(sourcefile, destfile)`
  - `parse_args` (function, line 61) `def parse_args()`

## tools/catalog-report.py
- Layer: utility
- Doc: SPDX-License-Identifier: MIT  This file is distributed under the MIT license, see below.  The MIT License (MIT)  Permiss
- Language: py
- Symbols:
  - `log_entry` (function, line 36) `def log_entry(entry)`

## tools/check-api-docs.sh
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/check-docs-urls.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `usage` (function, line 13)

## tools/check-efi-alignment.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later vi: set tw=110 sw=4 ts=4 et:
- Language: py
- Symbols:
  - `main` (function, line 14) `def main()`

## tools/check-help.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/check-version-history.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `find_undocumented_functions` (function, line 17) `def find_undocumented_functions(pages, ignorelist)`
  - `construct_path` (function, line 39) `def construct_path(element)`
  - `find_undocumented_commands` (function, line 60) `def find_undocumented_commands(pages, ignorelist)`
  - `process_pages` (function, line 87) `def process_pages(pages)`

## tools/check-version.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/coverity.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `coverity_install_script` (function, line 9)
  - `run_coverity` (function, line 27)

## tools/dbus_exporter.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `extract_interfaces_xml` (function, line 9) `def extract_interfaces_xml(output_dir, executable)`
  - `main` (function, line 37) `def main()`

## tools/debug-sd-boot.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/dump-auxv.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Note: the no-value-for-parameter here is expected, as the click module decor
- Language: py
- Symbols:
  - `dump` (function, line 106) `def dump(endian, field_width, file)`

## tools/elf2efi.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Convert ELF static PIE to PE/EFI image.  To do so we simply copy desired ELF
- Language: py
- Symbols:
  - `PeCoffHeader` (class, line 47) `class PeCoffHeader(LittleEndianStructure)`
  - `PeDataDirectory` (class, line 59) `class PeDataDirectory(LittleEndianStructure)`
  - `PeRelocationBlock` (class, line 66) `class PeRelocationBlock(LittleEndianStructure)`
  - `PeRelocationEntry` (class, line 77) `class PeRelocationEntry(LittleEndianStructure)`
  - `PeOptionalHeaderStart` (class, line 84) `class PeOptionalHeaderStart(LittleEndianStructure)`
  - `PeOptionalHeaderMiddle` (class, line 97) `class PeOptionalHeaderMiddle(LittleEndianStructure)`
  - `PeOptionalHeaderEnd` (class, line 116) `class PeOptionalHeaderEnd(LittleEndianStructure)`
  - `PeOptionalHeader` (class, line 139) `class PeOptionalHeader(LittleEndianStructure)`
  - `PeOptionalHeader32` (class, line 143) `class PeOptionalHeader32(PeOptionalHeader)`
  - `PeOptionalHeader32Plus` (class, line 158) `class PeOptionalHeader32Plus(PeOptionalHeader)`
  - `PeSection` (class, line 172) `class PeSection(LittleEndianStructure)`
  - `align_to` (method, line 233) `def align_to(x, align)`
  - `align_down` (method, line 237) `def align_down(x, align)`
  - `next_section_address` (method, line 241) `def next_section_address(sections)`
  - `BadSectionError` (class, line 246) `class BadSectionError(ValueError)`
  - `iter_copy_sections` (method, line 250) `def iter_copy_sections(file)`
  - `convert_sections` (method, line 308) `def convert_sections(file, opt)`
  - `copy_sections` (method, line 352) `def copy_sections(file, opt, input_names, sections)`
  - `apply_elf_relative_relocation` (method, line 378) `def apply_elf_relative_relocation(reloc, image_base, sections, addend_size)`
  - `convert_elf_reloc_table` (method, line 399) `def convert_elf_reloc_table(file, elf_reloc_table, elf_image_base, sections, pe_reloc_blocks)`
  - `convert_elf_relocations` (method, line 450) `def convert_elf_relocations(file, opt, sections, minimum_sections)`
  - `write_pe` (method, line 540) `def write_pe(file, coff, opt, sections)`
  - `elf2efi` (method, line 573) `def elf2efi(args)`
  - `create_parser` (method, line 642) `def create_parser()`
  - `main` (method, line 699) `def main()`
  - `__init__` (method, line 72) `def __init__(self, PageRVA)`
  - `__init__` (method, line 186) `def __init__(self)`

## tools/fetch-distro.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `parse_args` (function, line 15) `def parse_args()`
  - `read_config` (function, line 37) `def read_config(distro)`
  - `commit_file` (function, line 48) `def commit_file(distro, files, commit, changes)`
  - `checkout_distro` (function, line 58) `def checkout_distro(args, distro, config)`
  - `update_distro` (function, line 99) `def update_distro(args, distro, config)`

## tools/fetch-mkosi.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `parse_args` (function, line 20) `def parse_args()`
  - `read_config` (function, line 35) `def read_config()`
  - `commit_file` (function, line 44) `def commit_file(files, commit, changes)`
  - `checkout_mkosi` (function, line 54) `def checkout_mkosi(args)`
  - `update_mkosi` (function, line 67) `def update_mkosi(args)`

## tools/find-build-dir.sh
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/find-double-newline.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/find-tabs.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/find-unused-library-symbols.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `get_exported_symbols` (function, line 28) `def get_exported_symbols(library_path)`
  - `get_undefined_symbols` (function, line 70) `def get_undefined_symbols(executable_path)`
  - `verify_executable_links_library` (function, line 104) `def verify_executable_links_library(executable_path, library_name)`
  - `get_library_internal_references` (function, line 129) `def get_library_internal_references(library_path, exported_symbols)`
  - `find_unused_symbols` (function, line 166) `def find_unused_symbols(library_path, executable_paths, verify_linkage)`
  - `main` (function, line 210) `def main()`

## tools/gdb-sd_dump_hashmaps.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=consider-using-f-string
- Language: py
- Symbols:
  - `sd_dump_hashmaps` (class, line 7) `class sd_dump_hashmaps(Command)`
  - `__init__` (method, line 10) `def __init__(self)`
  - `invoke` (method, line 13) `def invoke(self, arg, _from_tty)`

## tools/generate-gperfs.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=unbalanced-tuple-unpacking,consider-using-f-string,consider-u
- Language: py

## tools/git-contrib.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/git-setup.sh
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/list-discoverable-partitions.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `extract` (function, line 143) `def extract(file)`
  - `generate` (function, line 168) `def generate(defines)`

## tools/make-autosuspend-rules.py
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Generate autosuspend rules for devices that have been tested to work properl
- Language: py
- Depends on: `tools/chromiumos/gen_autosuspend_rules.py`

## tools/make-directive-index.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `_extract_directives` (function, line 16) `def _extract_directives(directive_groups, formatting, page)`
  - `_make_section` (function, line 104) `def _make_section(template, name, directives, formatting)`
  - `_make_colophon` (function, line 126) `def _make_colophon(template, groups)`
  - `_make_page` (function, line 139) `def _make_page(template, directive_groups, formatting)`
  - `make_page` (function, line 155) `def make_page(template_path, xml_files)`
- Depends on: `tools/xml_helper.py`

## tools/make-man-index.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `check_id` (function, line 47) `def check_id(page, t)`
  - `make_index` (function, line 52) `def make_index(pages)`
  - `add_letter` (function, line 66) `def add_letter(template, letter, pages)`
  - `add_summary` (function, line 84) `def add_summary(template, indexpages)`
  - `make_page` (function, line 99) `def make_page()`
- Depends on: `tools/xml_helper.py`

## tools/meson-build.sh
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/meson-extract-unit-files.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `main` (function, line 9) `def main()`

## tools/meson-render-jinja2.py
- Layer: presentation
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=consider-using-with
- Language: py
- Symbols:
  - `parse_config_h` (function, line 12) `def parse_config_h(filename)`
  - `render` (function, line 27) `def render(filename, defines)`
  - `main` (function, line 36) `def main()`

## tools/oss-fuzz.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/sync-docs.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `process_file` (function, line 54) `def process_file(filename)`
  - `update_index_file` (function, line 73) `def update_index_file(version, index_filename)`
  - `get_latest_version` (function, line 89) `def get_latest_version()`
  - `main` (function, line 99) `def main(version, directory, www_target)`
- Depends on: `src/include/musl/glob.h`

## tools/update-dbus-docs.py
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=superfluous-parens,consider-using-with
- Language: py
- Symbols:
  - `NoCommand` (class, line 22) `class NoCommand(Exception)`
  - `xml_parser` (method, line 37) `def xml_parser()`
  - `print_method` (method, line 43) `def print_method(declarations, elem)`
  - `value_ellipsis` (method, line 81) `def value_ellipsis(prop_type)`
  - `print_property` (method, line 89) `def print_property(declarations, elem)`
  - `print_interface` (method, line 108) `def print_interface(iface)`
  - `check_documented` (method, line 138) `def check_documented(document, declarations, stats, interface, missing_version)`
  - `xml_to_text` (method, line 180) `def xml_to_text(destination, xml)`
  - `subst_output` (method, line 202) `def subst_output(document, programlisting, stats, missing_version)`
  - `process` (method, line 279) `def process(page, missing_version)`
  - `parse_args` (method, line 306) `def parse_args()`
  - `main` (method, line 316) `def main()`

## tools/update-hwdb-autosuspend.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/update-hwdb.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/update-man-rules.py
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `man` (function, line 13) `def man(page, number)`
  - `add_rules` (function, line 16) `def add_rules(rules, name)`
  - `create_rules` (function, line 37) `def create_rules(xml_files)`
  - `mjoin` (function, line 48) `def mjoin(files)`
  - `make_mesonfile` (function, line 62) `def make_mesonfile(rules, _dist_files)`
  - `main` (function, line 79) `def main()`
- Depends on: `src/include/musl/glob.h`, `tools/xml_helper.py`

## tools/update-syscall-tables.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/vcs-tag.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## tools/xml_helper.py
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `CustomResolver` (class, line 7) `class CustomResolver(Resolver)`
  - `xml_parse` (method, line 22) `def xml_parse(page)`
  - `xml_print` (method, line 27) `def xml_print(xml)`
  - `resolve` (method, line 8) `def resolve(self, url, _id, context)`
- Imported by: `tools/make-directive-index.py`, `tools/make-man-index.py`, `tools/update-man-rules.py`
