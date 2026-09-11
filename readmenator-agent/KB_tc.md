# Subsystem: tc

## src/network/tc/cake.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `cake_init` (function, line 14) `static int cake_init(QDisc *qdisc)`
  - `cake_fill_message` (function, line 34) `static int cake_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_cake_bandwidth` (function, line 140) `int config_parse_cake_bandwidth(
                const char *unit,
                const char *fi...`
  - `config_parse_cake_overhead` (function, line 194) `int config_parse_cake_overhead(
                const char *unit,
                const char *fil...`
  - `config_parse_cake_mpu` (function, line 253) `int config_parse_cake_mpu(
                const char *unit,
                const char *filename...`
  - `config_parse_cake_tristate` (function, line 311) `int config_parse_cake_tristate(
                const char *unit,
                const char *fil...`
  - `config_parse_cake_compensation_mode` (function, line 376) `int config_parse_cake_compensation_mode(
                const char *unit,
                const ...`
  - `config_parse_cake_flow_isolation_mode` (function, line 441) `int config_parse_cake_flow_isolation_mode(
                const char *unit,
                cons...`
  - `config_parse_cake_priority_queueing_preset` (function, line 503) `int config_parse_cake_priority_queueing_preset(
                const char *unit,
               ...`
  - `config_parse_cake_fwmark` (function, line 555) `int config_parse_cake_fwmark(
                const char *unit,
                const char *filen...`
  - `config_parse_cake_rtt` (function, line 613) `int config_parse_cake_rtt(
                const char *unit,
                const char *filename...`
  - `config_parse_cake_ack_filter` (function, line 679) `int config_parse_cake_ack_filter(
                const char *unit,
                const char *f...`
  - `assert` (function, line 17) `assert(qdisc);`
  - `assert_se` (function, line 42) `assert_se(c = CAKE(qdisc));`
  - `log_syntax` (function, line 167) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 176) `TAKE_PTR(qdisc);`
  - `assert_not_reached` (function, line 354) `else assert_not_reached();`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING` (function, line 374) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING(cake_compensation_mode, CakeCompensationMode);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 677) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(cake_ack_filter, CakeAckFilter, CAKE_ACK_FILTER_YES);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/cake.h`, `src/network/tc/qdisc.h`, `src/systemd/sd-netlink.h`

## src/network/tc/cake.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `CommonApplicationsKeptEnhanced` (struct, line 48)
  - `CakeCompensationMode` (enum, line 9)
  - `CakeFlowIsolationMode` (enum, line 17)
  - `CakePriorityQueueingPreset` (enum, line 30)
  - `CakeAckFilter` (enum, line 40)
  - `meta` (type_alias, line 47) `typedef struct CommonApplicationsKeptEnhanced { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 76) `DEFINE_QDISC_CAST(CAKE, CommonApplicationsKeptEnhanced);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 79) `CONFIG_PARSER_PROTOTYPE(config_parse_cake_bandwidth);`
  - `cake_vtable` (variable, line 78) `extern const QDiscVTable cake_vtable;`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`
- Imported by: `src/network/tc/cake.c`, `src/network/tc/qdisc.c`

## src/network/tc/codel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `controlled_delay_init` (function, line 12) `static int controlled_delay_init(QDisc *qdisc)`
  - `controlled_delay_fill_message` (function, line 25) `static int controlled_delay_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_codel_u32` (function, line 76) `int config_parse_codel_u32(
                const char *unit,
                const char *filenam...`
  - `config_parse_codel_usec` (function, line 128) `int config_parse_codel_usec(
                const char *unit,
                const char *filena...`
  - `config_parse_codel_bool` (function, line 193) `int config_parse_codel_bool(
                const char *unit,
                const char *filena...`
  - `assert` (function, line 15) `assert(qdisc);`
  - `assert_se` (function, line 33) `assert_se(cd = CODEL(qdisc));`
  - `log_syntax` (function, line 102) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 168) `else assert_not_reached();`
  - `TAKE_PTR` (function, line 233) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/codel.h`, `src/systemd/sd-netlink.h`

## src/network/tc/codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `ControlledDelay` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct ControlledDelay { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 16) `DEFINE_QDISC_CAST(CODEL, ControlledDelay);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 19) `CONFIG_PARSER_PROTOTYPE(config_parse_codel_u32);`
  - `codel_vtable` (variable, line 18) `extern const QDiscVTable codel_vtable;`
- Depends on: `src/network/tc/qdisc.h`
- Imported by: `src/network/tc/codel.c`, `src/network/tc/qdisc.c`

## src/network/tc/drr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `drr_class_fill_message` (function, line 17) `static int drr_class_fill_message(Link *link, TClass *tclass, sd_netlink_message *req)`
  - `config_parse_drr_size` (function, line 44) `int config_parse_drr_size(
                const char *unit,
                const char *filename...`
  - `assert` (function, line 21) `assert(link);`
  - `assert_se` (function, line 25) `assert_se(drr = TCLASS_TO_DRR(tclass));`
  - `log_syntax` (function, line 71) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to create traffic control class, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 80) `TAKE_PTR(tclass);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/drr.h`, `src/systemd/sd-netlink.h`

## src/network/tc/drr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `DeficitRoundRobinScheduler` (struct, line 9)
  - `DeficitRoundRobinSchedulerClass` (struct, line 16)
  - `meta` (type_alias, line 8) `typedef struct DeficitRoundRobinScheduler { QDisc meta;`
  - `meta` (type_alias, line 15) `typedef struct DeficitRoundRobinSchedulerClass { TClass meta;`
  - `DEFINE_QDISC_CAST` (function, line 12) `DEFINE_QDISC_CAST(DRR, DeficitRoundRobinScheduler);`
  - `DEFINE_TCLASS_CAST` (function, line 21) `DEFINE_TCLASS_CAST(DRR, DeficitRoundRobinSchedulerClass);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 24) `CONFIG_PARSER_PROTOTYPE(config_parse_drr_size);`
  - `drr_vtable` (variable, line 14) `extern const QDiscVTable drr_vtable;`
  - `drr_tclass_vtable` (variable, line 23) `extern const TClassVTable drr_tclass_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/drr.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`

## src/network/tc/ets.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enhanced_transmission_selection_fill_message` (function, line 14) `static int enhanced_transmission_selection_fill_message(Link *link, QDisc *qdisc, sd_netlink_mess...`
  - `config_parse_ets_u8` (function, line 77) `int config_parse_ets_u8(
                const char *unit,
                const char *filename,
...`
  - `config_parse_ets_quanta` (function, line 143) `int config_parse_ets_quanta(
                const char *unit,
                const char *filena...`
  - `config_parse_ets_prio` (function, line 226) `int config_parse_ets_prio(
                const char *unit,
                const char *filename...`
  - `enhanced_transmission_selection_verify` (function, line 303) `static int enhanced_transmission_selection_verify(QDisc *qdisc)`
  - `assert` (function, line 18) `assert(link);`
  - `assert_se` (function, line 22) `assert_se(ets = ETS(qdisc));`
  - `log_syntax` (function, line 104) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 114) `else assert_not_reached();`
  - `memzero` (function, line 177) `memzero(ets->quanta, sizeof(uint32_t) * TCQ_ETS_MAX_BANDS);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/ets.h`, `src/network/tc/qdisc.h`, `src/systemd/sd-netlink.h`

## src/network/tc/ets.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EnhancedTransmissionSelection` (struct, line 9)
  - `meta` (type_alias, line 8) `typedef struct EnhancedTransmissionSelection { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 19) `DEFINE_QDISC_CAST(ETS, EnhancedTransmissionSelection);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 22) `CONFIG_PARSER_PROTOTYPE(config_parse_ets_u8);`
  - `ets_vtable` (variable, line 21) `extern const QDiscVTable ets_vtable;`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/ets.c`, `src/network/tc/qdisc.c`

## src/network/tc/fifo.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `fifo_fill_message` (function, line 12) `static int fifo_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_pfifo_size` (function, line 42) `int config_parse_pfifo_size(
                const char *unit,
                const char *filena...`
  - `config_parse_bfifo_size` (function, line 102) `int config_parse_bfifo_size(
                const char *unit,
                const char *filena...`
  - `assert` (function, line 16) `assert(link);`
  - `assert_se` (function, line 22) `case QDISC_KIND_PFIFO: assert_se(fifo = PFIFO(qdisc));`
  - `assert_not_reached` (function, line 31) `default: assert_not_reached();`
  - `log_syntax` (function, line 68) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 86) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fifo.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fifo.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FirstInFirstOut` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FirstInFirstOut { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(PFIFO, FirstInFirstOut);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 23) `CONFIG_PARSER_PROTOTYPE(config_parse_pfifo_size);`
  - `pfifo_vtable` (variable, line 18) `extern const QDiscVTable pfifo_vtable;`
  - `bfifo_vtable` (variable, line 20) `extern const QDiscVTable bfifo_vtable;`
  - `pfifo_head_drop_vtable` (variable, line 21) `extern const QDiscVTable pfifo_head_drop_vtable;`
  - `pfifo_fast_vtable` (variable, line 22) `extern const QDiscVTable pfifo_fast_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fifo.c`, `src/network/tc/qdisc.c`

## src/network/tc/fq-codel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `fair_queueing_controlled_delay_init` (function, line 13) `static int fair_queueing_controlled_delay_init(QDisc *qdisc)`
  - `fair_queueing_controlled_delay_fill_message` (function, line 27) `static int fair_queueing_controlled_delay_fill_message(Link *link, QDisc *qdisc, sd_netlink_messa...`
  - `config_parse_fq_codel_u32` (function, line 96) `int config_parse_fq_codel_u32(
                const char *unit,
                const char *file...`
  - `config_parse_fq_codel_usec` (function, line 156) `int config_parse_fq_codel_usec(
                const char *unit,
                const char *fil...`
  - `config_parse_fq_codel_bool` (function, line 221) `int config_parse_fq_codel_bool(
                const char *unit,
                const char *fil...`
  - `config_parse_fq_codel_size` (function, line 266) `int config_parse_fq_codel_size(
                const char *unit,
                const char *fil...`
  - `assert` (function, line 16) `assert(qdisc);`
  - `assert_se` (function, line 35) `assert_se(fqcd = FQ_CODEL(qdisc));`
  - `log_syntax` (function, line 123) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 134) `else assert_not_reached();`
  - `TAKE_PTR` (function, line 139) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq-codel.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq-codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueingControlledDelay` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FairQueueingControlledDelay { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 20) `DEFINE_QDISC_CAST(FQ_CODEL, FairQueueingControlledDelay);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 23) `CONFIG_PARSER_PROTOTYPE(config_parse_fq_codel_u32);`
  - `fq_codel_vtable` (variable, line 22) `extern const QDiscVTable fq_codel_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq-codel.c`, `src/network/tc/qdisc.c`

