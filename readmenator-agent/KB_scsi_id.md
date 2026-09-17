# Subsystem: scsi_id

## src/udev/scsi_id/scsi.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_ioctl_command` (struct, line 8)
  - `scsi_id_search_values` (struct, line 70)
  - `DEF_TIMEOUT` (macro, line 18) `#define DEF_TIMEOUT`
  - `SENSE_BUFF_LEN` (macro, line 20) `#define SENSE_BUFF_LEN`
  - `SCSI_INQ_BUFF_LEN` (macro, line 27) `#define SCSI_INQ_BUFF_LEN`
  - `VENDOR_LENGTH` (macro, line 32) `#define VENDOR_LENGTH`
  - `MODEL_LENGTH` (macro, line 33) `#define MODEL_LENGTH`
  - `INQUIRY_CMD` (macro, line 35) `#define INQUIRY_CMD`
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
  - `set_type` (function, line 56) `static void set_type(unsigned type_num, char *to, size_t len)`
  - `get_file_options` (function, line 103) `static int get_file_options(const char *vendor, const char *model,
                            in...`
  - `startswith` (function, line 181) `startswith(vendor, vendor_in) &&
                           (!model_in || startswith(model, model...`
  - `help` (function, line 218) `static void help(void)`
  - `set_options` (function, line 235) `static int set_options(int argc, char **argv,
                       char *maj_min_dev)`
  - `per_dev_options` (function, line 322) `static int per_dev_options(struct scsi_id_device *dev_scsi, int *good_bad, int *page_code)`
  - `set_inq_values` (function, line 370) `static int set_inq_values(struct scsi_id_device *dev_scsi, const char *path)`
  - `main` (function, line 469) `int main(int argc, char **argv)`
  - `options` (function, line 496) `* Get command line options (overriding any config file settings). */ if (set_options(argc, argv, maj_min_dev) < 0) exit(EXIT_FAILURE);`
- Depends on: `src/basic/alloc-util.h`, `src/basic/device-nodes.h`, `src/basic/extract-word.h`, `src/basic/fd-util.h`, `src/basic/fileio.h`, `src/basic/string-util.h`, `src/basic/strv.h`, `src/basic/strxcpyx.h`, `src/basic/utf8.h`, `src/include/musl/getopt.h`, `src/include/musl/stdio.h`, `src/include/musl/stdlib.h`, `src/shared/udev-util.h`, `src/udev/scsi_id/scsi_id.h`

## src/udev/scsi_id/scsi_id.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_id_device` (struct, line 28)
  - `page_code` (enum, line 58)
  - `scsi_std_inquiry` (function, line 51) `int scsi_std_inquiry(struct scsi_id_device *dev_scsi, const char *devname);`
  - `scsi_get_serial` (function, line 52) `int scsi_get_serial(struct scsi_id_device *dev_scsi, const char *devname, int page_code, int len);`
  - `MAX_PATH_LEN` (macro, line 8) `#define MAX_PATH_LEN`
  - `MAX_ATTR_LEN` (macro, line 14) `#define MAX_ATTR_LEN`
  - `MAX_SERIAL_LEN` (macro, line 20) `#define MAX_SERIAL_LEN`
  - `MAX_BUFFER_LEN` (macro, line 26) `#define MAX_BUFFER_LEN`
- Imported by: `src/udev/scsi_id/scsi_id.c`, `src/udev/scsi_id/scsi_serial.c`

## src/udev/scsi_id/scsi_serial.c
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: c
- Symbols:
  - `sg_err_category_new` (function, line 85) `static int sg_err_category_new(int scsi_status, int msg_status, int
                             ...`
  - `sg_err_category3` (function, line 136) `static int sg_err_category3(struct sg_io_hdr *hp)`
  - `sg_err_category4` (function, line 142) `static int sg_err_category4(struct sg_io_v4 *hp)`
  - `scsi_dump_sense` (function, line 149) `static int scsi_dump_sense(struct scsi_id_device *dev_scsi,
                           unsigned c...`
  - `scsi_dump` (function, line 228) `static int scsi_dump(struct scsi_id_device *dev_scsi, struct sg_io_hdr *io)`
  - `scsi_dump_v4` (function, line 246) `static int scsi_dump_v4(struct scsi_id_device *dev_scsi, struct sg_io_v4 *io)`
  - `scsi_inquiry` (function, line 265) `static int scsi_inquiry(struct scsi_id_device *dev_scsi, int fd,
                        unsigned...`
  - `do_scsi_page0_inquiry` (function, line 358) `static int do_scsi_page0_inquiry(struct scsi_id_device *dev_scsi, int fd,
                       ...`
  - `append_vendor_model` (function, line 396) `static int append_vendor_model(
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
  - `scsi_std_inquiry` (function, line 739) `int scsi_std_inquiry(struct scsi_id_device *dev_scsi, const char *devname)`
  - `scsi_get_serial` (function, line 777) `int scsi_get_serial(struct scsi_id_device *dev_scsi, const char *devname,
                    int...`
  - `devices` (function, line 571) `* XXX Some devices (IBM 3542) return all spaces for an identifier if * the LUN is not actually configured. This leads to identifiers of * the form: "1 ". */ /* * Model 4, 5, and (some) model 6 EMC Sym`
  - `DID_NO_CONNECT` (macro, line 64) `#define DID_NO_CONNECT`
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
