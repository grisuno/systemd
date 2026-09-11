# Subsystem: scsi_id

## src/udev/scsi_id/scsi.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_ioctl_command` (struct, line 8)
  - `scsi_id_search_values` (struct, line 70)
  - `DEF_TIMEOUT` (macro, line 18) `#define DEF_TIMEOUT`
  - `SENSE_BUFF_LEN` (macro, line 19) `#define SENSE_BUFF_LEN`
  - `SCSI_INQ_BUFF_LEN` (macro, line 27) `#define SCSI_INQ_BUFF_LEN`
  - `VENDOR_LENGTH` (macro, line 32) `#define VENDOR_LENGTH`
  - `MODEL_LENGTH` (macro, line 33) `#define MODEL_LENGTH`
  - `INQUIRY_CMD` (macro, line 34) `#define INQUIRY_CMD`
  - `INQUIRY_CMDLEN` (macro, line 36) `#define INQUIRY_CMDLEN`
  - `SCSI_ID_VENDOR_SPECIFIC` (macro, line 46) `#define SCSI_ID_VENDOR_SPECIFIC`
  - `SCSI_ID_T10_VENDOR` (macro, line 47) `#define SCSI_ID_T10_VENDOR`
  - `SCSI_ID_EUI_64` (macro, line 48) `#define SCSI_ID_EUI_64`
  - `SCSI_ID_NAA` (macro, line 49) `#define SCSI_ID_NAA`
  - `SCSI_ID_RELPORT` (macro, line 50) `#define SCSI_ID_RELPORT`
  - `SCSI_ID_TGTGROUP` (macro, line 51) `#define SCSI_ID_TGTGROUP`
  - `SCSI_ID_LUNGROUP` (macro, line 52) `#define SCSI_ID_LUNGROUP`
  - `SCSI_ID_MD5` (macro, line 53) `#define SCSI_ID_MD5`
  - `SCSI_ID_NAME` (macro, line 54) `#define SCSI_ID_NAME`
  - `SCSI_ID_NAA_DONT_CARE` (macro, line 60) `#define SCSI_ID_NAA_DONT_CARE`
  - `SCSI_ID_NAA_IEEE_REG` (macro, line 61) `#define SCSI_ID_NAA_IEEE_REG`
  - `SCSI_ID_NAA_IEEE_REG_EXTENDED` (macro, line 62) `#define SCSI_ID_NAA_IEEE_REG_EXTENDED`
  - `SCSI_ID_BINARY` (macro, line 67) `#define SCSI_ID_BINARY`
  - `SCSI_ID_ASCII` (macro, line 68) `#define SCSI_ID_ASCII`
  - `SCSI_CHECK_CONDITION` (macro, line 81) `#define SCSI_CHECK_CONDITION`
  - `SCSI_CONDITION_MET` (macro, line 82) `#define SCSI_CONDITION_MET`
  - `SCSI_BUSY` (macro, line 83) `#define SCSI_BUSY`
  - `SCSI_IMMEDIATE` (macro, line 84) `#define SCSI_IMMEDIATE`
  - `SCSI_IMMEDIATE_CONDITION_MET` (macro, line 85) `#define SCSI_IMMEDIATE_CONDITION_MET`
  - `SCSI_RESERVATION_CONFLICT` (macro, line 86) `#define SCSI_RESERVATION_CONFLICT`
  - `SCSI_COMMAND_TERMINATED` (macro, line 87) `#define SCSI_COMMAND_TERMINATED`
  - `SCSI_TASK_SET_FULL` (macro, line 88) `#define SCSI_TASK_SET_FULL`
  - `SCSI_ACA_ACTIVE` (macro, line 89) `#define SCSI_ACA_ACTIVE`
  - `SCSI_TASK_ABORTED` (macro, line 90) `#define SCSI_TASK_ABORTED`
- Imported by: `src/udev/scsi_id/scsi_serial.c`, `src/udev/scsi_id/scsi_serial.c`