## src/network/tc/fq-pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `fq_pie_fill_message` (function, line 12) `static int fq_pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_fq_pie_packet_limit` (function, line 39) `int config_parse_fq_pie_packet_limit(
                const char *unit,
                const cha...`
  - `assert` (function, line 16) `assert(link);`
  - `assert_se` (function, line 20) `assert_se(fq_pie = FQ_PIE(qdisc));`
  - `log_syntax` (function, line 80) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to parse '%s=', ignoring assignment: %s", lvalue, rvalue);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq-pie.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq-pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FlowQueuePIE` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FlowQueuePIE { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(FQ_PIE, FlowQueuePIE);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 16) `CONFIG_PARSER_PROTOTYPE(config_parse_fq_pie_packet_limit);`
  - `fq_pie_vtable` (variable, line 15) `extern const QDiscVTable fq_pie_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq-pie.c`, `src/network/tc/qdisc.c`

## src/network/tc/fq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `fair_queueing_init` (function, line 14) `static int fair_queueing_init(QDisc *qdisc)`
  - `fair_queueing_fill_message` (function, line 27) `static int fair_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_fq_u32` (function, line 105) `int config_parse_fq_u32(
                const char *unit,
                const char *filename,
...`
  - `config_parse_fq_size` (function, line 169) `int config_parse_fq_size(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_bool` (function, line 237) `int config_parse_fq_bool(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_usec` (function, line 283) `int config_parse_fq_usec(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_max_rate` (function, line 343) `int config_parse_fq_max_rate(
                const char *unit,
                const char *filen...`
  - `assert` (function, line 17) `assert(qdisc);`
  - `assert_se` (function, line 35) `assert_se(fq = FQ(qdisc));`
  - `log_syntax` (function, line 132) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 147) `else assert_not_reached();`
  - `TAKE_PTR` (function, line 279) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueing` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FairQueueing { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 21) `DEFINE_QDISC_CAST(FQ, FairQueueing);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 24) `CONFIG_PARSER_PROTOTYPE(config_parse_fq_u32);`
  - `fq_vtable` (variable, line 23) `extern const QDiscVTable fq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq.c`, `src/network/tc/qdisc.c`

