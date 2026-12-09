# oh_pasteboard_err_code.h
<!--Kit: Basic Services Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @yangxiaodong41-->
<!--Designer: @guo867-->
<!--Tester: @maxiaorong-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=21d0c30947abfd84074fc8e55bc1c99ef9637bdb translatedAt=2026-12-08T06:49:11.771Z pushedAt=2026-12-08T06:59:09.887Z nl=1 -->

## Overview

Declares the error code information of the pasteboard. Pasteboard error codes are used to identify the pasteboard operation results. You can determine whether an operation is successful and find the cause of a failure based on the error codes.

**File to include**: <database/pasteboard/oh_pasteboard_err_code.h>

**Library**: libpasteboard.so

**System capability**: SystemCapability.MiscServices.Pasteboard

**Since**: 13

**Related module**: [Pasteboard](capi-pasteboard.md)

## Summary

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [PASTEBOARD_ErrCode](#pasteboard_errcode) | PASTEBOARD_ErrCode | Enumerates the error codes.|

## Enum Description

### PASTEBOARD_ErrCode

```c
enum PASTEBOARD_ErrCode
```

**Description**

Enumerates pasteboard error codes, which are used to identify the pasteboard operation results. You can determine whether an operation is successful and find the cause of a failure based on the error codes.

**Since**: 13

| Enum Item | Description |
| -- | -- |
| ERR_OK = 0 | Operation successful. |
| ERR_PERMISSION_ERROR = 201 | Permission verification failed. |
| ERR_INVALID_PARAMETER = 401 | Invalid parameter. |
| ERR_DEVICE_NOT_SUPPORTED = 801 | Device capability not supported. |
| ERR_INNER_ERROR = 12900000 | Internal error. |
| ERR_BUSY = 12900003 | System busy. |
| ERR_PASTEBOARD_COPY_FILE_ERROR = 12900007 | Failed to copy files.</br> **Since:** 15 |
| ERR_PASTEBOARD_PROGRESS_START_ERROR = 12900008 | Failed to display the progress.</br> **Since:** 15 |
| ERR_PASTEBOARD_PROGRESS_ABNORMAL = 12900009 | Abnormal progress.</br> **Since:** 15 |
| ERR_PASTEBOARD_GET_DATA_FAILED = 12900010 | Failed to obtain the pasteboard data.</br> **Since:** 15 |