## src/udev/scsi_id/scsi_id.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `set_type` (function, line 55) `static void set_type(unsigned type_num, char *to, size_t len)`
  - `get_file_options` (function, line 103) `static int get_file_options(const char *vendor, const char *model,
                            in...`
  - `startswith` (function, line 181) `startswith(vendor, vendor_in) &&
                           (!model_in || startswith(model, model...`
  - `help` (function, line 217) `static void help(void)`
  - `set_options` (function, line 234) `static int set_options(int argc, char **argv,
                       char *maj_min_dev)`
  - `per_dev_options` (function, line 321) `static int per_dev_options(struct scsi_id_device *dev_scsi, int *good_bad, int *page_code)`
  - `set_inq_values` (function, line 369) `static int set_inq_values(struct scsi_id_device *dev_scsi, const char *path)`
  - `main` (function, line 468) `int main(int argc, char **argv)`
  - `strscpy` (function, line 91) `strscpy(to, len, type);`
  - `log_error_errno` (function, line 115) `log_error_errno(errno, "can't open %s: %m", config_file);`
  - `printf` (function, line 219) `printf("Usage: %s [OPTION...] DEVICE\n\n" "SCSI device identification.\n\n" " -h --help Print this message\n" " --version Print version of the program\n\n" " -d --device= Device node for SG_IO command`
  - `exit` (function, line 266) `exit(EXIT_SUCCESS);`
  - `log_set_target` (function, line 294) `log_set_target(LOG_TARGET_CONSOLE);`
  - `log_set_max_level` (function, line 295) `log_set_max_level(LOG_DEBUG);`
  - `log_open` (function, line 296) `log_open();`
  - `version` (function, line 300) `version();`
  - `assert_not_reached` (function, line 309) `default: assert_not_reached();`
  - `log_error` (function, line 356) `log_error("Unknown page code '%s'", optarg);`
  - `encode_devnode_name` (function, line 378) `encode_devnode_name(dev_scsi->vendor, vendor_enc_str, sizeof(vendor_enc_str));`
  - `udev_replace_whitespace` (function, line 381) `udev_replace_whitespace(dev_scsi->vendor, vendor_str, sizeof(vendor_str)-1);`
  - `udev_replace_chars` (function, line 383) `udev_replace_chars(vendor_str, NULL);`
  - `scsi_get_serial` (function, line 415) `scsi_get_serial(&dev_scsi, maj_min_dev, page_code, MAX_SERIAL_LEN);`
  - `log_setup` (function, line 476) `log_setup();`
  - `assert` (function, line 487) `assert(newargv);`
  - `options` (function, line 496) `* Get command line options (overriding any config file settings). */ if (set_options(argc, argv, maj_min_dev) < 0) exit(EXIT_FAILURE);`
  - `log_close` (function, line 508) `exit: log_close();`
- Depends on: `src/basic/alloc-util.h`, `src/basic/device-nodes.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/shared/udev-util.h`, `src/udev/scsi_id/scsi_id.h`

## src/udev/scsi_id/scsi_id.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_id_device` (struct, line 28)
  - `page_code` (enum, line 58)
  - `scsi_std_inquiry` (function, line 50) `int scsi_std_inquiry(struct scsi_id_device *dev_scsi, const char *devname);`
  - `scsi_get_serial` (function, line 52) `int scsi_get_serial(struct scsi_id_device *dev_scsi, const char *devname, int page_code, int len);`
  - `MAX_PATH_LEN` (macro, line 7) `#define MAX_PATH_LEN`
  - `MAX_ATTR_LEN` (macro, line 14) `#define MAX_ATTR_LEN`
  - `MAX_SERIAL_LEN` (macro, line 20) `#define MAX_SERIAL_LEN`
  - `MAX_BUFFER_LEN` (macro, line 26) `#define MAX_BUFFER_LEN`
- Imported by: `src/udev/scsi_id/scsi_id.c`, `src/udev/scsi_id/scsi_serial.c`

