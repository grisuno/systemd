# Subsystem: units

## test/units/TEST-01-BASIC.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-02-UNITTESTS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `run_test` (function, line 53)

## test/units/TEST-03-JOBS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-04-JOURNAL.LogFilterPatterns.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `add_logs_filtering_override` (function, line 20)
  - `run_service_and_fetch_logs` (function, line 30)
  - `at_exit` (function, line 43)
  - `test_service` (function, line 50)
  - `test_delegate` (function, line 111)

## test/units/TEST-04-JOURNAL.SYSTEMD_JOURNAL_COMPRESS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.bsod.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 17)
  - `vcs_dump_and_check` (function, line 47)

## test/units/TEST-04-JOURNAL.cat.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.corrupted-journals.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.fss.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.invocation.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2002
- Language: sh

## test/units/TEST-04-JOURNAL.journal-append.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.journal-corrupt.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.journal-gatewayd.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 13)

## test/units/TEST-04-JOURNAL.journal-remote.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 17)

## test/units/TEST-04-JOURNAL.journal.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `write_and_match` (function, line 25)

## test/units/TEST-04-JOURNAL.journalctl-varlink.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.reload.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `write_to_journal` (function, line 15)
  - `verify_journals` (function, line 22)
  - `get_num_archived_journals` (function, line 42)
  - `cleanup` (function, line 48)

## test/units/TEST-04-JOURNAL.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-04-JOURNAL.stopped-socket-activation.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-05-RLIMITS.effective-limit.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-05-RLIMITS.rlimit.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-05-RLIMITS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-06-SELINUX.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.DeferReactivation.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-07-PID1.attach_processes.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 7)

## test/units/TEST-07-PID1.concurrency.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-07-PID1.delegate-namespaces.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 21)
  - `testcase_mount` (function, line 28)
  - `testcase_network` (function, line 33)
  - `testcase_pid` (function, line 38)
  - `testcase_uts` (function, line 47)
  - `testcase_implied_private_users_self` (function, line 52)
  - `testcase_user_manager` (function, line 60)
  - `testcase_multiple_features` (function, line 72)

## test/units/TEST-07-PID1.exec-context.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `proc_supports_option` (function, line 18)

## test/units/TEST-07-PID1.exec-deserialization.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `setup_base_unit` (function, line 12)
  - `check_output` (function, line 32)
  - `testcase_no_change` (function, line 44)
  - `testcase_swapped` (function, line 58)
  - `testcase_added_before` (function, line 84)
  - `testcase_added_after` (function, line 110)
  - `testcase_interleaved` (function, line 136)
  - `testcase_removal` (function, line 160)
  - `testcase_issue_6533` (function, line 186)

## test/units/TEST-07-PID1.exec-timestamps.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-14566.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-16115.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-1981.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-07-PID1.issue-2467.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-27953.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-30412.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-3166.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-3171.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-31752.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `cleanup` (function, line 17)

## test/units/TEST-07-PID1.issue-33672.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `cleanup` (function, line 17)

## test/units/TEST-07-PID1.issue-34104.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-35882.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.issue-38320.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 11)

## test/units/TEST-07-PID1.issue-40916.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cleanup` (function, line 15)

## test/units/TEST-07-PID1.main-PID-change.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.mask.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 6)

## test/units/TEST-07-PID1.mount-invalid-chars.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 8)

## test/units/TEST-07-PID1.mqueue-ownership.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-07-PID1.nft.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `run` (function, line 13)

## test/units/TEST-07-PID1.poll-limit.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.pr-31351.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.prefix-shell.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-07-PID1.private-bpf.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `check_mount_opts` (function, line 38)

## test/units/TEST-07-PID1.private-network.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.private-pids.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 17)
  - `testcase_basic` (function, line 37)
  - `testcase_analyze` (function, line 66)
  - `testcase_multiple_features` (function, line 92)
  - `testcase_unpriv` (function, line 128)

## test/units/TEST-07-PID1.private-users.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-07-PID1.protect-control-groups.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 18)
  - `test_basic` (function, line 45)
  - `testcase_basic_no` (function, line 91)
  - `testcase_basic_yes` (function, line 95)
  - `testcase_basic_private` (function, line 99)
  - `testcase_basic_strict` (function, line 103)
  - `testcase_delegate_subgroup` (function, line 107)
  - `testcase_delegate_subgroup_control` (function, line 119)
  - `testcase_delegate_subgroup_pam` (function, line 140)

## test/units/TEST-07-PID1.protect-hostname.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `testcase_yes` (function, line 15)
  - `testcase_private` (function, line 63)
  - `testcase_invalid` (function, line 106)

## test/units/TEST-07-PID1.quota.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `test_quotas` (function, line 7)

## test/units/TEST-07-PID1.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.socket-defer.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)
  - `wait_for_start` (function, line 56)
  - `wait_for_stop` (function, line 61)

## test/units/TEST-07-PID1.socket-max-connection.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 10)
  - `waitfor` (function, line 46)

## test/units/TEST-07-PID1.socket-on-failure.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)

## test/units/TEST-07-PID1.socket-pass-fds.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.start-limit.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 8)

## test/units/TEST-07-PID1.startv.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.subgroup-kill.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)

