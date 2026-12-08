# ResourceManager_Configuration

```c
typedef struct ResourceManager_Configuration {...} ResourceManager_Configuration
```

## 概述

设备状态的结构体。

<!--Device-struct ResourceManager_Configuration {...}--><!--Device-struct ResourceManager_Configuration {...}-End-->

**系统能力：** SystemCapability.Global.ResourceManager

**起始版本：** 12

**相关模块：** [resourcemanager](capi-localization-kit-resourcemanager.md)

**所在头文件：** [resmgr_common.h](capi-resmgr-common-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [ResourceManager_Direction](capi-resmgr-common-h.md#resourcemanager_direction) direction | 表示屏幕方向。<br><!--Device-ResourceManager_Direction direction--><!--Device-ResourceManager_Direction direction-End--> |
| char\* locale | 表示语言、文字、国家或地区，如zh_Hans_CN。<br><!--Device-char* locale--><!--Device-char* locale-End--> |
| [ResourceManager_DeviceType](capi-resmgr-common-h.md#resourcemanager_devicetype) deviceType | 表示设备类型。<br><!--Device-ResourceManager_DeviceType deviceType--><!--Device-ResourceManager_DeviceType deviceType-End--> |
| [ScreenDensity](capi-resmgr-common-h.md#screendensity) screenDensity | 表示屏幕密度。<br><!--Device-ScreenDensity screenDensity--><!--Device-ScreenDensity screenDensity-End--> |
| [ResourceManager_ColorMode](capi-resmgr-common-h.md#resourcemanager_colormode) colorMode | 表示颜色模式。<br><!--Device-ResourceManager_ColorMode colorMode--><!--Device-ResourceManager_ColorMode colorMode-End--> |
| uint32_t mcc | 表示移动国家码。<br><!--Device-uint32_t mcc--><!--Device-uint32_t mcc-End--> |
| uint32_t mnc | 表示移动网络码。<br><!--Device-uint32_t mnc--><!--Device-uint32_t mnc-End--> |
| uint32_t reserved[20] | 保留属性。<br><!--Device-uint32_t reserved[20]--><!--Device-uint32_t reserved[20]-End--> |


