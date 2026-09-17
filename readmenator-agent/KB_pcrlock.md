# Subsystem: pcrlock

## src/pcrlock/pcrlock-firmware.c
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: c
- Symbols:
  - `tcg_pcr_event2_digests_size` (function, line 10) `static int tcg_pcr_event2_digests_size(
                const TCG_EfiSpecIdEventAlgorithmSize *al...`
  - `FOREACH_ARRAY` (function, line 20) `FOREACH_ARRAY(a, algorithms, n_algorithms)`
  - `validate_firmware_event` (function, line 32) `int validate_firmware_event(
                const TCG_PCR_EVENT2 *event,
                size_t ...`
  - `validate_firmware_header` (function, line 83) `int validate_firmware_header(
                const void *start,
                size_t size,
   ...`
- Depends on: `src/basic/log.h`, `src/basic/memory-util.h`, `src/basic/unaligned.h`, `src/pcrlock/pcrlock-firmware.h`

## src/pcrlock/pcrlock-firmware.h
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later
- Language: h
- Symbols:
  - `validate_firmware_event` (function, line 7) `int validate_firmware_event( const TCG_PCR_EVENT2 *event, size_t left, const TCG_EfiSpecIdEventAlgorithmSize *algorithms, size_t n_algorithms, const TCG_PCR_EVENT2 **ret_next_event, size_t *ret_left, `
  - `validate_firmware_header` (function, line 17) `int validate_firmware_header( const void *start, size_t size, const TCG_EfiSpecIdEventAlgorithmSize **ret_algorithms, size_t *ret_n_algorithms, const TCG_PCR_EVENT2 **ret_first, size_t *ret_left);`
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
  - `event_log_record_bank_free` (function, line 249) `static EventLogRecordBank *event_log_record_bank_free(EventLogRecordBank *bank)`
  - `event_log_record_free` (function, line 255) `static EventLogRecord *event_log_record_free(EventLogRecord *record)`
  - `event_log_register_done` (function, line 275) `static void event_log_register_done(EventLog *el, EventLogRegister *reg)`
  - `event_log_component_variant_free` (function, line 282) `static EventLogComponentVariant* event_log_component_variant_free(EventLogComponentVariant *variant)`
  - `event_log_component_free` (function, line 299) `static EventLogComponent* event_log_component_free(EventLogComponent *component)`
  - `event_log_free` (function, line 314) `static EventLog* event_log_free(EventLog *el)`
  - `event_log_record_new` (function, line 337) `static EventLogRecord* event_log_record_new(EventLog *el)`
  - `event_log_add_record` (function, line 356) `static int event_log_add_record(
                EventLog *el,
                EventLogRecord **ret)`
  - `event_log_add_algorithm` (function, line 381) `static int event_log_add_algorithm(EventLog *el, uint16_t alg)`
  - `event_log_add_algorithms_from_environment` (function, line 400) `static int event_log_add_algorithms_from_environment(EventLog *el)`
  - `event_log_record_find_bank` (function, line 434) `static EventLogRecordBank *event_log_record_find_bank(
                const EventLogRecord *reco...`
  - `event_log_record_add_bank` (function, line 447) `static int event_log_record_add_bank(
                EventLogRecord *record,
                uin...`
  - `event_log_record_is_stub` (function, line 489) `static bool event_log_record_is_stub(EventLogRecord *rec)`
  - `event_log_record_parse_variable_data` (function, line 510) `static int event_log_record_parse_variable_data(
                EventLogRecord *rec,
           ...`
  - `event_log_record_extract_firmware_description` (function, line 555) `static int event_log_record_extract_firmware_description(EventLogRecord *rec)`
  - `event_log_add_algorithms_from_record` (function, line 871) `static int event_log_add_algorithms_from_record(EventLog *el, EventLogRecord *record)`
  - `LIST_FOREACH` (function, line 880) `LIST_FOREACH(banks, i, record->banks)`
  - `event_log_load_firmware` (function, line 889) `static int event_log_load_firmware(EventLog *el)`
  - `event_log_record_parse_json` (function, line 1016) `static int event_log_record_parse_json(EventLogRecord *record, sd_json_variant *j)`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1063) `JSON_VARIANT_ARRAY_FOREACH(k, x)`
  - `event_log_load_userspace` (function, line 1146) `static int event_log_load_userspace(EventLog *el)`
  - `event_log_new` (function, line 1232) `static EventLog *event_log_new(void)`
  - `event_log_load` (function, line 1246) `static int event_log_load(EventLog *el)`
  - `event_log_read_pcrs` (function, line 1262) `static int event_log_read_pcrs(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1272) `FOREACH_ARRAY(rr, el->registers, TPM2_PCRS_MAX)`
  - `FOREACH_ARRAY` (function, line 1291) `FOREACH_ARRAY(v, pcr_values, n_pcr_values)`
  - `event_log_initial_pcr_state` (function, line 1300) `static void event_log_initial_pcr_state(EventLog *el, uint32_t pcr, size_t size, TPM2B_DIGEST *ret)`
  - `event_log_calculate_pcrs` (function, line 1330) `static int event_log_calculate_pcrs(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1356) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `event_log_record_validate_hash_firmware` (function, line 1403) `static int event_log_record_validate_hash_firmware(
                EventLogRecord *record,
     ...`
  - `event_log_record_validate_hash_userspace` (function, line 1512) `static int event_log_record_validate_hash_userspace(
                EventLogRecord *record,
    ...`
  - `event_log_validate_record_hashes` (function, line 1560) `static int event_log_validate_record_hashes(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1567) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 1569) `LIST_FOREACH(banks, bank, (*rr)->banks)`
  - `event_log_component_cmp` (function, line 1589) `static int event_log_component_cmp(EventLogComponent *const*a, EventLogComponent *const*b)`
  - `event_log_find_component` (function, line 1595) `static EventLogComponent *event_log_find_component(EventLog *el, const char *id)`
  - `event_log_add_component` (function, line 1615) `static int event_log_add_component(EventLog *el, const char *id, EventLogComponent **ret)`
  - `event_log_record_equal` (function, line 1651) `static int event_log_record_equal(const EventLogRecord *a, const EventLogRecord *b)`
  - `event_log_add_component_file` (function, line 1677) `static int event_log_add_component_file(EventLog *el, EventLogComponent *component, const char *p...`
  - `JSON_VARIANT_ARRAY_FOREACH` (function, line 1748) `JSON_VARIANT_ARRAY_FOREACH(rj, records)`
  - `event_log_add_component_dir` (function, line 1771) `static int event_log_add_component_dir(EventLog *el, const char *path, char **base_search)`
  - `STRV_FOREACH` (function, line 1798) `STRV_FOREACH(b, base_search)`
  - `STRV_FOREACH` (function, line 1816) `STRV_FOREACH(f, files)`
  - `event_log_load_components` (function, line 1825) `static int event_log_load_components(EventLog *el)`
  - `STRV_FOREACH` (function, line 1845) `STRV_FOREACH(f, files)`
  - `event_log_unload_empty_components` (function, line 1859) `static void event_log_unload_empty_components(EventLog *el)`
  - `event_log_validate_fully_recognized` (function, line 1884) `static int event_log_validate_fully_recognized(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1889) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `event_log_match_component_variant` (function, line 1912) `static int event_log_match_component_variant(
                EventLog *el,
                size_...`
  - `event_log_component_variant_pcrs` (function, line 1956) `static uint32_t event_log_component_variant_pcrs(EventLogComponentVariant *i)`
  - `FOREACH_ARRAY` (function, line 1963) `FOREACH_ARRAY(rr, i->records, i->n_records)`
  - `event_log_component_pcrs` (function, line 1974) `static uint32_t event_log_component_pcrs(EventLogComponent *c)`
  - `event_log_map_components` (function, line 1987) `static int event_log_map_components(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 1994) `FOREACH_ARRAY(cc, el->components, el->n_components)`
  - `FOREACH_ARRAY` (function, line 2001) `FOREACH_ARRAY(ii, c->variants, c->n_variants)`
  - `ansi_true_color` (function, line 2057) `static const char *ansi_true_color(uint8_t r, uint8_t g, uint8_t b, char ret[static ANSI_TRUE_COL...`
  - `color_for_pcr` (function, line 2062) `static char *color_for_pcr(EventLog *el, uint32_t pcr)`
  - `add_algorithm_columns` (function, line 2079) `static int add_algorithm_columns(
                EventLog *el,
                Table *table,
   ...`
  - `FOREACH_ARRAY` (function, line 2090) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `show_log_table` (function, line 2128) `static int show_log_table(EventLog *el, sd_json_variant **ret_variant)`
  - `FOREACH_ARRAY` (function, line 2172) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `FOREACH_ARRAY` (function, line 2215) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `is_unset_pcr` (function, line 2258) `static bool is_unset_pcr(const void *value, size_t size)`
  - `event_log_pcr_checks_out` (function, line 2262) `static bool event_log_pcr_checks_out(const EventLog *el, const EventLogRegister *reg)`
  - `show_pcr_table` (function, line 2274) `static int show_pcr_table(EventLog *el, sd_json_variant **ret_variant)`
  - `event_determine_primary_algorithm` (function, line 2428) `static int event_determine_primary_algorithm(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 2437) `FOREACH_ARRAY(alg, el->algorithms, el->n_algorithms)`
  - `event_log_load_and_process` (function, line 2451) `static int event_log_load_and_process(EventLog **ret)`
  - `verb_show_log` (function, line 2497) `static int verb_show_log(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_to_cel` (function, line 2539) `static int event_log_record_to_cel(EventLogRecord *record, uint64_t *recnum, sd_json_variant **ret)`
  - `LIST_FOREACH` (function, line 2549) `LIST_FOREACH(banks, bank, record->banks)`
  - `verb_show_cel` (function, line 2610) `static int verb_show_cel(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 2626) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `verb_list_components` (function, line 2645) `static int verb_list_components(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 2675) `FOREACH_ARRAY(c, el->components, el->n_components)`
  - `FOREACH_ARRAY` (function, line 2714) `FOREACH_ARRAY(variant, (*c)->variants, (*c)->n_variants)`
  - `event_log_pcr_mask_checks_out` (function, line 2739) `static int event_log_pcr_mask_checks_out(EventLog *el, uint32_t mask)`
  - `make_pcrlock_record` (function, line 2754) `static int make_pcrlock_record(
                uint32_t pcr,
                const void *data,
 ...`
  - `FOREACH_ARRAY` (function, line 2771) `FOREACH_ARRAY(pa, tpm2_hash_algorithms, TPM2_N_HASH_ALGORITHMS)`
  - `evp_md_ctx_free_all` (function, line 2808) `static void evp_md_ctx_free_all(EVP_MD_CTX *(*md)[TPM2_N_HASH_ALGORITHMS])`
  - `make_pcrlock_record_from_stream` (function, line 2815) `static int make_pcrlock_record_from_stream(
                uint32_t pcr_mask,
                FI...`
  - `pcrlock_path` (function, line 2902) `static const char *pcrlock_path(const char *default_pcrlock_path)`
  - `write_pcrlock` (function, line 2906) `static int write_pcrlock(sd_json_variant *array, const char *default_pcrlock_path)`
  - `unlink_pcrlock` (function, line 2945) `static int unlink_pcrlock(const char *default_pcrlock_path)`
  - `verb_lock_raw` (function, line 2965) `static int verb_lock_raw(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_simple` (function, line 2986) `static int verb_unlock_simple(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_secureboot_policy` (function, line 2990) `static int verb_lock_secureboot_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ELEMENT` (function, line 3011) `FOREACH_ELEMENT(vv, variables)`
  - `verb_unlock_secureboot_policy` (function, line 3063) `static int verb_unlock_secureboot_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_is_secureboot_variable` (function, line 3067) `static int event_log_record_is_secureboot_variable(EventLogRecord *rec, sd_id128_t uuid, const ch...`
  - `event_log_record_is_secureboot_authority` (function, line 3099) `static bool event_log_record_is_secureboot_authority(EventLogRecord *rec)`
  - `event_log_ensure_secureboot_consistency` (function, line 3114) `static int event_log_ensure_secureboot_consistency(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 3138) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `verb_lock_secureboot_authority` (function, line 3184) `static int verb_lock_secureboot_authority(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3234) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 3243) `LIST_FOREACH(banks, bank, rec->banks)`
  - `verb_unlock_secureboot_authority` (function, line 3263) `static int verb_unlock_secureboot_authority(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_gpt` (function, line 3267) `static int verb_lock_gpt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_gpt` (function, line 3380) `static int verb_unlock_gpt(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_record_is_separator` (function, line 3384) `static bool event_log_record_is_separator(const EventLogRecord *rec)`
  - `event_log_record_is_action_calling_efi_app` (function, line 3398) `static int event_log_record_is_action_calling_efi_app(const EventLogRecord *rec)`
  - `enable_json_sse` (function, line 3425) `static void enable_json_sse(void)`
  - `verb_lock_firmware` (function, line 3439) `static int verb_lock_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3505) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `LIST_FOREACH` (function, line 3534) `LIST_FOREACH(banks, bank, rec->banks)`
  - `verb_unlock_firmware` (function, line 3558) `static int verb_unlock_firmware(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_machine_id` (function, line 3584) `static int verb_lock_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_machine_id` (function, line 3604) `static int verb_unlock_machine_id(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `pcrlock_file_system_path` (function, line 3608) `static int pcrlock_file_system_path(const char *normalized_path, char **ret)`
  - `verb_lock_file_system` (function, line 3635) `static int verb_lock_file_system(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 3660) `STRV_FOREACH(p, paths)`
  - `verb_unlock_file_system` (function, line 3688) `static int verb_unlock_file_system(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `STRV_FOREACH` (function, line 3699) `STRV_FOREACH(p, paths)`
  - `verb_lock_pe` (function, line 3718) `static int verb_lock_pe(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `FOREACH_ARRAY` (function, line 3741) `FOREACH_ARRAY(pa, tpm2_hash_algorithms, TPM2_N_HASH_ALGORITHMS)`
  - `section_hashes_array_done` (function, line 3775) `static void section_hashes_array_done(SectionHashArray *array)`
  - `verb_lock_uki` (function, line 3782) `static int verb_lock_uki(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_kernel_cmdline` (function, line 3877) `static int verb_lock_kernel_cmdline(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_kernel_cmdline` (function, line 3914) `static int verb_unlock_kernel_cmdline(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_lock_kernel_initrd` (function, line 3918) `static int verb_lock_kernel_initrd(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `verb_unlock_kernel_initrd` (function, line 3941) `static int verb_unlock_kernel_initrd(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `event_log_reduce_to_safe_pcrs` (function, line 3945) `static int event_log_reduce_to_safe_pcrs(EventLog *el, uint32_t *pcrs)`
  - `pcr_prediction_add_result` (function, line 4008) `static int pcr_prediction_add_result(
                Tpm2PCRPrediction *context,
               ...`
  - `evp_from_tpm2_alg` (function, line 4036) `static const EVP_MD* evp_from_tpm2_alg(uint16_t alg)`
  - `event_log_component_variant_calculate` (function, line 4046) `static int event_log_component_variant_calculate(
                Tpm2PCRPredictionResult *result...`
  - `FOREACH_ARRAY` (function, line 4054) `FOREACH_ARRAY(rr, variant->records, variant->n_records)`
  - `event_log_predict_pcrs` (function, line 4112) `static int event_log_predict_pcrs(
                EventLog *el,
                Tpm2PCRPredictio...`
  - `FOREACH_ARRAY` (function, line 4146) `FOREACH_ARRAY(ii, component->variants, component->n_variants)`
  - `event_log_calculate_component_combinations` (function, line 4191) `static ssize_t event_log_calculate_component_combinations(EventLog *el)`
  - `FOREACH_ARRAY` (function, line 4195) `FOREACH_ARRAY(cc, el->components, el->n_components)`
  - `event_log_show_predictions` (function, line 4209) `static int event_log_show_predictions(Tpm2PCRPrediction *context, uint16_t alg)`
  - `ORDERED_SET_FOREACH` (function, line 4262) `ORDERED_SET_FOREACH(result, context->results[pcr])`
  - `tpm2_pcr_prediction_run` (function, line 4289) `static int tpm2_pcr_prediction_run(
                EventLog *el,
                Tpm2PCRPredicti...`
  - `verb_predict` (function, line 4325) `static int verb_predict(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `remove_policy_file` (function, line 4354) `static int remove_policy_file(const char *path)`
  - `determine_boot_policy_file` (function, line 4368) `static int determine_boot_policy_file(char **ret_path, char **ret_credential_name)`
  - `write_boot_policy_file` (function, line 4433) `static int write_boot_policy_file(const char *json_text)`
  - `make_policy` (function, line 4476) `static int make_policy(bool force, RecoveryPinMode recovery_pin_mode)`
  - `verb_make_policy` (function, line 4904) `static int verb_make_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `undefine_policy_nv_index` (function, line 4914) `static int undefine_policy_nv_index(
                uint32_t nv_index,
                const str...`
  - `remove_policy` (function, line 4965) `static int remove_policy(void)`
  - `verb_remove_policy` (function, line 5004) `static int verb_remove_policy(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `test_tpm2_support_pcrlock` (function, line 5008) `static int test_tpm2_support_pcrlock(Tpm2Support *ret)`
  - `verb_is_supported` (function, line 5038) `static int verb_is_supported(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `help` (function, line 5062) `static int help(void)`
  - `verb_help` (function, line 5134) `static int verb_help(int argc, char *argv[], uintptr_t _data, void *userdata)`
  - `parse_argv` (function, line 5138) `static int parse_argv(int argc, char *argv[])`
  - `pcrlock_main` (function, line 5358) `static int pcrlock_main(int argc, char *argv[])`
  - `vl_method_read_event_log` (function, line 5398) `static int vl_method_read_event_log(sd_varlink *link, sd_json_variant *parameters, sd_varlink_met...`
  - `FOREACH_ARRAY` (function, line 5423) `FOREACH_ARRAY(rr, el->records, el->n_records)`
  - `vl_method_make_policy` (function, line 5441) `static int vl_method_make_policy(sd_varlink *link, sd_json_variant *parameters, sd_varlink_method...`
  - `vl_method_remove_policy` (function, line 5464) `static int vl_method_remove_policy(sd_varlink *link, sd_json_variant *parameters, sd_varlink_meth...`
  - `run` (function, line 5480) `static int run(int argc, char *argv[])`
  - `updated` (function, line 4482) `* new prediction is made and the NV index updated (which automatically invalidates any older * policies). * * Whenever we want to lock an encrypted object (for example FDE) against this policy, we'll `
  - `IOVEC_MAKE` (function, line 4786) `&IOVEC_MAKE(auth.buffer, auth.size), /* ret_policy_digest= */ NULL);`
  - `PCRLOCK_SECUREBOOT_POLICY_PATH` (macro, line 98) `#define PCRLOCK_SECUREBOOT_POLICY_PATH`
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
  - `EVENT_LOG_RECORD_IS_FIRMWARE` (macro, line 187) `#define EVENT_LOG_RECORD_IS_FIRMWARE(record)`
  - `EVENT_LOG_RECORD_IS_USERSPACE` (macro, line 188) `#define EVENT_LOG_RECORD_IS_USERSPACE(record)`
  - `EVENT_LOG_RECORD_IS_PCR` (macro, line 189) `#define EVENT_LOG_RECORD_IS_PCR(record)`
  - `EVENT_LOG_RECORD_IS_NV_INDEX` (macro, line 190) `#define EVENT_LOG_RECORD_IS_NV_INDEX(record)`
  - `ANSI_TRUE_COLOR_MAX` (macro, line 2055) `#define ANSI_TRUE_COLOR_MAX`
- Depends on: `src/basic/alloc-util.h`, `src/basic/bitfield.h`, `src/basic/chase.h`, `src/basic/conf-files.h`, `src/basic/efivars.h`, `src/basic/env-util.h`, `src/basic/errno-util.h`, `src/basic/escape.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/format-util.h`, `src/basic/fs-util.h`, `src/basic/hexdecoct.h`, `src/basic/initrd-util.h`, `src/basic/list.h`, `src/basic/ordered-set.h`, `src/basic/parse-util.h`, `src/basic/path-util.h`, `src/basic/proc-cmdline.h`, `src/basic/sort-util.h`, `src/basic/string-table.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/time-util.h`, `src/basic/unaligned.h`, `src/basic/unit-name.h`, `src/basic/utf8.h`, `src/fundamental/tpm2-pcr.h`, `src/include/musl/getopt.h`, `src/libsystemd/sd-json/json-util.h`, `src/libsystemd/sd-varlink/varlink-util.h`, `src/pcrlock/pcrlock-firmware.h`, `src/shared/ask-password-api.h`, `src/shared/blockdev-util.h`, `src/shared/boot-entry.h`, `src/shared/color-util.h`, `src/shared/creds-util.h`, `src/shared/efi-api.h`, `src/shared/format-table.h`, `src/shared/gpt.h`, `src/shared/label-util.h`, `src/shared/main-func.h`, `src/shared/mkdir-label.h`, `src/shared/parse-argument.h`, `src/shared/pcrextend-util.h`, `src/shared/pe-binary.h`, `src/shared/pretty-print.h`, `src/shared/recovery-key.h`, `src/shared/tpm2-util.h`, `src/shared/varlink-io.systemd.PCRLock.h`, `src/shared/verbs.h`, `src/systemd/sd-device.h`, `src/systemd/sd-json.h`, `src/systemd/sd-varlink.h`
