# Subsystem: can

## src/include/uapi/linux/can/netlink.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-only WITH Linux-syscall-note
- Language: h
- Symbols:
  - `can_bittiming` (struct, line 32)
  - `can_bittiming_const` (struct, line 48)
  - `can_clock` (struct, line 63)
  - `can_berr_counter` (struct, line 83)
  - `can_ctrlmode` (struct, line 91)
  - `can_device_stats` (struct, line 116)
  - `can_state` (enum, line 70)
  - `_CAN_NETLINK_H` (macro, line 21) `#define _CAN_NETLINK_H`
  - `CAN_CTRLMODE_LOOPBACK` (macro, line 96) `#define CAN_CTRLMODE_LOOPBACK`
  - `CAN_CTRLMODE_LISTENONLY` (macro, line 97) `#define CAN_CTRLMODE_LISTENONLY`
  - `CAN_CTRLMODE_3_SAMPLES` (macro, line 98) `#define CAN_CTRLMODE_3_SAMPLES`
  - `CAN_CTRLMODE_ONE_SHOT` (macro, line 99) `#define CAN_CTRLMODE_ONE_SHOT`
  - `CAN_CTRLMODE_BERR_REPORTING` (macro, line 100) `#define CAN_CTRLMODE_BERR_REPORTING`
  - `CAN_CTRLMODE_FD` (macro, line 101) `#define CAN_CTRLMODE_FD`
  - `CAN_CTRLMODE_PRESUME_ACK` (macro, line 102) `#define CAN_CTRLMODE_PRESUME_ACK`
  - `CAN_CTRLMODE_FD_NON_ISO` (macro, line 103) `#define CAN_CTRLMODE_FD_NON_ISO`
  - `CAN_CTRLMODE_CC_LEN8_DLC` (macro, line 104) `#define CAN_CTRLMODE_CC_LEN8_DLC`
  - `CAN_CTRLMODE_TDC_AUTO` (macro, line 105) `#define CAN_CTRLMODE_TDC_AUTO`
  - `CAN_CTRLMODE_TDC_MANUAL` (macro, line 106) `#define CAN_CTRLMODE_TDC_MANUAL`
  - `CAN_CTRLMODE_RESTRICTED` (macro, line 107) `#define CAN_CTRLMODE_RESTRICTED`
  - `CAN_CTRLMODE_XL` (macro, line 108) `#define CAN_CTRLMODE_XL`
  - `CAN_CTRLMODE_XL_TDC_AUTO` (macro, line 109) `#define CAN_CTRLMODE_XL_TDC_AUTO`
  - `CAN_CTRLMODE_XL_TDC_MANUAL` (macro, line 110) `#define CAN_CTRLMODE_XL_TDC_MANUAL`
  - `CAN_CTRLMODE_XL_TMS` (macro, line 111) `#define CAN_CTRLMODE_XL_TMS`
  - `CAN_TERMINATION_DISABLED` (macro, line 217) `#define CAN_TERMINATION_DISABLED`
- Depends on: `src/include/uapi/linux/sched/types.h`
- Imported by: `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/network/networkd-can.c`

## src/include/uapi/linux/can/vxcan.h
- Layer: presentation
- Doc: SPDX-License-Identifier: GPL-2.0-only WITH Linux-syscall-note
- Language: h
- Symbols:
  - `_CAN_VXCAN_H` (macro, line 3) `#define _CAN_VXCAN_H`
  - `VXCAN_INFO_MAX` (macro, line 10) `#define VXCAN_INFO_MAX`
- Imported by: `src/libsystemd/sd-netlink/netlink-types-rtnl.c`, `src/network/netdev/vxcan.c`