## src/network/tc/gred.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `generic_random_early_detection_init` (function, line 12) `static int generic_random_early_detection_init(QDisc *qdisc)`
  - `generic_random_early_detection_fill_message` (function, line 24) `static int generic_random_early_detection_fill_message(Link *link, QDisc *qdisc, sd_netlink_messa...`
  - `generic_random_early_detection_verify` (function, line 55) `static int generic_random_early_detection_verify(QDisc *qdisc)`
  - `config_parse_gred_u32` (function, line 67) `int config_parse_gred_u32(
                const char *unit,
                const char *filename...`
  - `config_parse_gred_bool` (function, line 134) `int config_parse_gred_bool(
                const char *unit,
                const char *filenam...`
  - `assert` (function, line 15) `assert(qdisc);`
  - `assert_se` (function, line 32) `assert_se(gred = GRED(qdisc));`
  - `log_syntax` (function, line 95) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 106) `else assert_not_reached();`
  - `TAKE_PTR` (function, line 111) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/gred.h`, `src/systemd/sd-netlink.h`

## src/network/tc/gred.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `GenericRandomEarlyDetection` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct GenericRandomEarlyDetection { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 15) `DEFINE_QDISC_CAST(GRED, GenericRandomEarlyDetection);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 18) `CONFIG_PARSER_PROTOTYPE(config_parse_gred_u32);`
  - `gred_vtable` (variable, line 17) `extern const QDiscVTable gred_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/gred.c`, `src/network/tc/qdisc.c`

## src/network/tc/hhf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `heavy_hitter_filter_fill_message` (function, line 12) `static int heavy_hitter_filter_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_hhf_packet_limit` (function, line 39) `int config_parse_hhf_packet_limit(
                const char *unit,
                const char *...`
  - `assert` (function, line 16) `assert(link);`
  - `assert_se` (function, line 20) `assert_se(hhf = HHF(qdisc));`
  - `log_syntax` (function, line 65) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 74) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/hhf.h`, `src/systemd/sd-netlink.h`

## src/network/tc/hhf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `HeavyHitterFilter` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct HeavyHitterFilter { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(HHF, HeavyHitterFilter);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 16) `CONFIG_PARSER_PROTOTYPE(config_parse_hhf_packet_limit);`
  - `hhf_vtable` (variable, line 15) `extern const QDiscVTable hhf_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/hhf.c`, `src/network/tc/qdisc.c`

