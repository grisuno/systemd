# Subsystem: test

## test/create-sys-script.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `handle_dir` (function, line 55) `def handle_dir(outfile, path)`
  - `handle_link` (function, line 60) `def handle_link(outfile, path)`
  - `escape_single_quotes` (function, line 65) `def escape_single_quotes(b)`
  - `handle_file` (function, line 75) `def handle_file(outfile, path)`
  - `process_sysdir` (function, line 87) `def process_sysdir(outfile)`
  - `verify_dir` (function, line 103) `def verify_dir(tmpd, path_a)`
  - `verify_link` (function, line 113) `def verify_link(tmpd, path_a)`
  - `verify_file` (function, line 121) `def verify_file(tmpd, path_a)`
  - `verify_script` (function, line 133) `def verify_script(tmpd)`

## test/hwdb-test.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Call built systemd-hwdb update on our hwdb files to ensure that they parse w
- Language: sh

## test/integration-test-setup.sh
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/networkd-test.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  networkd integration test This uses temporary configuration in /run and temp
- Language: py
- Symbols:
  - `setUpModule` (function, line 46) `def setUpModule()`
  - `tearDownModule` (function, line 119) `def tearDownModule()`
  - `NetworkdTestingUtilities` (class, line 129) `class NetworkdTestingUtilities`
  - `BridgeTest` (class, line 215) `class BridgeTest(NetworkdTestingUtilities, TestCase)`
  - `ClientTestBase` (class, line 348) `class ClientTestBase(NetworkdTestingUtilities)`
  - `DnsmasqClientTest` (class, line 636) `class DnsmasqClientTest(ClientTestBase, TestCase)`
  - `NetworkdClientTest` (class, line 922) `class NetworkdClientTest(ClientTestBase, TestCase)`
  - `MatchClientTest` (class, line 1137) `class MatchClientTest(TestCase, NetworkdTestingUtilities)`
  - `UnmanagedClientTest` (class, line 1181) `class UnmanagedClientTest(TestCase, NetworkdTestingUtilities)`
  - `add_veth_pair` (method, line 136) `def add_veth_pair(self, veth, peer, veth_options, peer_options)`
  - `write_config` (method, line 144) `def write_config(self, path, contents)`
  - `write_network` (method, line 152) `def write_network(self, unit_name, contents)`
  - `write_network_dropin` (method, line 156) `def write_network_dropin(self, unit_name, dropin_name, contents)`
  - `read_attr` (method, line 167) `def read_attr(self, link, attribute)`
  - `assert_link_states` (method, line 176) `def assert_link_states(self)`
  - `wait_online` (method, line 218) `def wait_online(self)`
  - `setUp` (method, line 239) `def setUp(self)`
  - `tearDown` (method, line 282) `def tearDown(self)`
  - `test_bridge_init` (method, line 292) `def test_bridge_init(self)`
  - `test_bridge_port_priority` (method, line 298) `def test_bridge_port_priority(self)`
  - `test_bridge_port_priority_set_zero` (method, line 309) `def test_bridge_port_priority_set_zero(self)`
  - `test_bridge_port_property` (method, line 321) `def test_bridge_port_property(self)`
  - `setUpClass` (method, line 352) `def setUpClass(klass)`
  - `tearDownClass` (method, line 359) `def tearDownClass(klass)`
  - `setUp` (method, line 362) `def setUp(self)`
  - `tearDown` (method, line 379) `def tearDown(self)`
  - `show_journal` (method, line 389) `def show_journal(self, unit)`
  - `show_ifaces` (method, line 398) `def show_ifaces(self)`
  - `show_resolvectl` (method, line 405) `def show_resolvectl(self)`
  - `create_iface` (method, line 412) `def create_iface(self, ipv6)`
  - `shutdown_iface` (method, line 417) `def shutdown_iface(self)`
  - `print_server_log` (method, line 422) `def print_server_log(self)`
  - `start_unit` (method, line 427) `def start_unit(self, unit)`
  - `do_test` (method, line 435) `def do_test(self, coldplug, ipv6, extra_opts, online_timeout, dhcp_mode)`
  - `test_coldplug_dhcp_yes_ip4` (method, line 533) `def test_coldplug_dhcp_yes_ip4(self)`
  - `test_coldplug_dhcp_yes_ip4_no_ra` (method, line 537) `def test_coldplug_dhcp_yes_ip4_no_ra(self)`
  - `test_coldplug_dhcp_ip4_only` (method, line 542) `def test_coldplug_dhcp_ip4_only(self)`
  - `test_coldplug_dhcp_ip4_only_no_ra` (method, line 547) `def test_coldplug_dhcp_ip4_only_no_ra(self)`
  - `test_coldplug_dhcp_ip6` (method, line 552) `def test_coldplug_dhcp_ip6(self)`
  - `test_hotplug_dhcp_ip4` (method, line 555) `def test_hotplug_dhcp_ip4(self)`
  - `test_hotplug_dhcp_ip6` (method, line 559) `def test_hotplug_dhcp_ip6(self)`
  - `test_route_only_dns` (method, line 562) `def test_route_only_dns(self)`
  - `test_route_only_dns_all_domains` (method, line 598) `def test_route_only_dns_all_domains(self)`
  - `setUp` (method, line 639) `def setUp(self)`
  - `create_iface` (method, line 644) `def create_iface(self, ipv6, dnsmasq_opts)`
  - `shutdown_iface` (method, line 675) `def shutdown_iface(self)`
  - `print_server_log` (method, line 686) `def print_server_log(self, log_file)`
  - `test_resolved_domain_restricted_dns` (method, line 693) `def test_resolved_domain_restricted_dns(self)`
  - `test_resolved_etc_hosts` (method, line 786) `def test_resolved_etc_hosts(self)`
  - `test_transient_hostname` (method, line 850) `def test_transient_hostname(self)`
  - `test_transient_hostname_with_static` (method, line 888) `def test_transient_hostname_with_static(self)`
  - `setUp` (method, line 925) `def setUp(self)`
  - `create_iface` (method, line 929) `def create_iface(self, ipv6, dhcpserver_opts)`
  - `shutdown_iface` (method, line 1013) `def shutdown_iface(self)`
  - `print_server_log` (method, line 1023) `def print_server_log(self)`
  - `test_hotplug_dhcp_ip6` (method, line 1029) `def test_hotplug_dhcp_ip6(self)`
  - `test_coldplug_dhcp_ip6` (method, line 1033) `def test_coldplug_dhcp_ip6(self)`
  - `test_search_domains` (method, line 1036) `def test_search_domains(self)`
  - `test_dropin` (method, line 1067) `def test_dropin(self)`
  - `test_dhcp_timezone` (method, line 1108) `def test_dhcp_timezone(self)`
  - `tearDown` (method, line 1146) `def tearDown(self)`
  - `test_basic_matching` (method, line 1151) `def test_basic_matching(self)`
  - `test_inverted_matching` (method, line 1163) `def test_inverted_matching(self)`
  - `setUp` (method, line 1184) `def setUp(self)`
  - `tearDown` (method, line 1204) `def tearDown(self)`
  - `create_iface` (method, line 1209) `def create_iface(self)`
  - `test_unmanaged_setting` (method, line 1214) `def test_unmanaged_setting(self)`
  - `test_unmanaged_setting_coldplug` (method, line 1223) `def test_unmanaged_setting_coldplug(self)`
  - `test_catchall_config` (method, line 1232) `def test_catchall_config(self)`
  - `test_catchall_config_coldplug` (method, line 1243) `def test_catchall_config_coldplug(self)`
  - `get_tz` (method, line 1111) `def get_tz()`