## test/units/TEST-07-PID1.thp-disable.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.transient-unit-container.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `temporary_mount_hack` (function, line 50)
  - `make_mounts` (function, line 78)
  - `config_container_service` (function, line 107)
  - `testcase_transient_unit_container_file_write` (function, line 137)
  - `file_write_cleanup` (function, line 182)

## test/units/TEST-07-PID1.transient.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.type-exec-parallel.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.user-namespace-path.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-07-PID1.working-directory.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-08-INITRD.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-09-REBOOT.journal.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `get_first_boot_id` (function, line 9)
  - `get_last_boot_id` (function, line 13)
  - `get_first_timestamp` (function, line 17)
  - `get_last_timestamp` (function, line 21)
  - `verify_seqnum` (function, line 90)

## test/units/TEST-09-REBOOT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-10-MOUNT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `setup_loop` (function, line 37)
  - `check_dependencies` (function, line 49)
  - `testcase_dependencies` (function, line 131)

## test/units/TEST-13-NSPAWN.importctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-13-NSPAWN.machined.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)
  - `long_running_machine_start` (function, line 67)

## test/units/TEST-13-NSPAWN.nspawn-oci.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-13-NSPAWN.nspawn.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016  Notes on coverage: when collecting coverage we nee
- Language: sh
- Symbols:
  - `at_exit` (function, line 40)
  - `testcase_sanity` (function, line 72)
  - `testcase_check_default_inaccessible_paths` (function, line 399)
  - `nspawn_settings_cleanup` (function, line 439)
  - `testcase_nspawn_settings` (function, line 447)
  - `bind_user_cleanup` (function, line 606)
  - `testcase_bind_user` (function, line 611)
  - `testcase_bind_user_shell` (function, line 659)
  - `testcase_bind_tmp_path` (function, line 804)
  - `testcase_norbind` (function, line 819)
  - `rootidmap_cleanup` (function, line 839)
  - `testcase_rootidmap` (function, line 846)
  - `owneridmap_cleanup` (function, line 883)
  - `testcase_owneridmap` (function, line 890)
  - `testcase_notification_socket` (function, line 955)
  - `testcase_os_release` (function, line 969)
  - `testcase_machinectl_bind` (function, line 1011)
  - `testcase_selinux` (function, line 1043)
  - `testcase_ephemeral_config` (function, line 1065)
  - `matrix_run_one` (function, line 1096)
  - `testcase_api_vfs` (function, line 1190)
  - `testcase_check_os_release` (function, line 1199)
  - `testcase_ip_masquerade` (function, line 1237)
  - `create_dummy_ddi` (function, line 1279)
  - `testcase_unpriv` (function, line 1313)
  - `testcase_fuse` (function, line 1349)
  - `testcase_unpriv_fuse` (function, line 1387)
  - `test_tun` (function, line 1420)
  - `testcase_dev_net_tun` (function, line 1436)
  - `testcase_unpriv_dir` (function, line 1457)
  - `testcase_link_journal_host` (function, line 1495)
  - `testcase_volatile_link_journal_no_userns` (function, line 1520)
  - `testcase_cap_net_bind_service` (function, line 1558)

## test/units/TEST-13-NSPAWN.nss-mymachines.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-13-NSPAWN.pull-oci.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 27)

## test/units/TEST-13-NSPAWN.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-13-NSPAWN.unpriv.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 15)

## test/units/TEST-15-DROPIN.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `clear_unit` (function, line 11)
  - `clear_units` (function, line 29)
  - `create_service` (function, line 36)
  - `create_services` (function, line 50)
  - `check_ok` (function, line 56)
  - `check_ko` (function, line 64)
  - `testcase_basic_dropins` (function, line 68)
  - `testcase_linked_units` (function, line 134)
  - `testcase_template_alias` (function, line 161)
  - `testcase_hierarchical_service_dropins` (function, line 187)
  - `testcase_hierarchical_slice_dropins` (function, line 233)
  - `testcase_transient_service_dropins` (function, line 296)
  - `testcase_transient_slice_dropins` (function, line 331)
  - `testcase_template_dropins` (function, line 381)
  - `testcase_alias_dropins` (function, line 530)
  - `testcase_masked_dropins` (function, line 562)
  - `testcase_invalid_dropins` (function, line 683)
  - `testcase_symlink_dropin_directory` (function, line 696)
  - `testcase_order_dropin_paths_set_property` (function, line 715)

## test/units/TEST-16-EXTEND-TIMEOUT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `wait_for` (function, line 10)
  - `wait_for_timeout` (function, line 26)

## test/units/TEST-17-UDEV.IMPORT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.SYSTEMD_ALIAS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.SYSTEMD_WANTS-escape.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2317
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-17-UDEV.SYSTEMD_WANTS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.SYSTEMD_WANTS_vs_StopWhenUnneeded.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `wait_service_active` (function, line 9)
  - `wait_service_inactive` (function, line 20)

## test/units/TEST-17-UDEV.TAG.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.buffer-size.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.credentials.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)

## test/units/TEST-17-UDEV.database.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.device_is_processing.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2317
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)

