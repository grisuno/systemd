# Subsystem: pcrlock

## src/pcrlock/pcrlock-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `tcg_pcr_event2_digests_size` (function, line 9) `static int tcg_pcr_event2_digests_size(
                const TCG_EfiSpecIdEventAlgorithmSize *al...`
  - `FOREACH_ARRAY` (function, line 19) `FOREACH_ARRAY(a, algorithms, n_algorithms)`
  - `validate_firmware_event` (function, line 31) `int validate_firmware_event(
                const TCG_PCR_EVENT2 *event,
                size_t ...`
  - `validate_firmware_header` (function, line 82) `int validate_firmware_header(
                const void *start,
                size_t size,
   ...`
  - `assert` (function, line 16) `assert(algorithms || n_algorithms == 0);`
  - `log_debug` (function, line 130) `log_debug("TPM PC Client Platform Firmware Profile: family %u.%u, revision %u.%u", id->specVersionMajor, id->specVersionMinor, id->specErrata / 100U, id->specErrata % 100U);`
  - `log_notice` (function, line 148) `log_notice("Event log advertises unknown hash algorithm 0x%4x, can't validate.", id->digestSizes[i].algorithmId);`
- Depends on: `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/unaligned.h`, `src/pcrlock/pcrlock-firmware.h`

## src/pcrlock/pcrlock-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `validate_firmware_event` (function, line 6) `int validate_firmware_event( const TCG_PCR_EVENT2 *event, size_t left, const TCG_EfiSpecIdEventAlgorithmSize *algorithms, size_t n_algorithms, const TCG_PCR_EVENT2 **ret_next_event, size_t *ret_left, `
  - `validate_firmware_header` (function, line 16) `int validate_firmware_header( const void *start, size_t size, const TCG_EfiSpecIdEventAlgorithmSize **ret_algorithms, size_t *ret_n_algorithms, const TCG_PCR_EVENT2 **ret_first, size_t *ret_left);`
- Depends on: `src/shared/shared-forward.h`, `src/shared/tpm2-event-log.h`
- Imported by: `src/pcrlock/pcrlock-firmware.c`, `src/pcrlock/pcrlock.c`

## src/pcrlock/pcrlock.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `EventLogRecordBank` (struct, line 142)
  - `EventLogRecord` (struct, line 156)
  - `EventLogRegisterBank` (struct, line 192)
  - `EventLogRegister` (struct, line 197)
  - `EventLogComponentVariant` (struct, line 204)
  - `EventLogComponent` (struct, line 214)
  - `EventLog` (struct, line 221)
  - `MethodMakePolicyParameters` (struct, line 5437)
  - `RecoveryPinMode` (enum, line 65)
  - `EventPayloadValid` (enum, line 148)
  - `EventLogRecordBank` (type_alias, line 133) `typedef struct EventLogRecordBank EventLogRecordBank;`
  - `EventLogRecord` (type_alias, line 135) `typedef struct EventLogRecord EventLogRecord;`
  - `EventLogRegisterBank` (type_alias, line 136) `typedef struct EventLogRegisterBank EventLogRegisterBank;`
  - `EventLogRegister` (type_alias, line 137) `typedef struct EventLogRegister EventLogRegister;`
  - `EventLogComponentVariant` (type_alias, line 138) `typedef struct EventLogComponentVariant EventLogComponentVariant;`
  - `EventLogComponent` (type_alias, line 139) `typedef struct EventLogComponent EventLogComponent;`
  - `EventLog` (type_alias, line 140) `typedef struct EventLog EventLog;`
  - `SectionHashArray` (type_alias, line 3772) `typedef void* SectionHashArray[_UNIFIED_SECTION_MAX * TPM2_N_HASH_ALGORITHMS];`
  - `force` (type_alias, line 5436) `typedef struct MethodMakePolicyParameters { bool force;`
  - `event_log_record_bank_free` (function, line 248) `static EventLogRecordBank *event_log_record_bank_free(EventLogRecordBank *bank)`
  - `event_log_record_free` (function, line 254) `static EventLogRecord *event_log_record_free(EventLogRecord *record)`
  - `event_log_register_done` (function, line 274) `static void event_log_register_done(EventLog *el, EventLogRegister *reg)`
  - `event_log_component_variant_free` (function, line 281) `static EventLogComponentVariant* event_log_component_variant_free(EventLogComponentVariant *variant)`
  - `event_log_component_free` (function, line 298) `static EventLogComponent* event_log_component_free(EventLogComponent *component)`
  - `event_log_free` (function, line 313) `static EventLog* event_log_free(EventLog *el)`
  - `event_log_record_new` (function, line 336) `static EventLogRecord* event_log_record_new(EventLog *el)`
  - `event_log_add_record` (function, line 355) `static int event_log_add_record(
                EventLog *el,
                EventLogRecord **ret)`
  - `event_log_add_algorithm` (function, line 380) `static int event_log_add_algorithm(EventLog *el, uint16_t alg)`
  - `event_log_add_algorithms_from_environment` (function, line 399) `static int event_log_add_algorithms_from_environment(EventLog *el)`
  - `event_log_record_find_bank` (function, line 433) `static EventLogRecordBank *event_log_record_find_bank(
                const EventLogRecord *reco...`
  - `event_log_record_add_bank` (function, line 446) `static int event_log_record_add_bank(
                EventLogRecord *record,
                uin...`
  - `event_log_record_is_stub` (function, line 488) `static bool event_log_record_is_stub(EventLogRecord *rec)`
  - `event_log_record_parse_variable_data` (function, line 509) `static int event_log_record_parse_variable_data(
                EventLogRecord *rec,
           ...`
  - `event_log_record_extract_firmware_description` (function, line 554) `static int event_log_record_extract_firmware_description(EventLogRecord *rec)`
  - `event_log_add_algorithms_from_record` (function, line 870) `static int event_log_add_algorithms_from_record(EventLog *el, EventLogRecord *record)`
  - `LIST_FOREACH` (function, line 879) `LIST_FOREACH(banks, i, record->banks)`
  - `event_log_load_firmware` (function, line 888) `static int event_log_load_firmware(EventLog *el)`
  - `event_log_record_parse_json` (function, line 1015) `static int event_log_record_parse_json(EventLogRecord *record, sd_json_variant *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1063) `JSON_VARIANT_ARRAY_FOREACH(k, x)`
  - `event_log_load_userspace` (function, line 1145) `static int event_log_load_userspace(EventLog *el)`
  - `event_log_new` (function, line 1231) `static EventLog *event_log_new(void)`
  - `event_log_load` (function, line 1245) `static int event_log_load(EventLog *el)`
  - `event_log_read_pcrs` (function, line 1261) `static int event_log_read_pcrs(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1271) `FOREACH_ARRAY(rr, el->registers, TPM2_PCRS_MAX)`
  - `FOREACH_ARRAY` (function, line 1290) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)`
  - `event_log_initial_pcr_state` (function, line 1299) `static void event_log_initial_pcr_state(EventLog *el, uint32_t pcr, size_t size, TPM2B_DIGEST *ret)`
  - `event_log_calculate_pcrs` (function, line 1329) `static int event_log_calculate_pcrs(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1355) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `event_log_record_validate_hash_firmware` (function, line 1402) `static int event_log_record_validate_hash_firmware(
                EventLogRecord *record,
     ...`
  - `event_log_record_validate_hash_userspace` (function, line 1511) `static int event_log_record_validate_hash_userspace(
                EventLogRecord *record,
    ...`
  - `event_log_validate_record_hashes` (function, line 1559) `static int event_log_validate_record_hashes(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1566) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 1568) `LIST_FOREACH(banks, bank, (*rr)->banks)`
  - `event_log_component_cmp` (function, line 1588) `static int event_log_component_cmp(EventLogComponent *const*a, EventLogComponent *const*b)`
  - `event_log_find_component` (function, line 1594) `static EventLogComponent *event_log_find_component(EventLog *el, const char *id)`
  - `event_log_add_component` (function, line 1614) `static int event_log_add_component(EventLog *el, const char *id, EventLogComponent **ret)`
  - `event_log_record_equal` (function, line 1650) `static int event_log_record_equal(const EventLogRecord *a, const EventLogRecord *b)`
  - `event_log_add_component_file` (function, line 1676) `static int event_log_add_component_file(EventLog *el, EventLogComponent *component, const char *p...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1747) `JSON_VARIANT_ARRAY_FOREACH(rj, records)`
  - `event_log_add_component_dir` (function, line 1770) `static int event_log_add_component_dir(EventLog *el, const char *path, char **base_search)`
  - `STRV_FOREACH` (function, line 1797) `STRV_FOREACH(b, base_search)`
  - `STRV_FOREACH` (function, line 1815) `STRV_FOREACH(f, files)`
  - `event_log_load_components` (function, line 1824) `static int event_log_load_components(EventLog *el)`
  - `STRV_FOREACH` (function, line 1844) `STRV_FOREACH(f, files)`
  - `event_log_unload_empty_components` (function, line 1858) `static void event_log_unload_empty_components(EventLog *el)`
  - `event_log_validate_fully_recognized` (function, line 1883) `static int event_log_validate_fully_recognized(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1888) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `event_log_match_component_variant` (function, line 1911) `static int event_log_match_component_variant(
                EventLog *el,
                size_...`
  - `event_log_component_variant_pcrs` (function, line 1955) `static uint32_t event_log_component_variant_pcrs(EventLogComponentVariant *i)`
  - `FOREACH_ARRAY` (function, line 1962) `FOREACH_ARRAY(rr, i->records, i->n_records)`
  - `event_log_component_pcrs` (function, line 1973) `static uint32_t event_log_component_pcrs(EventLogComponent *c)`
  - `event_log_map_components` (function, line 1986) `static int event_log_map_components(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1993) `FOREACH_ARRAY(cc, el->components, el->n_components)`
  - `FOREACH_ARRAY` (function, line 2000) `FOREACH_ARRAY(ii, c->variants, c->n_variants)`
  - `ansi_true_color` (function, line 2056) `static const char *ansi_true_color(uint8_t r, uint8_t g, uint8_t b, char ret[static ANSI_TRUE_COL...`
  - `color_for_pcr` (function, line 2061) `static char *color_for_pcr(EventLog *el, uint32_t pcr)`
  - `add_algorithm_columns` (function, line 2078) `static int add_algorithm_columns(
                EventLog *el,
                Table *table,
   ...`
  - `FOREACH_ARRAY` (function, line 2089) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `show_log_table` (function, line 2127) `static int show_log_table(EventLog *el, sd_json_variant **ret_variant)`
  - `FOREACH_ARRAY` (function, line 2171) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `FOREACH_ARRAY` (function, line 2214) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `is_unset_pcr` (function, line 2257) `static bool is_unset_pcr(const void *value, size_t size)`
  - `event_log_pcr_checks_out` (function, line 2261) `static bool event_log_pcr_checks_out(const EventLog *el, const EventLogRegister *reg)`
  - `show_pcr_table` (function, line 2273) `static int show_pcr_table(EventLog *el, sd_json_variant **ret_variant)`
  - `event_determine_primary_algorithm` (function, line 2427) `static int event_determine_primary_algorithm(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 2436) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `event_log_load_and_process` (function, line 2450) `static int event_log_load_and_process(EventLog **ret)`
  - `verb_show_log` (function, line 2496) `static int verb_show_log(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_to_cel` (function, line 2538) `static int event_log_record_to_cel(EventLogRecord *record, uint64_t *recnum, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2548) `LIST_FOREACH(banks, bank, record->banks)`
  - `verb_show_cel` (function, line 2609) `static int verb_show_cel(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 2625) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `verb_list_components` (function, line 2644) `static int verb_list_components(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 2674) `FOREACH_ARRAY(c, el->components, el->n_components)`
  - `FOREACH_ARRAY` (function, line 2713) `FOREACH_ARRAY(variant, (*c)->variants, (*c)->n_variants)`
  - `event_log_pcr_mask_checks_out` (function, line 2738) `static int event_log_pcr_mask_checks_out(EventLog *el, uint32_t mask)`
  - `make_pcrlock_record` (function, line 2753) `static int make_pcrlock_record(
                uint32_t pcr,
                const void *data,
 ...`
  - `FOREACH_ARRAY` (function, line 2770) `FOREACH_ARRAY(pa, tpm2_hash_algorithms, TPM2_N_HASH_ALGORITHMS)`
  - `evp_md_ctx_free_all` (function, line 2807) `static void evp_md_ctx_free_all(EVP_MD_CTX *(*md)[TPM2_N_HASH_ALGORITHMS])`
  - `make_pcrlock_record_from_stream` (function, line 2814) `static int make_pcrlock_record_from_stream(
                uint32_t pcr_mask,
                FI...`
  - `pcrlock_path` (function, line 2901) `static const char *pcrlock_path(const char *default_pcrlock_path)`
  - `write_pcrlock` (function, line 2905) `static int write_pcrlock(sd_json_variant *array, const char *default_pcrlock_path)`
  - `unlink_pcrlock` (function, line 2944) `static int unlink_pcrlock(const char *default_pcrlock_path)`
  - `verb_lock_raw` (function, line 2964) `static int verb_lock_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_simple` (function, line 2985) `static int verb_unlock_simple(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_secureboot_policy` (function, line 2989) `static int verb_lock_secureboot_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ELEMENT` (function, line 3010) `FOREACH_ELEMENT(vv, variables)`
  - `verb_unlock_secureboot_policy` (function, line 3062) `static int verb_unlock_secureboot_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_is_secureboot_variable` (function, line 3066) `static int event_log_record_is_secureboot_variable(EventLogRecord *rec, sd_id128_t uuid, const ch...`
  - `event_log_record_is_secureboot_authority` (function, line 3098) `static bool event_log_record_is_secureboot_authority(EventLogRecord *rec)`
  - `event_log_ensure_secureboot_consistency` (function, line 3113) `static int event_log_ensure_secureboot_consistency(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 3137) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `verb_lock_secureboot_authority` (function, line 3183) `static int verb_lock_secureboot_authority(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3233) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 3242) `LIST_FOREACH(banks, bank, rec->banks)`
  - `verb_unlock_secureboot_authority` (function, line 3262) `static int verb_unlock_secureboot_authority(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_gpt` (function, line 3266) `static int verb_lock_gpt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_gpt` (function, line 3379) `static int verb_unlock_gpt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_is_separator` (function, line 3383) `static bool event_log_record_is_separator(const EventLogRecord *rec)`
  - `event_log_record_is_action_calling_efi_app` (function, line 3397) `static int event_log_record_is_action_calling_efi_app(const EventLogRecord *rec)`
  - `enable_json_sse` (function, line 3424) `static void enable_json_sse(void)`
  - `verb_lock_firmware` (function, line 3438) `static int verb_lock_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3504) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 3533) `LIST_FOREACH(banks, bank, rec->banks)`
  - `verb_unlock_firmware` (function, line 3557) `static int verb_unlock_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_machine_id` (function, line 3583) `static int verb_lock_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_machine_id` (function, line 3603) `static int verb_unlock_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `pcrlock_file_system_path` (function, line 3607) `static int pcrlock_file_system_path(const char *normalized_path, char **ret)`
  - `verb_lock_file_system` (function, line 3634) `static int verb_lock_file_system(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 3659) `STRV_FOREACH(p, paths)`
  - `verb_unlock_file_system` (function, line 3687) `static int verb_unlock_file_system(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 3698) `STRV_FOREACH(p, paths)`
  - `verb_lock_pe` (function, line 3717) `static int verb_lock_pe(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3740) `FOREACH_ARRAY(pa, tpm2_hash_algorithms, TPM2_N_HASH_ALGORITHMS)`
  - `section_hashes_array_done` (function, line 3774) `static void section_hashes_array_done(SectionHashArray *array)`
  - `verb_lock_uki` (function, line 3781) `static int verb_lock_uki(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_kernel_cmdline` (function, line 3876) `static int verb_lock_kernel_cmdline(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_kernel_cmdline` (function, line 3913) `static int verb_unlock_kernel_cmdline(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_kernel_initrd` (function, line 3917) `static int verb_lock_kernel_initrd(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_kernel_initrd` (function, line 3940) `static int verb_unlock_kernel_initrd(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_reduce_to_safe_pcrs` (function, line 3944) `static int event_log_reduce_to_safe_pcrs(EventLog *el, uint32_t *pcrs)`
  - `pcr_prediction_add_result` (function, line 4007) `static int pcr_prediction_add_result(
                Tpm2PCRPrediction *context,
               ...`
  - `evp_from_tpm2_alg` (function, line 4035) `static const EVP_MD* evp_from_tpm2_alg(uint16_t alg)`
  - `event_log_component_variant_calculate` (function, line 4045) `static int event_log_component_variant_calculate(
                Tpm2PCRPredictionResult *result...`
  - `FOREACH_ARRAY` (function, line 4053) `FOREACH_ARRAY(rr, variant->records, variant->n_records)`
  - `event_log_predict_pcrs` (function, line 4111) `static int event_log_predict_pcrs(
                EventLog *el,
                Tpm2PCRPredictio...`
  - `FOREACH_ARRAY` (function, line 4145) `FOREACH_ARRAY(ii, component->variants, component->n_variants)`
  - `event_log_calculate_component_combinations` (function, line 4190) `static ssize_t event_log_calculate_component_combinations(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 4194) `FOREACH_ARRAY(cc, el->components, el->n_components)`
  - `event_log_show_predictions` (function, line 4208) `static int event_log_show_predictions(Tpm2PCRPrediction *context, uint16_t alg)`
  - `ORDERED_SET_FOREACH` (function, line 4261) `ORDERED_SET_FOREACH(result, context->results[pcr])`
  - `tpm2_pcr_prediction_run` (function, line 4288) `static int tpm2_pcr_prediction_run(
                EventLog *el,
                Tpm2PCRPredicti...`
  - `verb_predict` (function, line 4324) `static int verb_predict(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `remove_policy_file` (function, line 4353) `static int remove_policy_file(const char *path)`
  - `determine_boot_policy_file` (function, line 4367) `static int determine_boot_policy_file(char **ret_path, char **ret_credential_name)`
  - `write_boot_policy_file` (function, line 4432) `static int write_boot_policy_file(const char *json_text)`
  - `make_policy` (function, line 4475) `static int make_policy(bool force, RecoveryPinMode recovery_pin_mode)`
  - `verb_make_policy` (function, line 4903) `static int verb_make_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `undefine_policy_nv_index` (function, line 4913) `static int undefine_policy_nv_index(
                uint32_t nv_index,
                const str...`
  - `remove_policy` (function, line 4964) `static int remove_policy(void)`
  - `verb_remove_policy` (function, line 5003) `static int verb_remove_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `test_tpm2_support_pcrlock` (function, line 5007) `static int test_tpm2_support_pcrlock(Tpm2Support *ret)`
  - `verb_is_supported` (function, line 5037) `static int verb_is_supported(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 5061) `static int help(void)`
  - `verb_help` (function, line 5133) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 5137) `static int parse_argv(int argc, char *argv[])`
  - `pcrlock_main` (function, line 5357) `static int pcrlock_main(int argc, char *argv[])`
  - `vl_method_read_event_log` (function, line 5397) `static int vl_method_read_event_log(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `FOREACH_ARRAY` (function, line 5422) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `vl_method_make_policy` (function, line 5440) `static int vl_method_make_policy(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `vl_method_remove_policy` (function, line 5463) `static int vl_method_remove_policy(sd_varlink *link, sd_json_variant *parameters, sd_varlink_meth...`
  - `run` (function, line 5479) `static int run(int argc, char *argv[])`
  - `STATIC_DESTRUCTOR_REGISTER` (function, line 90) `STATIC_DESTRUCTOR_REGISTER(arg_components, strv_freep);`
  - `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN` (function, line 131) `DEFINE_PRIVATE_STRING_TABLE_LOOKUP_FROM_STRING_WITH_BOOLEAN(recovery_pin_mode, RecoveryPinMode, RECOVERY_PIN_QUERY);`
  - `LIST_FIELDS` (function, line 145) `LIST_FIELDS(EventLogRecordBank, banks);`
  - `LIST_HEAD` (function, line 183) `LIST_HEAD(EventLogRecordBank, banks);`
  - `mfree` (function, line 250) `return mfree(bank);`
  - `DEFINE_TRIVIAL_CLEANUP_FUNC` (function, line 252) `DEFINE_TRIVIAL_CLEANUP_FUNC(EventLogRecordBank*, event_log_record_bank_free);`
  - `free` (function, line 260) `free(record->description);`
  - `sd_json_variant_unref` (function, line 263) `sd_json_variant_unref(record->userspace_content);`
  - `assert` (function, line 276) `assert(reg);`
  - `TAKE_PTR` (function, line 375) `TAKE_PTR(record);`
  - `typesafe_qsort` (function, line 394) `typesafe_qsort(el->algorithms, el->n_algorithms, cmp_uint16);`
  - `LIST_PREPEND` (function, line 478) `LIST_PREPEND(banks, record->banks, bank);`
  - `log_warning_errno` (function, line 580) `log_warning_errno(r, "EFI variable data invalid, ignoring.");`
  - `log_warning` (function, line 595) `log_warning("EFI separator field has wrong size, ignoring.");`
  - `UINT32_C` (function, line 602) `case 0: case UINT32_C(0xffffffff): (void) asprintf(&rec->description, "Separator: Success (0x%02" PRIx32 ")", val);`
  - `log_debug` (function, line 836) `else log_debug("Ignoring device path element type=0x%02x subtype=0x%02x", dp->type, dp->subType);`
  - `assert_cc` (function, line 975) `assert_cc(__builtin_types_compatible_p(uint16_t, typeof(TPMI_ALG_HASH)));`
  - `log_debug_errno` (function, line 1077) `log_debug_errno(na, "Unsupported hash '%s' in userspace event log, ignoring: %m", sd_json_variant_string(a));`
  - `tpm2_tpml_pcr_selection_from_mask` (function, line 1285) `tpm2_tpml_pcr_selection_from_mask(TPM2_PCRS_MASK, el->algorithms[a], &selection);`
  - `memzero` (function, line 1310) `case 0: memzero(ret->buffer, ret->size-1);`
  - `memset` (function, line 1322) `memset(ret->buffer, 0xffu, ret->size);`
  - `assert_not_reached` (function, line 1324) `default: assert_not_reached();`
  - `assert_se` (function, line 1343) `assert_se(a = tpm2_hash_alg_to_string(el->algorithms[i]));`
  - `strcmp` (function, line 1591) `return strcmp(x->id, y->id);`
  - `STRV_MAKE` (function, line 1833) `STRV_MAKE("/etc/pcrlock.d", "/run/pcrlock.d", "/var/lib/pcrlock.d", "/usr/local/lib/pcrlock.d", "/usr/lib/pcrlock.d");`
  - `log_notice` (function, line 1873) `log_notice("Component '%s' has no defined variants, removing.", c->id);`
  - `memmove` (function, line 1876) `memmove(el->components + i, el->components + i + 1, (el->n_components - i - 1) * sizeof(el->components[0]));`
  - `log_info` (function, line 2027) `log_info("Didn't find component '%s' in event log, but irrelevant for location window, ignoring.", c->id);`
  - `hsv_to_rgb` (function, line 2071) `hsv_to_rgb(360.0 / (TPM2_PCRS_MAX - 1) * pcr, 100, 90, &r, &g, &b);`
  - `table_set_ersatz_string` (function, line 2137) `table_set_ersatz_string(table, TABLE_ERSATZ_DASH);`
  - `EVENT_LOG_RECORD_IS_NV_INDEX` (function, line 2181) `else if EVENT_LOG_RECORD_IS_NV_INDEX(record) r = table_add_many(table, TABLE_UINT32_HEX_0x, record->nv_index, TABLE_EMPTY, TABLE_EMPTY);`
  - `EVENT_LOG_RECORD_IS_USERSPACE` (function, line 2235) `EVENT_LOG_RECORD_IS_USERSPACE(record) ? "U" : NULL, TABLE_PATH_BASENAME, record->source, TABLE_PATH_BASENAME, record->n_mapped > 0 ? record->mapped[0]->component->id : NULL, TABLE_STRING, record->desc`
  - `memeqzero` (function, line 2259) `return memeqzero(value, size) || memeqbyte(0xffu, value, size);`
  - `SD_JSON_BUILD_PAIR_VARIANT` (function, line 2526) `SD_JSON_BUILD_PAIR_VARIANT("log", log_table), SD_JSON_BUILD_PAIR_VARIANT("pcrs", pcr_table));`
  - `SD_JSON_BUILD_PAIR_STRING` (function, line 2552) `SD_JSON_BUILD_PAIR_STRING("hashAlg", tpm2_hash_alg_to_string(bank->algorithm)), SD_JSON_BUILD_PAIR_HEX("digest", bank->hash.buffer, bank->hash.size));`
  - `log_oom` (function, line 2580) `return log_oom();`
  - `SD_JSON_BUILD_PAIR_CONDITION` (function, line 2598) `SD_JSON_BUILD_PAIR_CONDITION(EVENT_LOG_RECORD_IS_PCR(record), "pcr", SD_JSON_BUILD_UNSIGNED(record->pcr)), SD_JSON_BUILD_PAIR_CONDITION(EVENT_LOG_RECORD_IS_NV_INDEX(record), "nv_index", SD_JSON_BUILD_`
  - `sd_json_variant_dump` (function, line 2640) `sd_json_variant_dump(array, arg_json_format_flags|SD_JSON_FORMAT_EMPTY_ARRAY, stdout, NULL);`
  - `printf` (function, line 2732) `else printf("\n%zu components listed.\n", table_get_rows(table) - 1);`
  - `SD_JSON_BUILD_PAIR_UNSIGNED` (function, line 2800) `SD_JSON_BUILD_PAIR_UNSIGNED("pcr", pcr), SD_JSON_BUILD_PAIR_VARIANT("digests", digests));`
  - `efi_id128_to_guid` (function, line 3047) `efi_id128_to_guid(vv->id, vdata->variableName);`
  - `memcpy` (function, line 3049) `memcpy(mempcpy(vdata->unicodeName, name16, name16_bytes), data, data_size);`
  - `streq` (function, line 3095) `return streq(found_name, name);`
  - `unaligned_write_le64` (function, line 3364) `unaligned_write_le64(n_measured_entries, unaligned_read_le64(n_measured_entries) + 1);`
  - `FLAGS_SET` (function, line 3544) `FLAGS_SET(separator_seen_mask, bit) ? &array_late : &array_early, SD_JSON_BUILD_PAIR_UNSIGNED("pcr", rec->pcr), SD_JSON_BUILD_PAIR_VARIANT("digests", digests));`
  - `delete_trailing_chars` (function, line 3891) `delete_trailing_chars(cmdline, "\n");`
  - `EVP_get_digestbyname` (function, line 4042) `return EVP_get_digestbyname(name);`
  - `pager_open` (function, line 4213) `pager_open(arg_pager_flags);`
  - `tpm2_hash_alg_to_string` (function, line 4234) `tpm2_hash_alg_to_string(tpm2_hash_algorithms[i]), aj);`
  - `ascii_strlower` (function, line 4275) `ascii_strlower(aa);`
  - `log_error_errno` (function, line 4360) `return log_error_errno(errno, "Failed to remove policy file '%s': %m", path);`
  - `now` (function, line 4451) `now(CLOCK_REALTIME), /* not_after= */ USEC_INFINITY, /* tpm2_device= */ NULL, /* tpm2_hash_pcr_mask= */ 0, /* tpm2_pubkey_path= */ NULL, /* tpm2_pubkey_pcr_mask= */ 0, UID_INVALID, &IOVEC_MAKE_STRING(`
  - `updated` (function, line 4482) `* new prediction is made and the NV index updated (which automatically invalidates any older * policies). * * Whenever we want to lock an encrypted object (for example FDE) against this policy, we'll `
  - `_cleanup_` (function, line 4552) `_cleanup_(iovec_done) struct iovec nv_blob = TAKE_STRUCT(old_policy.nv_handle), nv_public_blob = TAKE_STRUCT(old_policy.nv_public), srk_blob = TAKE_STRUCT(old_policy.srk_handle), pin_public = TAKE_STR`
  - `CLEANUP_ERASE` (function, line 4665) `CLEANUP_ERASE(auth);`
  - `memcpy_safe` (function, line 4729) `memcpy_safe(auth.buffer, secret.iov_base, secret.iov_len);`
  - `IOVEC_MAKE` (function, line 4786) `&IOVEC_MAKE(auth.buffer, auth.size), /* ret_policy_digest= */ NULL);`
  - `RET_GATHER` (function, line 4981) `RET_GATHER(ret, r);`
  - `SET_FLAG` (function, line 5024) `SET_FLAG(s, TPM2_SUPPORT_AUTHORIZE_NV, tpm2_supports_command(tc, TPM2_CC_PolicyAuthorizeNV));`
  - `version` (function, line 5185) `case ARG_VERSION: return version();`
  - `free_and_replace` (function, line 5278) `free_and_replace(arg_location_start, start);`
  - `dispatch_verb` (function, line 5394) `return dispatch_verb(argc, argv, verbs, NULL);`
  - `sd_varlink_reply` (function, line 5460) `return sd_varlink_reply(link, NULL);`
  - `log_setup` (function, line 5482) `log_setup();`
  - `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE` (function, line 5523) `DEFINE_MAIN_FUNCTION_WITH_POSITIVE_FAILURE(run);`
  - `PCRLOCK_SECUREBOOT_POLICY_PATH` (macro, line 97) `#define PCRLOCK_SECUREBOOT_POLICY_PATH`
  - `PCRLOCK_FIRMWARE_CODE_EARLY_PATH` (macro, line 99) `#define PCRLOCK_FIRMWARE_CODE_EARLY_PATH`
  - `PCRLOCK_FIRMWARE_CONFIG_EARLY_PATH` (macro, line 100) `#define PCRLOCK_FIRMWARE_CONFIG_EARLY_PATH`
  - `PCRLOCK_FIRMWARE_CODE_LATE_PATH` (macro, line 101) `#define PCRLOCK_FIRMWARE_CODE_LATE_PATH`
  - `PCRLOCK_FIRMWARE_CONFIG_LATE_PATH` (macro, line 102) `#define PCRLOCK_FIRMWARE_CONFIG_LATE_PATH`
  - `PCRLOCK_GPT_PATH` (macro, line 103) `#define PCRLOCK_GPT_PATH`
  - `PCRLOCK_SECUREBOOT_AUTHORITY_PATH` (macro, line 104) `#define PCRLOCK_SECUREBOOT_AUTHORITY_PATH`
  - `PCRLOCK_KERNEL_CMDLINE_PATH` (macro, line 105) `#define PCRLOCK_KERNEL_CMDLINE_PATH`
  - `PCRLOCK_KERNEL_INITRD_PATH` (macro, line 106) `#define PCRLOCK_KERNEL_INITRD_PATH`
  - `PCRLOCK_MACHINE_ID_PATH` (macro, line 107) `#define PCRLOCK_MACHINE_ID_PATH`
  - `PCRLOCK_ROOT_FILE_SYSTEM_PATH` (macro, line 108) `#define PCRLOCK_ROOT_FILE_SYSTEM_PATH`
  - `PCRLOCK_FILE_SYSTEM_PATH_PREFIX` (macro, line 109) `#define PCRLOCK_FILE_SYSTEM_PATH_PREFIX`
  - `DEFAULT_PCR_MASK` (macro, line 112) `#define DEFAULT_PCR_MASK`
  - `EVENT_LOG_RECORD_IS_FIRMWARE` (macro, line 186) `#define EVENT_LOG_RECORD_IS_FIRMWARE(record)`
  - `EVENT_LOG_RECORD_IS_USERSPACE` (macro, line 188) `#define EVENT_LOG_RECORD_IS_USERSPACE(record)`
  - `EVENT_LOG_RECORD_IS_PCR` (macro, line 189) `#define EVENT_LOG_RECORD_IS_PCR(record)`
  - `EVENT_LOG_RECORD_IS_NV_INDEX` (macro, line 190) `#define EVENT_LOG_RECORD_IS_NV_INDEX(record)`
  - `ANSI_TRUE_COLOR_MAX` (macro, line 2054) `#define ANSI_TRUE_COLOR_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/list.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/basic/unit-name.h`, `src/basic/utf8.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/pcrlock/pcrlock-firmware.h`, `src/shared/ask-password-api.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/color-util.h`, `src/shared/creds-util.h`, `src/shared/efi-api.h`, `src/shared/format-table.h`, `src/shared/gpt.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/parse-argument.h`, `src/shared/pcrextend-util.h`, `src/shared/pe-binary.h`, `src/shared/pretty-print.h`, `src/shared/recovery-key.h`, `src/shared/tpm2-util.h`, `src/shared/varlink-io.systemd.PCRLock.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`
