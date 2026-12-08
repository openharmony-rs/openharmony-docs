# media_access_helper_capi.h

## 概述

定义与相册管理模块相关的API。

**库：** libmedia_asset_manager.so

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

**相关模块：** [MediaAssetManager](capi-media-library-kit-mediaassetmanager.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [MediaLibrary_ErrorCode OH_MediaAccessHelper_ApplyChanges(OH_MediaAssetChangeRequest\* changeRequest)](#oh_mediaaccesshelper_applychanges) | 发起应用资产或相册的更改请求。 |

## 函数说明

### OH_MediaAccessHelper_ApplyChanges()

```c
MediaLibrary_ErrorCode OH_MediaAccessHelper_ApplyChanges(OH_MediaAssetChangeRequest* changeRequest)
```

**描述：**

发起应用资产或相册的更改请求。

<!--Device-MediaLibrary_ErrorCode OH_MediaAccessHelper_ApplyChanges(OH_MediaAssetChangeRequest* changeRequest)--><!--Device-MediaLibrary_ErrorCode OH_MediaAccessHelper_ApplyChanges(OH_MediaAssetChangeRequest* changeRequest)-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**需要权限：** ohos.permission.WRITE_IMAGEVIDEO

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_MediaAssetChangeRequest](capi-mediaassetmanager-oh-mediaassetchangerequest.md)\* changeRequest | 变更请求实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode) | MEDIA_LIBRARY_OK：方法调用成功。<br>MEDIA_LIBRARY_PARAMETER_ERROR：参数错误。可能的原因：<br>1. 未指定强制参数。<br>2. 参数类型不正确。<br>3. 参数验证失败。<br>MEDIA_LIBRARY_PERMISSION_DENIED：没有权限。<br>MEDIA_LIBRARY_INTERNAL_SYSTEM_ERROR：内部系统错误。 |


