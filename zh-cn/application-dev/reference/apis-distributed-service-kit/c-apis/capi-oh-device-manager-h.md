# oh_device_manager.h

## 概述

提供访问可信设备和本地设备信息的接口。

**引用文件：** <distributedhardware/device_manager/oh_device_manager.h>

**库：** libdevicemanager_ndk.so

**系统能力：** SystemCapability.DistributedHardware.DeviceManager

**起始版本：** 20

**相关模块：** [DeviceManager](capi-distributed-service-kit-devicemanager.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_DeviceManager_GetLocalDeviceName(char \*\*localDeviceName, unsigned int &len)](#oh_devicemanager_getlocaldevicename) | 获取本地设备显示名。 设备显示名称涉及用户的隐私数据，需要应用提供相关隐私声明，声明设备显示名的用途。 该接口仅支持C++调用，C工程请使用[OH_DeviceManager_GetLocalDeviceNameC](capi-oh-device-manager-h.md#oh_devicemanager_getlocaldevicenamec)； 迁移时len参数由引用改为传地址（&len -> *len）。(已废弃) |
| [int32_t OH_DeviceManager_GetLocalDeviceNameC(char \*\*localDeviceName, unsigned int \*len)](#oh_devicemanager_getlocaldevicenamec) | 获取本地设备显示名。 设备显示名称涉及用户的隐私数据，需要应用提供相关隐私声明，声明设备显示名的用途。 |

## 函数说明

### OH_DeviceManager_GetLocalDeviceName()

```c
int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)
```

**描述：**

获取本地设备显示名。 设备显示名称涉及用户的隐私数据，需要应用提供相关隐私声明，声明设备显示名的用途。 该接口仅支持C++调用，C工程请使用[OH_DeviceManager_GetLocalDeviceNameC](capi-oh-device-manager-h.md#oh_devicemanager_getlocaldevicenamec)； 迁移时len参数由引用改为传地址（&len -> *len）。

<!--Device-int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)--><!--Device-int32_t OH_DeviceManager_GetLocalDeviceName(char **localDeviceName, unsigned int &len)-End-->

**系统能力：** SystemCapability.DistributedHardware.DeviceManager

**需要权限：** ohos.permission.READ_LOCAL_DEVICE_NAME

**起始版本：** 20

**废弃版本：** 26.0.0

**替代接口：** OH_DeviceManager_GetLocalDeviceNameC

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*localDeviceName | [out] 表示本地设备显示名字符串的地址指针。 使用后需要使用delete[]释放内存（delete[] *localDeviceName;）。 应用具备 ohos.permission.READ_LOCAL_DEVICE_NAME 权限，返回设备显示名称；否则返回设备默认名称。 |
| unsigned int &len | [out] 表示本地设备显示名的长度，单位：字节。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的错误码。错误码定义详见[DeviceManager_ErrorCode](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)。<br>返回[ERR_OK](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示执行成功。<br>返回[DM_ERR_FAILED](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示函数执行失败。<br>返回[DM_ERR_OBTAIN_SERVICE](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示获取设备管理服务失败。<br>返回[DM_ERR_OBTAIN_BUNDLE_NAME](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示获取bundleName失败。<br>返回[ERR_INVALID_PARAMETER](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示参数localDeviceName是空指针或者*localDeviceName是非空指针。 |

### OH_DeviceManager_GetLocalDeviceNameC()

```c
int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)
```

**描述：**

获取本地设备显示名。 设备显示名称涉及用户的隐私数据，需要应用提供相关隐私声明，声明设备显示名的用途。

<!--Device-int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)--><!--Device-int32_t OH_DeviceManager_GetLocalDeviceNameC(char **localDeviceName, unsigned int *len)-End-->

**系统能力：** SystemCapability.DistributedHardware.DeviceManager

**需要权限：** ohos.permission.READ_LOCAL_DEVICE_NAME

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*localDeviceName | [out] 表示本地设备显示名字符串的地址指针。 使用后需要使用delete[]释放内存（delete[] *localDeviceName;）。 应用具备 ohos.permission.READ_LOCAL_DEVICE_NAME 权限，返回设备显示名称；否则返回设备默认名称。 |
| unsigned int \*len | [out] 表示本地设备显示名字符串长度的地址指针，单位：字节。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的错误码。错误码定义详见[DeviceManager_ErrorCode](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)。<br>返回[ERR_OK](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示执行成功。<br>返回[DM_ERR_FAILED](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示函数执行失败。<br>返回[DM_ERR_OBTAIN_SERVICE](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示获取设备管理服务失败。<br>返回[DM_ERR_OBTAIN_BUNDLE_NAME](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示获取bundleName失败。<br>返回[ERR_INVALID_PARAMETER](capi-oh-device-manager-err-code-h.md#devicemanager_errorcode)，表示参数localDeviceName是空指针或者*localDeviceName是非空指针或者len是空指针。 |


