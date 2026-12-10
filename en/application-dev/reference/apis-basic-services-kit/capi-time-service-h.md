# time_service.h
<!--Kit: Basic Services Kit-->
<!--Subsystem: Time-->
<!--Owner: @huaxin05-->
<!--Designer: @hu-kai45-->
<!--Tester: @murphy1984-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=0743ccfab779363a67f310c65c3be76b653906b5 translatedAt=2026-12-03T11:04:28.595Z pushedAt=2026-12-08T12:18:14.603Z nl=1 -->

## Overview

Declares the APIs for obtaining the time and time zone.

**Library**: libtime_service_ndk.so

**File to include**: <BasicServicesKit/time_service.h>

**System capability**: SystemCapability.MiscServices.Time

**Since**: 12

**Related module**: [TimeService](capi-timeservice.md)

## Summary

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [TimeService_ErrCode](#timeservice_errcode) | TimeService_ErrCode | Enumerates the error codes.|

### Functions

| Name| Description|
| -- | -- |
| [TimeService_ErrCode OH_TimeService_GetTimeZone(char *timeZone, uint32_t len)](#oh_timeservice_gettimezone) | Obtains the current system time zone.|

## Enum Description

### TimeService_ErrCode

```c
enum TimeService_ErrCode
```

**Description**

Enumerates the error codes.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| TIMESERVICE_ERR_OK = 0 | Operation successful.|
| TIMESERVICE_ERR_INTERNAL_ERROR = 13000001 | Failed to obtain the system parameter. Try again later. If the problem persists, check the system service status. |
| TIMESERVICE_ERR_INVALID_PARAMETER = 13000002 | Invalid parameter. Check whether **timeZone** is a null pointer, or whether the size of the time zone name (excluding the terminator **\0**) is greater than or equal to **len**. |


## Function Description

### OH_TimeService_GetTimeZone()

```c
TimeService_ErrCode OH_TimeService_GetTimeZone(char *timeZone, uint32_t len)
```

**Description**

Obtains the current system time zone.

**System capability**: SystemCapability.MiscServices.Time

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| char *timeZone | Character array for the time zone ID. If the operation is successful, the current system time zone ID is written. When **timeZone** is not null and the operation fails, an empty string is written. The string ends with **\0**. |
| uint32_t len | Size of the memory allocated for the time zone ID character array. There is no maximum length specification for the current time zone string. It is recommended sufficient memory be allocated, at least 31 bytes. When **len** is less than or equal to the actual length of the time zone string (excluding the terminator), **TIMESERVICE_ERR_INVALID_PARAMETER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [TimeService_ErrCode](#timeservice_errcode) | Returns **`TIMESERVICE_ERR_OK`** if the operation is successful.<br>Returns **`TIMESERVICE_ERR_INTERNAL_ERROR`** if the system parameter fails to be obtained. Try again later. If the problem persists, check the system service status.<br>Returns **`TIMESERVICE_ERR_INVALID_PARAMETER`** if **timeZone** is a null pointer or the size of the time zone ID (excluding the terminating character **\0**) is greater than or equal to **len**. Ensure that **timeZone** is a valid pointer and **len** is greater than the actual length of the time zone ID. |
