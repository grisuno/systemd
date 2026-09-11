# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- `src/basic/alloc-util.h` (score: 1840.80)
- `src/basic/string-util.h` (score: 1728.20)
- `src/basic/log.h` (score: 1496.50)
- `src/basic/fd-util.h` (score: 1202.30)
- `src/basic/strv.h` (score: 1195.20)
- `src/shared/shared-forward.h` (score: 894.40)
- `src/basic/errno-util.h` (score: 862.70)
- `src/shared/tests.h` (score: 748.20)
- `src/basic/path-util.h` (score: 722.40)
- `src/basic/parse-util.h` (score: 647.90)

## Hotspots (complexity + centrality)

- `src/basic/alloc-util.h` -- complexity: 0.1, centrality: 1.0, combined: 0.6
- `src/basic/string-util.h` -- complexity: 0.1, centrality: 0.9, combined: 0.6
- `src/basic/log.h` -- complexity: 0.1, centrality: 0.8, combined: 0.5
- `src/basic/strv.h` -- complexity: 0.1, centrality: 0.6, combined: 0.4
- `src/basic/fd-util.h` -- complexity: 0.1, centrality: 0.7, combined: 0.4
- `src/include/uapi/linux/input-event-codes.h` -- complexity: 1.0, centrality: 0.0, combined: 0.4
- `src/systemd/sd-bus.h` -- complexity: 0.4, centrality: 0.3, combined: 0.3
- `src/shared/shared-forward.h` -- complexity: 0.1, centrality: 0.5, combined: 0.3
- `src/shared/tests.h` -- complexity: 0.2, centrality: 0.4, combined: 0.3
- `src/repart/repart.c` -- complexity: 0.5, centrality: 0.2, combined: 0.3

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
