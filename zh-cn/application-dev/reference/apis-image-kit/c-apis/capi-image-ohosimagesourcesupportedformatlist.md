# OhosImageSourceSupportedFormatList

```c
struct OhosImageSourceSupportedFormatList {...}
```

## 概述

定义图像源支持的格式字符串。此选项给[OhosImageSourceSupportedFormatList](capi-image-ohosimagesourcesupportedformatlist.md)和[OH_ImageSource_GetSupportedFormats](capi-image-source-mdk-h.md#oh_imagesource_getsupportedformats)接口使用。

<!--Device-struct OhosImageSourceSupportedFormatList {...}--><!--Device-struct OhosImageSourceSupportedFormatList {...}-End-->

**系统能力：** SystemCapability.Multimedia.Image.ImageSource

**起始版本：** 10

**相关模块：** [Image](capi-image-kit-image.md)

**所在头文件：** [image_source_mdk.h](capi-image-source-mdk-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| struct OhosImageSourceSupportedFormat\*\* supportedFormatList = nullptr | Image source supported format string list head.<br>**起始版本：** 10<br><!--Device-struct OhosImageSourceSupportedFormat** supportedFormatList = nullptr--><!--Device-struct OhosImageSourceSupportedFormat** supportedFormatList = nullptr-End--> |
| size_t size = 0 | Image source supported format string list size.<br>**起始版本：** 10<br><!--Device-size_t size = 0--><!--Device-size_t size = 0-End--> |
| [struct OhosImageSourceSupportedFormat\*](capi-image-ohosimagesourcesupportedformat.md)\* supportedFormatList | Image source supported format string list head.<br>**起始版本：** 10<br><!--Device-struct OhosImageSourceSupportedFormat** supportedFormatList--><!--Device-struct OhosImageSourceSupportedFormat** supportedFormatList-End--> |
| size_t size | Image source supported format string list size.<br>**起始版本：** 10<br><!--Device-size_t size--><!--Device-size_t size-End--> |