## test/units/TEST-17-UDEV.diskseq.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2010 shellcheck disable=SC2012 shellcheck disable=SC2317
- Language: sh

## test/units/TEST-17-UDEV.failed-event.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `setup` (function, line 10)
  - `teardown` (function, line 34)
  - `run_test_timeout` (function, line 46)
  - `run_test_killed` (function, line 73)

## test/units/TEST-17-UDEV.global-property.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `test_not_property` (function, line 11)
  - `test_property` (function, line 15)
  - `cleanup` (function, line 20)

## test/units/TEST-17-UDEV.link-property.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.loop-own.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2317
- Language: sh

## test/units/TEST-17-UDEV.netif-INTERFACE-property.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.netif-altname.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `create_link_file` (function, line 9)

## test/units/TEST-17-UDEV.owner-and-mode.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `check_owner_and_mode` (function, line 29)

## test/units/TEST-17-UDEV.queued-events-serialization.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.rename-netif.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  disable shellcheck warning about '"aaa"' type quotation shellcheck disable=S
- Language: sh
- Symbols:
  - `teardown_netif_renaming_conflict` (function, line 104)
  - `test_netif_renaming_conflict` (function, line 120)

## test/units/TEST-17-UDEV.sanity-check.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cleanup` (function, line 12)

## test/units/TEST-17-UDEV.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-17-UDEV.verify.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cleanup` (function, line 12)
  - `next_test_number` (function, line 46)
  - `assert_0_impl` (function, line 59)
  - `assert_0` (function, line 68)
  - `assert_1_impl` (function, line 73)
  - `assert_1` (function, line 92)
  - `test_syntax_error` (function, line 183)
  - `test_style_error` (function, line 197)

## test/units/TEST-17-UDEV.watch.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `check_validity` (function, line 11)
  - `check` (function, line 25)

## test/units/TEST-18-FAILUREACTION.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-19-CGROUP.ExitType-cgroup.sh
- Layer: testing
- Language: sh

## test/units/TEST-19-CGROUP.IPAddressAllow-Deny.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `ping_ok_one` (function, line 29)
  - `ping_fail_one` (function, line 37)
  - `ping_ok` (function, line 45)
  - `ping_fail` (function, line 52)

## test/units/TEST-19-CGROUP.abort-on-cgroup-creation-failure.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-19-CGROUP.cleanup-slice.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-19-CGROUP.delegate.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `testcase_controllers` (function, line 19)
  - `testcase_attributes` (function, line 61)
  - `testcase_scope_unpriv_delegation` (function, line 76)
  - `testcase_user_unpriv_delegation` (function, line 91)
  - `testcase_subgroup` (function, line 124)

## test/units/TEST-19-CGROUP.keyed-properties.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `testcase_iodevice_dbus` (function, line 16)
  - `testcase_iodevice_unitfile` (function, line 43)

## test/units/TEST-19-CGROUP.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-19-CGROUP.tasks-max-scale.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `testcase_tasks_max_scale_serialize` (function, line 11)

## test/units/TEST-21-DFUZZER.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `add_suppression` (function, line 17)
  - `test_systemd` (function, line 177)

## test/units/TEST-22-TMPFILES.01.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  With "e" don't attempt to set permissions when file doesn't exist, see https
- Language: sh

## test/units/TEST-22-TMPFILES.02.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Basic tests for types creating directories
- Language: sh

## test/units/TEST-22-TMPFILES.03.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Basic tests for types creating/writing files
- Language: sh

## test/units/TEST-22-TMPFILES.04.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Basic tests for types creating fifos
- Language: sh

## test/units/TEST-22-TMPFILES.05.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-22-TMPFILES.06.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Inspired by https://github.com/systemd/systemd/issues/9508
- Language: sh
- Symbols:
  - `test_snippet` (function, line 8)

## test/units/TEST-22-TMPFILES.07.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Verifies the issues described by https://github.com/systemd/systemd/issues/1
- Language: sh

## test/units/TEST-22-TMPFILES.08.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Verify tmpfiles can run in a root directory under a path prefix that contain
- Language: sh

## test/units/TEST-22-TMPFILES.09.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-22-TMPFILES.10.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-22-TMPFILES.11.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-22-TMPFILES.12.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Test the "Age" parameter (with age-by) for systemd-tmpfiles.
- Language: sh

## test/units/TEST-22-TMPFILES.13.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Tests for configuration directory and file precedences
- Language: sh

## test/units/TEST-22-TMPFILES.14.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Tests for the ":" uid/gid/mode modifier
- Language: sh

## test/units/TEST-22-TMPFILES.15.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Check specifier expansion in L lines.
- Language: sh

## test/units/TEST-22-TMPFILES.16.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Test for conditionalized execute bit ('X' bit)
- Language: sh

## test/units/TEST-22-TMPFILES.17.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Test for C-style escapes in file names and contents
- Language: sh

## test/units/TEST-22-TMPFILES.18.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Tests for the --purge switch
- Language: sh

## test/units/TEST-22-TMPFILES.19.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Tests for character and block device creation
- Language: sh

## test/units/TEST-22-TMPFILES.20.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later Test specifiers
- Language: sh

## test/units/TEST-22-TMPFILES.21.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh

