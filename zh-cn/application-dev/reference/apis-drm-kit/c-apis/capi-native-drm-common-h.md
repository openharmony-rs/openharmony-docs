# native_drm_common.h

## 概述

定义DRM数据类型，包括媒体密钥请求、内容保护级别、证书状态等核心数据结构，用于支持DRM（数字版权管理）功能的开发，帮助应用实现受版权保护的多媒体内容的播放和管理。

**引用文件：** <multimedia/drm_framework/native_drm_common.h>

**库：** libnative_drm.so

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

**相关模块：** [Drm](capi-drm-kit-drm.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [DRM_MediaKeyRequestInfo](capi-drm-drm-mediakeyrequestinfo.md) | DRM_MediaKeyRequestInfo | 媒体密钥请求信息。 |
| [DRM_MediaKeyRequest](capi-drm-drm-mediakeyrequest.md) | DRM_MediaKeyRequest | 媒体密钥请求。 |
| [DRM_Statistics](capi-drm-drm-statistics.md) | DRM_Statistics | MediaKeySystem的度量信息。 |
| [DRM_OfflineMediakeyIdArray](capi-drm-drm-offlinemediakeyidarray.md) | DRM_OfflineMediakeyIdArray | 离线媒体密钥ID数组。 |
| [DRM_KeysInfo](capi-drm-drm-keysinfo.md) | DRM_KeysInfo | 媒体密钥信息。 |
| [DRM_MediaKeyStatus](capi-drm-drm-mediakeystatus.md) | DRM_MediaKeyStatus | 媒体密钥状态。 |
| [DRM_PsshInfo](capi-drm-drm-psshinfo.md) | DRM_PsshInfo | DRM内容保护系统专用头（Protection System Specific Header）信息。 |
| [DRM_MediaKeySystemInfo](capi-drm-drm-mediakeysysteminfo.md) | DRM_MediaKeySystemInfo | 加密媒体内容的DRM信息。 |
| [DRM_MediaKeySystemDescription](capi-drm-drm-mediakeysystemdescription.md) | DRM_MediaKeySystemDescription | DRM解决方案名称及其UUID的列表。 |
| [MediaKeySystem](capi-drm-mediakeysystem.md) | MediaKeySystem | MediaKeySystem结构，用于表示一个媒体密钥系统实例。MediaKeySystem提供数字版权保护能力， 负责DRM插件配置管理、设备证书管理、统计信息获取、内容保护级别查询以及创建MediaKeySession等功能。 通过OH_MediaKeySystem_Create接口创建实例，通过OH_MediaKeySystem_Destroy接口销毁实例。 |
| [MediaKeySession](capi-drm-mediakeysession.md) | MediaKeySession | MediaKeySession结构，用于表示一个媒体密钥会话实例。MediaKeySession是DRM解密流程的核心组件， 负责生成许可证请求、处理许可证响应、管理密钥状态等功能。每个MediaKeySession实例对应一个播放会话的密钥解密过程。 通过OH_MediaKeySystem_CreateMediaKeySession接口创建实例，通过OH_MediaKeySession_Destroy接口销毁实例。 每个MediaKeySystem可创建多个MediaKeySession实例，用于处理不同的播放会话。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [DRM_EventType](#drm_eventtype) | DRM_EventType | 监听事件类型。 |
| [DRM_ContentProtectionLevel](#drm_contentprotectionlevel) | DRM_ContentProtectionLevel | 内容保护级别。 |
| [DRM_MediaKeyType](#drm_mediakeytype) | DRM_MediaKeyType | 媒体密钥类型。 |
| [DRM_MediaKeyRequestType](#drm_mediakeyrequesttype) | DRM_MediaKeyRequestType | 媒体密钥请求类型。 |
| [DRM_OfflineMediaKeyStatus](#drm_offlinemediakeystatus) | DRM_OfflineMediaKeyStatus | 离线媒体密钥状态。 |
| [DRM_CertificateStatus](#drm_certificatestatus) | DRM_CertificateStatus | 设备DRM证书状态。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| MAX_MEDIA_KEY_REQUEST_OPTION_COUNT 16 | 媒体密钥请求可选数据的最大数量。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_REQUEST_OPTION_NAME_LEN 64 | 媒体密钥请求可选数据名称的最大长度。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_REQUEST_OPTION_DATA_LEN 128 | 媒体密钥请求可选数据的最大长度。<br>**起始版本：** 11 |
| MAX_INIT_DATA_LEN 2048 | 媒体密钥请求初始化数据的最大长度。<br>**起始版本：** 11 |
| MAX_MIMETYPE_LEN 64 | 媒体mimetype的最大长度。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_REQUEST_DATA_LEN 8192 | 媒体密钥请求数据的最大长度。<br>**起始版本：** 11 |
| MAX_DEFAULT_URL_LEN 2048 | URL最大长度。<br>**起始版本：** 11 |
| MAX_STATISTICS_COUNT 10 | 度量记录的最大数量。<br>**起始版本：** 11 |
| MAX_STATISTICS_NAME_LEN 64 | 度量记录名称的最大长度。<br>**起始版本：** 11 |
| MAX_STATISTICS_BUFFER_LEN 256 | 度量记录缓冲区的最大长度。<br>**起始版本：** 11 |
| MAX_OFFLINE_MEDIA_KEY_ID_COUNT 512 | 离线媒体密钥标识的最大数量。<br>**起始版本：** 11 |
| MAX_OFFLINE_MEDIA_KEY_ID_LEN 64 | 离线媒体密钥标识的最大长度。<br>**起始版本：** 11 |
| MAX_KEY_INFO_COUNT 64 | 密钥信息的最大数量。<br>**起始版本：** 11 |
| MAX_KEY_ID_LEN 16 | 密钥标识的最大长度。<br>**起始版本：** 11 |
| MAX_KEY_STATUS_VALUE_LEN 128 | 密钥状态值的最大长度。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_STATUS_COUNT 64 | 媒体密钥状态的最大数量。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_STATUS_NAME_LEN 64 | 媒体密钥状态名称的最大长度。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_STATUS_VALUE_LEN 256 | 媒体密钥状态值的最大长度。<br>**起始版本：** 11 |
| DRM_UUID_LEN 16 | DRM解决方案的UUID长度。<br>**起始版本：** 11 |
| MAX_PSSH_DATA_LEN 2048 | PSSH（Protection System Specific Header）信息的最大长度。<br>**起始版本：** 11 |
| MAX_PSSH_INFO_COUNT 8 | PSSH（Protection System Specific Header）信息的最大数量。<br>**起始版本：** 11 |
| MAX_MEDIA_KEY_SYSTEM_NAME_LEN 128 | MediaKeySystem名称的最大长度。<br>**起始版本：** 12 |
| MAX_MEDIA_KEY_SYSTEM_NUM 8 | MediaKeySystem的最大数量。<br>**起始版本：** 12 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo \*mediaKeySystemInfo)](#drm_mediakeysysteminfocallback) | DRM_MediaKeySystemInfoCallback | 应用为从媒体源获取DRM信息而设置的回调函数。 |

## 枚举类型说明

### DRM_EventType

```c
enum DRM_EventType
```

**描述：**

监听事件类型。

<!--Device-enum DRM_EventType--><!--Device-enum DRM_EventType-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| EVENT_DRM_BASE = 200 | DRM基础事件。<br><!--Device-EVENT_DRM_BASE = 200--><!--Device-EVENT_DRM_BASE = 200-End--> |
| EVENT_PROVISION_REQUIRED = 201 | 设备证书请求事件。<br><!--Device-EVENT_PROVISION_REQUIRED = 201--><!--Device-EVENT_PROVISION_REQUIRED = 201-End--> |
| EVENT_KEY_REQUIRED = 202 | 密钥请求事件。<br><!--Device-EVENT_KEY_REQUIRED = 202--><!--Device-EVENT_KEY_REQUIRED = 202-End--> |
| EVENT_KEY_EXPIRED = 203 | 密钥过期事件。<br><!--Device-EVENT_KEY_EXPIRED = 203--><!--Device-EVENT_KEY_EXPIRED = 203-End--> |
| EVENT_VENDOR_DEFINED = 204 | DRM解决方案自定义事件。<br><!--Device-EVENT_VENDOR_DEFINED = 204--><!--Device-EVENT_VENDOR_DEFINED = 204-End--> |
| EVENT_EXPIRATION_UPDATE = 206 | 密钥过期更新事件。<br><!--Device-EVENT_EXPIRATION_UPDATE = 206--><!--Device-EVENT_EXPIRATION_UPDATE = 206-End--> |

### DRM_ContentProtectionLevel

```c
enum DRM_ContentProtectionLevel
```

**描述：**

内容保护级别。

<!--Device-enum DRM_ContentProtectionLevel--><!--Device-enum DRM_ContentProtectionLevel-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| CONTENT_PROTECTION_LEVEL_UNKNOWN = 0 | 未知级别。<br><!--Device-CONTENT_PROTECTION_LEVEL_UNKNOWN = 0--><!--Device-CONTENT_PROTECTION_LEVEL_UNKNOWN = 0-End--> |
| CONTENT_PROTECTION_LEVEL_SW_CRYPTO | 软件安全级别。<br><!--Device-CONTENT_PROTECTION_LEVEL_SW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_SW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_HW_CRYPTO | 硬件安全级别。<br><!--Device-CONTENT_PROTECTION_LEVEL_HW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_HW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO | 硬件增强级别。<br><!--Device-CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_MAX | 最大安全级别。<br><!--Device-CONTENT_PROTECTION_LEVEL_MAX--><!--Device-CONTENT_PROTECTION_LEVEL_MAX-End--> |

### DRM_MediaKeyType

```c
enum DRM_MediaKeyType
```

**描述：**

媒体密钥类型。

<!--Device-enum DRM_MediaKeyType--><!--Device-enum DRM_MediaKeyType-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_KEY_TYPE_OFFLINE = 0 | 离线。<br><!--Device-MEDIA_KEY_TYPE_OFFLINE = 0--><!--Device-MEDIA_KEY_TYPE_OFFLINE = 0-End--> |
| MEDIA_KEY_TYPE_ONLINE | 在线。<br><!--Device-MEDIA_KEY_TYPE_ONLINE--><!--Device-MEDIA_KEY_TYPE_ONLINE-End--> |

### DRM_MediaKeyRequestType

```c
enum DRM_MediaKeyRequestType
```

**描述：**

媒体密钥请求类型。

<!--Device-enum DRM_MediaKeyRequestType--><!--Device-enum DRM_MediaKeyRequestType-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0 | 未知请求类型。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0--><!--Device-MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0-End--> |
| MEDIA_KEY_REQUEST_TYPE_INITIAL | 初始化请求。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_INITIAL--><!--Device-MEDIA_KEY_REQUEST_TYPE_INITIAL-End--> |
| MEDIA_KEY_REQUEST_TYPE_RENEWAL | 续订请求。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_RENEWAL--><!--Device-MEDIA_KEY_REQUEST_TYPE_RENEWAL-End--> |
| MEDIA_KEY_REQUEST_TYPE_RELEASE | 释放请求。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_RELEASE--><!--Device-MEDIA_KEY_REQUEST_TYPE_RELEASE-End--> |
| MEDIA_KEY_REQUEST_TYPE_NONE | 无请求。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_NONE--><!--Device-MEDIA_KEY_REQUEST_TYPE_NONE-End--> |
| MEDIA_KEY_REQUEST_TYPE_UPDATE | 更新请求。<br><!--Device-MEDIA_KEY_REQUEST_TYPE_UPDATE--><!--Device-MEDIA_KEY_REQUEST_TYPE_UPDATE-End--> |

### DRM_OfflineMediaKeyStatus

```c
enum DRM_OfflineMediaKeyStatus
```

**描述：**

离线媒体密钥状态。

<!--Device-enum DRM_OfflineMediaKeyStatus--><!--Device-enum DRM_OfflineMediaKeyStatus-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0 | 未知状态。<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0--><!--Device-OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0-End--> |
| OFFLINE_MEDIA_KEY_STATUS_USABLE | 可用状态。<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_USABLE--><!--Device-OFFLINE_MEDIA_KEY_STATUS_USABLE-End--> |
| OFFLINE_MEDIA_KEY_STATUS_INACTIVE | 失活状态。<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_INACTIVE--><!--Device-OFFLINE_MEDIA_KEY_STATUS_INACTIVE-End--> |

### DRM_CertificateStatus

```c
enum DRM_CertificateStatus
```

**描述：**

设备DRM证书状态。

<!--Device-enum DRM_CertificateStatus--><!--Device-enum DRM_CertificateStatus-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| CERT_STATUS_PROVISIONED = 0 | 设备已安装设备DRM证书。<br><!--Device-CERT_STATUS_PROVISIONED = 0--><!--Device-CERT_STATUS_PROVISIONED = 0-End--> |
| CERT_STATUS_NOT_PROVISIONED | 设备未安装设备DRM证书或证书状态异常。<br><!--Device-CERT_STATUS_NOT_PROVISIONED--><!--Device-CERT_STATUS_NOT_PROVISIONED-End--> |
| CERT_STATUS_EXPIRED | 设备DRM证书过期。<br><!--Device-CERT_STATUS_EXPIRED--><!--Device-CERT_STATUS_EXPIRED-End--> |
| CERT_STATUS_INVALID | 设备DRM证书无效。<br><!--Device-CERT_STATUS_INVALID--><!--Device-CERT_STATUS_INVALID-End--> |
| CERT_STATUS_UNAVAILABLE | 设备DRM证书不可用。<br><!--Device-CERT_STATUS_UNAVAILABLE--><!--Device-CERT_STATUS_UNAVAILABLE-End--> |


## 函数说明

### DRM_MediaKeySystemInfoCallback()

```c
typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)
```

**描述：**

应用为从媒体源获取DRM信息而设置的回调函数。

<!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)--><!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)-End-->

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [DRM_MediaKeySystemInfo](capi-drm-drm-mediakeysysteminfo.md) \*mediaKeySystemInfo | 输出参数，从媒体源获取的DRM信息，包含DRM内容保护系统的唯一标识和PSSH数据。 |