## test/rule-syntax-check.py
- Layer: business_logic
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  Simple udev rules syntax checker  © 2010 Canonical Ltd. Author: Martin Pitt 
- Language: py

## test/run-unit-tests.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: py
- Symbols:
  - `total` (class, line 19) `class total`
  - `argument_parser` (method, line 25) `def argument_parser()`

## test/sd-script.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  sd-script.py: create LOTS of sd device entries in fake sysfs  (C) 2018 Marti
- Language: py
- Symbols:
  - `d` (function, line 23) `def d(path, mode)`
  - `l` (function, line 26) `def l(path, src)`
  - `f` (function, line 29) `def f(path, mode, contents)`
  - `SD` (class, line 34) `class SD(object)`
  - `MySD` (class, line 136) `class MySD(SD)`
  - `create_part_sysfs` (method, line 290) `def create_part_sysfs(disk, sd, prt)`
  - `create_disk_sysfs` (method, line 309) `def create_disk_sysfs(dsk, first_sg, n)`
  - `_init_from_name` (method, line 39) `def _init_from_name(self, name)`
  - `_init_from_dev` (method, line 55) `def _init_from_dev(self, dev)`
  - `_disk_num` (method, line 63) `def _disk_num(a, b)`
  - `_get_major` (method, line 70) `def _get_major(n)`
  - `_get_minor` (method, line 73) `def _get_minor(n)`
  - `_get_name` (method, line 77) `def _get_name(n)`
  - `_get_dev_t` (method, line 87) `def _get_dev_t(n)`
  - `__init__` (method, line 92) `def __init__(self, arg)`
  - `__cmp__` (method, line 100) `def __cmp__(self, other)`
  - `__eq__` (method, line 103) `def __eq__(self, other)`
  - `__ne__` (method, line 106) `def __ne__(self, other)`
  - `__hash__` (method, line 109) `def __hash__(self)`
  - `__str__` (method, line 112) `def __str__(self)`
  - `major` (method, line 117) `def major(self)`
  - `minor` (method, line 120) `def minor(self)`
  - `devstr` (method, line 123) `def devstr(self)`
  - `namestr` (method, line 127) `def namestr(self)`
  - `longstr` (method, line 130) `def longstr(self)`
  - `subst` (method, line 137) `def subst(self, first_sg)`