## test/units/TEST-22-TMPFILES.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.ExecReload.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.ExecStopPost.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.ExtraFileDescriptors.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-23-UNIT-FILE.JoinsNamespaceOf.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.RuntimeDirectory.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `at_exit` (function, line 8)

## test/units/TEST-23-UNIT-FILE.StandardOutput.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.Upholds.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.clean-unit.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `at_exit` (function, line 10)

## test/units/TEST-23-UNIT-FILE.exec-command-ex.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.oneshot-restart.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.openfile.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-23-UNIT-FILE.percentj-wantedby.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-23-UNIT-FILE.runtime-bind-paths.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-23-UNIT-FILE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.start-stop-no-reload.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `at_exit` (function, line 10)

## test/units/TEST-23-UNIT-FILE.statedir.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235 -*- mode: shell-script; indent-tabs-mode: nil; sh-b
- Language: sh

## test/units/TEST-23-UNIT-FILE.success-failure.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.type-exec.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-23-UNIT-FILE.utmp.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `cleanup` (function, line 14)

## test/units/TEST-23-UNIT-FILE.verify-unit-files.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-23-UNIT-FILE.whoami.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-24-CRYPTSETUP.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 20)
  - `cryptsetup_start_and_check` (function, line 34)

## test/units/TEST-25-IMPORT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-26-SYSTEMCTL.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 10)
  - `test_list_unit_files` (function, line 129)
  - `test_enable_disable_preset` (function, line 166)
  - `test_mask_unmask_revert` (function, line 193)
  - `test_get_set_default` (function, line 344)

## test/units/TEST-29-PORTABLE.directory.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-29-PORTABLE.image.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-29-PORTABLE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-29-PORTABLE.user.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `at_exit` (function, line 45)
  - `portablectl_user` (function, line 59)
  - `busctl_user` (function, line 63)
  - `systemctl_user` (function, line 67)
  - `runas_user` (function, line 71)

## test/units/TEST-30-ONCLOCKCHANGE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-31-DEVICE-ENUMERATION.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-32-OOMPOLICY.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-34-DYNAMICUSERMIGRATE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `test_directory` (function, line 6)
  - `test_check_writable` (function, line 122)
  - `test_check_idmapped_mounts` (function, line 163)
  - `test_check_idmapped_mounts_root` (function, line 195)

## test/units/TEST-35-LOGIN.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `setup_test_user` (function, line 22)
  - `session_bus_path` (function, line 28)
  - `test_write_dropin` (function, line 39)
  - `testcase_properties` (function, line 59)
  - `testcase_sleep_automated` (function, line 81)
  - `testcase_started` (function, line 100)
  - `wait_suspend` (function, line 115)
  - `testcase_suspend_on_lid` (function, line 134)
  - `testcase_shutdown` (function, line 243)
  - `create_session` (function, line 361)
  - `testcase_sanity_check` (function, line 384)
  - `testcase_session` (function, line 430)
  - `testcase_lock_idle_action` (function, line 511)
  - `testcase_session_properties` (function, line 560)
  - `testcase_list_users_sessions_seats` (function, line 574)
  - `testcase_stop_idle_session` (function, line 632)
  - `testcase_ambient_caps` (function, line 661)
  - `background_at_return` (function, line 713)
  - `testcase_background` (function, line 718)
  - `testcase_varlink` (function, line 800)
  - `testcase_restart` (function, line 804)

## test/units/TEST-36-NUMAPOLICY.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 12)
  - `startStrace` (function, line 39)
  - `stopStrace` (function, line 46)
  - `startJournalctl` (function, line 55)
  - `stopJournalctl` (function, line 61)
  - `checkNUMA` (function, line 70)
  - `writePID1NUMAPolicy` (function, line 75)
  - `writeTestUnit` (function, line 83)
  - `writeTestUnitNUMAPolicy` (function, line 88)
  - `pid1ReloadWithStrace` (function, line 97)
  - `pid1ReloadWithJournal` (function, line 104)
  - `pid1StartUnitWithStrace` (function, line 110)
  - `pid1StartUnitWithJournal` (function, line 117)
  - `pid1StopUnit` (function, line 124)
  - `systemctlCheckNUMAProperties` (function, line 128)

## test/units/TEST-38-FREEZER.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2317
- Language: sh
- Symbols:
  - `start_test_service` (function, line 17)
  - `dbus_freeze` (function, line 22)
  - `dbus_thaw` (function, line 36)
  - `dbus_freeze_unit` (function, line 50)
  - `dbus_thaw_unit` (function, line 60)
  - `check_freezer_state` (function, line 70)
  - `check_cgroup_state` (function, line 86)
  - `testcase_dbus_api` (function, line 97)
  - `testcase_systemctl` (function, line 130)
  - `testcase_systemctl_show` (function, line 156)
  - `testcase_recursive` (function, line 179)
  - `testcase_preserve_state` (function, line 288)
  - `testcase_watchdog` (function, line 336)

