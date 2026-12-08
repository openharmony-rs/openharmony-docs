# dlp_permission_api.h

## 概述

声明用于跨设备的文件权限管理、加密存储、授权访问等能力的接口。

**库：** libohdlp_permission.so

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**相关模块：** [DlpPermissionApi](capi-data-protection-kit-dlppermissionapi.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [DLP_ErrCode](#dlp_errcode) | DLP_ErrCode | DLP错误码的枚举。 |
| [DLP_FileAccess](#dlp_fileaccess) | DLP_FileAccess | DLP文件授权类型的枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [DLP_ErrCode OH_DLP_GetDlpPermissionInfo(DLP_FileAccess \*dlpFileAccess, uint32_t \*flags)](#oh_dlp_getdlppermissioninfo) | 获取当前DLP沙箱的权限信息。 |
| [DLP_ErrCode OH_DLP_GetOriginalFileName(const char \*fileName, char \*\*originalFileName)](#oh_dlp_getoriginalfilename) | 获取指定DLP文件名的原始文件名。 |
| [DLP_ErrCode OH_DLP_IsInSandbox(bool \*isInSandbox)](#oh_dlp_isinsandbox) | 查询当前应用是否运行在DLP沙箱环境。 |
| [DLP_ErrCode OH_DLP_SetSandboxAppConfig(const char \*configInfo)](#oh_dlp_setsandboxappconfig) | 设置沙箱应用配置信息。 |
| [DLP_ErrCode OH_DLP_GetSandboxAppConfig(char \*\*configInfo)](#oh_dlp_getsandboxappconfig) | 获取沙箱应用配置信息。 |
| [DLP_ErrCode OH_DLP_CleanSandboxAppConfig()](#oh_dlp_cleansandboxappconfig) | 清理沙箱应用配置信息。 |

## 枚举类型说明

### DLP_ErrCode

```c
enum DLP_ErrCode
```

**描述：**

DLP错误码的枚举。

<!--Device-enum DLP_ErrCode--><!--Device-enum DLP_ErrCode-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

| 枚举项 | 描述 |
| -- | -- |
| ERR_OH_SUCCESS = 0 | 表示操作成功。<br><!--Device-ERR_OH_SUCCESS = 0--><!--Device-ERR_OH_SUCCESS = 0-End--> |
| OH_DLP_NOT_SUPPORTED = 801 | 功能不支持。可能原因：车不支持。<br>**起始版本：** 26.0.1<br><!--Device-OH_DLP_NOT_SUPPORTED = 801--><!--Device-OH_DLP_NOT_SUPPORTED = 801-End--> |
| ERR_OH_INVALID_PARAMETER = 19100001 | 表示入参错误。<br><!--Device-ERR_OH_INVALID_PARAMETER = 19100001--><!--Device-ERR_OH_INVALID_PARAMETER = 19100001-End--> |
| ERR_OH_API_ONLY_FOR_SANDBOX = 19100006 | 表示非DLP沙箱应用。<br><!--Device-ERR_OH_API_ONLY_FOR_SANDBOX = 19100006--><!--Device-ERR_OH_API_ONLY_FOR_SANDBOX = 19100006-End--> |
| ERR_OH_API_NOT_FOR_SANDBOX = 19100007 | 表示DLP沙箱应用不允许调用此接口。<br><!--Device-ERR_OH_API_NOT_FOR_SANDBOX = 19100007--><!--Device-ERR_OH_API_NOT_FOR_SANDBOX = 19100007-End--> |
| ERR_OH_SYSTEM_SERVICE_EXCEPTION = 19100011 | 表示系统服务工作异常。<br><!--Device-ERR_OH_SYSTEM_SERVICE_EXCEPTION = 19100011--><!--Device-ERR_OH_SYSTEM_SERVICE_EXCEPTION = 19100011-End--> |
| ERR_OH_OUT_OF_MEMORY = 19100012 | 表示内存申请失败。<br><!--Device-ERR_OH_OUT_OF_MEMORY = 19100012--><!--Device-ERR_OH_OUT_OF_MEMORY = 19100012-End--> |
| ERR_OH_APPLICATION_NOT_AUTHORIZED = 19100018 | 表示应用未授权。<br><!--Device-ERR_OH_APPLICATION_NOT_AUTHORIZED = 19100018--><!--Device-ERR_OH_APPLICATION_NOT_AUTHORIZED = 19100018-End--> |

### DLP_FileAccess

```c
enum DLP_FileAccess
```

**描述：**

DLP文件授权类型的枚举。

<!--Device-enum DLP_FileAccess--><!--Device-enum DLP_FileAccess-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

| 枚举项 | 描述 |
| -- | -- |
| NO_PERMISSION = 0 | 表示无文件权限。<br><!--Device-NO_PERMISSION = 0--><!--Device-NO_PERMISSION = 0-End--> |
| READ_ONLY = 1 | 表示文件的只读权限。<br><!--Device-READ_ONLY = 1--><!--Device-READ_ONLY = 1-End--> |
| CONTENT_EDIT = 2 | 表示文件的编辑权限。<br><!--Device-CONTENT_EDIT = 2--><!--Device-CONTENT_EDIT = 2-End--> |
| FULL_CONTROL = 3 | 表示文件的完全控制权限。<br><!--Device-FULL_CONTROL = 3--><!--Device-FULL_CONTROL = 3-End--> |


## 函数说明

### OH_DLP_GetDlpPermissionInfo()

```c
DLP_ErrCode OH_DLP_GetDlpPermissionInfo(DLP_FileAccess *dlpFileAccess, uint32_t *flags)
```

**描述：**

获取当前DLP沙箱的权限信息。

<!--Device-DLP_ErrCode OH_DLP_GetDlpPermissionInfo(DLP_FileAccess *dlpFileAccess, uint32_t *flags)--><!--Device-DLP_ErrCode OH_DLP_GetDlpPermissionInfo(DLP_FileAccess *dlpFileAccess, uint32_t *flags)-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [DLP_FileAccess](capi-dlp-permission-api-h.md#dlp_fileaccess) \*dlpFileAccess | [out] 表示DLP文件针对用户的授权类型，例如：只读。 |
| uint32_t \*flags | [out] 表示DLP文件的详细操作权限，具体含义为： <br>0x00000000-表示无文件权限。 <br>0x00000001-表示文件的查看权限。 <br>0x00000002-表示文件的保存权限。 <br>0x00000004-表示文件的另存为权限。 <br>0x00000008-表示文件的编辑权限。 <br>0x00000010-表示文件的截屏权限。 <br>0x00000020-表示文件的共享屏幕权限。 <br>0x00000040-表示文件的录屏权限。 <br>0x00000080-表示文件的复制权限。 <br>0x00000100-表示文件的打印权限。 <br>0x00000200-表示文件的导出权限。 <br>0x00000400-表示文件的修改文件权限。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100001 - 入参错误。<br>19100006 - 非DLP沙箱应用。<br>19100011 - 系统服务工作异常。<br>19100012 - 内存申请失败。 |

### OH_DLP_GetOriginalFileName()

```c
DLP_ErrCode OH_DLP_GetOriginalFileName(const char *fileName, char **originalFileName)
```

**描述：**

获取指定DLP文件名的原始文件名。

<!--Device-DLP_ErrCode OH_DLP_GetOriginalFileName(const char *fileName, char **originalFileName)--><!--Device-DLP_ErrCode OH_DLP_GetOriginalFileName(const char *fileName, char **originalFileName)-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*fileName | [in] 指定要查询的文件名。长度不超过256字节。 |
| char \*\*originalFileName | [out] DLP文件的原始文件名。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100001 - 入参错误。<br>19100012 - 内存申请失败。 |

### OH_DLP_IsInSandbox()

```c
DLP_ErrCode OH_DLP_IsInSandbox(bool *isInSandbox)
```

**描述：**

查询当前应用是否运行在DLP沙箱环境。

<!--Device-DLP_ErrCode OH_DLP_IsInSandbox(bool *isInSandbox)--><!--Device-DLP_ErrCode OH_DLP_IsInSandbox(bool *isInSandbox)-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool \*isInSandbox | [out] true表示当前应用运行在DLP沙箱环境，false表示当前应用不是运行在DLP沙箱环境。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100011 - 系统服务工作异常。<br>19100012 - 内存申请失败。 |

### OH_DLP_SetSandboxAppConfig()

```c
DLP_ErrCode OH_DLP_SetSandboxAppConfig(const char *configInfo)
```

**描述：**

设置沙箱应用配置信息。

<!--Device-DLP_ErrCode OH_DLP_SetSandboxAppConfig(const char *configInfo)--><!--Device-DLP_ErrCode OH_DLP_SetSandboxAppConfig(const char *configInfo)-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*configInfo | [in] 沙箱应用配置信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100001 - 入参错误。<br>19100007 - DLP沙箱应用不允许调用此接口。<br>19100011 - 系统服务工作异常。<br>19100018 - 应用未授权。 |

### OH_DLP_GetSandboxAppConfig()

```c
DLP_ErrCode OH_DLP_GetSandboxAppConfig(char **configInfo)
```

**描述：**

获取沙箱应用配置信息。

<!--Device-DLP_ErrCode OH_DLP_GetSandboxAppConfig(char **configInfo)--><!--Device-DLP_ErrCode OH_DLP_GetSandboxAppConfig(char **configInfo)-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*configInfo | [out] 沙箱应用配置信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100011 - 系统服务工作异常。<br>19100012 - 内存申请失败。<br>19100018 - 应用未授权。 |

### OH_DLP_CleanSandboxAppConfig()

```c
DLP_ErrCode OH_DLP_CleanSandboxAppConfig()
```

**描述：**

清理沙箱应用配置信息。

<!--Device-DLP_ErrCode OH_DLP_CleanSandboxAppConfig()--><!--Device-DLP_ErrCode OH_DLP_CleanSandboxAppConfig()-End-->

**系统能力：** SystemCapability.Security.DataLossPrevention

**起始版本：** 14

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [DLP_ErrCode](capi-dlp-permission-api-h.md#dlp_errcode) | 0 - 操作成功。<br>801 - 功能不支持。可能原因：车不支持。在API版本26.0.1及其以上版本，将返回该错误码。[since 26.0.1] <br>19100007 - DLP沙箱应用不允许调用此接口。<br>19100011 - 系统服务工作异常。<br>19100018 - 应用未授权。 |


