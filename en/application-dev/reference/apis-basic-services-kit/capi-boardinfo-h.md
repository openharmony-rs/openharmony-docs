# boardinfo.h
<!--Kit: Basic Services Kit-->
<!--Subsystem: Startup-->
<!--Owner: @chenjinxiang3-->
<!--Designer: @chenjinxiang3-->
<!--Tester: @liuhaonan2-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=895f71aee057fc8c7684f698db714219930e9412 translatedAt=2026-12-03T10:53:21.250Z pushedAt=2026-12-08T11:55:11.152Z nl=1 -->

## Overview

Declares the APIs for querying hardware device information.

**File to include:** <boardinfo.h>

**Library:** libboardinfo.so

**System capability:** SystemCapability.Startup.BoardInfo

**Since:** 26.1.0

**Related module:** [BoardInfo](capi-boardinfo.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [const char *OH_BoardInfo_GetCpuId(void)](#oh_boardinfo_getcpuid) | Obtains the device CPUID. |
| [int32_t OH_BoardInfo_GetBoardSn(char *boardSn)](#oh_boardinfo_getboardsn) | Obtains the device SN. The value length is 16. The parameter buffer capacity must not be less than 17 bytes (including the terminator). |

## Function Description

### OH_BoardInfo_GetCpuId()

```c
const char *OH_BoardInfo_GetCpuId(void)
```

**Description**

Obtains the device CPUID.

**Since:** 26.1.0

**Return**

| Type | Description |
| -- | -- |
| const char* | Device CPUID. String type. |

### OH_BoardInfo_GetBoardSn()

```c
int32_t OH_BoardInfo_GetBoardSn(char *boardSn)
```

**Description**

Obtains the device SN. The value length is 16. The parameter buffer capacity must not be less than 17 bytes (including the terminator).

**Required permissions:** ohos.permission.ACCESS_BOARD_INFO

**Parameters**

| Name | Description |
| --  | -- |
| char* boardSn | Board serial number. The buffer capacity must not be less than 17 bytes (including the terminator). |

**Since:** 26.1.0

**Return**

| Type | Description |
| -- | -- |
| int32_t | <ul><li>Returns **0** if the operation is successful.</li><li>Returns **201** if the caller does not have **ohos.permission.ACCESS_BOARD_INFO**.</li><li>Returns **401** if the input parameter passed by the caller is null or invalid.</li></ul> |
