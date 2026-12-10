# oh_device_manager_err_code.h
<!--Kit: Distributed Service Kit-->
<!--Subsystem: DistributedHardware-->
<!--Owner: @liwei_hw-->
<!--Designer: @hwzhangchuang-->
<!--Tester: @zhaodengqi-->
<!--Adviser: @hu-zhiqiang1-->
<!-- md-trans-meta sourceCommit=779c5aed00d4c156fd9fb43d69171815e990e7f1 translatedAt=2026-12-03T11:49:10.875Z pushedAt=2026-12-08T11:34:57.179Z nl=1 -->

## Overview

Declares the error codes of the distributed device management module.

**File to include**: <distributedhardware/device_manager/oh_device_manager_err_code.h>

**Library**: libdevicemanager_ndk.so

**System capability**: SystemCapability.DistributedHardware.DeviceManager

**Since**: 20

**Related module**: [DeviceManager](capi-devicemanager.md)

## Summary

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [DeviceManager_ErrorCode](#devicemanager_errorcode) | DeviceManager_ErrorCode | Error code information of distributed device management module.|

## Enum Description

### DeviceManager_ErrorCode

```c
enum DeviceManager_ErrorCode
```

**Description**

Error codes of the distributed device management module.

**Since**: 20

| Enum| Description|
| -- | -- |
| ERR_OK = 0 | Operation success.|
| ERR_PERMISSION_ERROR = 201 | Permission verification failed.|
| ERR_INVALID_PARAMETER = 401 | Invalid parameter.|
| DM_ERR_FAILED = 11600101 | Function execution failed.|
| DM_ERR_OBTAIN_SERVICE = 11600102 | Failed to obtain the device management service.|
| DM_ERR_OBTAIN_BUNDLE_NAME = 11600109 | Failed to obtain the bundle name.|