## test/units/TEST-43-PRIVATEUSER-UNPRIV.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-44-LOG-NAMESPACE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-45-TIMEDATE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `testcase_timedatectl` (function, line 12)
  - `restore_timezone` (function, line 33)
  - `testcase_timezone` (function, line 41)
  - `restore_adjtime` (function, line 77)
  - `check_adjtime_not_exist` (function, line 85)
  - `testcase_adjtime` (function, line 92)
  - `assert_ntp` (function, line 207)
  - `assert_timedated_signal` (function, line 218)
  - `assert_timesyncd_state` (function, line 240)
  - `testcase_ntp` (function, line 251)
  - `assert_timesyncd_signal` (function, line 300)
  - `assert_networkd_ntp` (function, line 323)
  - `testcase_timesyncd` (function, line 337)
  - `teardown_timedated_alternate_paths` (function, line 412)
  - `testcase_timedated_alternate_paths` (function, line 420)

## test/units/TEST-46-HOMED.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016,SC2209
- Language: sh
- Symbols:
  - `inspect` (function, line 18)
  - `wait_for_exist` (function, line 35)
  - `wait_for_state` (function, line 39)
  - `testcase_basic` (function, line 54)
  - `testcase_blob` (function, line 276)
  - `testcase_userdbctl` (function, line 438)
  - `testcase_ssh` (function, line 615)
  - `testcase_alias` (function, line 712)
  - `testcase_quota` (function, line 741)
  - `testcase_subarea` (function, line 770)
  - `testcase_sign` (function, line 834)
  - `testcase_match` (function, line 958)

## test/units/TEST-50-DISSECT.DDI.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-50-DISSECT.dissect.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh

## test/units/TEST-50-DISSECT.encrypted.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-50-DISSECT.mountfsd.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 20)

## test/units/TEST-50-DISSECT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-50-DISSECT.sysext.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 15)
  - `init_trap` (function, line 37)
  - `prepend_trap` (function, line 41)
  - `prepare_root` (function, line 62)
  - `cleanup_os_release` (function, line 100)
  - `prepare_extension_image` (function, line 118)
  - `prepare_extension_image_with_matching_id` (function, line 134)
  - `prepare_extension_image_with_matching_id_like` (function, line 150)
  - `prepare_extension_image_raw` (function, line 166)
  - `prepare_extension_image_raw_verity` (function, line 184)
  - `prepare_extension_mutable_dir` (function, line 230)
  - `make_read_only` (function, line 238)
  - `prepare_hierarchy` (function, line 246)
  - `prepare_read_only_hierarchy` (function, line 256)
  - `move_existing_hierarchy_aside` (function, line 264)
  - `extension_verify` (function, line 285)
  - `run_systemd_sysext` (function, line 366)
  - `run_sysext_tests` (function, line 382)

## test/units/TEST-52-HONORFIRSTSHUTDOWN.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-53-TIMER.RandomizedDelaySec-persistent.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Persistent timers (i.e. timers with Persitent=yes) save their last trigger t
- Language: sh

## test/units/TEST-53-TIMER.RandomizedDelaySec-reload.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  When deserializing a serialized timer unit with RandomizedDelaySec= set, sys
- Language: sh
- Symbols:
  - `at_exit` (function, line 36)
  - `check_elapse_timestamp` (function, line 62)

## test/units/TEST-53-TIMER.issue-16347.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-53-TIMER.restart-trigger.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Restarting an already elapsed timer shouldn't immediately trigger the corres
- Language: sh

## test/units/TEST-53-TIMER.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-54-CREDS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `test_mount_with_credential` (function, line 24)
  - `clean_usertest` (function, line 520)

## test/units/TEST-55-OOMD.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `test_basic` (function, line 97)
  - `testcase_basic_system` (function, line 134)
  - `testcase_basic_user` (function, line 138)
  - `testcase_preference_avoid` (function, line 148)
  - `testcase_duration_analyze` (function, line 192)
  - `testcase_duration_override` (function, line 214)
  - `testcase_reload` (function, line 267)
  - `testcase_kernel_oom` (function, line 301)
  - `testcase_prekill_hook` (function, line 356)

## test/units/TEST-58-REPART.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2317
- Language: sh
- Symbols:
  - `testcase_basic` (function, line 90)
  - `testcase_dropin` (function, line 401)
  - `testcase_multiple_definitions` (function, line 462)
  - `testcase_copy_blocks` (function, line 535)
  - `testcase_unaligned_partition` (function, line 619)
  - `testcase_issue_21817` (function, line 656)
  - `testcase_issue_24553` (function, line 694)
  - `testcase_zero_uuid` (function, line 799)
  - `testcase_verity` (function, line 829)
  - `testcase_verity_explicit_block_size` (function, line 956)
  - `testcase_verity_hash_size_from_data_size` (function, line 1014)
  - `testcase_exclude_files` (function, line 1091)
  - `testcase_minimize` (function, line 1187)
  - `testcase_free_area_calculation` (function, line 1242)
  - `test_sector` (function, line 1325)
  - `testcase_sector` (function, line 1388)
  - `testcase_dropped_partitions` (function, line 1398)
  - `testcase_urandom` (function, line 1421)
  - `testcase_list_devices` (function, line 1441)
  - `testcase_compression` (function, line 1445)
  - `testcase_random_seed` (function, line 1483)
  - `testcase_make_symlinks` (function, line 1526)
  - `testcase_fallback_partitions` (function, line 1565)
  - `testcase_btrfs` (function, line 1641)
  - `testcase_btrfs_compression` (function, line 1692)
  - `testcase_varlink_list_devices` (function, line 1762)
  - `testcase_get_size` (function, line 1773)
  - `testcase_varlink_run` (function, line 1795)
  - `_test_luks2_integrity` (function, line 1837)
  - `testcase_luks2_integrity` (function, line 1891)
  - `testcase_ext_reproducibility` (function, line 1898)
  - `testcase_luks2_keyhash` (function, line 1945)
  - `testcase_fstab_crypttab_in_repart` (function, line 2000)

