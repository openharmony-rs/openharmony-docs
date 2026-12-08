# native_drm_common.h

## Overview

The file declares the DRM data types.

**Library**: libnative_drm.so

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

**Related module**: [Drm](capi-drm-kit-drm.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [DRM_MediaKeyRequestInfo](capi-drm-drm-mediakeyrequestinfo.md) | DRM_MediaKeyRequestInfo | The struct describes the information about a media key request. |
| [DRM_MediaKeyRequest](capi-drm-drm-mediakeyrequest.md) | DRM_MediaKeyRequest | The struct describes a media key request. |
| [DRM_Statistics](capi-drm-drm-statistics.md) | DRM_Statistics | The struct describes the metrics for a media key system. |
| [DRM_OfflineMediakeyIdArray](capi-drm-drm-offlinemediakeyidarray.md) | DRM_OfflineMediakeyIdArray | The struct describes an array of offline media key IDs. |
| [DRM_KeysInfo](capi-drm-drm-keysinfo.md) | DRM_KeysInfo | The struct describes the information about media keys. |
| [DRM_MediaKeyStatus](capi-drm-drm-mediakeystatus.md) | DRM_MediaKeyStatus | The struct describes the media key status. |
| [DRM_PsshInfo](capi-drm-drm-psshinfo.md) | DRM_PsshInfo | The struct describes the Protection System Specific Header (PSSH) data for a DRM system. |
| [DRM_MediaKeySystemInfo](capi-drm-drm-mediakeysysteminfo.md) | DRM_MediaKeySystemInfo | The struct describes the DRM information for encrypted content. |
| [DRM_MediaKeySystemDescription](capi-drm-drm-mediakeysystemdescription.md) | DRM_MediaKeySystemDescription | The struct describes the DRM solution name and UUID list. |
| [MediaKeySystem](capi-drm-mediakeysystem.md) | MediaKeySystem | The struct describes a media key system. |
| [MediaKeySession](capi-drm-mediakeysession.md) | MediaKeySession | The struct describes a media key session. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [DRM_EventType](#drm_eventtype) | DRM_EventType | Enumerates the types of events that can be subscribed to. |
| [DRM_ContentProtectionLevel](#drm_contentprotectionlevel) | DRM_ContentProtectionLevel | Enumerates the content protection levels. |
| [DRM_MediaKeyType](#drm_mediakeytype) | DRM_MediaKeyType | Enumerates the types of media keys. |
| [DRM_MediaKeyRequestType](#drm_mediakeyrequesttype) | DRM_MediaKeyRequestType | Enumerates the types of media key requests. |
| [DRM_OfflineMediaKeyStatus](#drm_offlinemediakeystatus) | DRM_OfflineMediaKeyStatus | Enumerates the statuses of offline media keys. |
| [DRM_CertificateStatus](#drm_certificatestatus) | DRM_CertificateStatus | Enumerates the device certificate statuses. |

### Macros

| Name | Description |
| -- | -- |
| MAX_MEDIA_KEY_REQUEST_OPTION_COUNT 16 | Maximum number of optional data entries in a media key request.<br>**Since**: 11 |
| MAX_MEDIA_KEY_REQUEST_OPTION_NAME_LEN 64 | Maximum length of an optional data name in a media key request.<br>**Since**: 11 |
| MAX_MEDIA_KEY_REQUEST_OPTION_DATA_LEN 128 | Maximum length of optional data in a media key request.<br>**Since**: 11 |
| MAX_INIT_DATA_LEN 2048 | Maximum length of initialization data for a media key request.<br>**Since**: 11 |
| MAX_MIMETYPE_LEN 64 | Maximum length of a MIME type.<br>**Since**: 11 |
| MAX_MEDIA_KEY_REQUEST_DATA_LEN 8192 | Maximum length of data in a media key request.<br>**Since**: 11 |
| MAX_DEFAULT_URL_LEN 2048 | Maximum length of a URL.<br>**Since**: 11 |
| MAX_STATISTICS_COUNT 10 | Maximum number of metric records.<br>**Since**: 11 |
| MAX_STATISTICS_NAME_LEN 64 | Maximum length of a metric name.<br>**Since**: 11 |
| MAX_STATISTICS_BUFFER_LEN 256 | Maximum length of a metric buffer.<br>**Since**: 11 |
| MAX_OFFLINE_MEDIA_KEY_ID_COUNT 512 | Maximum number of offline media key IDs.<br>**Since**: 11 |
| MAX_OFFLINE_MEDIA_KEY_ID_LEN 64 | Maximum length of an offline media key ID.<br>**Since**: 11 |
| MAX_KEY_INFO_COUNT 64 | Maximum number of key information entries.<br>**Since**: 11 |
| MAX_KEY_ID_LEN 16 | Maximum length of a key ID.<br>**Since**: 11 |
| MAX_KEY_STATUS_VALUE_LEN 128 | Maximum length of a key status value.<br>**Since**: 11 |
| MAX_MEDIA_KEY_STATUS_COUNT 64 | Maximum number of media key statuses.<br>**Since**: 11 |
| MAX_MEDIA_KEY_STATUS_NAME_LEN 64 | Maximum length of a media key status name.<br>**Since**: 11 |
| MAX_MEDIA_KEY_STATUS_VALUE_LEN 256 | Maximum length of a media key status value.<br>**Since**: 11 |
| DRM_UUID_LEN 16 | Length of the UUID of a DRM solution.<br>**Since**: 11 |
| MAX_PSSH_DATA_LEN 2048 | Maximum length of PSSH data.<br>**Since**: 11 |
| MAX_PSSH_INFO_COUNT 8 | Maximum number of PSSH data entries.<br>**Since**: 11 |
| MAX_MEDIA_KEY_SYSTEM_NAME_LEN 128 | Maximum length of a MediaKeySystem instance name.<br>**Since**: 12 |
| MAX_MEDIA_KEY_SYSTEM_NUM 8 | Maximum number of MediaKeySystem instances.<br>**Since**: 12 |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo \*mediaKeySystemInfo)](#drm_mediakeysysteminfocallback) | DRM_MediaKeySystemInfoCallback | Defines the callback used to obtain DRM information from a media source. |

## Enum type description

### DRM_EventType

```c
enum DRM_EventType
```

**Description**

Enumerates the types of events that can be subscribed to.

<!--Device-enum DRM_EventType--><!--Device-enum DRM_EventType-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| EVENT_DRM_BASE = 200 | DRM event.<br><!--Device-EVENT_DRM_BASE = 200--><!--Device-EVENT_DRM_BASE = 200-End--> |
| EVENT_PROVISION_REQUIRED = 201 | Event indicating that the application needs to request a device certificate.<br><!--Device-EVENT_PROVISION_REQUIRED = 201--><!--Device-EVENT_PROVISION_REQUIRED = 201-End--> |
| EVENT_KEY_REQUIRED = 202 | Event indicating that the application needs to request a media key.<br><!--Device-EVENT_KEY_REQUIRED = 202--><!--Device-EVENT_KEY_REQUIRED = 202-End--> |
| EVENT_KEY_EXPIRED = 203 | Event indicating that the media key expires.<br><!--Device-EVENT_KEY_EXPIRED = 203--><!--Device-EVENT_KEY_EXPIRED = 203-End--> |
| EVENT_VENDOR_DEFINED = 204 | Vendor-defined event.<br><!--Device-EVENT_VENDOR_DEFINED = 204--><!--Device-EVENT_VENDOR_DEFINED = 204-End--> |
| EVENT_EXPIRATION_UPDATE = 206 | Event indicating that the media key is updated on expiry.<br><!--Device-EVENT_EXPIRATION_UPDATE = 206--><!--Device-EVENT_EXPIRATION_UPDATE = 206-End--> |

### DRM_ContentProtectionLevel

```c
enum DRM_ContentProtectionLevel
```

**Description**

Enumerates the content protection levels.

<!--Device-enum DRM_ContentProtectionLevel--><!--Device-enum DRM_ContentProtectionLevel-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| CONTENT_PROTECTION_LEVEL_UNKNOWN = 0 | Unknown level.<br><!--Device-CONTENT_PROTECTION_LEVEL_UNKNOWN = 0--><!--Device-CONTENT_PROTECTION_LEVEL_UNKNOWN = 0-End--> |
| CONTENT_PROTECTION_LEVEL_SW_CRYPTO | Software-based content protection.<br><!--Device-CONTENT_PROTECTION_LEVEL_SW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_SW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_HW_CRYPTO | Hardware-based content protection.<br><!--Device-CONTENT_PROTECTION_LEVEL_HW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_HW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO | Enhanced hardware-based content protection.<br><!--Device-CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO--><!--Device-CONTENT_PROTECTION_LEVEL_ENHANCED_HW_CRYPTO-End--> |
| CONTENT_PROTECTION_LEVEL_MAX | Maximum content protection level.<br><!--Device-CONTENT_PROTECTION_LEVEL_MAX--><!--Device-CONTENT_PROTECTION_LEVEL_MAX-End--> |

### DRM_MediaKeyType

```c
enum DRM_MediaKeyType
```

**Description**

Enumerates the types of media keys.

<!--Device-enum DRM_MediaKeyType--><!--Device-enum DRM_MediaKeyType-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| MEDIA_KEY_TYPE_OFFLINE = 0 | Offline media key.<br><!--Device-MEDIA_KEY_TYPE_OFFLINE = 0--><!--Device-MEDIA_KEY_TYPE_OFFLINE = 0-End--> |
| MEDIA_KEY_TYPE_ONLINE | Online media key.<br><!--Device-MEDIA_KEY_TYPE_ONLINE--><!--Device-MEDIA_KEY_TYPE_ONLINE-End--> |

### DRM_MediaKeyRequestType

```c
enum DRM_MediaKeyRequestType
```

**Description**

Enumerates the types of media key requests.

<!--Device-enum DRM_MediaKeyRequestType--><!--Device-enum DRM_MediaKeyRequestType-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0 | Unknown type.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0--><!--Device-MEDIA_KEY_REQUEST_TYPE_UNKNOWN = 0-End--> |
| MEDIA_KEY_REQUEST_TYPE_INITIAL | Initialization request.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_INITIAL--><!--Device-MEDIA_KEY_REQUEST_TYPE_INITIAL-End--> |
| MEDIA_KEY_REQUEST_TYPE_RENEWAL | Renewal request.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_RENEWAL--><!--Device-MEDIA_KEY_REQUEST_TYPE_RENEWAL-End--> |
| MEDIA_KEY_REQUEST_TYPE_RELEASE | Release request.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_RELEASE--><!--Device-MEDIA_KEY_REQUEST_TYPE_RELEASE-End--> |
| MEDIA_KEY_REQUEST_TYPE_NONE | No request.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_NONE--><!--Device-MEDIA_KEY_REQUEST_TYPE_NONE-End--> |
| MEDIA_KEY_REQUEST_TYPE_UPDATE | Update request.<br><!--Device-MEDIA_KEY_REQUEST_TYPE_UPDATE--><!--Device-MEDIA_KEY_REQUEST_TYPE_UPDATE-End--> |

### DRM_OfflineMediaKeyStatus

```c
enum DRM_OfflineMediaKeyStatus
```

**Description**

Enumerates the statuses of offline media keys.

<!--Device-enum DRM_OfflineMediaKeyStatus--><!--Device-enum DRM_OfflineMediaKeyStatus-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0 | Unknown status.<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0--><!--Device-OFFLINE_MEDIA_KEY_STATUS_UNKNOWN = 0-End--> |
| OFFLINE_MEDIA_KEY_STATUS_USABLE | The media key is available.<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_USABLE--><!--Device-OFFLINE_MEDIA_KEY_STATUS_USABLE-End--> |
| OFFLINE_MEDIA_KEY_STATUS_INACTIVE | The media key is inactive.<br><!--Device-OFFLINE_MEDIA_KEY_STATUS_INACTIVE--><!--Device-OFFLINE_MEDIA_KEY_STATUS_INACTIVE-End--> |

### DRM_CertificateStatus

```c
enum DRM_CertificateStatus
```

**Description**

Enumerates the device certificate statuses.

<!--Device-enum DRM_CertificateStatus--><!--Device-enum DRM_CertificateStatus-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| CERT_STATUS_PROVISIONED = 0 | A device certificate is provisioned.<br><!--Device-CERT_STATUS_PROVISIONED = 0--><!--Device-CERT_STATUS_PROVISIONED = 0-End--> |
| CERT_STATUS_NOT_PROVISIONED | No device certificate is provisioned or the certificate status is abnormal.<br><!--Device-CERT_STATUS_NOT_PROVISIONED--><!--Device-CERT_STATUS_NOT_PROVISIONED-End--> |
| CERT_STATUS_EXPIRED | The device certificate has expired.<br><!--Device-CERT_STATUS_EXPIRED--><!--Device-CERT_STATUS_EXPIRED-End--> |
| CERT_STATUS_INVALID | The device certificate is invalid.<br><!--Device-CERT_STATUS_INVALID--><!--Device-CERT_STATUS_INVALID-End--> |
| CERT_STATUS_UNAVAILABLE | The device certificate is unavailable.<br><!--Device-CERT_STATUS_UNAVAILABLE--><!--Device-CERT_STATUS_UNAVAILABLE-End--> |


## Function description

### DRM_MediaKeySystemInfoCallback()

```c
typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)
```

**Description**

Defines the callback used to obtain DRM information from a media source.

<!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)--><!--Device-typedef void (*DRM_MediaKeySystemInfoCallback)(DRM_MediaKeySystemInfo *mediaKeySystemInfo)-End-->

**System capability**: SystemCapability.Multimedia.Drm.Core

**Since**: 11


