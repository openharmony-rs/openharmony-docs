# image_mdk.h

## 概述

声明访问图像矩形、大小、格式和组件数据的函数。

**库：** libimage_ndk.z.so

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**相关模块：** [Image](capi-image-kit-image.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OhosImageRect](capi-image-ohosimagerect.md) | - | 定义图像矩形信息。 |
| [OhosImageComponent](capi-image-ohosimagecomponent.md) | - | 定义图像组件信息。 |
| [ImageNative_](capi-image-imagenative-.md) | ImageNative | 为图像接口定义native层图像对象。 |

### 枚举

| 名称 | 描述 |
| -- | -- |
| [anonymous0](#anonymous0) | 图像格式枚举值。 |
| [anonymous1](#anonymous1) | 图像颜色通道类型枚举值。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ImageNative\* OH_Image_InitImageNative(napi_env env, napi_value source)](#oh_image_initimagenative) | 从输入的JavaScript Native API图像对象中解析native ImageNative对象。 |
| [int32_t OH_Image_ClipRect(const ImageNative\* native, struct OhosImageRect\* rect)](#oh_image_cliprect) | 获取native ImageNative对象OhosImageRect信息。 |
| [int32_t OH_Image_Size(const ImageNative\* native, struct OhosImageSize\* size)](#oh_image_size) | 获取native ImageNative对象的OhosImageSize信息。 <br>如果ImageNative对象所存储的是相机预览流数据，即YUV图像数据，那么获取到的OhosImageSize中的宽高分别对应YUV图像的宽高；如果ImageNative对象所存储的是相机拍照流数据，即JPEG图像， 由于已经是编码后的数据，OhosImageSize中的宽等于JPEG数据大小，高等于1。 <br>ImageNative对象所存储的数据是预览流还是拍照流，取决于应用将receiver中的surfaceId传给相机的previewOutput还是captureOutput。相机预览与拍照最佳实践请参考 预览流二次处理(C/C++)与拍照(C/C++)。 |
| [int32_t OH_Image_Format(const ImageNative\* native, int32_t\* format)](#oh_image_format) | 获取native ImageNative对象的图像格式。 |
| [int32_t OH_Image_GetComponent(const ImageNative\* native, int32_t componentType, struct OhosImageComponent\* componentNative)](#oh_image_getcomponent) | 从native ImageNative对象中获取OhosImageComponent。 |
| [int32_t OH_Image_Release(ImageNative\* native)](#oh_image_release) | 释放ImageNative native对象。 <br>这个方法无法释放JavaScript Native API Image对象，而是释放被[OH_Image_InitImageNative](capi-image-mdk-h.md#oh_image_initimagenative)解析的ImageNative native对象。 |

## 枚举类型说明

### anonymous0

```c
enum anonymous0
```

**描述：**

图像格式枚举值。

<!--Device-enum anonymous0--><!--Device-enum anonymous0-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OHOS_IMAGE_FORMAT_YCBCR_422_SP = 1000 | YCBCR422 semi-planar格式。<br><!--Device-OHOS_IMAGE_FORMAT_YCBCR_422_SP = 1000--><!--Device-OHOS_IMAGE_FORMAT_YCBCR_422_SP = 1000-End--> |
| OHOS_IMAGE_FORMAT_JPEG = 2000 | JPEG编码格式。<br><!--Device-OHOS_IMAGE_FORMAT_JPEG = 2000--><!--Device-OHOS_IMAGE_FORMAT_JPEG = 2000-End--> |

### anonymous1

```c
enum anonymous1
```

**描述：**

图像颜色通道类型枚举值。

<!--Device-enum anonymous1--><!--Device-enum anonymous1-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OHOS_IMAGE_COMPONENT_FORMAT_YUV_Y = 1 | 亮度信息。<br><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_Y = 1--><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_Y = 1-End--> |
| OHOS_IMAGE_COMPONENT_FORMAT_YUV_U = 2 | 色度信息。<br><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_U = 2--><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_U = 2-End--> |
| OHOS_IMAGE_COMPONENT_FORMAT_YUV_V = 3 | 色差值信息。<br><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_V = 3--><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_YUV_V = 3-End--> |
| OHOS_IMAGE_COMPONENT_FORMAT_JPEG = 4 | JPEG格式。<br><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_JPEG = 4--><!--Device-OHOS_IMAGE_COMPONENT_FORMAT_JPEG = 4-End--> |


## 函数说明

### OH_Image_InitImageNative()

```c
ImageNative* OH_Image_InitImageNative(napi_env env, napi_value source)
```

**描述：**

从输入的JavaScript Native API图像对象中解析native ImageNative对象。

<!--Device-ImageNative* OH_Image_InitImageNative(napi_env env, napi_value source)--><!--Device-ImageNative* OH_Image_InitImageNative(napi_env env, napi_value source)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| napi_env env | 表示指向JNI环境的指针。 |
| napi_value source | 表示JavaScript Native API图像对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ImageNative\*](capi-image-imagenative-.md) | 如果操作成功返回ImageNative指针对象，如果操作失败返回空指针。 |

**参考：**

ImageNative, OH_Image_Release


### OH_Image_ClipRect()

```c
int32_t OH_Image_ClipRect(const ImageNative* native, struct OhosImageRect* rect)
```

**描述：**

获取native ImageNative对象OhosImageRect信息。

<!--Device-int32_t OH_Image_ClipRect(const ImageNative* native, struct OhosImageRect* rect)--><!--Device-int32_t OH_Image_ClipRect(const ImageNative* native, struct OhosImageRect* rect)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ImageNative](capi-image-imagenative-.md)\* native | 表示指向ImageNative native层对象的指针。 |
| [struct OhosImageRect](capi-image-ohosimagerect.md)\* rect | 表示作为转换结果的OhosImageRect对象指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode)：<br>IMAGE_RESULT_SUCCESS：操作成功。<br>IMAGE_RESULT_JNI_ENV_ABNORMAL：JNI环境异常。<br>IMAGE_RESULT_INVALID_PARAMETER：参数无效。<br>IMAGE_RESULT_SURFACE_GET_PARAMETER_FAILED：从surface获取参数失败。<br>IMAGE_RESULT_BAD_PARAMETER：参数错误。 |

**参考：**

ImageNative, OhosImageRect


### OH_Image_Size()

```c
int32_t OH_Image_Size(const ImageNative* native, struct OhosImageSize* size)
```

**描述：**

获取native ImageNative对象的OhosImageSize信息。 <br>如果ImageNative对象所存储的是相机预览流数据，即YUV图像数据，那么获取到的OhosImageSize中的宽高分别对应YUV图像的宽高；如果ImageNative对象所存储的是相机拍照流数据，即JPEG图像， 由于已经是编码后的数据，OhosImageSize中的宽等于JPEG数据大小，高等于1。 <br>ImageNative对象所存储的数据是预览流还是拍照流，取决于应用将receiver中的surfaceId传给相机的previewOutput还是captureOutput。相机预览与拍照最佳实践请参考 预览流二次处理(C/C++)与拍照(C/C++)。

<!--Device-int32_t OH_Image_Size(const ImageNative* native, struct OhosImageSize* size)--><!--Device-int32_t OH_Image_Size(const ImageNative* native, struct OhosImageSize* size)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ImageNative](capi-image-imagenative-.md)\* native | 表示ImageNative native对象的指针。 |
| [struct OhosImageSize](capi-image-ohosimagesize.md)\* size | 表示作为转换结果的OhosImageSize对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode)：<br>IMAGE_RESULT_SUCCESS：操作成功。<br>IMAGE_RESULT_JNI_ENV_ABNORMAL：JNI环境异常。<br>IMAGE_RESULT_INVALID_PARAMETER：参数无效。<br>IMAGE_RESULT_SURFACE_GET_PARAMETER_FAILED：从surface获取参数失败。<br>IMAGE_RESULT_BAD_PARAMETER：参数错误。 |

**参考：**

ImageNative, OhosImageSize


### OH_Image_Format()

```c
int32_t OH_Image_Format(const ImageNative* native, int32_t* format)
```

**描述：**

获取native ImageNative对象的图像格式。

<!--Device-int32_t OH_Image_Format(const ImageNative* native, int32_t* format)--><!--Device-int32_t OH_Image_Format(const ImageNative* native, int32_t* format)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ImageNative](capi-image-imagenative-.md)\* native | 表示ImageNative native对象的指针。 |
| int32_t\* format | 表示作为转换结果的图像格式对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode)：<br>IMAGE_RESULT_SUCCESS：操作成功。<br>IMAGE_RESULT_JNI_ENV_ABNORMAL：JNI环境异常。<br>IMAGE_RESULT_INVALID_PARAMETER：参数无效。<br>IMAGE_RESULT_SURFACE_GET_PARAMETER_FAILED：从surface获取参数失败。<br>IMAGE_RESULT_BAD_PARAMETER：参数错误。 |