## test/units/TEST-59-RELOADING-RESTART.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `wait_on_state_or_fail` (function, line 9)
  - `reload` (function, line 119)
  - `leave` (function, line 125)

## test/units/TEST-60-MOUNT-RATELIMIT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `testcase_issue_20329` (function, line 11)
  - `testcase_issue_23796` (function, line 63)
  - `testcase_long_path` (function, line 107)
  - `testcase_mount_ratelimit` (function, line 132)

## test/units/TEST-62-RESTRICT-IFACES.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `setup` (function, line 6)
  - `teardown` (function, line 24)

## test/units/TEST-63-PATH.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-64-UDEV-STORAGE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later vi: ts=4 sw=4 tw=0 et:
- Language: sh
- Symbols:
  - `helper_check_device_symlinks` (function, line 10)
  - `helper_check_udev_watch` (function, line 43)
  - `check_device_unit` (function, line 83)
  - `check_device_units` (function, line 131)
  - `helper_check_device_units` (function, line 157)
  - `testcase_virtio_scsi_basic` (function, line 172)
  - `testcase_nvme_basic` (function, line 177)
  - `testcase_nvme_subsystem` (function, line 228)
  - `testcase_virtio_scsi_identically_named_partitions` (function, line 241)
  - `testcase_multipath_basic_failover` (function, line 266)
  - `testcase_simultaneous_events_1` (function, line 389)
  - `testcase_simultaneous_events_2` (function, line 497)
  - `testcase_simultaneous_events_3` (function, line 568)
  - `testcase_simultaneous_events` (function, line 619)
  - `testcase_lvm_basic` (function, line 632)
  - `testcase_btrfs_basic` (function, line 813)
  - `testcase_iscsi_lvm` (function, line 948)
  - `testcase_long_sysfs_path` (function, line 1074)
  - `testcase_mdadm_basic` (function, line 1146)
  - `testcase_mdadm_lvm` (function, line 1285)

## test/units/TEST-65-ANALYZE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `check` (function, line 1028)

## test/units/TEST-66-DEVICE-ISOLATION.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-67-INTEGRITY.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `test_one` (function, line 74)

## test/units/TEST-68-PROPAGATE-EXIT-STATUS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `wait_on_state_or_fail` (function, line 9)

## test/units/TEST-69-SHUTDOWN.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=broad-except
- Language: py
- Symbols:
  - `main` (function, line 11) `def main()`

## test/units/TEST-70-TPM2.creds.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-70-TPM2.cryptenroll.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cryptenroll_wipe_and_check` (function, line 6)

## test/units/TEST-70-TPM2.cryptsetup.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cryptsetup_has_token_plugin_support` (function, line 11)
  - `tpm_check_failure_with_wrong_pin` (function, line 18)
  - `at_exit` (function, line 33)

## test/units/TEST-70-TPM2.measure.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-70-TPM2.nvpcr.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 17)

## test/units/TEST-70-TPM2.pcrextend.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 17)

## test/units/TEST-70-TPM2.pcrlock.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 20)

## test/units/TEST-70-TPM2.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-70-TPM2.tpm2-setup.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-71-HOSTNAME.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `restore_hostname` (function, line 12)
  - `testcase_hostname` (function, line 20)
  - `restore_machine_info` (function, line 49)
  - `stop_hostnamed` (function, line 64)
  - `testcase_chassis` (function, line 70)
  - `restore_sysfs_dmi` (function, line 100)
  - `fake_sysfs_dmi` (function, line 107)
  - `testcase_firmware_date` (function, line 121)
  - `testcase_hardware_serial` (function, line 145)
  - `test_varlink` (function, line 261)
  - `test_wildcard` (function, line 269)
  - `teardown_hostnamed_alternate_paths` (function, line 285)
  - `testcase_hostnamed_alternate_paths` (function, line 299)
  - `testcase_get_machine_info` (function, line 323)

## test/units/TEST-72-SYSUPDATE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `at_exit` (function, line 46)
  - `update_checksums` (function, line 58)
  - `update_checksums_with_best_before` (function, line 62)
  - `new_version` (function, line 66)
  - `update_now` (function, line 96)
  - `verify_version` (function, line 131)
  - `verify_version_current` (function, line 155)
  - `verify_object_fields` (function, line 165)

