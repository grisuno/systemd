# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- `src/include/uapi/linux/input-event-codes.h` (score: 79.30)
- `test/test-network/systemd-networkd-tests.py` (score: 46.00)
- `src/include/uapi/linux/ethtool.h` (score: 32.70)
- `src/repart/repart.c` (score: 29.00)
- `src/systemd/sd-gpt.h` (score: 28.90)
- `src/core/unit.c` (score: 28.60)
- `src/include/uapi/linux/rtnetlink.h` (score: 26.20)
- `src/shared/tpm2-util.c` (score: 26.10)
- `src/include/uapi/linux/btrfs.h` (score: 24.00)
- `src/systemd/sd-messages.h` (score: 23.10)

## Hotspots (complexity + centrality)

- `src/nspawn/nspawn.c` -- complexity: 0.1, centrality: 1.0, combined: 0.6
- `src/repart/repart.c` -- complexity: 0.4, centrality: 0.7, combined: 0.6
- `src/core/manager.c` -- complexity: 0.2, centrality: 0.8, combined: 0.6
- `src/core/main.c` -- complexity: 0.1, centrality: 0.8, combined: 0.5
- `src/core/exec-invoke.c` -- complexity: 0.2, centrality: 0.7, combined: 0.5
- `src/core/unit.c` -- complexity: 0.4, centrality: 0.5, combined: 0.5
- `src/vmspawn/vmspawn.c` -- complexity: 0.1, centrality: 0.7, combined: 0.4
- `src/shared/dissect-image.c` -- complexity: 0.1, centrality: 0.6, combined: 0.4
- `src/include/uapi/linux/input-event-codes.h` -- complexity: 1.0, centrality: 0.0, combined: 0.4
- `src/network/networkd-link.c` -- complexity: 0.1, centrality: 0.6, combined: 0.4

## Layer Violations

- `test/integration-tests/integration-test-wrapper.py` (testing) -> `src/include/uapi/linux/sched/types.h` (presentation): testing must not import presentation