**参考：**

[ImageNative](capi-image-imagenative-.md)


### OH_Image_GetComponent()

```c
int32_t OH_Image_GetComponent(const ImageNative* native, int32_t componentType, struct OhosImageComponent* componentNative)
```

**描述：**

从native ImageNative对象中获取OhosImageComponent。

<!--Device-int32_t OH_Image_GetComponent(const ImageNative* native, int32_t componentType, struct OhosImageComponent* componentNative)--><!--Device-int32_t OH_Image_GetComponent(const ImageNative* native, int32_t componentType, struct OhosImageComponent* componentNative)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ImageNative](capi-image-imagenative-.md)\* native | 表示ImageNative native对象的指针。 |
| int32_t componentType | 表示所需组件的组件类型。 |
| [struct OhosImageComponent](capi-image-ohosimagecomponent.md)\* componentNative | 表示转换结果的OhosImageComponent对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode)：<br>IMAGE_RESULT_SUCCESS：操作成功。<br>IMAGE_RESULT_JNI_ENV_ABNORMAL：JNI环境异常。<br>IMAGE_RESULT_INVALID_PARAMETER：参数无效。<br>IMAGE_RESULT_SURFACE_GET_PARAMETER_FAILED：从surface获取参数失败。<br>IMAGE_RESULT_BAD_PARAMETER：参数错误。 |

**参考：**

ImageNative, OhosImageComponent


### OH_Image_Release()

```c
int32_t OH_Image_Release(ImageNative* native)
```

**描述：**

释放ImageNative native对象。 <br>这个方法无法释放JavaScript Native API Image对象，而是释放被[OH_Image_InitImageNative](capi-image-mdk-h.md#oh_image_initimagenative)解析的ImageNative native对象。

<!--Device-int32_t OH_Image_Release(ImageNative* native)--><!--Device-int32_t OH_Image_Release(ImageNative* native)-End-->

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ImageNative](capi-image-imagenative-.md)\* native | 表示ImageNative native对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode)：<br>IMAGE_RESULT_SUCCESS：操作成功。<br>IMAGE_RESULT_JNI_ENV_ABNORMAL：JNI环境异常。<br>IMAGE_RESULT_INVALID_PARAMETER：参数无效。<br>IMAGE_RESULT_BAD_PARAMETER：参数错误。 |

**参考：**

ImageNative, OH_Image_InitImageNative