## test/units/TEST-73-LOCALE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `enable_debug` (function, line 12)
  - `testcase_locale` (function, line 31)
  - `backup_keymap` (function, line 141)
  - `restore_keymap` (function, line 158)
  - `wait_vconsole_setup` (function, line 179)
  - `testcase_vc_keymap` (function, line 197)
  - `testcase_x11_keymap` (function, line 266)
  - `testcase_convert` (function, line 405)
  - `testcase_validate` (function, line 526)
  - `locale_gen_cleanup` (function, line 622)
  - `testcase_locale_gen_leading_space` (function, line 631)
  - `teardown_localed_alternate_paths` (function, line 654)
  - `testcase_localed_alternate_paths` (function, line 662)

## test/units/TEST-74-AUX-UTILS.ask-password.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-74-AUX-UTILS.battery-check.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.busctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `signal_emit_command` (function, line 60)

## test/units/TEST-74-AUX-UTILS.capsule.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-74-AUX-UTILS.cgls.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.cgtop.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.delta.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 6)

## test/units/TEST-74-AUX-UTILS.detect-virt.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.escape.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `check_escape` (function, line 14)

## test/units/TEST-74-AUX-UTILS.firstboot.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)

## test/units/TEST-74-AUX-UTILS.id128.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.keyutil.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `testcase_validate` (function, line 36)
  - `testcase_extract_public` (function, line 40)
  - `testcase_extract_certificate` (function, line 50)
  - `verify_pkcs7` (function, line 57)
  - `verify_pkcs7_fail` (function, line 64)
  - `testcase_pkcs7` (function, line 71)

## test/units/TEST-74-AUX-UTILS.machine-id-setup.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2064
- Language: sh
- Symbols:
  - `root_mock` (function, line 12)
  - `root_cleanup` (function, line 22)
  - `testcase_sanity` (function, line 29)
  - `testcase_invalid` (function, line 41)
  - `testcase_transient` (function, line 54)

## test/units/TEST-74-AUX-UTILS.mount.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-74-AUX-UTILS.mute-console.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.network-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 7)

## test/units/TEST-74-AUX-UTILS.networkctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `at_exit` (function, line 10)

## test/units/TEST-74-AUX-UTILS.path.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 11)

## test/units/TEST-74-AUX-UTILS.pty-forward.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.report.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.run.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh

## test/units/TEST-74-AUX-UTILS.sbsign.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `testcase_sign_systemd_boot` (function, line 39)
  - `testcase_sign_systemd_boot_offline` (function, line 56)

## test/units/TEST-74-AUX-UTILS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.socket-activate.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-74-AUX-UTILS.socket-proxyd.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)
  - `proxy_echo` (function, line 46)

## test/units/TEST-74-AUX-UTILS.ssh.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `removesshid` (function, line 28)
  - `rm_sshd_conf` (function, line 53)

## test/units/TEST-74-AUX-UTILS.sysusers.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 20)

## test/units/TEST-74-AUX-UTILS.userdbctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cleanup` (function, line 9)

## test/units/TEST-74-AUX-UTILS.varlinkctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `rm_rf_sshbindir` (function, line 102)

## test/units/TEST-74-AUX-UTILS.vpick.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 6)

## test/units/TEST-75-RESOLVED.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later vi: ts=4 sw=4 tw=0 et:  TODO: - IPv6-only stack - mDNS - LLMNR - DoT/DoH
- Language: sh
- Symbols:
  - `run` (function, line 34)
  - `run_delv` (function, line 38)
  - `disable_ipv6` (function, line 44)
  - `enable_ipv6` (function, line 48)
  - `restart_resolved` (function, line 67)
  - `setup` (function, line 78)
  - `manual_testcase_01_resolvectl` (function, line 230)
  - `manual_testcase_02_mdns_llmnr` (function, line 318)
  - `testcase_03_23951` (function, line 410)
  - `testcase_04_18812` (function, line 434)
  - `testcase_05_25088` (function, line 458)
  - `testcase_06_20158` (function, line 469)
  - `testcase_07_22229` (function, line 480)
  - `testcase_08_resolved` (function, line 505)
  - `testcase_09_resolvectl_showcache` (function, line 809)
  - `testcase_10_resolvectl_json` (function, line 869)
  - `testcase_11_nft` (function, line 969)
  - `testcase_12_resolvectl2` (function, line 1042)
  - `testcase_13_varlink_subscribe_dns_configuration` (function, line 1139)
  - `testcase_14_refuse_record_types` (function, line 1222)
  - `testcase_15_wait_online_dns` (function, line 1383)
  - `testcase_delegate` (function, line 1445)
  - `testcase_static_record` (function, line 1490)

## test/units/TEST-78-SIGQUEUE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-79-MEMPRESS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-80-NOTIFYACCESS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2016
- Language: sh
- Symbols:
  - `sync_in` (function, line 12)
  - `sync_out` (function, line 17)

## test/units/TEST-81-GENERATORS.debug-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 13)

## test/units/TEST-81-GENERATORS.environment-d-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 14)
  - `check_environment` (function, line 51)

## test/units/TEST-81-GENERATORS.fstab-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235,SC2233
- Language: sh
- Symbols:
  - `at_exit` (function, line 15)
  - `check_fstab_mount_units` (function, line 99)