## src/udev/scsi_id/scsi_serial.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `sg_err_category_new` (function, line 84) `static int sg_err_category_new(int scsi_status, int msg_status, int
                             ...`
  - `sg_err_category3` (function, line 135) `static int sg_err_category3(struct sg_io_hdr *hp)`
  - `sg_err_category4` (function, line 141) `static int sg_err_category4(struct sg_io_v4 *hp)`
  - `scsi_dump_sense` (function, line 148) `static int scsi_dump_sense(struct scsi_id_device *dev_scsi,
                           unsigned c...`
  - `scsi_dump` (function, line 227) `static int scsi_dump(struct scsi_id_device *dev_scsi, struct sg_io_hdr *io)`
  - `scsi_dump_v4` (function, line 245) `static int scsi_dump_v4(struct scsi_id_device *dev_scsi, struct sg_io_v4 *io)`
  - `scsi_inquiry` (function, line 264) `static int scsi_inquiry(struct scsi_id_device *dev_scsi, int fd,
                        unsigned...`
  - `do_scsi_page0_inquiry` (function, line 358) `static int do_scsi_page0_inquiry(struct scsi_id_device *dev_scsi, int fd,
                       ...`
  - `append_vendor_model` (function, line 395) `static int append_vendor_model(
                const struct scsi_id_device *dev_scsi,
          ...`
  - `check_fill_0x83_id` (function, line 420) `static int check_fill_0x83_id(struct scsi_id_device *dev_scsi,
                              unsi...`
  - `check_fill_0x83_prespc3` (function, line 529) `static int check_fill_0x83_prespc3(struct scsi_id_device *dev_scsi,
                             ...`
  - `do_scsi_page83_inquiry` (function, line 549) `static int do_scsi_page83_inquiry(struct scsi_id_device *dev_scsi, int fd,
                      ...`
  - `do_scsi_page83_prespc3_inquiry` (function, line 634) `static int do_scsi_page83_prespc3_inquiry(struct scsi_id_device *dev_scsi, int fd,
              ...`
  - `do_scsi_page80_inquiry` (function, line 694) `static int do_scsi_page80_inquiry(struct scsi_id_device *dev_scsi, int fd,
                      ...`
  - `scsi_std_inquiry` (function, line 738) `int scsi_std_inquiry(struct scsi_id_device *dev_scsi, const char *devname)`
  - `scsi_get_serial` (function, line 776) `int scsi_get_serial(struct scsi_id_device *dev_scsi, const char *devname,
                    int...`
  - `log_debug_errno` (function, line 202) `return log_debug_errno(SYNTHETIC_ERRNO(EINVAL), "%s: invalid sense code 0x%x", dev_scsi->kernel, code);`
  - `log_debug` (function, line 205) `log_debug("%s: sense key 0x%x ASC 0x%x ASCQ 0x%x", dev_scsi->kernel, sense_key, asc, ascq);`
  - `memzero` (function, line 283) `memzero(&io_v4, sizeof(struct sg_io_v4));`
  - `assert` (function, line 399) `assert(dev_scsi);`
  - `memcpy` (function, line 411) `memcpy(buf, dev_scsi->vendor, VENDOR_LENGTH);`
  - `sprintf` (function, line 481) `sprintf(tgpt_group,"%x", group);`
  - `strcpy` (function, line 516) `strcpy(serial_short, serial + s);`
  - `strncpy` (function, line 520) `strncpy(wwn, serial + s, 16);`
  - `devices` (function, line 571) `* XXX Some devices (IBM 3542) return all spaces for an identifier if * the LUN is not actually configured. This leads to identifiers of * the form: "1 ". */ /* * Model 4, 5, and (some) model 6 EMC Sym`
  - `format_devnum` (function, line 756) `format_devnum(statbuf.st_rdev, dev_scsi->kernel);`
  - `close` (function, line 771) `out: close(fd);`
  - `usleep_safe` (function, line 790) `usleep_safe(200U*USEC_PER_MSEC + random_u64_range(100U*USEC_PER_MSEC));`
  - `DID_NO_CONNECT` (macro, line 63) `#define DID_NO_CONNECT`
  - `DID_BUS_BUSY` (macro, line 65) `#define DID_BUS_BUSY`
  - `DID_TIME_OUT` (macro, line 66) `#define DID_TIME_OUT`
  - `DID_TRANSPORT_DISRUPTED` (macro, line 67) `#define DID_TRANSPORT_DISRUPTED`
  - `DRIVER_TIMEOUT` (macro, line 68) `#define DRIVER_TIMEOUT`
  - `DRIVER_SENSE` (macro, line 69) `#define DRIVER_SENSE`
  - `SG_ERR_CAT_CLEAN` (macro, line 72) `#define SG_ERR_CAT_CLEAN`
  - `SG_ERR_CAT_MEDIA_CHANGED` (macro, line 73) `#define SG_ERR_CAT_MEDIA_CHANGED`
  - `SG_ERR_CAT_RESET` (macro, line 74) `#define SG_ERR_CAT_RESET`
  - `SG_ERR_CAT_TIMEOUT` (macro, line 75) `#define SG_ERR_CAT_TIMEOUT`
  - `SG_ERR_CAT_RECOVERED` (macro, line 76) `#define SG_ERR_CAT_RECOVERED`
  - `SG_ERR_CAT_NOTSUPPORTED` (macro, line 77) `#define SG_ERR_CAT_NOTSUPPORTED`
  - `SG_ERR_CAT_RETRY` (macro, line 78) `#define SG_ERR_CAT_RETRY`
  - `SG_ERR_CAT_SENSE` (macro, line 79) `#define SG_ERR_CAT_SENSE`
  - `SG_ERR_CAT_OTHER` (macro, line 80) `#define SG_ERR_CAT_OTHER`
- Depends on: `src/basic/devnum-util.h`, `src/basic/hexdecoct.h`, `src/basic/log.h`, `src/basic/random-util.h`, `src/basic/string-util.h`, `src/basic/time-util.h`, `src/include/musl/stdio.h`, `src/include/override/fcntl.h`, `src/include/uapi/linux/hdlc/ioctl.h`, `src/udev/scsi_id/scsi.h`, `src/udev/scsi_id/scsi_id.h`
