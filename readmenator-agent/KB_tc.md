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

## src/network/tc/cake.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `CommonApplicationsKeptEnhanced` (struct, line 48)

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

## src/network/tc/codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `ControlledDelay` (struct, line 7)

## src/network/tc/drr.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `drr_class_fill_message` (function, line 17) `static int drr_class_fill_message(Link *link, TClass *tclass, sd_netlink_message *req)`
  - `config_parse_drr_size` (function, line 44) `int config_parse_drr_size(
                const char *unit,
                const char *filename...`

## src/network/tc/drr.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `DeficitRoundRobinScheduler` (struct, line 9)
  - `DeficitRoundRobinSchedulerClass` (struct, line 16)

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

## src/network/tc/ets.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `EnhancedTransmissionSelection` (struct, line 9)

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

## src/network/tc/fifo.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FirstInFirstOut` (struct, line 8)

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

## src/network/tc/fq-codel.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueingControlledDelay` (struct, line 8)

## src/network/tc/fq-pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `fq_pie_fill_message` (function, line 12) `static int fq_pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_fq_pie_packet_limit` (function, line 39) `int config_parse_fq_pie_packet_limit(
                const char *unit,
                const cha...`

## src/network/tc/fq-pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `FlowQueuePIE` (struct, line 8)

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

## src/network/tc/fq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `FairQueueing` (struct, line 8)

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

## src/network/tc/gred.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `GenericRandomEarlyDetection` (struct, line 8)

## src/network/tc/hhf.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `heavy_hitter_filter_fill_message` (function, line 12) `static int heavy_hitter_filter_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_hhf_packet_limit` (function, line 39) `int config_parse_hhf_packet_limit(
                const char *unit,
                const char *...`

## src/network/tc/hhf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `HeavyHitterFilter` (struct, line 8)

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
  - `HTB_DEFAULT_RATE_TO_QUANTUM` (macro, line 14)
  - `HTB_DEFAULT_MTU` (macro, line 16)

## src/network/tc/htb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `HierarchyTokenBucket` (struct, line 8)
  - `HierarchyTokenBucketClass` (struct, line 21)

## src/network/tc/mq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c

## src/network/tc/mq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `ClassfulMultiQueueing` (struct, line 7)

## src/network/tc/multiq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `multi_queueing_fill_message` (function, line 8) `static int multi_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`

## src/network/tc/multiq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `BandMultiQueueing` (struct, line 7)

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

## src/network/tc/netem.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `NetworkEmulator` (struct, line 8)

## src/network/tc/pie.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `pie_fill_message` (function, line 12) `static int pie_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_pie_packet_limit` (function, line 39) `int config_parse_pie_packet_limit(
                const char *unit,
                const char *...`

## src/network/tc/pie.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `ProportionalIntegralControllerEnhanced` (struct, line 8)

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

## src/network/tc/qdisc.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `QDisc` (struct, line 36)
  - `QDiscVTable` (struct, line 52)
  - `UPPERCASE` (function, line 68) `static inline MixedCase* UPPERCASE(QDisc *q)`
  - `QDISC_VTABLE` (macro, line 63)
  - `DEFINE_QDISC_CAST` (macro, line 67)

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
  - `QFQ_MAX_WEIGHT` (macro, line 12)
  - `QFQ_MIN_MAX_PACKET` (macro, line 14)
  - `QFQ_MAX_MAX_PACKET` (macro, line 15)

## src/network/tc/qfq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `QuickFairQueueing` (struct, line 9)
  - `QuickFairQueueingClass` (struct, line 16)

## src/network/tc/sfb.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fair_blue_fill_message` (function, line 12) `static int stochastic_fair_blue_fill_message(Link *link, QDisc *qdisc, sd_netlink_message *req)`
  - `config_parse_sfb_u32` (function, line 49) `int config_parse_sfb_u32(
                const char *unit,
                const char *filename,...`

## src/network/tc/sfb.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2020 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairBlue` (struct, line 8)

## src/network/tc/sfq.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: c
- Symbols:
  - `stochastic_fairness_queueing_fill_message` (function, line 11) `static int stochastic_fairness_queueing_fill_message(Link *link, QDisc *qdisc, sd_netlink_message...`
  - `config_parse_sfq_perturb_period` (function, line 32) `int config_parse_sfq_perturb_period(
                const char *unit,
                const char...`

## src/network/tc/sfq.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `StochasticFairnessQueueing` (struct, line 8)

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

## src/network/tc/tbf.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `TokenBucketFilter` (struct, line 8)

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

## src/network/tc/tc-util.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h

## src/network/tc/tc.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `link_request_traffic_control` (function, line 9) `int link_request_traffic_control(Link *link)`
  - `HASHMAP_FOREACH` (function, line 19) `HASHMAP_FOREACH(qdisc, link->network->qdiscs_by_section)`
  - `HASHMAP_FOREACH` (function, line 25) `HASHMAP_FOREACH(tclass, link->network->tclasses_by_section)`

## src/network/tc/tc.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h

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

## src/network/tc/tclass.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Copyright © 2019 VMware, Inc.
- Language: h
- Symbols:
  - `TClass` (struct, line 16)
  - `TClassVTable` (struct, line 32)
  - `TCLASS_VTABLE` (macro, line 42)
  - `DEFINE_TCLASS_CAST` (macro, line 46)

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

## src/network/tc/teql.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `TrivialLinkEqualizer` (struct, line 7)
