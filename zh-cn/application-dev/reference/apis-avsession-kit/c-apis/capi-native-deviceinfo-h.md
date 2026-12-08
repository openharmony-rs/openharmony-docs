# native_deviceinfo.h

## 概述

提供播控设备信息的定义。

**库：** libohavsession.so

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**相关模块：** [OHAVSession](capi-avsession-kit-ohavsession.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [AVSession_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md) | AVSession_OutputDeviceInfo | 输出设备信息的定义。 |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) | AVSession_DeviceInfo | 设备信息的结构体声明。 该结构体用于存储设备信息及详细属性。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [AVSession_ErrCode OH_DeviceInfo_GetAVCastCategory(AVSession_DeviceInfo \*deviceInfo, AVSession_AVCastCategory \*aVCastCategory)](#oh_deviceinfo_getavcastcategory) | 获取目标设备的投播类别。 |
| [AVSession_ErrCode OH_DeviceInfo_GetDeviceId(AVSession_DeviceInfo \*deviceInfo, char \*\*deviceId)](#oh_deviceinfo_getdeviceid) | 获取目标设备的设备ID。 |
| [AVSession_ErrCode OH_DeviceInfo_GetDeviceName(AVSession_DeviceInfo \*deviceInfo, char \*\*deviceName)](#oh_deviceinfo_getdevicename) | 获取目标设备的设备名称。 |
| [AVSession_ErrCode OH_DeviceInfo_GetDeviceType(AVSession_DeviceInfo \*deviceInfo, AVSession_DeviceType \*deviceType)](#oh_deviceinfo_getdevicetype) | 获取目标设备的设备类型。 |
| [AVSession_ErrCode OH_DeviceInfo_GetSupportedProtocols(AVSession_DeviceInfo \*deviceInfo, uint32_t \*deviceProtocolType)](#oh_deviceinfo_getsupportedprotocols) | 获取目标设备支持的协议。 |

## 函数说明

### OH_DeviceInfo_GetAVCastCategory()

```c
AVSession_ErrCode OH_DeviceInfo_GetAVCastCategory(AVSession_DeviceInfo *deviceInfo, AVSession_AVCastCategory *aVCastCategory)
```

**描述：**

获取目标设备的投播类别。

<!--Device-AVSession_ErrCode OH_DeviceInfo_GetAVCastCategory(AVSession_DeviceInfo *deviceInfo, AVSession_AVCastCategory *aVCastCategory)--><!--Device-AVSession_ErrCode OH_DeviceInfo_GetAVCastCategory(AVSession_DeviceInfo *deviceInfo, AVSession_AVCastCategory *aVCastCategory)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) \*deviceInfo | 表示设备信息实例指针。 |
| [AVSession_AVCastCategory](capi-native-avsession-base-h.md#avsession_avcastcategory) \*aVCastCategory | 返回aVCastCategory值的指针变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数deviceInfo为nullptr。\n 2. 参数aVCastCategory为nullptr。 |

### OH_DeviceInfo_GetDeviceId()

```c
AVSession_ErrCode OH_DeviceInfo_GetDeviceId(AVSession_DeviceInfo *deviceInfo, char **deviceId)
```

**描述：**

获取目标设备的设备ID。

<!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceId(AVSession_DeviceInfo *deviceInfo, char **deviceId)--><!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceId(AVSession_DeviceInfo *deviceInfo, char **deviceId)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) \*deviceInfo | 表示设备信息实例指针。 |
| char \*\*deviceId | 用于获取设备ID字符串指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数deviceInfo为nullptr。\n 2. 参数deviceId为nullptr。 |

### OH_DeviceInfo_GetDeviceName()

```c
AVSession_ErrCode OH_DeviceInfo_GetDeviceName(AVSession_DeviceInfo *deviceInfo, char **deviceName)
```

**描述：**

获取目标设备的设备名称。

<!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceName(AVSession_DeviceInfo *deviceInfo, char **deviceName)--><!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceName(AVSession_DeviceInfo *deviceInfo, char **deviceName)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) \*deviceInfo | 表示设备信息实例指针。 |
| char \*\*deviceName | 用于获取设备名称字符串指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数deviceInfo为nullptr。\n 2. 参数deviceName为nullptr。 |

### OH_DeviceInfo_GetDeviceType()

```c
AVSession_ErrCode OH_DeviceInfo_GetDeviceType(AVSession_DeviceInfo *deviceInfo, AVSession_DeviceType *deviceType)
```

**描述：**

获取目标设备的设备类型。

<!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceType(AVSession_DeviceInfo *deviceInfo, AVSession_DeviceType *deviceType)--><!--Device-AVSession_ErrCode OH_DeviceInfo_GetDeviceType(AVSession_DeviceInfo *deviceInfo, AVSession_DeviceType *deviceType)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) \*deviceInfo | 表示设备信息实例指针。 |
| [AVSession_DeviceType](capi-native-avsession-base-h.md#avsession_devicetype) \*deviceType | 返回设备类型的指针变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数deviceInfo为nullptr。\n 2. 参数deviceType为nullptr。 |

### OH_DeviceInfo_GetSupportedProtocols()

```c
AVSession_ErrCode OH_DeviceInfo_GetSupportedProtocols(AVSession_DeviceInfo *deviceInfo, uint32_t *deviceProtocolType)
```

**描述：**

获取目标设备支持的协议。

<!--Device-AVSession_ErrCode OH_DeviceInfo_GetSupportedProtocols(AVSession_DeviceInfo *deviceInfo, uint32_t *deviceProtocolType)--><!--Device-AVSession_ErrCode OH_DeviceInfo_GetSupportedProtocols(AVSession_DeviceInfo *deviceInfo, uint32_t *deviceProtocolType)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_DeviceInfo](capi-ohavsession-avsession-deviceinfo.md) \*deviceInfo | 表示设备信息实例指针。 |
| uint32_t \*deviceProtocolType | 用于获取设备支持协议类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数deviceInfo为nullptr。\n 2. 参数deviceProtocolType为nullptr。 |


