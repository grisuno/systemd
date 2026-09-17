# Subsystem: tc

## src/network/tc/cake.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `cake_init` (function, line 15) `static int cake_init(QDisc *qdisc)`
  - `cake_fill_message` (function, line 35) `static int cake_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_cake_bandwidth` (function, line 141) `int config_parse_cake_bandwidth(
                const char *unit,
                const char *fi...`
  - `config_parse_cake_overhead` (function, line 195) `int config_parse_cake_overhead(
                const char *unit,
                const char *fil...`
  - `config_parse_cake_mpu` (function, line 254) `int config_parse_cake_mpu(
                const char *unit,
                const char *filename...`
  - `config_parse_cake_tristate` (function, line 312) `int config_parse_cake_tristate(
                const char *unit,
                const char *fil...`
  - `config_parse_cake_compensation_mode` (function, line 377) `int config_parse_cake_compensation_mode(
                const char *unit,
                const ...`
  - `config_parse_cake_flow_isolation_mode` (function, line 442) `int config_parse_cake_flow_isolation_mode(
                const char *unit,
                cons...`
  - `config_parse_cake_priority_queueing_preset` (function, line 504) `int config_parse_cake_priority_queueing_preset(
                const char *unit,
               ...`
  - `config_parse_cake_fwmark` (function, line 556) `int config_parse_cake_fwmark(
                const char *unit,
                const char *filen...`
  - `config_parse_cake_rtt` (function, line 614) `int config_parse_cake_rtt(
                const char *unit,
                const char *filename...`
  - `config_parse_cake_ack_filter` (function, line 680) `int config_parse_cake_ack_filter(
                const char *unit,
                const char *f...`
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
  - `cake_vtable` (variable, line 78) `extern const QDiscVTable cake_vtable;`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`
- Imported by: `src/network/tc/cake.c`, `src/network/tc/qdisc.c`

## src/network/tc/codel.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `controlled_delay_init` (function, line 13) `static int controlled_delay_init(QDisc *qdisc)`
  - `controlled_delay_fill_message` (function, line 26) `static int controlled_delay_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_codel_u32` (function, line 77) `int config_parse_codel_u32(
                const char *unit,
                const char *filenam...`
  - `config_parse_codel_usec` (function, line 129) `int config_parse_codel_usec(
                const char *unit,
                const char *filena...`
  - `config_parse_codel_bool` (function, line 194) `int config_parse_codel_bool(
                const char *unit,
                const char *filena...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/codel.h`, `src/systemd/sd-netlink.h`

## src/network/tc/codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `ControlledDelay` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct ControlledDelay { QDisc meta;`
  - `codel_vtable` (variable, line 18) `extern const QDiscVTable codel_vtable;`
- Depends on: `src/network/tc/qdisc.h`
- Imported by: `src/network/tc/codel.c`, `src/network/tc/qdisc.c`

## src/network/tc/drr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `drr_class_fill_message` (function, line 18) `static int drr_class_fill_message(Link *link, TClass *tclass, sd_netlink_message *req)`
  - `config_parse_drr_size` (function, line 45) `int config_parse_drr_size(
                const char *unit,
                const char *filename...`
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
  - `drr_vtable` (variable, line 14) `extern const QDiscVTable drr_vtable;`
  - `drr_tclass_vtable` (variable, line 23) `extern const TClassVTable drr_tclass_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/drr.c`, `src/network/tc/qdisc.c`, `src/network/tc/tclass.c`

## src/network/tc/ets.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `enhanced_transmission_selection_fill_message` (function, line 15) `static int enhanced_transmission_selection_fill_message(Link *link, QDisc *qdisc, sd_netlink_mess...`
  - `config_parse_ets_u8` (function, line 78) `int config_parse_ets_u8(
                const char *unit,
                const char *filename,
...`
  - `config_parse_ets_quanta` (function, line 144) `int config_parse_ets_quanta(
                const char *unit,
                const char *filena...`
  - `config_parse_ets_prio` (function, line 227) `int config_parse_ets_prio(
                const char *unit,
                const char *filename...`
  - `enhanced_transmission_selection_verify` (function, line 304) `static int enhanced_transmission_selection_verify(QDisc *qdisc)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/ets.h`, `src/network/tc/qdisc.h`, `src/systemd/sd-netlink.h`

## src/network/tc/ets.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EnhancedTransmissionSelection` (struct, line 9)
  - `meta` (type_alias, line 8) `typedef struct EnhancedTransmissionSelection { QDisc meta;`
  - `ets_vtable` (variable, line 21) `extern const QDiscVTable ets_vtable;`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/ets.c`, `src/network/tc/qdisc.c`

## src/network/tc/fifo.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `fifo_fill_message` (function, line 13) `static int fifo_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_pfifo_size` (function, line 43) `int config_parse_pfifo_size(
                const char *unit,
                const char *filena...`
  - `config_parse_bfifo_size` (function, line 103) `int config_parse_bfifo_size(
                const char *unit,
                const char *filena...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fifo.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fifo.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FirstInFirstOut` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FirstInFirstOut { QDisc meta;`
  - `pfifo_vtable` (variable, line 19) `extern const QDiscVTable pfifo_vtable;`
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
  - `fair_queueing_controlled_delay_init` (function, line 14) `static int fair_queueing_controlled_delay_init(QDisc *qdisc)`
  - `fair_queueing_controlled_delay_fill_message` (function, line 28) `static int fair_queueing_controlled_delay_fill_message(Link *link, QDisc *qdisc, sd_netlink_messa...`
  - `config_parse_fq_codel_u32` (function, line 97) `int config_parse_fq_codel_u32(
                const char *unit,
                const char *file...`
  - `config_parse_fq_codel_usec` (function, line 157) `int config_parse_fq_codel_usec(
                const char *unit,
                const char *fil...`
  - `config_parse_fq_codel_bool` (function, line 222) `int config_parse_fq_codel_bool(
                const char *unit,
                const char *fil...`
  - `config_parse_fq_codel_size` (function, line 267) `int config_parse_fq_codel_size(
                const char *unit,
                const char *fil...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq-codel.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq-codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueingControlledDelay` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FairQueueingControlledDelay { QDisc meta;`
  - `fq_codel_vtable` (variable, line 22) `extern const QDiscVTable fq_codel_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq-codel.c`, `src/network/tc/qdisc.c`

## src/network/tc/fq-pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `fq_pie_fill_message` (function, line 13) `static int fq_pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_fq_pie_packet_limit` (function, line 40) `int config_parse_fq_pie_packet_limit(
                const char *unit,
                const cha...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq-pie.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq-pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FlowQueuePIE` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FlowQueuePIE { QDisc meta;`
  - `fq_pie_vtable` (variable, line 15) `extern const QDiscVTable fq_pie_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq-pie.c`, `src/network/tc/qdisc.c`

## src/network/tc/fq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `fair_queueing_init` (function, line 15) `static int fair_queueing_init(QDisc *qdisc)`
  - `fair_queueing_fill_message` (function, line 28) `static int fair_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_fq_u32` (function, line 106) `int config_parse_fq_u32(
                const char *unit,
                const char *filename,
...`
  - `config_parse_fq_size` (function, line 170) `int config_parse_fq_size(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_bool` (function, line 238) `int config_parse_fq_bool(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_usec` (function, line 284) `int config_parse_fq_usec(
                const char *unit,
                const char *filename,...`
  - `config_parse_fq_max_rate` (function, line 344) `int config_parse_fq_max_rate(
                const char *unit,
                const char *filen...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/fundamental/logarithm.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/fq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/fq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueing` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct FairQueueing { QDisc meta;`
  - `fq_vtable` (variable, line 23) `extern const QDiscVTable fq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/fq.c`, `src/network/tc/qdisc.c`

## src/network/tc/gred.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `generic_random_early_detection_init` (function, line 13) `static int generic_random_early_detection_init(QDisc *qdisc)`
  - `generic_random_early_detection_fill_message` (function, line 25) `static int generic_random_early_detection_fill_message(Link *link, QDisc *qdisc, sd_netlink_messa...`
  - `generic_random_early_detection_verify` (function, line 56) `static int generic_random_early_detection_verify(QDisc *qdisc)`
  - `config_parse_gred_u32` (function, line 68) `int config_parse_gred_u32(
                const char *unit,
                const char *filename...`
  - `config_parse_gred_bool` (function, line 134) `int config_parse_gred_bool(
                const char *unit,
                const char *filenam...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/gred.h`, `src/systemd/sd-netlink.h`

## src/network/tc/gred.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `GenericRandomEarlyDetection` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct GenericRandomEarlyDetection { QDisc meta;`
  - `gred_vtable` (variable, line 17) `extern const QDiscVTable gred_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/gred.c`, `src/network/tc/qdisc.c`

## src/network/tc/hhf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `heavy_hitter_filter_fill_message` (function, line 13) `static int heavy_hitter_filter_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_hhf_packet_limit` (function, line 40) `int config_parse_hhf_packet_limit(
                const char *unit,
                const char *...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/hhf.h`, `src/systemd/sd-netlink.h`

## src/network/tc/hhf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `HeavyHitterFilter` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct HeavyHitterFilter { QDisc meta;`
  - `hhf_vtable` (variable, line 15) `extern const QDiscVTable hhf_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/hhf.c`, `src/network/tc/qdisc.c`

## src/network/tc/htb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `hierarchy_token_bucket_fill_message` (function, line 18) `static int hierarchy_token_bucket_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_htb_default_class` (function, line 48) `int config_parse_htb_default_class(
                const char *unit,
                const char ...`
  - `config_parse_htb_u32` (function, line 100) `int config_parse_htb_u32(
                const char *unit,
                const char *filename,...`
  - `hierarchy_token_bucket_init` (function, line 152) `static int hierarchy_token_bucket_init(QDisc *qdisc)`
  - `hierarchy_token_bucket_class_fill_message` (function, line 171) `static int hierarchy_token_bucket_class_fill_message(Link *link, TClass *tclass, sd_netlink_messa...`
  - `config_parse_htb_class_u32` (function, line 242) `int config_parse_htb_class_u32(
                const char *unit,
                const char *fil...`
  - `config_parse_htb_class_size` (function, line 295) `int config_parse_htb_class_size(
                const char *unit,
                const char *fi...`
  - `config_parse_htb_class_rate` (function, line 378) `int config_parse_htb_class_rate(
                const char *unit,
                const char *fi...`
  - `hierarchy_token_bucket_class_init` (function, line 438) `static int hierarchy_token_bucket_class_init(TClass *tclass)`
  - `hierarchy_token_bucket_class_verify` (function, line 450) `static int hierarchy_token_bucket_class_verify(TClass *tclass)`
  - `HTB_DEFAULT_RATE_TO_QUANTUM` (macro, line 15) `#define HTB_DEFAULT_RATE_TO_QUANTUM`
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
  - `mq_vtable` (variable, line 12) `extern const QDiscVTable mq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/mq.c`, `src/network/tc/qdisc.c`

## src/network/tc/multiq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `multi_queueing_fill_message` (function, line 9) `static int multi_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
- Depends on: `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/multiq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/multiq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BandMultiQueueing` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct BandMultiQueueing { QDisc meta;`
  - `multiq_vtable` (variable, line 12) `extern const QDiscVTable multiq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/multiq.c`, `src/network/tc/qdisc.c`

## src/network/tc/netem.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `network_emulator_fill_message` (function, line 16) `static int network_emulator_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_netem_delay` (function, line 51) `int config_parse_netem_delay(
                const char *unit,
                const char *filen...`
  - `config_parse_netem_rate` (function, line 112) `int config_parse_netem_rate(
                const char *unit,
                const char *filena...`
  - `config_parse_netem_packet_limit` (function, line 172) `int config_parse_netem_packet_limit(
                const char *unit,
                const char...`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/tc/netem.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc-util.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`

## src/network/tc/netem.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `NetworkEmulator` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct NetworkEmulator { QDisc meta;`
  - `netem_vtable` (variable, line 20) `extern const QDiscVTable netem_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/netem.c`, `src/network/tc/qdisc.c`

## src/network/tc/pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `pie_fill_message` (function, line 13) `static int pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_pie_packet_limit` (function, line 40) `int config_parse_pie_packet_limit(
                const char *unit,
                const char *...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/pie.h`, `src/systemd/sd-netlink.h`

## src/network/tc/pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `ProportionalIntegralControllerEnhanced` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct ProportionalIntegralControllerEnhanced { QDisc meta;`
  - `pie_vtable` (variable, line 15) `extern const QDiscVTable pie_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/pie.c`, `src/network/tc/qdisc.c`

## src/network/tc/qdisc.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `qdisc_detach_impl` (function, line 68) `static QDisc* qdisc_detach_impl(QDisc *qdisc)`
  - `qdisc_detach` (function, line 90) `static void qdisc_detach(QDisc *qdisc)`
  - `qdisc_new` (function, line 114) `static int qdisc_new(QDiscKind kind, QDisc **ret)`
  - `qdisc_new_static` (function, line 150) `int qdisc_new_static(QDiscKind kind, Network *network, const char *filename, unsigned section_lin...`
  - `qdisc_free` (function, line 202) `static QDisc* qdisc_free(QDisc *qdisc)`
  - `qdisc_get_tca_kind` (function, line 216) `static const char *qdisc_get_tca_kind(const QDisc *qdisc)`
  - `qdisc_hash_func` (function, line 223) `static void qdisc_hash_func(const QDisc *qdisc, struct siphash *state)`
  - `qdisc_compare_func` (function, line 232) `static int qdisc_compare_func(const QDisc *a, const QDisc *b)`
  - `qdisc_get` (function, line 249) `static int qdisc_get(Link *link, const QDisc *in, QDisc **ret)`
  - `qdisc_get_request` (function, line 264) `static int qdisc_get_request(Link *link, const QDisc *qdisc, Request **ret)`
  - `qdisc_attach` (function, line 288) `static int qdisc_attach(Link *link, QDisc *qdisc)`
  - `qdisc_dup` (function, line 307) `static int qdisc_dup(const QDisc *src, QDisc **ret)`
  - `log_qdisc_debug` (function, line 337) `static void log_qdisc_debug(QDisc *qdisc, Link *link, const char *str)`
  - `link_find_qdisc` (function, line 355) `int link_find_qdisc(Link *link, uint32_t handle, const char *kind, QDisc **ret)`
  - `SET_FOREACH` (function, line 360) `SET_FOREACH(qdisc, link->qdiscs)`
  - `qdisc_mark_recursive` (function, line 378) `void qdisc_mark_recursive(QDisc *qdisc)`
  - `SET_FOREACH` (function, line 390) `SET_FOREACH(tclass, qdisc->link->tclasses)`
  - `link_qdisc_drop_marked` (function, line 398) `void link_qdisc_drop_marked(Link *link)`
  - `SET_FOREACH` (function, line 403) `SET_FOREACH(qdisc, link->qdiscs)`
  - `qdisc_drop` (function, line 422) `static void qdisc_drop(QDisc *qdisc)`
  - `qdisc_handler` (function, line 433) `static int qdisc_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, QDisc...`
  - `qdisc_configure` (function, line 455) `static int qdisc_configure(QDisc *qdisc, Link *link, Request *req)`
  - `qdisc_is_ready_to_configure` (function, line 486) `static bool qdisc_is_ready_to_configure(QDisc *qdisc, Link *link)`
  - `qdisc_process_request` (function, line 512) `static int qdisc_process_request(Request *req, Link *link, QDisc *qdisc)`
  - `link_request_qdisc` (function, line 534) `int link_request_qdisc(Link *link, const QDisc *qdisc)`
  - `manager_rtnl_process_qdisc` (function, line 575) `int manager_rtnl_process_qdisc(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `qdisc_section_verify` (function, line 690) `static int qdisc_section_verify(QDisc *qdisc, bool *has_root, bool *has_clsact)`
  - `network_drop_invalid_qdisc` (function, line 725) `void network_drop_invalid_qdisc(Network *network)`
  - `config_parse_qdisc_parent` (function, line 736) `int config_parse_qdisc_parent(
                const char *unit,
                const char *file...`
  - `config_parse_qdisc_handle` (function, line 795) `int config_parse_qdisc_handle(
                const char *unit,
                const char *file...`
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
  - `qdisc_new_static` (function, line 78) `int qdisc_new_static(QDiscKind kind, Network *network, const char *filename, unsigned section_line, QDisc **ret);`
  - `qdisc_mark_recursive` (function, line 80) `void qdisc_mark_recursive(QDisc *qdisc);`
  - `link_qdisc_drop_marked` (function, line 81) `void link_qdisc_drop_marked(Link *link);`
  - `link_find_qdisc` (function, line 83) `int link_find_qdisc(Link *link, uint32_t handle, const char *kind, QDisc **ret);`
  - `link_request_qdisc` (function, line 85) `int link_request_qdisc(Link *link, const QDisc *qdisc);`
  - `network_drop_invalid_qdisc` (function, line 87) `void network_drop_invalid_qdisc(Network *network);`
  - `manager_rtnl_process_qdisc` (function, line 89) `int manager_rtnl_process_qdisc(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `qdisc_vtable` (variable, line 62) `extern const QDiscVTable * const qdisc_vtable[_QDISC_KIND_MAX];`
  - `QDISC_VTABLE` (macro, line 64) `#define QDISC_VTABLE(q)`
  - `DEFINE_QDISC_CAST` (macro, line 67) `#define DEFINE_QDISC_CAST(UPPERCASE, MixedCase)`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/network/tc/cake.c`, `src/network/tc/cake.h`, `src/network/tc/codel.h`, `src/network/tc/drr.h`, `src/network/tc/ets.c`, `src/network/tc/ets.h`, `src/network/tc/fifo.h`, `src/network/tc/fq-codel.h`, `src/network/tc/fq-pie.h`, `src/network/tc/fq.h`, `src/network/tc/gred.h`, `src/network/tc/hhf.h`, `src/network/tc/htb.c`, `src/network/tc/htb.h`, `src/network/tc/mq.h`, `src/network/tc/multiq.h`, `src/network/tc/netem.c`, `src/network/tc/netem.h`, `src/network/tc/pie.h`, `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/qfq.h`, `src/network/tc/sfb.c`, `src/network/tc/sfb.h`, `src/network/tc/sfq.c`, `src/network/tc/sfq.h`, `src/network/tc/tbf.h`, `src/network/tc/tc.c`, `src/network/tc/teql.h`

## src/network/tc/qfq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `quick_fair_queueing_class_fill_message` (function, line 22) `static int quick_fair_queueing_class_fill_message(Link *link, TClass *tclass, sd_netlink_message ...`
  - `config_parse_qfq_weight` (function, line 55) `int config_parse_qfq_weight(
                const char *unit,
                const char *filena...`
  - `config_parse_qfq_max_packet` (function, line 115) `int config_parse_qfq_max_packet(
                const char *unit,
                const char *fi...`
  - `QFQ_MAX_WEIGHT` (macro, line 13) `#define QFQ_MAX_WEIGHT`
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
  - `qfq_vtable` (variable, line 14) `extern const QDiscVTable qfq_vtable;`
  - `qfq_tclass_vtable` (variable, line 24) `extern const TClassVTable qfq_tclass_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/network/tc/tclass.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/qfq.c`, `src/network/tc/tclass.c`

## src/network/tc/sfb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fair_blue_fill_message` (function, line 13) `static int stochastic_fair_blue_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_sfb_u32` (function, line 50) `int config_parse_sfb_u32(
                const char *unit,
                const char *filename,...`
- Depends on: `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/network/tc/sfb.h`, `src/systemd/sd-netlink.h`

## src/network/tc/sfb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairBlue` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct StochasticFairBlue { QDisc meta;`
  - `sfb_vtable` (variable, line 15) `extern const QDiscVTable sfb_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/sfb.c`

## src/network/tc/sfq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fairness_queueing_fill_message` (function, line 12) `static int stochastic_fairness_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message...`
  - `config_parse_sfq_perturb_period` (function, line 33) `int config_parse_sfq_perturb_period(
                const char *unit,
                const char...`
- Depends on: `src/basic/log.h`, `src/basic/string-util.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/tc/qdisc.h`, `src/network/tc/sfq.h`, `src/systemd/sd-netlink.h`

## src/network/tc/sfq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairnessQueueing` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct StochasticFairnessQueueing { QDisc meta;`
  - `sfq_vtable` (variable, line 15) `extern const QDiscVTable sfq_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/sfq.c`

## src/network/tc/tbf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `token_bucket_filter_fill_message` (function, line 16) `static int token_bucket_filter_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_tbf_size` (function, line 111) `int config_parse_tbf_size(
                const char *unit,
                const char *filename...`
  - `config_parse_tbf_rate` (function, line 184) `int config_parse_tbf_rate(
                const char *unit,
                const char *filename...`
  - `config_parse_tbf_latency` (function, line 245) `int config_parse_tbf_latency(
                const char *unit,
                const char *filen...`
  - `token_bucket_filter_verify` (function, line 300) `static int token_bucket_filter_verify(QDisc *qdisc)`
- Depends on: `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/include/uapi/linux/pkt_sched.h`, `src/network/networkd-link.h`, `src/network/tc/tbf.h`, `src/network/tc/tc-util.h`, `src/shared/log-link.h`, `src/systemd/sd-netlink.h`

## src/network/tc/tbf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `TokenBucketFilter` (struct, line 8)
  - `meta` (type_alias, line 7) `typedef struct TokenBucketFilter { QDisc meta;`
  - `tbf_vtable` (variable, line 21) `extern const QDiscVTable tbf_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/tbf.c`

## src/network/tc/tc-util.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `tc_init` (function, line 14) `int tc_init(double *ret_ticks_in_usec, uint32_t *ret_hz)`
  - `tc_time_to_tick` (function, line 44) `int tc_time_to_tick(usec_t t, uint32_t *ret)`
  - `parse_tc_percent` (function, line 63) `int parse_tc_percent(const char *s, uint32_t *ret_fraction)`
  - `tc_transmit_time` (function, line 77) `int tc_transmit_time(uint64_t rate, uint32_t size, uint32_t *ret)`
  - `tc_fill_ratespec_and_table` (function, line 81) `int tc_fill_ratespec_and_table(struct tc_ratespec *rate, uint32_t *rtab, uint32_t mtu)`
  - `parse_handle` (function, line 108) `int parse_handle(const char *t, uint32_t *ret)`
- Depends on: `src/basic/alloc-util.h`, `src/basic/extract-word.h`, `src/basic/fileio.h`, `src/basic/parse-util.h`, `src/basic/percent-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/network/tc/tc-util.h`

## src/network/tc/tc-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `tc_init` (function, line 9) `int tc_init(double *ret_ticks_in_usec, uint32_t *ret_hz);`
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
  - `link_request_traffic_control` (function, line 10) `int link_request_traffic_control(Link *link)`
  - `HASHMAP_FOREACH` (function, line 20) `HASHMAP_FOREACH(qdisc, link->network->qdiscs_by_section)`
  - `HASHMAP_FOREACH` (function, line 26) `HASHMAP_FOREACH(tclass, link->network->tclasses_by_section)`
- Depends on: `src/basic/hashmap.h`, `src/network/networkd-link.h`, `src/network/networkd-network.h`, `src/network/tc/qdisc.h`, `src/network/tc/tc.h`, `src/network/tc/tclass.h`

## src/network/tc/tc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `link_request_traffic_control` (function, line 6) `int link_request_traffic_control(Link *link);`
- Depends on: `src/network/networkd-forward.h`
- Imported by: `src/network/networkd-link.c`, `src/network/tc/tc.c`

## src/network/tc/tclass.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `tclass_detach_impl` (function, line 30) `static TClass* tclass_detach_impl(TClass *tclass)`
  - `tclass_detach` (function, line 52) `static void tclass_detach(TClass *tclass)`
  - `tclass_new` (function, line 76) `static int tclass_new(TClassKind kind, TClass **ret)`
  - `tclass_new_static` (function, line 112) `int tclass_new_static(TClassKind kind, Network *network, const char *filename, unsigned section_l...`
  - `tclass_free` (function, line 152) `static TClass* tclass_free(TClass *tclass)`
  - `tclass_get_tca_kind` (function, line 166) `static const char *tclass_get_tca_kind(const TClass *tclass)`
  - `tclass_hash_func` (function, line 173) `static void tclass_hash_func(const TClass *tclass, struct siphash *state)`
  - `tclass_compare_func` (function, line 182) `static int tclass_compare_func(const TClass *a, const TClass *b)`
  - `tclass_get` (function, line 199) `static int tclass_get(Link *link, const TClass *in, TClass **ret)`
  - `tclass_get_request` (function, line 214) `static int tclass_get_request(Link *link, const TClass *tclass, Request **ret)`
  - `tclass_attach` (function, line 238) `static int tclass_attach(Link *link, TClass *tclass)`
  - `tclass_dup` (function, line 257) `static int tclass_dup(const TClass *src, TClass **ret)`
  - `link_find_tclass` (function, line 287) `int link_find_tclass(Link *link, uint32_t classid, TClass **ret)`
  - `SET_FOREACH` (function, line 292) `SET_FOREACH(tclass, link->tclasses)`
  - `log_tclass_debug` (function, line 307) `static void log_tclass_debug(TClass *tclass, Link *link, const char *str)`
  - `tclass_mark_recursive` (function, line 325) `void tclass_mark_recursive(TClass *tclass)`
  - `SET_FOREACH` (function, line 337) `SET_FOREACH(qdisc, tclass->link->qdiscs)`
  - `link_tclass_drop_marked` (function, line 345) `void link_tclass_drop_marked(Link *link)`
  - `SET_FOREACH` (function, line 350) `SET_FOREACH(tclass, link->tclasses)`
  - `tclass_drop` (function, line 369) `static void tclass_drop(TClass *tclass)`
  - `tclass_handler` (function, line 379) `static int tclass_handler(sd_netlink *rtnl, sd_netlink_message *m, Request *req, Link *link, TCla...`
  - `tclass_configure` (function, line 401) `static int tclass_configure(TClass *tclass, Link *link, Request *req)`
  - `tclass_is_ready_to_configure` (function, line 432) `static bool tclass_is_ready_to_configure(TClass *tclass, Link *link)`
  - `tclass_process_request` (function, line 442) `static int tclass_process_request(Request *req, Link *link, TClass *tclass)`
  - `link_request_tclass` (function, line 464) `int link_request_tclass(Link *link, const TClass *tclass)`
  - `manager_rtnl_process_tclass` (function, line 505) `int manager_rtnl_process_tclass(sd_netlink *rtnl, sd_netlink_message *message, Manager *m)`
  - `link_enumerate_tclass` (function, line 611) `int link_enumerate_tclass(Link *link, uint32_t parent)`
  - `tclass_section_verify` (function, line 626) `static int tclass_section_verify(TClass *tclass)`
  - `network_drop_invalid_tclass` (function, line 643) `void network_drop_invalid_tclass(Network *network)`
  - `config_parse_tclass_parent` (function, line 653) `int config_parse_tclass_parent(
                const char *unit,
                const char *fil...`
  - `config_parse_tclass_classid` (function, line 699) `int config_parse_tclass_classid(
                const char *unit,
                const char *fi...`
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
  - `tclass_new_static` (function, line 57) `int tclass_new_static(TClassKind kind, Network *network, const char *filename, unsigned section_line, TClass **ret);`
  - `tclass_mark_recursive` (function, line 59) `void tclass_mark_recursive(TClass *tclass);`
  - `link_tclass_drop_marked` (function, line 60) `void link_tclass_drop_marked(Link *link);`
  - `link_find_tclass` (function, line 62) `int link_find_tclass(Link *link, uint32_t classid, TClass **ret);`
  - `link_request_tclass` (function, line 64) `int link_request_tclass(Link *link, const TClass *tclass);`
  - `network_drop_invalid_tclass` (function, line 66) `void network_drop_invalid_tclass(Network *network);`
  - `manager_rtnl_process_tclass` (function, line 68) `int manager_rtnl_process_tclass(sd_netlink *rtnl, sd_netlink_message *message, Manager *m);`
  - `link_enumerate_tclass` (function, line 69) `int link_enumerate_tclass(Link *link, uint32_t parent);`
  - `tclass_vtable` (variable, line 41) `extern const TClassVTable * const tclass_vtable[_TCLASS_KIND_MAX];`
  - `TCLASS_VTABLE` (macro, line 43) `#define TCLASS_VTABLE(t)`
  - `DEFINE_TCLASS_CAST` (macro, line 46) `#define DEFINE_TCLASS_CAST(UPPERCASE, MixedCase)`
- Depends on: `src/network/networkd-forward.h`, `src/network/networkd-util.h`
- Imported by: `src/network/networkd-manager.c`, `src/network/networkd-network.c`, `src/network/tc/drr.h`, `src/network/tc/htb.h`, `src/network/tc/qfq.h`, `src/network/tc/tc.c`, `src/network/tc/tclass.c`

## src/network/tc/teql.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `trivial_link_equalizer_verify` (function, line 12) `static int trivial_link_equalizer_verify(QDisc *qdisc)`
  - `trivial_link_equalizer_is_ready` (function, line 24) `static int trivial_link_equalizer_is_ready(QDisc *qdisc, Link *link)`
  - `config_parse_teql_id` (function, line 44) `int config_parse_teql_id(
                const char *unit,
                const char *filename,...`
- Depends on: `src/basic/alloc-util.h`, `src/basic/log.h`, `src/basic/parse-util.h`, `src/basic/string-util.h`, `src/include/musl/stdio.h`, `src/network/networkd-link.h`, `src/network/tc/teql.h`

## src/network/tc/teql.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TrivialLinkEqualizer` (struct, line 7)
  - `meta` (type_alias, line 6) `typedef struct TrivialLinkEqualizer { QDisc meta;`
  - `teql_vtable` (variable, line 14) `extern const QDiscVTable teql_vtable;`
- Depends on: `src/network/tc/qdisc.h`, `src/shared/shared-forward.h`
- Imported by: `src/network/tc/qdisc.c`, `src/network/tc/teql.c`
