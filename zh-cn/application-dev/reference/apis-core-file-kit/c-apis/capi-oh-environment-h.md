# oh_environment.h

## 概述

environment模块接口定义，使用environment提供的native接口，获取公共文件根目录的沙箱路径。

**引用文件：** <filemanagement/environment/oh_environment.h>

**库：** libohenvironment.so

**系统能力：** SystemCapability.FileManagement.File.Environment.FolderObtain

**起始版本：** 12

**相关模块：** [Environment](capi-core-file-kit-environment.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char \*\*result)](#oh_environment_getuserdownloaddir) | 获取当前用户下载目录的沙箱路径，用于访问对应目录中的文件。 |
| [FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char \*\*result)](#oh_environment_getuserdesktopdir) | 获取当前用户桌面目录的沙箱路径，用于访问对应目录中的文件。 |
| [FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char \*\*result)](#oh_environment_getuserdocumentdir) | 获取当前用户文档目录的沙箱路径，用于访问对应目录中的文件。 |

## 函数说明

### OH_Environment_GetUserDownloadDir()

```c
 FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char **result)
```

**描述：**

获取当前用户下载目录的沙箱路径，用于访问对应目录中的文件。

<!--Device-FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char **result)--><!--Device-FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char **result)-End-->

**系统能力：** SystemCapability.FileManagement.File.Environment.FolderObtain

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*result | 返回Download根目录的沙箱路径。该字符串由系统分配内存，调用者需在使用完毕后通过free()释放，避免内存泄漏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FileManagement_ErrCode | 返回FileManagement模块错误码。[ERR_INVALID_PARAMETER](../../apis-distributed-service-kit/c-apis/capi-oh-device-manager-err-code-h.md#devicemanager_errorcode) 401 - Invalid input parameter, pointer is null. [ERR_DEVICE_NOT_SUPPORTED](../../apis-basic-services-kit/c-apis/capi-oh-pasteboard-err-code-h.md#pasteboard_errcode) 801 - Device not supported. ERR_ENOMEM 13900011 - Failed to apply for memory. |

### OH_Environment_GetUserDesktopDir()

```c
 FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char **result)
```

**描述：**

获取当前用户桌面目录的沙箱路径，用于访问对应目录中的文件。

<!--Device-FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char **result)--><!--Device-FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char **result)-End-->

**系统能力：** SystemCapability.FileManagement.File.Environment.FolderObtain

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*result | 返回Desktop根目录的沙箱路径。该字符串由系统分配内存，调用者需在使用完毕后通过free()释放，避免内存泄漏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FileManagement_ErrCode | 返回FileManagement模块错误码。[ERR_INVALID_PARAMETER](../../apis-distributed-service-kit/c-apis/capi-oh-device-manager-err-code-h.md#devicemanager_errorcode) 401 - Invalid input parameter, pointer is null. [ERR_DEVICE_NOT_SUPPORTED](../../apis-basic-services-kit/c-apis/capi-oh-pasteboard-err-code-h.md#pasteboard_errcode) 801 - Device not supported. ERR_ENOMEM 13900011 - Failed to apply for memory. |

### OH_Environment_GetUserDocumentDir()

```c
 FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char **result)
```

**描述：**

获取当前用户文档目录的沙箱路径，用于访问对应目录中的文件。

<!--Device-FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char **result)--><!--Device-FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char **result)-End-->

**系统能力：** SystemCapability.FileManagement.File.Environment.FolderObtain

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| char \*\*result | 返回Document根目录的沙箱路径。该字符串由系统分配内存，调用者需在使用完毕后通过free()释放，避免内存泄漏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| FileManagement_ErrCode | 返回FileManagement模块错误码。[ERR_INVALID_PARAMETER](../../apis-distributed-service-kit/c-apis/capi-oh-device-manager-err-code-h.md#devicemanager_errorcode) 401 - Invalid input parameter, pointer is null. [ERR_DEVICE_NOT_SUPPORTED](../../apis-basic-services-kit/c-apis/capi-oh-pasteboard-err-code-h.md#pasteboard_errcode) 801 - Device not supported. ERR_ENOMEM 13900011 - Failed to apply for memory. |


