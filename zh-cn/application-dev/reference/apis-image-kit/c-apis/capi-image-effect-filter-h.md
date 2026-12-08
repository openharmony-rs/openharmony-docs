# image_effect_filter.h

## 概述

声明滤镜相关接口。<br> 开发者可以通过滤镜的接口快速实现基本的效果处理，也可以将滤镜添加到效果器中，组合成滤镜链串联执行。 系统提供了如“亮度”、“裁剪”等基本的效果处理滤镜。

**库：** libimage_effect.so

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**相关模块：** [ImageEffect](capi-image-kit-imageeffect.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) | OH_EffectFilter | 定义滤镜结构类型。 |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) | OH_EffectFilterInfo | 定义滤镜信息结构体。 |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) | OH_EffectBufferInfo | 定义图像信息。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ImageEffect_DataType](#imageeffect_datatype) | ImageEffect_DataType | 数据类型枚举值。 |
| [ImageEffect_Format](#imageeffect_format) | ImageEffect_Format | 像素格式枚举值。 |
| [ImageEffect_BufferType](#imageeffect_buffertype) | ImageEffect_BufferType | 内存类型枚举值。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_EFFECT_BRIGHTNESS_FILTER "Brightness" | 亮度滤镜，对应的参数为OH_EFFECT_FILTER_INTENSITY_KEY，参数类型为[EFFECT_DATA_TYPE_FLOAT](capi-image-effect-filter-h.md#imageeffect_datatype)。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.Multimedia.ImageEffect.Core |
| OH_EFFECT_CONTRAST_FILTER "Contrast" | 对比度滤镜，对应的参数为OH_EFFECT_FILTER_INTENSITY_KEY，参数类型为[EFFECT_DATA_TYPE_FLOAT](capi-image-effect-filter-h.md#imageeffect_datatype)。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.Multimedia.ImageEffect.Core |
| OH_EFFECT_CROP_FILTER "Crop" | 裁剪滤镜，对应的参数为OH_EFFECT_FILTER_REGION_KEY，参数类型为[EFFECT_DATA_TYPE_PTR](capi-image-effect-filter-h.md#imageeffect_datatype)， 参数值为结构体 ImageEffect_Region。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.Multimedia.ImageEffect.Core |
| OH_EFFECT_FILTER_INTENSITY_KEY "FilterIntensity" | 强度参数。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.Multimedia.ImageEffect.Core |
| OH_EFFECT_FILTER_REGION_KEY "FilterRegion" | 图像区域参数。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.Multimedia.ImageEffect.Core |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_EffectFilterInfo \*OH_EffectFilterInfo_Create()](#oh_effectfilterinfo_create) | - | 创建OH_EffectFilterInfo实例，调用[OH_EffectFilterInfo_Release](capi-image-effect-filter-h.md#oh_effectfilterinfo_release)进行资源释放。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_SetFilterName(OH_EffectFilterInfo \*info, const char \*name)](#oh_effectfilterinfo_setfiltername) | - | 设置滤镜名。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_GetFilterName(OH_EffectFilterInfo \*info, char \*\*name)](#oh_effectfilterinfo_getfiltername) | - | 获取滤镜名。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedBufferTypes(OH_EffectFilterInfo \*info, uint32_t size, ImageEffect_BufferType \*bufferTypeArray)](#oh_effectfilterinfo_setsupportedbuffertypes) | - | 设置滤镜所支持的内存类型。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedBufferTypes(OH_EffectFilterInfo \*info, uint32_t \*size, ImageEffect_BufferType \*\*bufferTypeArray)](#oh_effectfilterinfo_getsupportedbuffertypes) | - | 获取滤镜所支持的内存类型。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedFormats(OH_EffectFilterInfo \*info, uint32_t size, ImageEffect_Format \*formatArray)](#oh_effectfilterinfo_setsupportedformats) | - | 设置滤镜所支持的像素格式。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedFormats(OH_EffectFilterInfo \*info, uint32_t \*size, ImageEffect_Format \*\*formatArray)](#oh_effectfilterinfo_getsupportedformats) | - | 获取滤镜所支持的像素格式。 |
| [ImageEffect_ErrorCode OH_EffectFilterInfo_Release(OH_EffectFilterInfo \*info)](#oh_effectfilterinfo_release) | - | 销毁OH_EffectFilterInfo实例。 |
| [OH_EffectBufferInfo \*OH_EffectBufferInfo_Create()](#oh_effectbufferinfo_create) | - | 创建OH_EffectBufferInfo实例，调用[OH_EffectBufferInfo_Release](capi-image-effect-filter-h.md#oh_effectbufferinfo_release)进行资源释放。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetAddr(OH_EffectBufferInfo \*info, void \*addr)](#oh_effectbufferinfo_setaddr) | - | 设置图像内存地址。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetAddr(OH_EffectBufferInfo \*info, void \*\*addr)](#oh_effectbufferinfo_getaddr) | - | 获取图像内存地址。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetWidth(OH_EffectBufferInfo \*info, int32_t width)](#oh_effectbufferinfo_setwidth) | - | 设置图像宽度。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetWidth(OH_EffectBufferInfo \*info, int32_t \*width)](#oh_effectbufferinfo_getwidth) | - | 获取图像宽度。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetHeight(OH_EffectBufferInfo \*info, int32_t height)](#oh_effectbufferinfo_setheight) | - | 设置图像高度。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetHeight(OH_EffectBufferInfo \*info, int32_t \*height)](#oh_effectbufferinfo_getheight) | - | 获取图像高度。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetRowSize(OH_EffectBufferInfo \*info, int32_t rowSize)](#oh_effectbufferinfo_setrowsize) | - | 设置图像每一行的字节数。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetRowSize(OH_EffectBufferInfo \*info, int32_t \*rowSize)](#oh_effectbufferinfo_getrowsize) | - | 获取图像每一行的字节数。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetEffectFormat(OH_EffectBufferInfo \*info, ImageEffect_Format format)](#oh_effectbufferinfo_seteffectformat) | - | 设置图像的像素格式。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetEffectFormat(OH_EffectBufferInfo \*info, ImageEffect_Format \*format)](#oh_effectbufferinfo_geteffectformat) | - | 获取图像的像素格式。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetTextureId(OH_EffectBufferInfo \*info, int32_t textureId)](#oh_effectbufferinfo_settextureid) | - | 设置OH_EffectBufferInfo的图像的textureId。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetTextureId(OH_EffectBufferInfo \*info, int32_t \*textureId)](#oh_effectbufferinfo_gettextureid) | - | 从OH_EffectBufferInfo中获取图像的textureId。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_Release(OH_EffectBufferInfo \*info)](#oh_effectbufferinfo_release) | - | 销毁OH_EffectBufferInfo实例。 |
| [typedef bool (\*OH_EffectFilterDelegate_SetValue)(OH_EffectFilter \*filter, const char \*key, const ImageEffect_Any \*value)](#oh_effectfilterdelegate_setvalue) | OH_EffectFilterDelegate_SetValue | 自定义滤镜设置参数的回调函数，用于开发者校验参数及参数值。 |
| [typedef void (\*OH_EffectFilterDelegate_PushData)(OH_EffectFilter \*filter, OH_EffectBufferInfo \*info)](#oh_effectfilterdelegate_pushdata) | OH_EffectFilterDelegate_PushData | 自定义滤镜传递图像信息到下一级滤镜的函数指针。需要在[OH_EffectFilterDelegate_Render](capi-image-effect-filter-h.md#oh_effectfilterdelegate_render) 的回调中主动调用该函数指针。 |
| [typedef bool (\*OH_EffectFilterDelegate_Render)(OH_EffectFilter \*filter, OH_EffectBufferInfo \*info, OH_EffectFilterDelegate_PushData pushData)](#oh_effectfilterdelegate_render) | OH_EffectFilterDelegate_Render | 自定义滤镜渲染图像的回调函数。 |
| [typedef bool (\*OH_EffectFilterDelegate_Save)(OH_EffectFilter \*filter, char \*\*info)](#oh_effectfilterdelegate_save) | OH_EffectFilterDelegate_Save | 自定义滤镜序列化的回调函数，按照JSON格式进行滤镜序列化处理。 |
| [typedef OH_EffectFilter \*(\*OH_EffectFilterDelegate_Restore)(const char \*info)](#oh_effectfilterdelegate_restore) | OH_EffectFilterDelegate_Restore | 自定义滤镜反序列化的回调函数。 |
| [OH_EffectFilter \*OH_EffectFilter_Create(const char \*name)](#oh_effectfilter_create) | - | 创建OH_EffectFilter实例，调用[OH_EffectFilter_Release](capi-image-effect-filter-h.md#oh_effectfilter_release)进行资源释放。 |
| [ImageEffect_ErrorCode OH_EffectFilter_SetValue(OH_EffectFilter \*filter, const char \*key, const ImageEffect_Any \*value)](#oh_effectfilter_setvalue) | - | 设置滤镜参数。 |
| [ImageEffect_ErrorCode OH_EffectFilter_GetValue(OH_EffectFilter \*filter, const char \*key, ImageEffect_Any \*value)](#oh_effectfilter_getvalue) | - | 获取滤镜参数。 |
| [ImageEffect_ErrorCode OH_EffectFilter_Register(const OH_EffectFilterInfo \*info, const ImageEffect_FilterDelegate \*delegate)](#oh_effectfilter_register) | - | 注册自定义滤镜。 |
| [ImageEffect_FilterNames \*OH_EffectFilter_LookupFilters(const char \*key)](#oh_effectfilter_lookupfilters) | - | 查询满足条件的滤镜。 |
| [void OH_EffectFilter_ReleaseFilterNames()](#oh_effectfilter_releasefilternames) | - | 释放滤镜名内存资源。 |
| [ImageEffect_ErrorCode OH_EffectFilter_LookupFilterInfo(const char \*name, OH_EffectFilterInfo \*info)](#oh_effectfilter_lookupfilterinfo) | - | 查询滤镜信息。 |
| [ImageEffect_ErrorCode OH_EffectFilter_Render(OH_EffectFilter \*filter, OH_PixelmapNative \*inputPixelmap, OH_PixelmapNative \*outputPixelmap)](#oh_effectfilter_render) | - | 执行图像渲染。 |
| [ImageEffect_ErrorCode OH_EffectFilter_RenderWithTextureId(OH_EffectFilter \*filter, int32_t inputTextureId, int32_t outputTextureId, int32_t colorSpace)](#oh_effectfilter_renderwithtextureid) | - | 使用纹理标识渲染滤镜效果。该函数不支持相同的输入和输出图像。 |
| [ImageEffect_ErrorCode OH_EffectFilter_Release(OH_EffectFilter \*filter)](#oh_effectfilter_release) | - | 销毁OH_EffectFilter实例。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_SetTimestamp(OH_EffectBufferInfo \*info, int64_t timestamp)](#oh_effectbufferinfo_settimestamp) | - | 设置滤镜时间戳。 |
| [ImageEffect_ErrorCode OH_EffectBufferInfo_GetTimestamp(OH_EffectBufferInfo \*info, int64_t \*timestamp)](#oh_effectbufferinfo_gettimestamp) | - | 获取滤镜时间戳。 |

## 枚举类型说明

### ImageEffect_DataType

```c
enum ImageEffect_DataType
```

**描述：**

数据类型枚举值。

<!--Device-enum ImageEffect_DataType--><!--Device-enum ImageEffect_DataType-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| EFFECT_DATA_TYPE_UNKNOWN = 0 | 未定义类型。<br><!--Device-EFFECT_DATA_TYPE_UNKNOWN = 0--><!--Device-EFFECT_DATA_TYPE_UNKNOWN = 0-End--> |
| EFFECT_DATA_TYPE_INT32 = 1 | 整形。<br><!--Device-EFFECT_DATA_TYPE_INT32 = 1--><!--Device-EFFECT_DATA_TYPE_INT32 = 1-End--> |
| EFFECT_DATA_TYPE_FLOAT = 2 | 单精度浮点型。<br><!--Device-EFFECT_DATA_TYPE_FLOAT = 2--><!--Device-EFFECT_DATA_TYPE_FLOAT = 2-End--> |
| EFFECT_DATA_TYPE_DOUBLE = 3 | 双精度浮点型。<br><!--Device-EFFECT_DATA_TYPE_DOUBLE = 3--><!--Device-EFFECT_DATA_TYPE_DOUBLE = 3-End--> |
| EFFECT_DATA_TYPE_CHAR = 4 | 字节类型。<br><!--Device-EFFECT_DATA_TYPE_CHAR = 4--><!--Device-EFFECT_DATA_TYPE_CHAR = 4-End--> |
| EFFECT_DATA_TYPE_LONG = 5 | 长整型。<br><!--Device-EFFECT_DATA_TYPE_LONG = 5--><!--Device-EFFECT_DATA_TYPE_LONG = 5-End--> |
| EFFECT_DATA_TYPE_BOOL = 6 | 布尔类型。<br><!--Device-EFFECT_DATA_TYPE_BOOL = 6--><!--Device-EFFECT_DATA_TYPE_BOOL = 6-End--> |
| EFFECT_DATA_TYPE_PTR = 7 | 指针类型。<br><!--Device-EFFECT_DATA_TYPE_PTR = 7--><!--Device-EFFECT_DATA_TYPE_PTR = 7-End--> |

### ImageEffect_Format

```c
enum ImageEffect_Format
```

**描述：**

像素格式枚举值。

<!--Device-enum ImageEffect_Format--><!--Device-enum ImageEffect_Format-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| EFFECT_PIXEL_FORMAT_UNKNOWN = 0 | 未定义类型。<br><!--Device-EFFECT_PIXEL_FORMAT_UNKNOWN = 0--><!--Device-EFFECT_PIXEL_FORMAT_UNKNOWN = 0-End--> |
| EFFECT_PIXEL_FORMAT_RGBA8888 = 1 | RGBA8888类型。<br><!--Device-EFFECT_PIXEL_FORMAT_RGBA8888 = 1--><!--Device-EFFECT_PIXEL_FORMAT_RGBA8888 = 1-End--> |
| EFFECT_PIXEL_FORMAT_NV21 = 2 | NV21类型。<br><!--Device-EFFECT_PIXEL_FORMAT_NV21 = 2--><!--Device-EFFECT_PIXEL_FORMAT_NV21 = 2-End--> |
| EFFECT_PIXEL_FORMAT_NV12 = 3 | NV12类型。<br><!--Device-EFFECT_PIXEL_FORMAT_NV12 = 3--><!--Device-EFFECT_PIXEL_FORMAT_NV12 = 3-End--> |
| EFFECT_PIXEL_FORMAT_RGBA1010102 = 4 | 10bit RGBA类型。<br><!--Device-EFFECT_PIXEL_FORMAT_RGBA1010102 = 4--><!--Device-EFFECT_PIXEL_FORMAT_RGBA1010102 = 4-End--> |
| EFFECT_PIXEL_FORMAT_YCBCR_P010 = 5 | 10bit YCBCR420类型。<br><!--Device-EFFECT_PIXEL_FORMAT_YCBCR_P010 = 5--><!--Device-EFFECT_PIXEL_FORMAT_YCBCR_P010 = 5-End--> |
| EFFECT_PIXEL_FORMAT_YCRCB_P010 = 6 | 10bit YCRCB420类型。<br><!--Device-EFFECT_PIXEL_FORMAT_YCRCB_P010 = 6--><!--Device-EFFECT_PIXEL_FORMAT_YCRCB_P010 = 6-End--> |

### ImageEffect_BufferType

```c
enum ImageEffect_BufferType
```

**描述：**

内存类型枚举值。

<!--Device-enum ImageEffect_BufferType--><!--Device-enum ImageEffect_BufferType-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| EFFECT_BUFFER_TYPE_UNKNOWN = 0 | 未定义类型。<br><!--Device-EFFECT_BUFFER_TYPE_UNKNOWN = 0--><!--Device-EFFECT_BUFFER_TYPE_UNKNOWN = 0-End--> |
| EFFECT_BUFFER_TYPE_PIXEL = 1 | 像素图类型。<br><!--Device-EFFECT_BUFFER_TYPE_PIXEL = 1--><!--Device-EFFECT_BUFFER_TYPE_PIXEL = 1-End--> |
| EFFECT_BUFFER_TYPE_TEXTURE = 2 | 纹理类型。<br><!--Device-EFFECT_BUFFER_TYPE_TEXTURE = 2--><!--Device-EFFECT_BUFFER_TYPE_TEXTURE = 2-End--> |


## 函数说明

### OH_EffectFilterInfo_Create()

```c
OH_EffectFilterInfo *OH_EffectFilterInfo_Create()
```

**描述：**

创建OH_EffectFilterInfo实例，调用[OH_EffectFilterInfo_Release](capi-image-effect-filter-h.md#oh_effectfilterinfo_release)进行资源释放。

<!--Device-OH_EffectFilterInfo *OH_EffectFilterInfo_Create()--><!--Device-OH_EffectFilterInfo *OH_EffectFilterInfo_Create()-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_EffectFilterInfo \*](capi-imageeffect-oh-effectfilterinfo.md) | 返回一个指向OH_EffectFilterInfo实例的指针，创建失败时返回空指针。 |

### OH_EffectFilterInfo_SetFilterName()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_SetFilterName(OH_EffectFilterInfo *info, const char *name)
```

**描述：**

设置滤镜名。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetFilterName(OH_EffectFilterInfo *info, const char *name)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetFilterName(OH_EffectFilterInfo *info, const char *name)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| const char \*name | 滤镜名，例如：OH_EFFECT_BRIGHTNESS_FILTER。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_GetFilterName()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_GetFilterName(OH_EffectFilterInfo *info, char **name)
```

**描述：**

获取滤镜名。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetFilterName(OH_EffectFilterInfo *info, char **name)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetFilterName(OH_EffectFilterInfo *info, char **name)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| char \*\*name | 指向char数组的指针，返回滤镜名。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_SetSupportedBufferTypes()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_BufferType *bufferTypeArray)
```

**描述：**

设置滤镜所支持的内存类型。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_BufferType *bufferTypeArray)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_BufferType *bufferTypeArray)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| uint32_t size | 滤镜所支持内存类型[ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype)个数。 |
| [ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype) \*bufferTypeArray | 滤镜所支持内存类型[ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype)数组。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_GetSupportedBufferTypes()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_BufferType **bufferTypeArray)
```

**描述：**

获取滤镜所支持的内存类型。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_BufferType **bufferTypeArray)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedBufferTypes(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_BufferType **bufferTypeArray)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| uint32_t \*size | 滤镜所支持内存类型[ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype)个数。 |
| [ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype) \*\*bufferTypeArray | 滤镜所支持内存类型[ImageEffect_BufferType](capi-image-effect-filter-h.md#imageeffect_buffertype)数组。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_SetSupportedFormats()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedFormats(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_Format *formatArray)
```

**描述：**

设置滤镜所支持的像素格式。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedFormats(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_Format *formatArray)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_SetSupportedFormats(OH_EffectFilterInfo *info, uint32_t size, ImageEffect_Format *formatArray)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| uint32_t size | 滤镜所支持像素格式[ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format)个数。 |
| [ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format) \*formatArray | 滤镜所支持像素格式[ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format)数组。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_GetSupportedFormats()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedFormats(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_Format **formatArray)
```

**描述：**

获取滤镜所支持的像素格式。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedFormats(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_Format **formatArray)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_GetSupportedFormats(OH_EffectFilterInfo *info, uint32_t *size, ImageEffect_Format **formatArray)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |
| uint32_t \*size | 滤镜所支持像素格式[ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format)个数。 |
| [ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format) \*\*formatArray | 滤镜所支持像素格式[ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format)数组。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterInfo_Release()

```c
ImageEffect_ErrorCode OH_EffectFilterInfo_Release(OH_EffectFilterInfo *info)
```

**描述：**

销毁OH_EffectFilterInfo实例。

<!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_Release(OH_EffectFilterInfo *info)--><!--Device-ImageEffect_ErrorCode OH_EffectFilterInfo_Release(OH_EffectFilterInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_Create()

```c
OH_EffectBufferInfo *OH_EffectBufferInfo_Create()
```

**描述：**

创建OH_EffectBufferInfo实例，调用[OH_EffectBufferInfo_Release](capi-image-effect-filter-h.md#oh_effectbufferinfo_release)进行资源释放。

<!--Device-OH_EffectBufferInfo *OH_EffectBufferInfo_Create()--><!--Device-OH_EffectBufferInfo *OH_EffectBufferInfo_Create()-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_EffectBufferInfo \*](capi-imageeffect-oh-effectbufferinfo.md) | 返回一个指向OH_EffectBufferInfo实例的指针，创建失败时返回空指针。 |

### OH_EffectBufferInfo_SetAddr()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetAddr(OH_EffectBufferInfo *info, void *addr)
```

**描述：**

设置图像内存地址。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetAddr(OH_EffectBufferInfo *info, void *addr)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetAddr(OH_EffectBufferInfo *info, void *addr)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| void \*addr | 图像虚拟内存地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetAddr()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetAddr(OH_EffectBufferInfo *info, void **addr)
```

**描述：**

获取图像内存地址。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetAddr(OH_EffectBufferInfo *info, void **addr)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetAddr(OH_EffectBufferInfo *info, void **addr)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| void \*\*addr | 图像虚拟内存地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetWidth()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetWidth(OH_EffectBufferInfo *info, int32_t width)
```

**描述：**

设置图像宽度。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetWidth(OH_EffectBufferInfo *info, int32_t width)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetWidth(OH_EffectBufferInfo *info, int32_t width)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t width | 图像宽度，单位：像素。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetWidth()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetWidth(OH_EffectBufferInfo *info, int32_t *width)
```

**描述：**

获取图像宽度。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetWidth(OH_EffectBufferInfo *info, int32_t *width)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetWidth(OH_EffectBufferInfo *info, int32_t *width)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t \*width | 图像宽度，单位：像素。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetHeight()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetHeight(OH_EffectBufferInfo *info, int32_t height)
```

**描述：**

设置图像高度。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetHeight(OH_EffectBufferInfo *info, int32_t height)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetHeight(OH_EffectBufferInfo *info, int32_t height)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t height | 图像高度，单位：像素。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetHeight()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetHeight(OH_EffectBufferInfo *info, int32_t *height)
```

**描述：**

获取图像高度。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetHeight(OH_EffectBufferInfo *info, int32_t *height)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetHeight(OH_EffectBufferInfo *info, int32_t *height)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t \*height | 图像高度，单位：像素。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetRowSize()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetRowSize(OH_EffectBufferInfo *info, int32_t rowSize)
```

**描述：**

设置图像每一行的字节数。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetRowSize(OH_EffectBufferInfo *info, int32_t rowSize)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetRowSize(OH_EffectBufferInfo *info, int32_t rowSize)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t rowSize | 图像每一行的字节数，单位：字节。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetRowSize()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetRowSize(OH_EffectBufferInfo *info, int32_t *rowSize)
```

**描述：**

获取图像每一行的字节数。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetRowSize(OH_EffectBufferInfo *info, int32_t *rowSize)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetRowSize(OH_EffectBufferInfo *info, int32_t *rowSize)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int32_t \*rowSize | 图像每一行的字节数，单位：字节。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetEffectFormat()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format format)
```

**描述：**

设置图像的像素格式。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format format)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format format)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| [ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format) format | 图像像素格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetEffectFormat()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format *format)
```

**描述：**

获取图像的像素格式。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format *format)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetEffectFormat(OH_EffectBufferInfo *info, ImageEffect_Format *format)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| [ImageEffect_Format](capi-image-effect-filter-h.md#imageeffect_format) \*format | 图像像素格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetTextureId()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetTextureId(OH_EffectBufferInfo *info, int32_t textureId)
```

**描述：**

设置OH_EffectBufferInfo的图像的textureId。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetTextureId(OH_EffectBufferInfo *info, int32_t textureId)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetTextureId(OH_EffectBufferInfo *info, int32_t textureId)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | OH_EffectBufferInfo结构体实例指针。 |
| int32_t textureId | 图像纹理标识。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：参数缺失。 |

### OH_EffectBufferInfo_GetTextureId()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetTextureId(OH_EffectBufferInfo *info, int32_t *textureId)
```

**描述：**

从OH_EffectBufferInfo中获取图像的textureId。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetTextureId(OH_EffectBufferInfo *info, int32_t *textureId)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetTextureId(OH_EffectBufferInfo *info, int32_t *textureId)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | OH_EffectBufferInfo结构体实例指针。 |
| int32_t \*textureId | 图像纹理标识。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：参数缺失。 |

### OH_EffectBufferInfo_Release()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_Release(OH_EffectBufferInfo *info)
```

**描述：**

销毁OH_EffectBufferInfo实例。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_Release(OH_EffectBufferInfo *info)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_Release(OH_EffectBufferInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilterDelegate_SetValue()

```c
typedef bool (*OH_EffectFilterDelegate_SetValue)(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)
```

**描述：**

自定义滤镜设置参数的回调函数，用于开发者校验参数及参数值。

<!--Device-typedef bool (*OH_EffectFilterDelegate_SetValue)(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)--><!--Device-typedef bool (*OH_EffectFilterDelegate_SetValue)(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| const char \*key | 滤镜参数。 |
| const ImageEffect_Any \*value | 滤镜参数值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 参数有效时返回true，否则返回false。 |

### OH_EffectFilterDelegate_PushData()

```c
typedef void (*OH_EffectFilterDelegate_PushData)(OH_EffectFilter *filter, OH_EffectBufferInfo *info)
```

**描述：**

自定义滤镜传递图像信息到下一级滤镜的函数指针。需要在[OH_EffectFilterDelegate_Render](capi-image-effect-filter-h.md#oh_effectfilterdelegate_render) 的回调中主动调用该函数指针。

<!--Device-typedef void (*OH_EffectFilterDelegate_PushData)(OH_EffectFilter *filter, OH_EffectBufferInfo *info)--><!--Device-typedef void (*OH_EffectFilterDelegate_PushData)(OH_EffectFilter *filter, OH_EffectBufferInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息OH_EffectBufferInfo指针。 |

### OH_EffectFilterDelegate_Render()

```c
typedef bool (*OH_EffectFilterDelegate_Render)(OH_EffectFilter *filter, OH_EffectBufferInfo *info, OH_EffectFilterDelegate_PushData pushData)
```

**描述：**

自定义滤镜渲染图像的回调函数。

<!--Device-typedef bool (*OH_EffectFilterDelegate_Render)(OH_EffectFilter *filter, OH_EffectBufferInfo *info, OH_EffectFilterDelegate_PushData pushData)--><!--Device-typedef bool (*OH_EffectFilterDelegate_Render)(OH_EffectFilter *filter, OH_EffectBufferInfo *info, OH_EffectFilterDelegate_PushData pushData)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息OH_EffectBufferInfo指针。 |
| [OH_EffectFilterDelegate_PushData](capi-image-effect-filter-h.md#oh_effectfilterdelegate_pushdata) pushData | 自定义滤镜传递图像信息到下一级滤镜的函数指针OH_EffectFilterDelegate_PushData。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 执行成功时返回true，否则返回false。 |

### OH_EffectFilterDelegate_Save()

```c
typedef bool (*OH_EffectFilterDelegate_Save)(OH_EffectFilter *filter, char **info)
```

**描述：**

自定义滤镜序列化的回调函数，按照JSON格式进行滤镜序列化处理。

<!--Device-typedef bool (*OH_EffectFilterDelegate_Save)(OH_EffectFilter *filter, char **info)--><!--Device-typedef bool (*OH_EffectFilterDelegate_Save)(OH_EffectFilter *filter, char **info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| char \*\*info | 指向char数组的指针，返回序列化JSON字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 执行成功时返回true，否则返回false。 |

### OH_EffectFilterDelegate_Restore()

```c
typedef OH_EffectFilter *(*OH_EffectFilterDelegate_Restore)(const char *info)
```

**描述：**

自定义滤镜反序列化的回调函数。

<!--Device-typedef OH_EffectFilter *(*OH_EffectFilterDelegate_Restore)(const char *info)--><!--Device-typedef OH_EffectFilter *(*OH_EffectFilterDelegate_Restore)(const char *info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*info | 序列化JSON字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_EffectFilter \*](capi-imageeffect-oh-effectfilter.md) | 执行成功时返回OH_EffectFilter实例，否则返回空指针。 |

### OH_EffectFilter_Create()

```c
OH_EffectFilter *OH_EffectFilter_Create(const char *name)
```

**描述：**

创建OH_EffectFilter实例，调用[OH_EffectFilter_Release](capi-image-effect-filter-h.md#oh_effectfilter_release)进行资源释放。

<!--Device-OH_EffectFilter *OH_EffectFilter_Create(const char *name)--><!--Device-OH_EffectFilter *OH_EffectFilter_Create(const char *name)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*name | 滤镜名，例如：OH_EFFECT_BRIGHTNESS_FILTER。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_EffectFilter \*](capi-imageeffect-oh-effectfilter.md) | 返回一个指向OH_EffectFilter实例的指针，创建失败时返回空指针。 |

### OH_EffectFilter_SetValue()

```c
ImageEffect_ErrorCode OH_EffectFilter_SetValue(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)
```

**描述：**

设置滤镜参数。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_SetValue(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_SetValue(OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| const char \*key | 滤镜参数，例如：OH_EFFECT_FILTER_INTENSITY_KEY。 |
| const ImageEffect_Any \*value | 滤镜参数值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。EFFECT_KEY_ERROR：参数无效。EFFECT_PARAM_ERROR：参数值无效。 |

### OH_EffectFilter_GetValue()

```c
ImageEffect_ErrorCode OH_EffectFilter_GetValue(OH_EffectFilter *filter, const char *key, ImageEffect_Any *value)
```

**描述：**

获取滤镜参数。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_GetValue(OH_EffectFilter *filter, const char *key, ImageEffect_Any *value)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_GetValue(OH_EffectFilter *filter, const char *key, ImageEffect_Any *value)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| const char \*key | 滤镜参数，例如：OH_EFFECT_FILTER_INTENSITY_KEY。 |
| ImageEffect_Any \*value | 滤镜参数值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。EFFECT_KEY_ERROR：参数无效。 |

### OH_EffectFilter_Register()

```c
ImageEffect_ErrorCode OH_EffectFilter_Register(const OH_EffectFilterInfo *info, const ImageEffect_FilterDelegate *delegate)
```

**描述：**

注册自定义滤镜。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_Register(const OH_EffectFilterInfo *info, const ImageEffect_FilterDelegate *delegate)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_Register(const OH_EffectFilterInfo *info, const ImageEffect_FilterDelegate *delegate)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针OH_EffectFilterInfo。 |
| const ImageEffect_FilterDelegate \*delegate | 自定义滤镜回调函数ImageEffect_FilterDelegate。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilter_LookupFilters()

```c
ImageEffect_FilterNames *OH_EffectFilter_LookupFilters(const char *key)
```

**描述：**

查询满足条件的滤镜。

<!--Device-ImageEffect_FilterNames *OH_EffectFilter_LookupFilters(const char *key)--><!--Device-ImageEffect_FilterNames *OH_EffectFilter_LookupFilters(const char *key)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*key | 查询条件，可根据“Default”关键词查询所有的滤镜。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ImageEffect_FilterNames \* | 滤镜名列表。 |

### OH_EffectFilter_ReleaseFilterNames()

```c
void OH_EffectFilter_ReleaseFilterNames()
```

**描述：**

释放滤镜名内存资源。

<!--Device-void OH_EffectFilter_ReleaseFilterNames()--><!--Device-void OH_EffectFilter_ReleaseFilterNames()-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

### OH_EffectFilter_LookupFilterInfo()

```c
ImageEffect_ErrorCode OH_EffectFilter_LookupFilterInfo(const char *name, OH_EffectFilterInfo *info)
```

**描述：**

查询滤镜信息。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_LookupFilterInfo(const char *name, OH_EffectFilterInfo *info)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_LookupFilterInfo(const char *name, OH_EffectFilterInfo *info)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*name | 滤镜名。 |
| [OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md) \*info | 滤镜信息指针OH_EffectFilterInfo。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针或其他无效值。 |

### OH_EffectFilter_Render()

```c
ImageEffect_ErrorCode OH_EffectFilter_Render(OH_EffectFilter *filter, OH_PixelmapNative *inputPixelmap, OH_PixelmapNative *outputPixelmap)
```

**描述：**

执行图像渲染。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_Render(OH_EffectFilter *filter, OH_PixelmapNative *inputPixelmap, OH_PixelmapNative *outputPixelmap)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_Render(OH_EffectFilter *filter, OH_PixelmapNative *inputPixelmap, OH_PixelmapNative *outputPixelmap)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*inputPixelmap | 输入图像。 |
| [OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md) \*outputPixelmap | 输出图像。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectFilter_RenderWithTextureId()

```c
ImageEffect_ErrorCode OH_EffectFilter_RenderWithTextureId(OH_EffectFilter *filter, int32_t inputTextureId, int32_t outputTextureId, int32_t colorSpace)
```

**描述：**

使用纹理标识渲染滤镜效果。该函数不支持相同的输入和输出图像。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_RenderWithTextureId(OH_EffectFilter *filter, int32_t inputTextureId, int32_t outputTextureId, int32_t colorSpace)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_RenderWithTextureId(OH_EffectFilter *filter, int32_t inputTextureId, int32_t outputTextureId, int32_t colorSpace)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | OH_EffectFilter结构体实例指针。 |
| int32_t inputTextureId | 输入纹理标识。输入的纹理标识必须是有效的且绑定了GL_TEXTURE_2D类型的纹理。 |
| int32_t outputTextureId | 输出纹理标识，输入纹理标识必须是一个有效的纹理。 如果纹理标识未被绑定纹理图片，纹理标识会自动绑定GL_TEXTURE_2D类型； 如果纹理标识已经被绑定纹理且尺寸不合适，结果可能会被裁剪或部分填充到此纹理上。 |
| int32_t colorSpace | 图片对应的色彩空间。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：参数缺失。 |

### OH_EffectFilter_Release()

```c
ImageEffect_ErrorCode OH_EffectFilter_Release(OH_EffectFilter *filter)
```

**描述：**

销毁OH_EffectFilter实例。

<!--Device-ImageEffect_ErrorCode OH_EffectFilter_Release(OH_EffectFilter *filter)--><!--Device-ImageEffect_ErrorCode OH_EffectFilter_Release(OH_EffectFilter *filter)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectFilter](capi-imageeffect-oh-effectfilter.md) \*filter | 滤镜指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_SetTimestamp()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_SetTimestamp(OH_EffectBufferInfo *info, int64_t timestamp)
```

**描述：**

设置滤镜时间戳。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetTimestamp(OH_EffectBufferInfo *info, int64_t timestamp)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_SetTimestamp(OH_EffectBufferInfo *info, int64_t timestamp)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int64_t timestamp | 图像帧数据的时间戳。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |

### OH_EffectBufferInfo_GetTimestamp()

```c
ImageEffect_ErrorCode OH_EffectBufferInfo_GetTimestamp(OH_EffectBufferInfo *info, int64_t *timestamp)
```

**描述：**

获取滤镜时间戳。

<!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetTimestamp(OH_EffectBufferInfo *info, int64_t *timestamp)--><!--Device-ImageEffect_ErrorCode OH_EffectBufferInfo_GetTimestamp(OH_EffectBufferInfo *info, int64_t *timestamp)-End-->

**系统能力：** SystemCapability.Multimedia.ImageEffect.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md) \*info | 图像信息指针。 |
| int64_t \*timestamp | 图像帧数据的时间戳。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageEffect_ErrorCode](capi-image-effect-errors-h.md#imageeffect_errorcode) | EFFECT_SUCCESS：方法调用成功。EFFECT_ERROR_PARAM_INVALID：入参为空指针。 |