## test/units/TEST-81-GENERATORS.getty-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 15)
  - `check_none` (function, line 23)
  - `check_container` (function, line 27)
  - `check_no_container` (function, line 34)
  - `check_console` (function, line 61)
  - `check_no_console` (function, line 75)
  - `check_builtin` (function, line 94)
  - `check_no_builtin` (function, line 108)

## test/units/TEST-81-GENERATORS.run-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 13)
  - `check_kernel_cmdline_target` (function, line 21)

## test/units/TEST-81-GENERATORS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-81-GENERATORS.system-update-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `at_exit` (function, line 13)

## test/units/TEST-82-SOFTREBOOT.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `trigger_uevent` (function, line 24)
  - `check_device_property` (function, line 55)

## test/units/TEST-83-BTRFS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-84-STORAGETM.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-86-MULTI-PROFILE-UKI.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-87-AUX-UTILS-VM.bootctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `restore_esp` (function, line 24)
  - `backup_esp` (function, line 40)
  - `basic_tests` (function, line 61)
  - `testcase_bootctl_basic` (function, line 101)
  - `testcase_bootctl_image` (function, line 131)
  - `testcase_bootctl_raid` (function, line 231)
  - `testcase_bootctl_varlink` (function, line 310)
  - `testcase_bootctl_secure_boot_auto_enroll` (function, line 323)
  - `testcase_00_secureboot` (function, line 358)
  - `remove_root_dir` (function, line 375)
  - `testcase_install_varlink` (function, line 379)

## test/units/TEST-87-AUX-UTILS-VM.coredump.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 16)

## test/units/TEST-87-AUX-UTILS-VM.detect-virt.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-87-AUX-UTILS-VM.modules-load.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-87-AUX-UTILS-VM.mount.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 9)

## test/units/TEST-87-AUX-UTILS-VM.pstore.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `file_count` (function, line 40)
  - `file_size` (function, line 41)
  - `random_efi_timestamp` (function, line 42)
  - `prepare_efi_logs` (function, line 49)
  - `prepare_erst_logs` (function, line 73)
  - `prepare_pstore_config` (function, line 97)
  - `start_pstore` (function, line 116)
  - `at_exit` (function, line 123)

## test/units/TEST-87-AUX-UTILS-VM.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-87-AUX-UTILS-VM.sysctl.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/TEST-87-AUX-UTILS-VM.validatefs.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `at_exit` (function, line 19)

## test/units/TEST-88-UPGRADE.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later -*- mode: shell-script; indent-tabs-mode: nil; sh-basic-offset: 4; -*- ex: ts
- Language: sh
- Symbols:
  - `check_sd` (function, line 30)

## test/units/TEST-89-RESOLVED-MDNS.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `create_container` (function, line 22)
  - `check_both` (function, line 64)
  - `check_first` (function, line 86)
  - `run_and_check_services` (function, line 113)
  - `testcase_all_sequential` (function, line 169)
  - `testcase_all_parallel` (function, line 179)
  - `testcase_single_service_multiple_times` (function, line 188)
  - `run_and_check_services_with_ifindex` (function, line 197)
  - `testcase_browse_all_interfaces_ifindex_zero` (function, line 233)
  - `testcase_second_unreachable` (function, line 240)

## test/units/generator-utils.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `link_endswith` (function, line 4)
  - `link_eq` (function, line 8)
  - `opt_get_arg` (function, line 13)
  - `in_initrd` (function, line 21)
  - `in_initrd_host` (function, line 26)
  - `in_container` (function, line 30)
  - `run_and_list` (function, line 52)

## test/units/post.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/units/test-control.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck shell=bash
- Language: sh
- Symbols:
  - `_trap_with_sig` (function, line 13)
  - `_handle_signal` (function, line 25)
  - `_wait_harder` (function, line 46)
  - `_show_summary` (function, line 56)
  - `run_subtests_with_signals` (function, line 72)
  - `run_subtests` (function, line 118)
  - `run_testcases` (function, line 155)

## test/units/util.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Utility functions for shell tests  shellcheck disable=SC2034
- Language: sh
- Symbols:
  - `assert_ok` (function, line 9)
  - `assert_fail` (function, line 22)
  - `assert_eq` (function, line 33)
  - `assert_neq` (function, line 42)
  - `assert_le` (function, line 51)
  - `assert_ge` (function, line 60)
  - `assert_in` (function, line 69)
  - `assert_not_in` (function, line 79)
  - `assert_rc` (function, line 89)
  - `assert_not_reached` (function, line 100)
  - `run_and_grep` (function, line 105)
  - `get_cgroup_hierarchy` (function, line 144)
  - `runas` (function, line 162)
  - `coverage_create_nspawn_dropin` (function, line 168)
  - `create_dummy_container` (function, line 184)
  - `can_do_rootless_nspawn` (function, line 198)
  - `systemctl_final` (function, line 229)
  - `cgroupfs_supports_user_xattrs` (function, line 243)
  - `tpm_has_pcr` (function, line 254)
  - `openssl_supports_kdf` (function, line 261)
  - `kernel_supports_lsm` (function, line 269)
  - `machine_supports_verity_keyring` (function, line 288)
  - `install_extension_images` (function, line 302)
  - `restore_locale` (function, line 457)
  - `generate_locale` (function, line 481)