## test/sys-script.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  sys-script.py  © 2017 Canonical Ltd. Author: Dan Streetman <dan.streetman@ca
- Language: py
- Symbols:
  - `d` (function, line 12) `def d(path, mode)`
  - `l` (function, line 15) `def l(path, src)`
  - `f` (function, line 18) `def f(path, mode, contents)`

## test/test-bootctl-json.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/test-compare-versions.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/test-fstab-generator.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh

## test/test-network-generator-conversion.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck disable=SC2235
- Language: sh
- Symbols:
  - `run_network_generator` (function, line 47)
  - `check_dhcp` (function, line 70)
  - `check_one_dhcp` (function, line 119)
  - `check_one_interface_dhcp` (function, line 137)
  - `check_one_long` (function, line 158)

## test/test-rpm-macros.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later This test makes some basic checks that RPM macros work correctly. RPM is a si
- Language: sh
- Symbols:
  - `at_exit` (function, line 22)
  - `die` (function, line 34)
  - `mk_mini_spec` (function, line 39)

## test/test-shutdown.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later pylint: disable=broad-except
- Language: py
- Symbols:
  - `run` (function, line 14) `def run(args)`
  - `main` (function, line 119) `def main()`

## test/test-systemctl-enable.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
- Symbols:
  - `cleanup` (function, line 12)
  - `islink` (function, line 18)
  - `check_alias` (function, line 592)

## test/test-systemd-tmpfiles.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  systemd is free software; you can redistribute it and/or modify it under the
- Language: py
- Symbols:
  - `test_line` (function, line 42) `def test_line(line)`
  - `test_invalids` (function, line 50) `def test_invalids()`
  - `test_uninitialized_t` (function, line 80) `def test_uninitialized_t()`
  - `test_content` (function, line 87) `def test_content(line, expected)`
  - `test_valid_specifiers` (function, line 98) `def test_valid_specifiers()`
  - `mkfifo` (function, line 161) `def mkfifo(parent, subpath)`
  - `mkdir` (function, line 168) `def mkdir(parent, subpath)`
  - `symlink` (function, line 174) `def symlink(parent, subpath)`
  - `file` (function, line 183) `def file(parent, subpath)`
  - `valid_symlink` (function, line 190) `def valid_symlink(parent, subpath)`
  - `test_hard_cleanup` (function, line 198) `def test_hard_cleanup()`
  - `test_base64` (function, line 212) `def test_base64()`
  - `test_conditionalized_execute_bit` (function, line 215) `def test_conditionalized_execute_bit()`

## test/test-udev.py
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later  pylint: disable=redefined-outer-name,no-else-return,multiple-imports pylint:
- Language: py
- Symbols:
  - `Device` (class, line 63) `class Device`
  - `listify` (method, line 149) `def listify(f)`
  - `all_block_devs` (method, line 155) `def all_block_devs(exp_func)`
  - `Rules` (class, line 176) `class Rules`
  - `fork_and_run_udev` (method, line 2329) `def fork_and_run_udev(action, rules)`
  - `environment_issue` (method, line 2350) `def environment_issue()`
  - `udev_setup` (method, line 2368) `def udev_setup()`
  - `test_udev` (method, line 2427) `def test_udev(rules, udev_setup)`
  - `check_permissions` (method, line 72) `def check_permissions(self, st)`
  - `check_major_minor` (method, line 96) `def check_major_minor(self, st)`
  - `get_devnode` (method, line 102) `def get_devnode(self)`
  - `check_link_add` (method, line 106) `def check_link_add(self, link, devnode)`
  - `check_link_nonexistent` (method, line 111) `def check_link_nonexistent(self, link, devnode)`
  - `check_add` (method, line 121) `def check_add(self)`
  - `check_link_remove` (method, line 136) `def check_link_remove(self, link)`
  - `check_remove` (method, line 141) `def check_remove(self)`
  - `wrap` (method, line 150) `def wrap()`
  - `new` (method, line 185) `def new(cls, desc)`
  - `generate_devices` (method, line 193) `def generate_devices(self)`
  - `create_rules_file` (method, line 198) `def create_rules_file(self)`

## test/udev-dmi-memory-id-test.sh
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: sh
