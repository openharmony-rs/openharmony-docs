# image_pixel_map_napi.h

## 概述

声明可以锁定并访问pixelmap数据的方法，声明解锁的方法。

**库：** libpixelmap_ndk.z.so

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**相关模块：** [Image](capi-image-kit-image.md)

## 汇总

### 结构体

| 名称 | 描述 |
| -- | -- |
| [OhosPixelMapInfo](capi-image-ohospixelmapinfo.md) | 用于定义PixelMap的相关信息。 |

### 枚举

| 名称 | 描述 |
| -- | -- |
| [anonymous0](#anonymous0) | 函数方法返回值的错误码的枚举。(已废弃) |
| [anonymous1](#anonymous1) | 像素格式的枚举。(已废弃) |
| [anonymous2](#anonymous2) | PixelMap缩放类型的枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_GetImageInfo(napi_env env, napi_value value, OhosPixelMapInfo \*info)](#oh_getimageinfo) | 获取PixelMap的信息，并记录信息到[OhosPixelMapInfo](capi-image-ohospixelmapinfo.md)结构中。(已废弃) |
| [int32_t OH_AccessPixels(napi_env env, napi_value value, void\*\* addrPtr)](#oh_accesspixels) | 获取PixelMap对象数据的内存地址，并锁定该内存。<br><br> 函数执行成功后，\*addrPtr就是获取的待访问的内存地址。访问操作完成后，必须要使用[OH_UnAccessPixels](capi-image-pixel-map-napi-h.md#oh_unaccesspixels)来释放锁，否则的话资源无法被释放。 待解锁后，内存地址就不可以再被访问和操作。(已废弃) |
| [int32_t OH_UnAccessPixels(napi_env env, napi_value value)](#oh_unaccesspixels) | 释放PixelMap对象数据的内存锁，用于匹配方法[OH_AccessPixels](capi-image-pixel-map-napi-h.md#oh_accesspixels)。(已废弃) |

## 枚举类型说明

### anonymous0

```c
enum anonymous0
```

**描述：**

函数方法返回值的错误码的枚举。

<!--Device-enum anonymous0--><!--Device-enum anonymous0-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**废弃版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OHOS_IMAGE_RESULT_SUCCESS = 0 | 成功的结果。<br><!--Device-OHOS_IMAGE_RESULT_SUCCESS = 0--><!--Device-OHOS_IMAGE_RESULT_SUCCESS = 0-End--> |
| OHOS_IMAGE_RESULT_BAD_PARAMETER = -1 | 无效值。<br><!--Device-OHOS_IMAGE_RESULT_BAD_PARAMETER = -1--><!--Device-OHOS_IMAGE_RESULT_BAD_PARAMETER = -1-End--> |

### anonymous1

```c
enum anonymous1
```

**描述：**

像素格式的枚举。

<!--Device-enum anonymous1--><!--Device-enum anonymous1-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**废弃版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OHOS_PIXEL_MAP_FORMAT_NONE = 0 | 未知的格式。<br><!--Device-OHOS_PIXEL_MAP_FORMAT_NONE = 0--><!--Device-OHOS_PIXEL_MAP_FORMAT_NONE = 0-End--> |
| OHOS_PIXEL_MAP_FORMAT_RGBA_8888 = 3 | RGBA_8888格式。<br><!--Device-OHOS_PIXEL_MAP_FORMAT_RGBA_8888 = 3--><!--Device-OHOS_PIXEL_MAP_FORMAT_RGBA_8888 = 3-End--> |
| OHOS_PIXEL_MAP_FORMAT_RGB_565 = 2 | RGB_565格式。<br><!--Device-OHOS_PIXEL_MAP_FORMAT_RGB_565 = 2--><!--Device-OHOS_PIXEL_MAP_FORMAT_RGB_565 = 2-End--> |

### anonymous2

```c
enum anonymous2
```

**描述：**

PixelMap缩放类型的枚举。

<!--Device-enum anonymous2--><!--Device-enum anonymous2-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OHOS_PIXEL_MAP_SCALE_MODE_FIT_TARGET_SIZE = 0 | 适应目标图片大小的格式。<br><!--Device-OHOS_PIXEL_MAP_SCALE_MODE_FIT_TARGET_SIZE = 0--><!--Device-OHOS_PIXEL_MAP_SCALE_MODE_FIT_TARGET_SIZE = 0-End--> |
| OHOS_PIXEL_MAP_SCALE_MODE_CENTER_CROP = 1 | 以中心进行缩放的格式。<br><!--Device-OHOS_PIXEL_MAP_SCALE_MODE_CENTER_CROP = 1--><!--Device-OHOS_PIXEL_MAP_SCALE_MODE_CENTER_CROP = 1-End--> |


## 函数说明

### OH_GetImageInfo()

```c
int32_t OH_GetImageInfo(napi_env env, napi_value value, OhosPixelMapInfo *info)
```

**描述：**

获取PixelMap的信息，并记录信息到[OhosPixelMapInfo](capi-image-ohospixelmapinfo.md)结构中。

<!--Device-int32_t OH_GetImageInfo(napi_env env, napi_value value, OhosPixelMapInfo *info)--><!--Device-int32_t OH_GetImageInfo(napi_env env, napi_value value, OhosPixelMapInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| napi_env env | napi的环境指针。 |
| napi_value value | 应用层的PixelMap对象。 |
| [OhosPixelMapInfo](capi-image-ohospixelmapinfo.md) \*info | 用于保存信息的指针对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码：<br> OHOS_IMAGE_RESULT_SUCCESS：操作成功。<br> OHOS_IMAGE_RESULT_BAD_PARAMETER：操作失败。 |

### OH_AccessPixels()

```c
int32_t OH_AccessPixels(napi_env env, napi_value value, void** addrPtr)
```

**描述：**

获取PixelMap对象数据的内存地址，并锁定该内存。<br><br> 函数执行成功后，\*addrPtr就是获取的待访问的内存地址。访问操作完成后，必须要使用[OH_UnAccessPixels](capi-image-pixel-map-napi-h.md#oh_unaccesspixels)来释放锁，否则的话资源无法被释放。 待解锁后，内存地址就不可以再被访问和操作。

<!--Device-int32_t OH_AccessPixels(napi_env env, napi_value value, void** addrPtr)--><!--Device-int32_t OH_AccessPixels(napi_env env, napi_value value, void** addrPtr)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| napi_env env | napi的环境指针。 |
| napi_value value | 应用层的PixelMap对象。 |
| void\*\* addrPtr | 用于指向的内存地址的双指针对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码：<br> OHOS_IMAGE_RESULT_SUCCESS：操作成功。<br> OHOS_IMAGE_RESULT_BAD_PARAMETER：操作失败。 |

### OH_UnAccessPixels()

```c
int32_t OH_UnAccessPixels(napi_env env, napi_value value)
```

**描述：**

释放PixelMap对象数据的内存锁，用于匹配方法[OH_AccessPixels](capi-image-pixel-map-napi-h.md#oh_accesspixels)。

<!--Device-int32_t OH_UnAccessPixels(napi_env env, napi_value value)--><!--Device-int32_t OH_UnAccessPixels(napi_env env, napi_value value)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 8

**废弃版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| napi_env env | napi的环境指针。 |
| napi_value value | 应用层的PixelMap对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码：<br> OHOS_IMAGE_RESULT_SUCCESS：操作成功。<br> OHOS_IMAGE_RESULT_BAD_PARAMETER：操作失败。 |


