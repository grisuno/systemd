# Subsystem: busctl

## src/busctl/busctl-introspect.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Context` (struct, line 14)
  - `context_reset_member` (function, line 30) `static void context_reset_member(Context *c)`
  - `context_reset_interface` (function, line 40) `static void context_reset_interface(Context *c)`
  - `parse_xml_annotation` (function, line 47) `static int parse_xml_annotation(Context *context, uint64_t *flags)`
  - `parse_xml_node` (function, line 154) `static int parse_xml_node(Context *context, const char *prefix, unsigned n_depth)`
  - `parse_xml_introspect` (function, line 678) `int parse_xml_introspect(const char *prefix, const char *xml, const XMLIntrospectOps *ops, void *...`
  - `NODE_DEPTH_MAX` (macro, line 11)

## src/busctl/busctl-introspect.h
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `XMLIntrospectOps` (struct, line 6)

## src/busctl/busctl.c
- Layer: infrastructure
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `Member` (struct, line 743)
  - `acquire_bus` (function, line 81) `static int acquire_bus(bool set_monitor, sd_bus **ret)`
  - `notify_bus_error` (function, line 169) `static void notify_bus_error(const sd_bus_error *error)`
  - `verb_list_bus_names` (function, line 177) `static int verb_list_bus_names(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 216) `STRV_FOREACH(i, acquired)`
  - `STRV_FOREACH` (function, line 222) `STRV_FOREACH(i, activatable)`
  - `HASHMAP_FOREACH_KEY` (function, line 277) `HASHMAP_FOREACH_KEY(v, k, names)`
  - `print_subtree` (function, line 394) `static void print_subtree(const char *prefix, const char *path, char **l)`
  - `print_tree` (function, line 441) `static void print_tree(char **l)`
  - `on_path` (function, line 452) `static int on_path(const char *path, void *userdata)`
  - `find_nodes` (function, line 463) `static int find_nodes(sd_bus *bus, const char *service, const char *path, Set *paths)`
  - `tree_one` (function, line 492) `static int tree_one(sd_bus *bus, const char *service)`
  - `verb_tree` (function, line 537) `static int verb_tree(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 576) `STRV_FOREACH(name, names)`
  - `format_cmdline` (function, line 595) `static int format_cmdline(sd_bus_message *m, FILE *f, bool needs_space)`
  - `member_hash_func` (function, line 753) `static void member_hash_func(const Member *m, struct siphash *state)`
  - `member_compare_func` (function, line 775) `static int member_compare_func(const Member *x, const Member *y)`
  - `member_free` (function, line 798) `static Member* member_free(Member *m)`
  - `on_interface` (function, line 811) `static int on_interface(const char *interface, uint64_t flags, void *userdata)`
  - `on_method` (function, line 841) `static int on_method(const char *interface, const char *name, const char *signature, const char *...`
  - `on_signal` (function, line 884) `static int on_signal(const char *interface, const char *name, const char *signature, uint64_t fla...`
  - `on_property` (function, line 923) `static int on_property(const char *interface, const char *name, const char *signature, bool writa...`
  - `members_flags_to_string` (function, line 970) `static int members_flags_to_string(const Member *m, char **ret)`
  - `verb_introspect` (function, line 996) `static int verb_introspect(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `SET_FOREACH` (function, line 1047) `SET_FOREACH(m, members)`
  - `FOREACH_ARRAY` (function, line 1149) `FOREACH_ARRAY(p, sorted, n)`
  - `message_dump` (function, line 1197) `static int message_dump(sd_bus_message *m, FILE *f)`
  - `message_pcap` (function, line 1209) `static int message_pcap(sd_bus_message *m, FILE *f)`
  - `message_json` (function, line 1221) `static int message_json(sd_bus_message *m, FILE *f)`
  - `monitor` (function, line 1238) `static int monitor(int argc, char **argv, int (*dump)(sd_bus_message *m, FILE *f))`
  - `STRV_FOREACH` (function, line 1268) `STRV_FOREACH(i, argv+1)`
  - `STRV_FOREACH` (function, line 1292) `STRV_FOREACH(i, arg_matches)`
  - `verb_monitor` (function, line 1383) `static int verb_monitor(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_capture` (function, line 1387) `static int verb_capture(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_status` (function, line 1414) `static int verb_status(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `message_append_cmdline` (function, line 1469) `static int message_append_cmdline(sd_bus_message *m, const char *signature, FDSet **passed_fdset,...`
  - `bus_message_dump` (function, line 1717) `static int bus_message_dump(sd_bus_message *m, uint64_t flags)`
  - `verb_call` (function, line 1784) `static int verb_call(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_emit_signal` (function, line 1851) `static int verb_emit_signal(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_get_property` (function, line 1896) `static int verb_get_property(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 1912) `STRV_FOREACH(i, argv + 4)`
  - `on_bus_signal` (function, line 1933) `static int on_bus_signal(sd_bus_message *msg, void *userdata, sd_bus_error *ret_error)`
  - `verb_wait_signal` (function, line 1954) `static int verb_wait_signal(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_set_property` (function, line 2002) `static int verb_set_property(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 2057) `static int help(void)`
  - `verb_help` (function, line 2133) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 2137) `static int parse_argv(int argc, char *argv[])`
  - `busctl_main` (function, line 2405) `static int busctl_main(int argc, char *argv[])`
  - `run` (function, line 2425) `static int run(int argc, char *argv[])`
  - `NAME_IS_ACQUIRED` (macro, line 78)
  - `NAME_IS_ACTIVATABLE` (macro, line 80)

## src/busctl/test-busctl-introspect.c
- Layer: testing
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `on_path` (function, line 307) `static int on_path(const char *path, void *userdata)`
  - `TEST` (function, line 316) `TEST(introspect_on_path)`