## src/network/tc/htb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hierarchy_token_bucket_fill_message` (function, line 17) `static int hierarchy_token_bucket_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_htb_default_class` (function, line 47) `int config_parse_htb_default_class(
                const char *unit,
                const char ...`
  - `config_parse_htb_u32` (function, line 99) `int config_parse_htb_u32(
                const char *unit,
                const char *filename,...`
  - `hierarchy_token_bucket_init` (function, line 151) `static int hierarchy_token_bucket_init(QDisc *qdisc)`
  - `hierarchy_token_bucket_class_fill_message` (function, line 170) `static int hierarchy_token_bucket_class_fill_message(Link *link, TClass *tclass, sd_netlink_messa...`
  - `config_parse_htb_class_u32` (function, line 241) `int config_parse_htb_class_u32(
                const char *unit,
                const char *fil...`
  - `config_parse_htb_class_size` (function, line 294) `int config_parse_htb_class_size(
                const char *unit,
                const char *fi...`
  - `config_parse_htb_class_rate` (function, line 377) `int config_parse_htb_class_rate(
                const char *unit,
                const char *fi...`
  - `hierarchy_token_bucket_class_init` (function, line 437) `static int hierarchy_token_bucket_class_init(TClass *tclass)`
  - `hierarchy_token_bucket_class_verify` (function, line 449) `static int hierarchy_token_bucket_class_verify(TClass *tclass)`
  - `assert` (function, line 21) `assert(link);`
  - `assert_se` (function, line 25) `assert_se(htb = HTB(qdisc));`
  - `log_syntax` (function, line 73) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 82) `TAKE_PTR(qdisc);`
  - `assert_not_reached` (function, line 339) `else assert_not_reached();`
  - `HTB_DEFAULT_RATE_TO_QUANTUM` (macro, line 14) `#define HTB_DEFAULT_RATE_TO_QUANTUM`
  - `HTB_DEFAULT_MTU` (macro, line 16) `#define HTB_DEFAULT_MTU`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/tc/htb.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc-util.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`

## src/network/tc/htb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HierarchyTokenBucket` (struct, line 8)
  - `HierarchyTokenBucketClass` (struct, line 21)
  - `meta` (type_alias, line 7) `typedef struct HierarchyTokenBucket { QDisc meta;`
  - `meta` (type_alias, line 20) `typedef struct HierarchyTokenBucketClass { TClass meta;`
  - `DEFINE_QDISC_CAST` (function, line 14) `DEFINE_QDISC_CAST(HTB, HierarchyTokenBucket);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 17) `CONFIG_PARSER_PROTOTYPE(config_parse_htb_default_class);`
  - `DEFINE_TCLASS_CAST` (function, line 33) `DEFINE_TCLASS_CAST(HTB, HierarchyTokenBucketClass);`
  - `htb_vtable` (variable, line 16) `extern const QDiscVTable htb_vtable;`
  - `htb_tclass_vtable` (variable, line 35) `extern const TClassVTable htb_tclass_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/htb.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`

## src/network/tc/mq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Depends on: `src/network/tc/mq.h`, `src/shared/shared-forward.h`

## src/network/tc/mq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ClassfulMultiQueueing` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct ClassfulMultiQueueing { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 10) `DEFINE_QDISC_CAST(MQ, ClassfulMultiQueueing);`
  - `mq_vtable` (variable, line 12) `extern const QDiscVTable mq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/mq.c`, `src/network/tc/qdisc.c`

## src/network/tc/multiq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `multi_queueing_fill_message` (function, line 8) `static int multi_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `assert` (function, line 11) `assert(req);`
  - `sd_netlink_message_append_data` (function, line 16) `return sd_netlink_message_append_data(req, TCA_OPTIONS, &opt, sizeof(opt));`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/multiq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/multiq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BandMultiQueueing` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct BandMultiQueueing { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 10) `DEFINE_QDISC_CAST(MULTIQ, BandMultiQueueing);`
  - `multiq_vtable` (variable, line 12) `extern const QDiscVTable multiq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/multiq.c`, `src/network/tc/qdisc.c`

## src/network/tc/netem.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `network_emulator_fill_message` (function, line 15) `static int network_emulator_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_netem_delay` (function, line 50) `int config_parse_netem_delay(
                const char *unit,
                const char *filen...`
  - `config_parse_netem_rate` (function, line 111) `int config_parse_netem_rate(
                const char *unit,
                const char *filena...`
  - `config_parse_netem_packet_limit` (function, line 171) `int config_parse_netem_packet_limit(
                const char *unit,
                const char...`
  - `assert` (function, line 19) `assert(link);`
  - `assert_se` (function, line 23) `assert_se(ne = NETEM(qdisc));`
  - `log_syntax` (function, line 77) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 89) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/tc/netem.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc-util.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`

## src/network/tc/netem.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `NetworkEmulator` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct NetworkEmulator { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 18) `DEFINE_QDISC_CAST(NETEM, NetworkEmulator);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 21) `CONFIG_PARSER_PROTOTYPE(config_parse_netem_delay);`
  - `netem_vtable` (variable, line 20) `extern const QDiscVTable netem_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/netem.c`, `src/network/tc/qdisc.c`

## src/network/tc/pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `pie_fill_message` (function, line 12) `static int pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_pie_packet_limit` (function, line 39) `int config_parse_pie_packet_limit(
                const char *unit,
                const char *...`
  - `assert` (function, line 16) `assert(link);`
  - `assert_se` (function, line 20) `assert_se(pie = PIE(qdisc));`
  - `log_syntax` (function, line 65) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 74) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/pie.h`, `src/systemd/sd-netlink.h`

## src/network/tc/pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `ProportionalIntegralControllerEnhanced` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct ProportionalIntegralControllerEnhanced { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(PIE, ProportionalIntegralControllerEnhanced);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 16) `CONFIG_PARSER_PROTOTYPE(config_parse_pie_packet_limit);`
  - `pie_vtable` (variable, line 15) `extern const QDiscVTable pie_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/pie.c`, `src/network/tc/qdisc.c`

## src/network/tc/qdisc.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `qdisc_detach_impl` (function, line 67) `static QDisc* qdisc_detach_impl(QDisc *qdisc)`
  - `qdisc_detach` (function, line 89) `static void qdisc_detach(QDisc *qdisc)`
  - `qdisc_new` (function, line 113) `static int qdisc_new(QDiscKind kind, QDisc **ret)`
  - `qdisc_new_static` (function, line 149) `int qdisc_new_static(QDiscKind kind, Network *network, const char *filename, unsigned section_lin...`
  - `qdisc_free` (function, line 201) `static QDisc* qdisc_free(QDisc *qdisc)`
  - `qdisc_get_tca_kind` (function, line 215) `static const char *qdisc_get_tca_kind(const QDisc *qdisc)`
  - `qdisc_hash_func` (function, line 222) `static void qdisc_hash_func(const QDisc *qdisc, struct siphash *state)`
  - `qdisc_compare_func` (function, line 231) `static int qdisc_compare_func(const QDisc *a, const QDisc *b)`
  - `qdisc_get` (function, line 248) `static int qdisc_get(Link *link, const QDisc *in, QDisc **ret)`
  - `qdisc_get_request` (function, line 263) `static int qdisc_get_request(Link *link, const QDisc *qdisc, Request **ret)`
  - `qdisc_attach` (function, line 287) `static int qdisc_attach(Link *link, QDisc *qdisc)`
  - `qdisc_dup` (function, line 306) `static int qdisc_dup(const QDisc *src, QDisc **ret)`
  - `log_qdisc_debug` (function, line 336) `static void log_qdisc_debug(QDisc *qdisc, Link *link, const char *str)`
  - `link_find_qdisc` (function, line 354) `int link_find_qdisc(Link *link, uint32_t handle, const char *kind, QDisc **ret)`
  - `SET_FOREACH` (function, line 359) `SET_FOREACH(qdisc, link->qdiscs)`
  - `qdisc_mark_recursive` (function, line 377) `void qdisc_mark_recursive(QDisc *qdisc)`
  - `SET_FOREACH` (function, line 390) `SET_FOREACH(tclass, qdisc->link->tclasses)`
  - `link_qdisc_drop_marked` (function, line 397) `void link_qdisc_drop_marked(Link *link)`
  - `SET_FOREACH` (function, line 402) `SET_FOREACH(qdisc, link->qdiscs)`
  - `qdisc_drop` (function, line 421) `static void qdisc_drop(QDisc *qdisc)`
  - `qdisc_handler` (function, line 432) `static int qdisc_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, QDisc...`
  - `qdisc_configure` (function, line 454) `static int qdisc_configure(QDisc *qdisc, Link *link, Request *req)`
  - `qdisc_is_ready_to_configure` (function, line 485) `static bool qdisc_is_ready_to_configure(QDisc *qdisc, Link *link)`
  - `qdisc_process_request` (function, line 511) `static int qdisc_process_request(Request *req, Link *link, QDisc *qdisc)`
  - `link_request_qdisc` (function, line 533) `int link_request_qdisc(Link *link, const QDisc *qdisc)`
  - `manager_rtnl_process_qdisc` (function, line 574) `int manager_rtnl_process_qdisc(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `qdisc_section_verify` (function, line 689) `static int qdisc_section_verify(QDisc *qdisc, bool *has_root, bool *has_clsact)`
  - `network_drop_invalid_qdisc` (function, line 724) `void network_drop_invalid_qdisc(Network *network)`
  - `config_parse_qdisc_parent` (function, line 735) `int config_parse_qdisc_parent(
                const char *unit,
                const char *file...`
  - `config_parse_qdisc_handle` (function, line 794) `int config_parse_qdisc_handle(
                const char *unit,
                const char *file...`
  - `assert` (function, line 69) `assert(qdisc);`
  - `hashmap_remove` (function, line 74) `hashmap_remove(qdisc->network->qdiscs_by_section, qdisc->section);`
  - `set_remove` (function, line 81) `set_remove(qdisc->link->qdiscs, qdisc);`
  - `qdisc_unref` (function, line 92) `qdisc_unref(qdisc_detach_impl(qdisc));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 98) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( qdisc_hash_ops, QDisc, qdisc_hash_func, qdisc_compare_func, qdisc_detach);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 105) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( qdisc_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, QDisc, qdisc_detach);`
  - `config_section_free` (function, line 207) `config_section_free(qdisc->section);`
  - `free` (function, line 209) `free(qdisc->tca_kind);`
  - `mfree` (function, line 211) `return mfree(qdisc);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 213) `DEFINE_TRIVIAL_REF_UNREF_FUNC(QDisc, qdisc, qdisc_free);`
  - `siphash24_compress_typesafe` (function, line 226) `siphash24_compress_typesafe(qdisc->handle, state);`
  - `siphash24_compress_string` (function, line 229) `siphash24_compress_string(qdisc_get_tca_kind(qdisc), state);`
  - `strcmp_ptr` (function, line 245) `return strcmp_ptr(qdisc_get_tca_kind(a), qdisc_get_tca_kind(b));`
  - `qdisc_ref` (function, line 303) `qdisc_ref(qdisc);`
  - `log_link_debug` (function, line 347) `log_link_debug(link, "%s %s QDisc (%s): handle=%"PRIx32":%"PRIx32", parent=%"PRIx32":%"PRIx32", kind=%s", str, strna(network_config_source_to_string(qdisc->source)), strna(state), TC_H_MAJ(qdisc->hand`
  - `qdisc_mark` (function, line 386) `qdisc_mark(qdisc);`
  - `tclass_mark_recursive` (function, line 393) `tclass_mark_recursive(tclass);`
  - `qdisc_unmark` (function, line 408) `qdisc_unmark(qdisc);`
  - `qdisc_enter_removed` (function, line 410) `qdisc_enter_removed(qdisc);`
  - `link_tclass_drop_marked` (function, line 429) `link_tclass_drop_marked(qdisc->link);`
  - `log_link_message_error_errno` (function, line 441) `log_link_message_error_errno(link, m, r, "Could not set QDisc");`
  - `link_enter_failed` (function, line 442) `link_enter_failed(link);`
  - `link_check_ready` (function, line 449) `link_check_ready(link);`
  - `request_call_netlink_async` (function, line 482) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `qdisc_enter_configuring` (function, line 526) `qdisc_enter_configuring(qdisc);`
  - `qdisc_enter_requesting` (function, line 566) `qdisc_enter_requesting(tmp);`
  - `TAKE_PTR` (function, line 570) `TAKE_PTR(tmp);`
  - `log_warning_errno` (function, line 597) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 600) `log_warning("rtnl: received unexpected message type %u when processing QDisc, ignoring.", type);`
  - `log_link_warning_errno` (function, line 625) `log_link_warning_errno(link, r, "rtnl: received QDisc message without handle, ignoring: %m");`
  - `qdisc_enter_configured` (function, line 672) `qdisc_enter_configured(qdisc);`
  - `HASHMAP_FOREACH` (function, line 730) `HASHMAP_FOREACH(qdisc, network->qdiscs_by_section) if (qdisc_section_verify(qdisc, &has_root, &has_clsact) < 0) qdisc_detach(qdisc);`
  - `log_syntax` (function, line 760) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/tc/cake.h`, `src/network/tc/codel.h`, `src/network/tc/drr.h`, `src/network/tc/ets.h`, `src/network/tc/fifo.h`, `src/network/tc/fq-codel.h`, `src/network/tc/fq-pie.h`, `src/network/tc/fq.h`, `src/network/tc/gred.h`, `src/network/tc/hhf.h`, `src/network/tc/htb.h`, `src/network/tc/mq.h`, `src/network/tc/multiq.h`, `src/network/tc/netem.h`, `src/network/tc/pie.h`, `src/network/tc/qdisc.h`, `src/network/tc/qfq.h`, `src/network/tc/sfb.h`, `src/network/tc/sfq.h`, `src/network/tc/tbf.h`, `src/network/tc/tc-util.h`, `src/network/tc/teql.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/tc/qdisc.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `QDisc` (struct, line 36)
  - `QDiscVTable` (struct, line 52)
  - `QDiscKind` (enum, line 8)
  - `object_size` (type_alias, line 51) `typedef struct QDiscVTable { size_t object_size;`
  - `UPPERCASE` (function, line 68) `static inline MixedCase* UPPERCASE(QDisc *q)`
  - `int` (function, line 56) `int (*init)(QDisc *qdisc);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 74) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(QDisc, qdisc);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 76) `DECLARE_TRIVIAL_REF_UNREF_FUNC(QDisc, qdisc);`
  - `qdisc_new_static` (function, line 78) `int qdisc_new_static(QDiscKind kind, Network *network, const char *filename, unsigned section_line, QDisc **ret);`
  - `qdisc_mark_recursive` (function, line 79) `void qdisc_mark_recursive(QDisc *qdisc);`
  - `link_qdisc_drop_marked` (function, line 81) `void link_qdisc_drop_marked(Link *link);`
  - `link_find_qdisc` (function, line 82) `int link_find_qdisc(Link *link, uint32_t handle, const char *kind, QDisc **ret);`
  - `link_request_qdisc` (function, line 84) `int link_request_qdisc(Link *link, const QDisc *qdisc);`
  - `network_drop_invalid_qdisc` (function, line 86) `void network_drop_invalid_qdisc(Network *network);`
  - `manager_rtnl_process_qdisc` (function, line 88) `int manager_rtnl_process_qdisc(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 90) `DEFINE_SECTION_CLEANUP_FUNCTIONS(QDisc, qdisc_unref);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 92) `CONFIG_PARSER_PROTOTYPE(config_parse_qdisc_parent);`
  - `qdisc_vtable` (variable, line 61) `extern const QDiscVTable * const qdisc_vtable[_QDISC_KIND_MAX];`
  - `QDISC_VTABLE` (macro, line 63) `#define QDISC_VTABLE(q)`
  - `DEFINE_QDISC_CAST` (macro, line 67) `#define DEFINE_QDISC_CAST(UPPERCASE, MixedCase)`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/network/tc/cake.c`, `src/network/tc/cake.h`, `src/network/tc/codel.h`, `src/network/tc/drr.h`, `src/network/tc/ets.c`, `src/network/tc/ets.h`, `src/network/tc/fifo.h`, `src/network/tc/fq-codel.h`, `src/network/tc/fq-pie.h`, `src/network/tc/fq.h`, `src/network/tc/gred.h`, `src/network/tc/hhf.h`, `src/network/tc/htb.c`, `src/network/tc/htb.h`, `src/network/tc/mq.h`, `src/network/tc/multiq.h`, `src/network/tc/netem.c`, `src/network/tc/netem.h`, `src/network/tc/pie.h`, `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/qfq.h`, `src/network/tc/sfb.c`, `src/network/tc/sfb.h`, `src/network/tc/sfq.c`, `src/network/tc/sfq.h`, `src/network/tc/tbf.h`, `src/network/tc/tc.c`, `src/network/tc/teql.h`

## src/network/tc/qfq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `quick_fair_queueing_class_fill_message` (function, line 21) `static int quick_fair_queueing_class_fill_message(Link *link, TClass *tclass, sd_netlink_message ...`
  - `config_parse_qfq_weight` (function, line 54) `int config_parse_qfq_weight(
                const char *unit,
                const char *filena...`
  - `config_parse_qfq_max_packet` (function, line 114) `int config_parse_qfq_max_packet(
                const char *unit,
                const char *fi...`
  - `assert` (function, line 25) `assert(link);`
  - `assert_se` (function, line 29) `assert_se(qfq = TCLASS_TO_QFQ(tclass));`
  - `log_syntax` (function, line 81) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to create traffic control class, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 90) `TAKE_PTR(tclass);`
  - `QFQ_MAX_WEIGHT` (macro, line 12) `#define QFQ_MAX_WEIGHT`
  - `QFQ_MIN_MAX_PACKET` (macro, line 14) `#define QFQ_MIN_MAX_PACKET`
  - `QFQ_MAX_MAX_PACKET` (macro, line 15) `#define QFQ_MAX_MAX_PACKET`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/network/tc/qfq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/qfq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `QuickFairQueueing` (struct, line 9)
  - `QuickFairQueueingClass` (struct, line 16)
  - `meta` (type_alias, line 8) `typedef struct QuickFairQueueing { QDisc meta;`
  - `meta` (type_alias, line 15) `typedef struct QuickFairQueueingClass { TClass meta;`
  - `DEFINE_QDISC_CAST` (function, line 12) `DEFINE_QDISC_CAST(QFQ, QuickFairQueueing);`
  - `DEFINE_TCLASS_CAST` (function, line 22) `DEFINE_TCLASS_CAST(QFQ, QuickFairQueueingClass);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 25) `CONFIG_PARSER_PROTOTYPE(config_parse_qfq_weight);`
  - `qfq_vtable` (variable, line 14) `extern const QDiscVTable qfq_vtable;`
  - `qfq_tclass_vtable` (variable, line 24) `extern const TClassVTable qfq_tclass_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/tclass.c`

## src/network/tc/sfb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fair_blue_fill_message` (function, line 12) `static int stochastic_fair_blue_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_sfb_u32` (function, line 49) `int config_parse_sfb_u32(
                const char *unit,
                const char *filename,...`
  - `assert` (function, line 16) `assert(link);`
  - `assert_se` (function, line 20) `assert_se(sfb = SFB(qdisc));`
  - `log_syntax` (function, line 75) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 84) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/network/tc/sfb.h`, `src/systemd/sd-netlink.h`

## src/network/tc/sfb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairBlue` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct StochasticFairBlue { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(SFB, StochasticFairBlue);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 16) `CONFIG_PARSER_PROTOTYPE(config_parse_sfb_u32);`
  - `sfb_vtable` (variable, line 15) `extern const QDiscVTable sfb_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/sfb.c`

## src/network/tc/sfq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fairness_queueing_fill_message` (function, line 11) `static int stochastic_fairness_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message...`
  - `config_parse_sfq_perturb_period` (function, line 32) `int config_parse_sfq_perturb_period(
                const char *unit,
                const char...`
  - `assert` (function, line 15) `assert(link);`
  - `assert_se` (function, line 19) `assert_se(sfq = SFQ(qdisc));`
  - `log_syntax` (function, line 58) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 67) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/network/tc/sfq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/sfq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairnessQueueing` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct StochasticFairnessQueueing { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 13) `DEFINE_QDISC_CAST(SFQ, StochasticFairnessQueueing);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 16) `CONFIG_PARSER_PROTOTYPE(config_parse_sfq_perturb_period);`
  - `sfq_vtable` (variable, line 15) `extern const QDiscVTable sfq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/sfq.c`

## src/network/tc/tbf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `token_bucket_filter_fill_message` (function, line 15) `static int token_bucket_filter_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_tbf_size` (function, line 110) `int config_parse_tbf_size(
                const char *unit,
                const char *filename...`
  - `config_parse_tbf_rate` (function, line 183) `int config_parse_tbf_rate(
                const char *unit,
                const char *filename...`
  - `config_parse_tbf_latency` (function, line 244) `int config_parse_tbf_latency(
                const char *unit,
                const char *filen...`
  - `token_bucket_filter_verify` (function, line 299) `static int token_bucket_filter_verify(QDisc *qdisc)`
  - `assert` (function, line 20) `assert(link);`
  - `assert_se` (function, line 24) `assert_se(tbf = TBF(qdisc));`
  - `log_syntax` (function, line 137) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `assert_not_reached` (function, line 153) `else assert_not_reached();`
  - `TAKE_PTR` (function, line 155) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/tc/tbf.h`, `src/network/tc/tc-util.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`

## src/network/tc/tbf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `TokenBucketFilter` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct TokenBucketFilter { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 19) `DEFINE_QDISC_CAST(TBF, TokenBucketFilter);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 22) `CONFIG_PARSER_PROTOTYPE(config_parse_tbf_latency);`
  - `tbf_vtable` (variable, line 21) `extern const QDiscVTable tbf_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`

## src/network/tc/tc-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `tc_init` (function, line 13) `int tc_init(double *ret_ticks_in_usec, uint32_t *ret_hz)`
  - `tc_time_to_tick` (function, line 43) `int tc_time_to_tick(usec_t t, uint32_t *ret)`
  - `parse_tc_percent` (function, line 62) `int parse_tc_percent(const char *s, uint32_t *ret_fraction)`
  - `tc_transmit_time` (function, line 76) `int tc_transmit_time(uint64_t rate, uint32_t size, uint32_t *ret)`
  - `tc_fill_ratespec_and_table` (function, line 80) `int tc_fill_ratespec_and_table(struct tc_ratespec *rate, uint32_t *rtab, uint32_t mtu)`
  - `parse_handle` (function, line 107) `int parse_handle(const char *t, uint32_t *ret)`
  - `assert` (function, line 48) `assert(ret);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/network/tc/tc-util.h`

## src/network/tc/tc-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `tc_init` (function, line 8) `int tc_init(double *ret_ticks_in_usec, uint32_t *ret_hz);`
  - `tc_time_to_tick` (function, line 10) `int tc_time_to_tick(usec_t t, uint32_t *ret);`
  - `parse_tc_percent` (function, line 11) `int parse_tc_percent(const char *s, uint32_t *ret_fraction);`
  - `tc_transmit_time` (function, line 12) `int tc_transmit_time(uint64_t rate, uint32_t size, uint32_t *ret);`
  - `tc_fill_ratespec_and_table` (function, line 13) `int tc_fill_ratespec_and_table(struct tc_ratespec *rate, uint32_t *rtab, uint32_t mtu);`
  - `parse_handle` (function, line 14) `int parse_handle(const char *t, uint32_t *ret);`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/htb.c`, `src/network/tc/netem.c`, `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`, `src/network/tc/tc-util.c`, `src/network/tc/tclass.c`

## src/network/tc/tc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_request_traffic_control` (function, line 9) `int link_request_traffic_control(Link *link)`
  - `HASHMAP_FOREACH` (function, line 19) `HASHMAP_FOREACH(qdisc, link->network->qdiscs_by_section)`
  - `HASHMAP_FOREACH` (function, line 25) `HASHMAP_FOREACH(tclass, link->network->tclasses_by_section)`
  - `assert` (function, line 14) `assert(link);`
  - `link_check_ready` (function, line 34) `link_check_ready(link);`
  - `log_link_debug` (function, line 36) `log_link_debug(link, "Setting traffic control");`
  - `link_set_state` (function, line 37) `link_set_state(link, LINK_STATE_CONFIGURING);`
- Depends on: `src/basic/hashmap.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc.h`, `src/network/tc/tclass.h`

## src/network/tc/tc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_request_traffic_control` (function, line 5) `int link_request_traffic_control(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/tc/tc.c`

## src/network/tc/tclass.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `tclass_detach_impl` (function, line 29) `static TClass* tclass_detach_impl(TClass *tclass)`
  - `tclass_detach` (function, line 51) `static void tclass_detach(TClass *tclass)`
  - `tclass_new` (function, line 75) `static int tclass_new(TClassKind kind, TClass **ret)`
  - `tclass_new_static` (function, line 111) `int tclass_new_static(TClassKind kind, Network *network, const char *filename, unsigned section_l...`
  - `tclass_free` (function, line 151) `static TClass* tclass_free(TClass *tclass)`
  - `tclass_get_tca_kind` (function, line 165) `static const char *tclass_get_tca_kind(const TClass *tclass)`
  - `tclass_hash_func` (function, line 172) `static void tclass_hash_func(const TClass *tclass, struct siphash *state)`
  - `tclass_compare_func` (function, line 181) `static int tclass_compare_func(const TClass *a, const TClass *b)`
  - `tclass_get` (function, line 198) `static int tclass_get(Link *link, const TClass *in, TClass **ret)`
  - `tclass_get_request` (function, line 213) `static int tclass_get_request(Link *link, const TClass *tclass, Request **ret)`
  - `tclass_attach` (function, line 237) `static int tclass_attach(Link *link, TClass *tclass)`
  - `tclass_dup` (function, line 256) `static int tclass_dup(const TClass *src, TClass **ret)`
  - `link_find_tclass` (function, line 286) `int link_find_tclass(Link *link, uint32_t classid, TClass **ret)`
  - `SET_FOREACH` (function, line 291) `SET_FOREACH(tclass, link->tclasses)`
  - `log_tclass_debug` (function, line 306) `static void log_tclass_debug(TClass *tclass, Link *link, const char *str)`
  - `tclass_mark_recursive` (function, line 324) `void tclass_mark_recursive(TClass *tclass)`
  - `SET_FOREACH` (function, line 337) `SET_FOREACH(qdisc, tclass->link->qdiscs)`
  - `link_tclass_drop_marked` (function, line 344) `void link_tclass_drop_marked(Link *link)`
  - `SET_FOREACH` (function, line 349) `SET_FOREACH(tclass, link->tclasses)`
  - `tclass_drop` (function, line 368) `static void tclass_drop(TClass *tclass)`
  - `tclass_handler` (function, line 378) `static int tclass_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, TCla...`
  - `tclass_configure` (function, line 400) `static int tclass_configure(TClass *tclass, Link *link, Request *req)`
  - `tclass_is_ready_to_configure` (function, line 431) `static bool tclass_is_ready_to_configure(TClass *tclass, Link *link)`
  - `tclass_process_request` (function, line 441) `static int tclass_process_request(Request *req, Link *link, TClass *tclass)`
  - `link_request_tclass` (function, line 463) `int link_request_tclass(Link *link, const TClass *tclass)`
  - `manager_rtnl_process_tclass` (function, line 504) `int manager_rtnl_process_tclass(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `link_enumerate_tclass` (function, line 610) `int link_enumerate_tclass(Link *link, uint32_t parent)`
  - `tclass_section_verify` (function, line 625) `static int tclass_section_verify(TClass *tclass)`
  - `network_drop_invalid_tclass` (function, line 642) `void network_drop_invalid_tclass(Network *network)`
  - `config_parse_tclass_parent` (function, line 652) `int config_parse_tclass_parent(
                const char *unit,
                const char *fil...`
  - `config_parse_tclass_classid` (function, line 698) `int config_parse_tclass_classid(
                const char *unit,
                const char *fi...`
  - `assert` (function, line 31) `assert(tclass);`
  - `hashmap_remove` (function, line 36) `hashmap_remove(tclass->network->tclasses_by_section, tclass->section);`
  - `set_remove` (function, line 43) `set_remove(tclass->link->tclasses, tclass);`
  - `tclass_unref` (function, line 54) `tclass_unref(tclass_detach_impl(tclass));`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR` (function, line 60) `DEFINE_PRIVATE_HASH_OPS_WITH_KEY_DESTRUCTOR( tclass_hash_ops, TClass, tclass_hash_func, tclass_compare_func, tclass_detach);`
  - `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR` (function, line 67) `DEFINE_PRIVATE_HASH_OPS_WITH_VALUE_DESTRUCTOR( tclass_section_hash_ops, ConfigSection, config_section_hash_func, config_section_compare_func, TClass, tclass_detach);`
  - `config_section_free` (function, line 157) `config_section_free(tclass->section);`
  - `free` (function, line 159) `free(tclass->tca_kind);`
  - `mfree` (function, line 161) `return mfree(tclass);`
  - `DEFINE_TRIVIAL_REF_UNREF_FUNC` (function, line 163) `DEFINE_TRIVIAL_REF_UNREF_FUNC(TClass, tclass, tclass_free);`
  - `siphash24_compress_typesafe` (function, line 176) `siphash24_compress_typesafe(tclass->classid, state);`
  - `siphash24_compress_string` (function, line 179) `siphash24_compress_string(tclass_get_tca_kind(tclass), state);`
  - `strcmp_ptr` (function, line 195) `return strcmp_ptr(tclass_get_tca_kind(a), tclass_get_tca_kind(b));`
  - `tclass_ref` (function, line 253) `tclass_ref(tclass);`
  - `log_link_debug` (function, line 317) `log_link_debug(link, "%s %s TClass (%s): classid=%"PRIx32":%"PRIx32", parent=%"PRIx32":%"PRIx32", kind=%s", str, strna(network_config_source_to_string(tclass->source)), strna(state), TC_H_MAJ(tclass->`
  - `tclass_mark` (function, line 333) `tclass_mark(tclass);`
  - `qdisc_mark_recursive` (function, line 340) `qdisc_mark_recursive(qdisc);`
  - `tclass_unmark` (function, line 355) `tclass_unmark(tclass);`
  - `tclass_enter_removed` (function, line 357) `tclass_enter_removed(tclass);`
  - `link_qdisc_drop_marked` (function, line 375) `link_qdisc_drop_marked(tclass->link);`
  - `log_link_message_error_errno` (function, line 387) `log_link_message_error_errno(link, m, r, "Could not set TClass");`
  - `link_enter_failed` (function, line 388) `link_enter_failed(link);`
  - `link_check_ready` (function, line 395) `link_check_ready(link);`
  - `request_call_netlink_async` (function, line 428) `return request_call_netlink_async(link->manager->rtnl, m, req);`
  - `tclass_enter_configuring` (function, line 456) `tclass_enter_configuring(tclass);`
  - `tclass_enter_requesting` (function, line 496) `tclass_enter_requesting(tmp);`
  - `TAKE_PTR` (function, line 500) `TAKE_PTR(tmp);`
  - `log_warning_errno` (function, line 527) `log_warning_errno(r, "rtnl: could not get message type, ignoring: %m");`
  - `log_warning` (function, line 530) `log_warning("rtnl: received unexpected message type %u when processing TClass, ignoring.", type);`
  - `log_link_warning_errno` (function, line 555) `log_link_warning_errno(link, r, "rtnl: received TClass message without handle, ignoring: %m");`
  - `tclass_enter_configured` (function, line 602) `tclass_enter_configured(tclass);`
  - `manager_enumerate_internal` (function, line 622) `return manager_enumerate_internal(link->manager, link->manager->rtnl, req, manager_rtnl_process_tclass);`
  - `HASHMAP_FOREACH` (function, line 647) `HASHMAP_FOREACH(tclass, network->tclasses_by_section) if (tclass_section_verify(tclass) < 0) tclass_detach(tclass);`
  - `log_syntax` (function, line 677) `log_syntax(unit, LOG_WARNING, filename, line, r, "Failed to create traffic control class, ignoring assignment: %m");`
- Depends on: `src/basic/alloc-util.h`, `src/basic/ordered-set.h`, `src/basic/set.h`, `src/basic/siphash24.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/networkd-manager.h`, `src/network/networkd-network.h`, `src/network/networkd-queue.h`, `src/network/tc/drr.h`, `src/network/tc/htb.h`, `src/network/tc/qfq.h`, `src/network/tc/tc-util.h`, `src/network/tc/tclass.h`, `src/shared/conf-parser.h`, `src/systemd/sd-netlink.h`

## src/network/tc/tclass.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `TClass` (struct, line 16)
  - `TClassVTable` (struct, line 32)
  - `TClassKind` (enum, line 8)
  - `object_size` (type_alias, line 31) `typedef struct TClassVTable { size_t object_size;`
  - `int` (function, line 36) `int (*init)(TClass *tclass);`
  - `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS` (function, line 53) `DEFINE_NETWORK_CONFIG_STATE_FUNCTIONS(TClass, tclass);`
  - `DECLARE_TRIVIAL_REF_UNREF_FUNC` (function, line 55) `DECLARE_TRIVIAL_REF_UNREF_FUNC(TClass, tclass);`
  - `tclass_new_static` (function, line 57) `int tclass_new_static(TClassKind kind, Network *network, const char *filename, unsigned section_line, TClass **ret);`
  - `tclass_mark_recursive` (function, line 58) `void tclass_mark_recursive(TClass *tclass);`
  - `link_tclass_drop_marked` (function, line 60) `void link_tclass_drop_marked(Link *link);`
  - `link_find_tclass` (function, line 61) `int link_find_tclass(Link *link, uint32_t classid, TClass **ret);`
  - `link_request_tclass` (function, line 63) `int link_request_tclass(Link *link, const TClass *tclass);`
  - `network_drop_invalid_tclass` (function, line 65) `void network_drop_invalid_tclass(Network *network);`
  - `manager_rtnl_process_tclass` (function, line 67) `int manager_rtnl_process_tclass(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `link_enumerate_tclass` (function, line 69) `int link_enumerate_tclass(Link *link, uint32_t parent);`
  - `DEFINE_SECTION_CLEANUP_FUNCTIONS` (function, line 70) `DEFINE_SECTION_CLEANUP_FUNCTIONS(TClass, tclass_unref);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 72) `CONFIG_PARSER_PROTOTYPE(config_parse_tclass_parent);`
  - `tclass_vtable` (variable, line 40) `extern const TClassVTable * const tclass_vtable[_TCLASS_KIND_MAX];`
  - `TCLASS_VTABLE` (macro, line 42) `#define TCLASS_VTABLE(t)`
  - `DEFINE_TCLASS_CAST` (macro, line 46) `#define DEFINE_TCLASS_CAST(UPPERCASE, MixedCase)`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/network/tc/drr.h`, `src/network/tc/htb.h`, `src/network/tc/qfq.h`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`

## src/network/tc/teql.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trivial_link_equalizer_verify` (function, line 11) `static int trivial_link_equalizer_verify(QDisc *qdisc)`
  - `trivial_link_equalizer_is_ready` (function, line 23) `static int trivial_link_equalizer_is_ready(QDisc *qdisc, Link *link)`
  - `config_parse_teql_id` (function, line 43) `int config_parse_teql_id(
                const char *unit,
                const char *filename,...`
  - `free_and_replace` (function, line 20) `return free_and_replace(qdisc->tca_kind, tca_kind);`
  - `assert` (function, line 26) `assert(qdisc);`
  - `link_is_ready_to_configure` (function, line 34) `return link_is_ready_to_configure(teql, /* allow_unmanaged= */ true);`
  - `log_syntax` (function, line 70) `log_syntax(unit, LOG_WARNING, filename, line, r, "More than one kind of queueing discipline, ignoring assignment: %m");`
  - `TAKE_PTR` (function, line 79) `TAKE_PTR(qdisc);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/network/networkd-link.h`, `src/network/tc/teql.h`

## src/network/tc/teql.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TrivialLinkEqualizer` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct TrivialLinkEqualizer { QDisc meta;`
  - `DEFINE_QDISC_CAST` (function, line 12) `DEFINE_QDISC_CAST(TEQL, TrivialLinkEqualizer);`
  - `CONFIG_PARSER_PROTOTYPE` (function, line 15) `CONFIG_PARSER_PROTOTYPE(config_parse_teql_id);`
  - `teql_vtable` (variable, line 14) `extern const QDiscVTable teql_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/teql.c`
