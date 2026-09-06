# Subsystem: scsi_id

## src/udev/scsi_id/scsi.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_ioctl_command` (struct, line 8)
  - `scsi_id_search_values` (struct, line 70)
  - `DEF_TIMEOUT` (macro, line 18)
  - `SENSE_BUFF_LEN` (macro, line 19)
  - `SCSI_INQ_BUFF_LEN` (macro, line 27)
  - `VENDOR_LENGTH` (macro, line 32)
  - `MODEL_LENGTH` (macro, line 33)
  - `INQUIRY_CMD` (macro, line 34)
  - `INQUIRY_CMDLEN` (macro, line 36)
  - `SCSI_ID_VENDOR_SPECIFIC` (macro, line 46)
  - `SCSI_ID_T10_VENDOR` (macro, line 47)
  - `SCSI_ID_EUI_64` (macro, line 48)
  - `SCSI_ID_NAA` (macro, line 49)
  - `SCSI_ID_RELPORT` (macro, line 50)
  - `SCSI_ID_TGTGROUP` (macro, line 51)
  - `SCSI_ID_LUNGROUP` (macro, line 52)
  - `SCSI_ID_MD5` (macro, line 53)
  - `SCSI_ID_NAME` (macro, line 54)
  - `SCSI_ID_NAA_DONT_CARE` (macro, line 60)
  - `SCSI_ID_NAA_IEEE_REG` (macro, line 61)
  - `SCSI_ID_NAA_IEEE_REG_EXTENDED` (macro, line 62)
  - `SCSI_ID_BINARY` (macro, line 67)
  - `SCSI_ID_ASCII` (macro, line 68)
  - `SCSI_CHECK_CONDITION` (macro, line 81)
  - `SCSI_CONDITION_MET` (macro, line 82)
  - `SCSI_BUSY` (macro, line 83)
  - `SCSI_IMMEDIATE` (macro, line 84)
  - `SCSI_IMMEDIATE_CONDITION_MET` (macro, line 85)
  - `SCSI_RESERVATION_CONFLICT` (macro, line 86)
  - `SCSI_COMMAND_TERMINATED` (macro, line 87)
  - `SCSI_TASK_SET_FULL` (macro, line 88)
  - `SCSI_ACA_ACTIVE` (macro, line 89)
  - `SCSI_TASK_ABORTED` (macro, line 90)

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

## src/udev/scsi_id/scsi_id.h
- Layer: utility
- Doc: SPDX-License-Identifier: GPL-2.0-or-later
- Language: h
- Symbols:
  - `scsi_id_device` (struct, line 28)
  - `MAX_PATH_LEN` (macro, line 7)
  - `MAX_ATTR_LEN` (macro, line 14)
  - `MAX_SERIAL_LEN` (macro, line 20)
  - `MAX_BUFFER_LEN` (macro, line 26)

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
  - `DID_NO_CONNECT` (macro, line 63)
  - `DID_BUS_BUSY` (macro, line 65)
  - `DID_TIME_OUT` (macro, line 66)
  - `DID_TRANSPORT_DISRUPTED` (macro, line 67)
  - `DRIVER_TIMEOUT` (macro, line 68)
  - `DRIVER_SENSE` (macro, line 69)
  - `SG_ERR_CAT_CLEAN` (macro, line 72)
  - `SG_ERR_CAT_MEDIA_CHANGED` (macro, line 73)
  - `SG_ERR_CAT_RESET` (macro, line 74)
  - `SG_ERR_CAT_TIMEOUT` (macro, line 75)
  - `SG_ERR_CAT_RECOVERED` (macro, line 76)
  - `SG_ERR_CAT_NOTSUPPORTED` (macro, line 77)
  - `SG_ERR_CAT_RETRY` (macro, line 78)
  - `SG_ERR_CAT_SENSE` (macro, line 79)
  - `SG_ERR_CAT_OTHER` (macro, line 80)
