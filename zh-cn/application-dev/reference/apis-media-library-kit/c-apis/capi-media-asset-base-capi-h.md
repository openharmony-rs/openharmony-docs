# media_asset_base_capi.h

## 概述

定义了媒体资产管理器的结构和枚举。

**库：** libmedia_asset_manager.so

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

**相关模块：** [MediaAssetManager](capi-media-library-kit-mediaassetmanager.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md) | MediaLibrary_RequestId | 定义请求ID。<br>当请求媒体库资源时，会返回此类型。<br>请求ID可用于取消请求。<br>如果请求失败，值将全为零，如 "00000000-0000-0000-0000-000000000000"。 |
| [MediaLibrary_RequestOptions](capi-mediaassetmanager-medialibrary-requestoptions.md) | MediaLibrary_RequestOptions | 请求策略模式配置项。<br>此结构体为媒体资源请求策略模式配置项。 |
| [OH_MediaAssetManager](capi-mediaassetmanager-oh-mediaassetmanager.md) | OH_MediaAssetManager | 定义媒体资产管理器。<br>此结构提供了请求媒体库资源的能力。<br>如果创建失败，则返回空指针。 |
| [OH_MediaAssetChangeRequest](capi-mediaassetmanager-oh-mediaassetchangerequest.md) | OH_MediaAssetChangeRequest | 定义媒体资产更改请求。<br>此结构体提供了处理媒体资产更改请求的能力。 |
| [OH_MovingPhoto](capi-mediaassetmanager-oh-movingphoto.md) | OH_MovingPhoto | 定义动态照片。<br>此结构体提供了获取关于动态照片的信息的能力。 |
| [OH_MediaAsset](capi-mediaassetmanager-oh-mediaasset.md) | OH_MediaAsset | 定义媒体资产。<br>此结构体提供了封装文件资源属性的能力。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [MediaLibrary_ErrorCode](#medialibrary_errorcode) | MediaLibrary_ErrorCode | 媒体库错误代码的枚举。 |
| [MediaLibrary_DeliveryMode](#medialibrary_deliverymode) | MediaLibrary_DeliveryMode | 请求资源分发模式。 <br>快速分发：不考虑资源质量，直接基于现有资源返回。 <br>高质量分发：返回高质量资源，若没有，则触发生成高质量资源，成功后才返回。 <br>均衡分发：若存在高质量资源，则直接返回高质量资源。否则，先返回低质量资源，并触发生成高质量资源，成功后再返回一次高质量资源。 |
| [MediaLibrary_MediaType](#medialibrary_mediatype) | MediaLibrary_MediaType | 媒体类型的枚举。 |
| [MediaLibrary_MediaSubType](#medialibrary_mediasubtype) | MediaLibrary_MediaSubType | 媒体资源子类型的枚举。 |
| [MediaLibrary_ResourceType](#medialibrary_resourcetype) | MediaLibrary_ResourceType | 资源类型的枚举。 |
| [MediaLibrary_ImageFileType](#medialibrary_imagefiletype) | MediaLibrary_ImageFileType | 图像文件类型的枚举。 |
| [MediaLibrary_MediaQuality](#medialibrary_mediaquality) | MediaLibrary_MediaQuality | 媒体资源质量枚举。 <br>此枚举与请求媒体资源时定义的分发模式有关。 <br>快速分发：不考虑资源质量，直接基于现有资源返回。 <br>高质量分发：返回高质量资源，若没有，则触发生成高质量资源，成功后才返回。 <br>均衡分发：若存在高质量资源，则直接返回高质量资源。否则，先返回低质量资源，并触发生成高质量资源，成功后再返回一次高质量资源。 |
| [MediaLibrary_MediaContentType](#medialibrary_mediacontenttype) | MediaLibrary_MediaContentType | 媒体内容类型的枚举。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_MediaLibrary_OnDataPrepared)(int32_t result, MediaLibrary_RequestId requestId)](#oh_medialibrary_ondataprepared) | OH_MediaLibrary_OnDataPrepared | 当所请求的媒体资源准备完成时会触发回调。 |
| [typedef void (\*OH_MediaLibrary_OnImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative\* imageSourceNative)](#oh_medialibrary_onimagedataprepared) | OH_MediaLibrary_OnImageDataPrepared | 当请求的图像源准备就绪时会触发回调。 |
| [typedef void (\*OH_MediaLibrary_OnMovingPhotoDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_MovingPhoto\* movingPhoto)](#oh_medialibrary_onmovingphotodataprepared) | OH_MediaLibrary_OnMovingPhotoDataPrepared | 当请求的动态照片准备就绪时会触发回调。 |
| [typedef void (\*OH_MediaLibrary_OnQuickImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative\* imageSourceNative, OH_PictureNative\* pictureNative)](#oh_medialibrary_onquickimagedataprepared) | OH_MediaLibrary_OnQuickImageDataPrepared | 当请求的图像源准备就绪时调用此函数。如果系统中存在图像缓冲区，则会返回一个图片对象，从而减少编码时间。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| static const int32_t UUID_STR_MAX_LENGTH = 37 | 定义UUID最大长度。这个常量定义了UUID字符串的最大长度。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core<br><!--Device-static const int32_t UUID_STR_MAX_LENGTH = 37--><!--Device-static const int32_t UUID_STR_MAX_LENGTH = 37-End--> |
| static const int32_t UUID_STR_MAX_LENGTH = 37 | Maximum length of a request ID.<br>**起始版本：** 12<br>**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core<br><!--Device-static const int32_t UUID_STR_MAX_LENGTH = 37--><!--Device-static const int32_t UUID_STR_MAX_LENGTH = 37-End--> |

## 枚举类型说明

### MediaLibrary_ErrorCode

```c
enum MediaLibrary_ErrorCode
```

**描述：**

媒体库错误代码的枚举。

<!--Device-enum MediaLibrary_ErrorCode--><!--Device-enum MediaLibrary_ErrorCode-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_OK = 0 | 媒体库结果正常。<br><!--Device-MEDIA_LIBRARY_OK = 0--><!--Device-MEDIA_LIBRARY_OK = 0-End--> |
| MEDIA_LIBRARY_PERMISSION_DENIED = 201 | 权限被拒绝。<br><!--Device-MEDIA_LIBRARY_PERMISSION_DENIED = 201--><!--Device-MEDIA_LIBRARY_PERMISSION_DENIED = 201-End--> |
| MEDIA_LIBRARY_PARAMETER_ERROR = 401 | 强制参数未指定，参数类型不正确或参数验证失败。<br><!--Device-MEDIA_LIBRARY_PARAMETER_ERROR = 401--><!--Device-MEDIA_LIBRARY_PARAMETER_ERROR = 401-End--> |
| MEDIA_LIBRARY_NO_SUCH_FILE = 23800101 | 文件不存在。<br><!--Device-MEDIA_LIBRARY_NO_SUCH_FILE = 23800101--><!--Device-MEDIA_LIBRARY_NO_SUCH_FILE = 23800101-End--> |
| MEDIA_LIBRARY_INVALID_DISPLAY_NAME = 23800102 | 显示名称无效。<br><!--Device-MEDIA_LIBRARY_INVALID_DISPLAY_NAME = 23800102--><!--Device-MEDIA_LIBRARY_INVALID_DISPLAY_NAME = 23800102-End--> |
| MEDIA_LIBRARY_INVALID_ASSET_URI = 23800103 | 资产uri无效。<br><!--Device-MEDIA_LIBRARY_INVALID_ASSET_URI = 23800103--><!--Device-MEDIA_LIBRARY_INVALID_ASSET_URI = 23800103-End--> |
| MEDIA_LIBRARY_INVALID_PHOTO_KEY = 23800104 | PhotoKey无效。<br><!--Device-MEDIA_LIBRARY_INVALID_PHOTO_KEY = 23800104--><!--Device-MEDIA_LIBRARY_INVALID_PHOTO_KEY = 23800104-End--> |
| MEDIA_LIBRARY_OPERATION_NOT_SUPPORTED = 23800201 | 不支持该操作。<br><!--Device-MEDIA_LIBRARY_OPERATION_NOT_SUPPORTED = 23800201--><!--Device-MEDIA_LIBRARY_OPERATION_NOT_SUPPORTED = 23800201-End--> |
| MEDIA_LIBRARY_INTERNAL_SYSTEM_ERROR = 23800301 | 内部系统错误。建议重试并检查日志。可能的原因：<br>1. 数据库已损坏。<br>2. 文件系统异常。<br>3. IPC请求超时。<br><!--Device-MEDIA_LIBRARY_INTERNAL_SYSTEM_ERROR = 23800301--><!--Device-MEDIA_LIBRARY_INTERNAL_SYSTEM_ERROR = 23800301-End--> |

### MediaLibrary_DeliveryMode

```c
enum MediaLibrary_DeliveryMode
```

**描述：**

请求资源分发模式。 <br>快速分发：不考虑资源质量，直接基于现有资源返回。 <br>高质量分发：返回高质量资源，若没有，则触发生成高质量资源，成功后才返回。 <br>均衡分发：若存在高质量资源，则直接返回高质量资源。否则，先返回低质量资源，并触发生成高质量资源，成功后再返回一次高质量资源。

<!--Device-enum MediaLibrary_DeliveryMode--><!--Device-enum MediaLibrary_DeliveryMode-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_FAST_MODE = 0 | delivery fast mode<br><!--Device-MEDIA_LIBRARY_FAST_MODE = 0--><!--Device-MEDIA_LIBRARY_FAST_MODE = 0-End--> |
| MEDIA_LIBRARY_HIGH_QUALITY_MODE = 1 | delivery high quality mode<br><!--Device-MEDIA_LIBRARY_HIGH_QUALITY_MODE = 1--><!--Device-MEDIA_LIBRARY_HIGH_QUALITY_MODE = 1-End--> |
| MEDIA_LIBRARY_BALANCED_MODE = 2 | delivery balanced mode<br><!--Device-MEDIA_LIBRARY_BALANCED_MODE = 2--><!--Device-MEDIA_LIBRARY_BALANCED_MODE = 2-End--> |

### MediaLibrary_MediaType

```c
enum MediaLibrary_MediaType
```

**描述：**

媒体类型的枚举。

<!--Device-enum MediaLibrary_MediaType--><!--Device-enum MediaLibrary_MediaType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_IMAGE = 1 | image asset<br><!--Device-MEDIA_LIBRARY_IMAGE = 1--><!--Device-MEDIA_LIBRARY_IMAGE = 1-End--> |
| MEDIA_LIBRARY_VIDEO = 2 | video asset<br><!--Device-MEDIA_LIBRARY_VIDEO = 2--><!--Device-MEDIA_LIBRARY_VIDEO = 2-End--> |

### MediaLibrary_MediaSubType

```c
enum MediaLibrary_MediaSubType
```

**描述：**

媒体资源子类型的枚举。

<!--Device-enum MediaLibrary_MediaSubType--><!--Device-enum MediaLibrary_MediaSubType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_DEFAULT = 0 | default Photo Type<br><!--Device-MEDIA_LIBRARY_DEFAULT = 0--><!--Device-MEDIA_LIBRARY_DEFAULT = 0-End--> |
| MEDIA_LIBRARY_MOVING_PHOTO = 3 | moving Photo Type<br><!--Device-MEDIA_LIBRARY_MOVING_PHOTO = 3--><!--Device-MEDIA_LIBRARY_MOVING_PHOTO = 3-End--> |
| MEDIA_LIBRARY_BURST = 4 | burst Photo Type<br><!--Device-MEDIA_LIBRARY_BURST = 4--><!--Device-MEDIA_LIBRARY_BURST = 4-End--> |

### MediaLibrary_ResourceType

```c
enum MediaLibrary_ResourceType
```

**描述：**

资源类型的枚举。

<!--Device-enum MediaLibrary_ResourceType--><!--Device-enum MediaLibrary_ResourceType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_IMAGE_RESOURCE = 1 | image resource<br><!--Device-MEDIA_LIBRARY_IMAGE_RESOURCE = 1--><!--Device-MEDIA_LIBRARY_IMAGE_RESOURCE = 1-End--> |
| MEDIA_LIBRARY_VIDEO_RESOURCE = 2 | video resource<br><!--Device-MEDIA_LIBRARY_VIDEO_RESOURCE = 2--><!--Device-MEDIA_LIBRARY_VIDEO_RESOURCE = 2-End--> |

### MediaLibrary_ImageFileType

```c
enum MediaLibrary_ImageFileType
```

**描述：**

图像文件类型的枚举。

<!--Device-enum MediaLibrary_ImageFileType--><!--Device-enum MediaLibrary_ImageFileType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_IMAGE_JPEG = 1 | JPEG type<br><!--Device-MEDIA_LIBRARY_IMAGE_JPEG = 1--><!--Device-MEDIA_LIBRARY_IMAGE_JPEG = 1-End--> |
| MEDIA_LIBRARY_FILE_VIDEO = 3 | MPEG.<br>**起始版本：** 19<br><!--Device-MEDIA_LIBRARY_FILE_VIDEO = 3--><!--Device-MEDIA_LIBRARY_FILE_VIDEO = 3-End--> |
| MEDIA_LIBRARY_IMAGE_HEIF = 2 | HEIF.<br>**起始版本：** 23<br><!--Device-MEDIA_LIBRARY_IMAGE_HEIF = 2--><!--Device-MEDIA_LIBRARY_IMAGE_HEIF = 2-End--> |

### MediaLibrary_MediaQuality

```c
enum MediaLibrary_MediaQuality
```

**描述：**

媒体资源质量枚举。 <br>此枚举与请求媒体资源时定义的分发模式有关。 <br>快速分发：不考虑资源质量，直接基于现有资源返回。 <br>高质量分发：返回高质量资源，若没有，则触发生成高质量资源，成功后才返回。 <br>均衡分发：若存在高质量资源，则直接返回高质量资源。否则，先返回低质量资源，并触发生成高质量资源，成功后再返回一次高质量资源。

<!--Device-enum MediaLibrary_MediaQuality--><!--Device-enum MediaLibrary_MediaQuality-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_QUALITY_FAST = 1 | fast quality<br><!--Device-MEDIA_LIBRARY_QUALITY_FAST = 1--><!--Device-MEDIA_LIBRARY_QUALITY_FAST = 1-End--> |
| MEDIA_LIBRARY_QUALITY_FULL = 2 | full quality<br><!--Device-MEDIA_LIBRARY_QUALITY_FULL = 2--><!--Device-MEDIA_LIBRARY_QUALITY_FULL = 2-End--> |

### MediaLibrary_MediaContentType

```c
enum MediaLibrary_MediaContentType
```

**描述：**

媒体内容类型的枚举。

<!--Device-enum MediaLibrary_MediaContentType--><!--Device-enum MediaLibrary_MediaContentType-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_LIBRARY_COMPRESSED = 1 | compressed media content type<br><!--Device-MEDIA_LIBRARY_COMPRESSED = 1--><!--Device-MEDIA_LIBRARY_COMPRESSED = 1-End--> |
| MEDIA_LIBRARY_PICTURE_OBJECT = 2 | picture object media content type<br><!--Device-MEDIA_LIBRARY_PICTURE_OBJECT = 2--><!--Device-MEDIA_LIBRARY_PICTURE_OBJECT = 2-End--> |


## 函数说明

### OH_MediaLibrary_OnDataPrepared()

```c
typedef void (*OH_MediaLibrary_OnDataPrepared)(int32_t result, MediaLibrary_RequestId requestId)
```

**描述：**

当所请求的媒体资源准备完成时会触发回调。

<!--Device-typedef void (*OH_MediaLibrary_OnDataPrepared)(int32_t result, MediaLibrary_RequestId requestId)--><!--Device-typedef void (*OH_MediaLibrary_OnDataPrepared)(int32_t result, MediaLibrary_RequestId requestId)-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t result | 请求资源处理的结果。 |
| [MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md) requestId | 请求Id。 |

### OH_MediaLibrary_OnImageDataPrepared()

```c
typedef void (*OH_MediaLibrary_OnImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative)
```

**描述：**

当请求的图像源准备就绪时会触发回调。

<!--Device-typedef void (*OH_MediaLibrary_OnImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative)--><!--Device-typedef void (*OH_MediaLibrary_OnImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative)-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode) result | 处理所请求资源的结果[MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode)。 |
| [MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md) requestId | 请求的[MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md)。 |
| [MediaLibrary_MediaQuality](capi-media-asset-base-capi-h.md#medialibrary_mediaquality) mediaQuality | 请求源的[MediaLibrary_MediaQuality](capi-media-asset-base-capi-h.md#medialibrary_mediaquality)。 |
| [MediaLibrary_MediaContentType](capi-media-asset-base-capi-h.md#medialibrary_mediacontenttype) type | 请求源的[MediaLibrary_MediaContentType](capi-media-asset-base-capi-h.md#medialibrary_mediacontenttype)。 |
| [OH_ImageSourceNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-imagesourcenative.md)\* imageSourceNative | 当请求的图像源准备就绪时获取[OH_ImageSourceNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-imagesourcenative.md)。 |

### OH_MediaLibrary_OnMovingPhotoDataPrepared()

```c
typedef void (*OH_MediaLibrary_OnMovingPhotoDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_MovingPhoto* movingPhoto)
```

**描述：**

当请求的动态照片准备就绪时会触发回调。

<!--Device-typedef void (*OH_MediaLibrary_OnMovingPhotoDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_MovingPhoto* movingPhoto)--><!--Device-typedef void (*OH_MediaLibrary_OnMovingPhotoDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_MovingPhoto* movingPhoto)-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode) result | 处理所请求资源的结果[MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode)。 |
| [MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md) requestId | 请求的[MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md)。 |
| [MediaLibrary_MediaQuality](capi-media-asset-base-capi-h.md#medialibrary_mediaquality) mediaQuality | 请求资源的[MediaLibrary_MediaQuality](capi-media-asset-base-capi-h.md#medialibrary_mediaquality)。 |
| [MediaLibrary_MediaContentType](capi-media-asset-base-capi-h.md#medialibrary_mediacontenttype) type | 请求资源的[MediaLibrary_MediaContentType](capi-media-asset-base-capi-h.md#medialibrary_mediacontenttype)。 |
| [OH_MovingPhoto](capi-mediaassetmanager-oh-movingphoto.md)\* movingPhoto | 当请求的动态图片准备就绪时获取[OH_MovingPhoto](capi-mediaassetmanager-oh-movingphoto.md)。 |

### OH_MediaLibrary_OnQuickImageDataPrepared()

```c
typedef void (*OH_MediaLibrary_OnQuickImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative, OH_PictureNative* pictureNative)
```

**描述：**

当请求的图像源准备就绪时调用此函数。如果系统中存在图像缓冲区，则会返回一个图片对象，从而减少编码时间。

<!--Device-typedef void (*OH_MediaLibrary_OnQuickImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative, OH_PictureNative* pictureNative)--><!--Device-typedef void (*OH_MediaLibrary_OnQuickImageDataPrepared)(MediaLibrary_ErrorCode result, MediaLibrary_RequestId requestId, MediaLibrary_MediaQuality mediaQuality, MediaLibrary_MediaContentType type, OH_ImageSourceNative* imageSourceNative, OH_PictureNative* pictureNative)-End-->

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [MediaLibrary_ErrorCode](capi-media-asset-base-capi-h.md#medialibrary_errorcode) result | 处理所请求资源的结果。 |
| [MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md) requestId | 请求资源的MediaLibrary_RequestId。 |
| [MediaLibrary_MediaQuality](capi-media-asset-base-capi-h.md#medialibrary_mediaquality) mediaQuality | 请求资源的MediaLibrary_MediaQuality。 |
| [MediaLibrary_MediaContentType](capi-media-asset-base-capi-h.md#medialibrary_mediacontenttype) type | 请求来源的MediaLibrary_MediaContentType。 |
| [OH_ImageSourceNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-imagesourcenative.md)\* imageSourceNative | 用于在准备图像文件时获取OH_ImageSourceNative信息，否则imageSourceNative为null。 |
| [OH_PictureNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-picturenative.md)\* pictureNative | 用于在准备图像源时获取OH_PictureNative信息，否则pictureNative为null。 |


