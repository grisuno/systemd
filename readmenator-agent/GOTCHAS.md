# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- `src/basic/alloc-util.h` (score: 1839.90)
- `src/basic/string-util.h` (score: 1727.80)
- `src/basic/log.h` (score: 1495.80)
- `src/basic/fd-util.h` (score: 1202.00)
- `src/basic/strv.h` (score: 1194.50)
- `src/shared/shared-forward.h` (score: 894.30)
- `src/basic/errno-util.h` (score: 862.50)
- `src/shared/tests.h` (score: 746.30)
- `src/basic/path-util.h` (score: 721.90)
- `src/basic/parse-util.h` (score: 647.80)

## Hotspots (complexity + centrality)

- `src/basic/alloc-util.h` -- complexity: 0.0, centrality: 1.0, combined: 0.6
- `src/basic/string-util.h` -- complexity: 0.1, centrality: 0.9, combined: 0.6
- `src/basic/log.h` -- complexity: 0.1, centrality: 0.8, combined: 0.5
- `src/basic/fd-util.h` -- complexity: 0.1, centrality: 0.7, combined: 0.4
- `src/basic/strv.h` -- complexity: 0.1, centrality: 0.6, combined: 0.4
- `src/include/uapi/linux/input-event-codes.h` -- complexity: 1.0, centrality: 0.0, combined: 0.4
- `src/systemd/sd-bus.h` -- complexity: 0.4, centrality: 0.3, combined: 0.3
- `src/shared/shared-forward.h` -- complexity: 0.1, centrality: 0.5, combined: 0.3
- `src/shared/tests.h` -- complexity: 0.1, centrality: 0.4, combined: 0.3
- `src/basic/errno-util.h` -- complexity: 0.0, centrality: 0.5, combined: 0.3

## Layer Violations

- `src/basic/uid-range.c` (presentation) -> `src/basic/format-util.h` (data_access): presentation must not import data_access
- `src/core/crash-handler.c` (presentation) -> `src/basic/format-util.h` (data_access): presentation must not import data_access
- `src/libsystemd/sd-journal/test-journal-dump.c` (testing) -> `src/shared/pager.h` (presentation): testing must not import presentation
- `src/libsystemd/sd-netlink/test-netlink.c` (testing) -> `src/include/uapi/linux/fou.h` (presentation): testing must not import presentation
- `src/libsystemd/sd-netlink/test-netlink.c` (testing) -> `src/include/uapi/linux/genetlink.h` (presentation): testing must not import presentation
- `src/libsystemd/sd-netlink/test-netlink.c` (testing) -> `src/include/uapi/linux/if_macsec.h` (presentation): testing must not import presentation
- `src/libsystemd/sd-netlink/test-netlink.c` (testing) -> `src/include/uapi/linux/l2tp.h` (presentation): testing must not import presentation
- `src/libsystemd/sd-netlink/test-netlink.c` (testing) -> `src/include/uapi/linux/nl80211.h` (presentation): testing must not import presentation
- `src/libsystemd-network/test-dhcp-client.c` (testing) -> `src/libsystemd-network/dhcp-duid-internal.h` (presentation): testing must not import presentation
- `src/libsystemd-network/test-lldp-rx.c` (testing) -> `src/include/uapi/linux/if_ether.h` (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- `hwdb.d/acpi-update.py:9` `read_table` [UNCHECKED_ALLOC] `table`: Result of allocator stored in `table` is never checked against NULL.
- `hwdb.d/ids_parser.py:373` `oui` [UNCHECKED_ALLOC] `p`: Result of allocator stored in `p` is never checked against NULL.
- `hwdb.d/ids_parser.py:374` `oui` [UNCHECKED_ALLOC] `p2`: Result of allocator stored in `p2` is never checked against NULL.
- `hwdb.d/ids_parser.py:375` `oui` [UNCHECKED_ALLOC] `p3`: Result of allocator stored in `p3` is never checked against NULL.
- `man/check-os-release.py:14` `read_os_release` [UNCHECKED_ALLOC] `f`: Result of allocator stored in `f` is never checked against NULL.
- `man/journal-enumerate-fields.c:17` `main` [UNINIT_USE] `field`: `field` may be read before initialization (declared line 9).
- `man/journal-iterate-unique.c:23` `main` [UNINIT_USE] `d`: `d` may be read before initialization (declared line 9).
- `man/journal-iterate-unique.c:23` `main` [UNINIT_USE] `l`: `l` may be read before initialization (declared line 10).
- `src/analyze/analyze-calendar.c:126` `verb_calendar` [DEAD_STORE] `r`: `r` assigned at line 126 but never read afterwards.
- `src/analyze/analyze-calendar.c:132` `verb_calendar` [DEAD_STORE] `n`: `n` assigned at line 132 but never read afterwards.
