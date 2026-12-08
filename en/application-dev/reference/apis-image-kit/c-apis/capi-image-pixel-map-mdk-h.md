# image_pixel_map_mdk.h

## Overview

Declares the APIs that can lock, access, and unlock a pixel map.

**Library**: libpixelmap_ndk.z.so

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Related module**: [Image](capi-image-kit-image.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OhosPixelMapInfos](capi-image-ohospixelmapinfos.md) | OhosPixelMapInfos | Defines the pixel map information. |
| [OhosPixelMapCreateOps](capi-image-ohospixelmapcreateops.md) | - | Defines the options used for creating a pixel map. |
| [NativePixelMap_](capi-image-nativepixelmap-.md) | - | Defines the native pixel map information. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [anonymous0](#anonymous0) | - | Enumerates the pixel map alpha types. |
| [anonymous1](#anonymous1) | - | Enumerates the pixel map editing types. |
| [OH_PixelMap_AntiAliasingLevel](#oh_pixelmap_antialiasinglevel) | OH_PixelMap_AntiAliasingLevel | Enumerates the anti-aliasing level. |

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_PixelMap_CreatePixelMap(napi_env env, OhosPixelMapCreateOps info, void\* buf, size_t len, napi_value\* res)](#oh_pixelmap_createpixelmap) | Creates a PixelMap object. Currently, only BGRA input streams are supported. |
| [int32_t OH_PixelMap_CreatePixelMapWithStride(napi_env env, OhosPixelMapCreateOps info, void\* buf, size_t len, int32_t rowStride, napi_value\* res)](#oh_pixelmap_createpixelmapwithstride) | Creates a PixelMap object. |
| [int32_t OH_PixelMap_CreateAlphaPixelMap(napi_env env, napi_value source, napi_value\* alpha)](#oh_pixelmap_createalphapixelmap) | Creates a PixelMap object that contains only alpha channel information. |
| [NativePixelMap\* OH_PixelMap_InitNativePixelMap(napi_env env, napi_value source)](#oh_pixelmap_initnativepixelmap) | Initializes a NativePixelMap object. |
| [int32_t OH_PixelMap_GetBytesNumberPerRow(const NativePixelMap\* native, int32_t\* num)](#oh_pixelmap_getbytesnumberperrow) | Obtains the number of bytes per row of a NativePixelMap object. |
| [int32_t OH_PixelMap_GetIsEditable(const NativePixelMap\* native, int32_t\* editable)](#oh_pixelmap_getiseditable) | Checks whether a NativePixelMap object is editable. |
| [int32_t OH_PixelMap_IsSupportAlpha(const NativePixelMap\* native, int32_t\* alpha)](#oh_pixelmap_issupportalpha) | Checks whether a NativePixelMap object supports alpha channels. |
| [int32_t OH_PixelMap_SetAlphaAble(const NativePixelMap\* native, int32_t alpha)](#oh_pixelmap_setalphaable) | Sets an alpha channel for a NativePixelMap object. |
| [int32_t OH_PixelMap_GetDensity(const NativePixelMap\* native, int32_t\* density)](#oh_pixelmap_getdensity) | Obtains the pixel density of a NativePixelMap object. |
| [int32_t OH_PixelMap_SetDensity(const NativePixelMap\* native, int32_t density)](#oh_pixelmap_setdensity) | Sets the pixel density for a NativePixelMap object. |
| [int32_t OH_PixelMap_SetOpacity(const NativePixelMap\* native, float opacity)](#oh_pixelmap_setopacity) | Sets the opacity for a NativePixelMap object. |
| [int32_t OH_PixelMap_Scale(const NativePixelMap\* native, float x, float y)](#oh_pixelmap_scale) | Scales a NativePixelMap object. |
| [int32_t OH_PixelMap_ScaleWithAntiAliasing(const NativePixelMap\* native, float x, float y, OH_PixelMap_AntiAliasingLevel level)](#oh_pixelmap_scalewithantialiasing) | Scales a NativePixelMap object based on the specified anti-aliasing level, width, and height. |
| [int32_t OH_PixelMap_Translate(const NativePixelMap\* native, float x, float y)](#oh_pixelmap_translate) | Translates a NativePixelMap object. |
| [int32_t OH_PixelMap_Rotate(const NativePixelMap\* native, float angle)](#oh_pixelmap_rotate) | Rotates a NativePixelMap object. |
| [int32_t OH_PixelMap_Flip(const NativePixelMap\* native, int32_t x, int32_t y)](#oh_pixelmap_flip) | Flips a NativePixelMap object. |
| [int32_t OH_PixelMap_Crop(const NativePixelMap\* native, int32_t x, int32_t y, int32_t width, int32_t height)](#oh_pixelmap_crop) | Crops a NativePixelMap object. |
| [int32_t OH_PixelMap_GetImageInfo(const NativePixelMap\* native, OhosPixelMapInfos \*info)](#oh_pixelmap_getimageinfo) | Obtains the image information of a NativePixelMap object. |
| [int32_t OH_PixelMap_AccessPixels(const NativePixelMap\* native, void\*\* addr)](#oh_pixelmap_accesspixels) | Obtains the memory address of a NativePixelMap object and locks the memory. |
| [int32_t OH_PixelMap_UnAccessPixels(const NativePixelMap\* native)](#oh_pixelmap_unaccesspixels) | Unlocks the memory of a NativePixelMap object. This function is used with [OH_PixelMap_AccessPixels](capi-image-pixel-map-mdk-h.md#oh_pixelmap_accesspixels) in pairs. |

## Enum type description

### anonymous0

```c
enum anonymous0
```

**Description**

Enumerates the pixel map alpha types.

<!--Device-enum anonymous0--><!--Device-enum anonymous0-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

| Enum item | Description |
| -- | -- |
| OHOS_PIXEL_MAP_ALPHA_TYPE_UNKNOWN = 0 | Unknown format.<br><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_UNKNOWN = 0--><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_UNKNOWN = 0-End--> |
| OHOS_PIXEL_MAP_ALPHA_TYPE_OPAQUE = 1 | Opaque format.<br><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_OPAQUE = 1--><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_OPAQUE = 1-End--> |
| OHOS_PIXEL_MAP_ALPHA_TYPE_PREMUL = 2 | Premultiplied format.<br><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_PREMUL = 2--><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_PREMUL = 2-End--> |
| OHOS_PIXEL_MAP_ALPHA_TYPE_UNPREMUL = 3 | Unpremultiplied format.<br><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_UNPREMUL = 3--><!--Device-OHOS_PIXEL_MAP_ALPHA_TYPE_UNPREMUL = 3-End--> |

### anonymous1

```c
enum anonymous1
```

**Description**

Enumerates the pixel map editing types.

<!--Device-enum anonymous1--><!--Device-enum anonymous1-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

| Enum item | Description |
| -- | -- |
| OHOS_PIXEL_MAP_READ_ONLY = 0 | Read-only.<br><!--Device-OHOS_PIXEL_MAP_READ_ONLY = 0--><!--Device-OHOS_PIXEL_MAP_READ_ONLY = 0-End--> |
| OHOS_PIXEL_MAP_EDITABLE = 1 | Editable.<br><!--Device-OHOS_PIXEL_MAP_EDITABLE = 1--><!--Device-OHOS_PIXEL_MAP_EDITABLE = 1-End--> |

### OH_PixelMap_AntiAliasingLevel

```c
enum OH_PixelMap_AntiAliasingLevel
```

**Description**

Enumerates the anti-aliasing level.

<!--Device-enum OH_PixelMap_AntiAliasingLevel--><!--Device-enum OH_PixelMap_AntiAliasingLevel-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_PixelMap_AntiAliasing_NONE = 0 | Nearest-neighbor interpolation.<br><!--Device-OH_PixelMap_AntiAliasing_NONE = 0--><!--Device-OH_PixelMap_AntiAliasing_NONE = 0-End--> |
| OH_PixelMap_AntiAliasing_LOW = 1 | Bilinear interpolation, without mipmap linear filtering.<br><!--Device-OH_PixelMap_AntiAliasing_LOW = 1--><!--Device-OH_PixelMap_AntiAliasing_LOW = 1-End--> |
| OH_PixelMap_AntiAliasing_MEDIUM = 2 | Bilinear interpolation, with mipmap linear filtering.<br><!--Device-OH_PixelMap_AntiAliasing_MEDIUM = 2--><!--Device-OH_PixelMap_AntiAliasing_MEDIUM = 2-End--> |
| OH_PixelMap_AntiAliasing_HIGH = 3 | Cubic interpolation.<br><!--Device-OH_PixelMap_AntiAliasing_HIGH = 3--><!--Device-OH_PixelMap_AntiAliasing_HIGH = 3-End--> |


## Function description

### OH_PixelMap_CreatePixelMap()

```c
int32_t OH_PixelMap_CreatePixelMap(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, napi_value* res)
```

**Description**

Creates a PixelMap object. Currently, only BGRA input streams are supported.

<!--Device-int32_t OH_PixelMap_CreatePixelMap(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, napi_value* res)--><!--Device-int32_t OH_PixelMap_CreatePixelMap(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, napi_value* res)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| napi_env env | Pointer to the NAPI environment. |
| [OhosPixelMapCreateOps](capi-image-ohospixelmapcreateops.md) info | Options for setting the PixelMap object. |
| void\* buf | Pointer to the buffer of the image. |
| size_t len | Image size. |
| napi_value\* res | Pointer to the PixelMap object at the application layer. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_DECODE_HEAD_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during decoding of the image header.</li> <li>[IMAGE_RESULT_CREATE_DECODER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The decoder fails to be created.</li> <li>[IMAGE_RESULT_CREATE_ENCODER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The encoder fails to be created.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_DECODE_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Image decoding fails.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_INIT_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image fails to be initialized.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ENCODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The image fails to be encoded.</li> <li>[IMAGE_RESULT_HW_DECODE_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): Hardware decoding is not supported.</li> <li>[IMAGE_RESULT_HW_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Hardware decoding fails.</li> <li>[IMAGE_RESULT_INDEX_INVALID](capi-image-mdk-common-h.md#irndkerrcode): Index fails.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

CreatePixelMap


### OH_PixelMap_CreatePixelMapWithStride()

```c
int32_t OH_PixelMap_CreatePixelMapWithStride(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, int32_t rowStride, napi_value* res)
```

**Description**

Creates a PixelMap object.

<!--Device-int32_t OH_PixelMap_CreatePixelMapWithStride(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, int32_t rowStride, napi_value* res)--><!--Device-int32_t OH_PixelMap_CreatePixelMapWithStride(napi_env env, OhosPixelMapCreateOps info, void* buf, size_t len, int32_t rowStride, napi_value* res)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| napi_env env | Pointer to the NAPI environment. |
| [OhosPixelMapCreateOps](capi-image-ohospixelmapcreateops.md) info | Options for setting the PixelMap object. |
| void\* buf | Pointer to the buffer of the image. |
| size_t len | Buffer size. |
| int32_t rowStride | Row stride. The stride is the actual memory size occupied by each row of the image, in bytes. Stride = Width \*Number of bytes per pixel + Padding, where padding refers to the extra space added at the end of each row for memory alignment purposes. |
| napi_value\* res | Pointer to the PixelMap object at the application layer. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li></ul> |

**Reference**:

[OH_PixelMap_CreatePixelMapWithStride](capi-image-pixel-map-mdk-h.md#oh_pixelmap_createpixelmapwithstride)


### OH_PixelMap_CreateAlphaPixelMap()

```c
int32_t OH_PixelMap_CreateAlphaPixelMap(napi_env env, napi_value source, napi_value* alpha)
```

**Description**

Creates a PixelMap object that contains only alpha channel information.

<!--Device-int32_t OH_PixelMap_CreateAlphaPixelMap(napi_env env, napi_value source, napi_value* alpha)--><!--Device-int32_t OH_PixelMap_CreateAlphaPixelMap(napi_env env, napi_value source, napi_value* alpha)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| napi_env env | Pointer to the NAPI environment. |
| napi_value source | PixelMap object at the application layer. |
| napi_value\* alpha | Pointer to the alpha channel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_DECODE_HEAD_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during decoding of the image header.</li> <li>[IMAGE_RESULT_CREATE_DECODER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The decoder fails to be created.</li> <li>[IMAGE_RESULT_CREATE_ENCODER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The encoder fails to be created.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_DECODE_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Image decoding fails.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_INIT_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image fails to be initialized.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ENCODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The image fails to be encoded.</li> <li>[IMAGE_RESULT_HW_DECODE_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): Hardware decoding is not supported.</li> <li>[IMAGE_RESULT_HW_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Hardware decoding fails.</li> <li>[IMAGE_RESULT_INDEX_INVALID](capi-image-mdk-common-h.md#irndkerrcode): Index fails.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

CreateAlphaPixelMap


### OH_PixelMap_InitNativePixelMap()

```c
NativePixelMap* OH_PixelMap_InitNativePixelMap(napi_env env, napi_value source)
```

**Description**

Initializes a NativePixelMap object.

<!--Device-NativePixelMap* OH_PixelMap_InitNativePixelMap(napi_env env, napi_value source)--><!--Device-NativePixelMap* OH_PixelMap_InitNativePixelMap(napi_env env, napi_value source)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| napi_env env | Pointer to the NAPI environment. |
| napi_value source | PixelMap object at the application layer. |

**Returns**:

| Type | Description |
| -- | -- |
| [NativePixelMap\*](capi-image-nativepixelmap-.md) | Pointer to the NativePixelMap object. |

**Reference**:

InitNativePixelMap


### OH_PixelMap_GetBytesNumberPerRow()

```c
int32_t OH_PixelMap_GetBytesNumberPerRow(const NativePixelMap* native, int32_t* num)
```

**Description**

Obtains the number of bytes per row of a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_GetBytesNumberPerRow(const NativePixelMap* native, int32_t* num)--><!--Device-int32_t OH_PixelMap_GetBytesNumberPerRow(const NativePixelMap* native, int32_t* num)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t\* num | Pointer to the number of bytes per row. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

GetBytesNumberPerRow


### OH_PixelMap_GetIsEditable()

```c
int32_t OH_PixelMap_GetIsEditable(const NativePixelMap* native, int32_t* editable)
```

**Description**

Checks whether a NativePixelMap object is editable.

<!--Device-int32_t OH_PixelMap_GetIsEditable(const NativePixelMap* native, int32_t* editable)--><!--Device-int32_t OH_PixelMap_GetIsEditable(const NativePixelMap* native, int32_t* editable)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t\* editable | Pointer to the editing type of the NativePixelMap object. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

GetIsEditable


### OH_PixelMap_IsSupportAlpha()

```c
int32_t OH_PixelMap_IsSupportAlpha(const NativePixelMap* native, int32_t* alpha)
```

**Description**

Checks whether a NativePixelMap object supports alpha channels.

<!--Device-int32_t OH_PixelMap_IsSupportAlpha(const NativePixelMap* native, int32_t* alpha)--><!--Device-int32_t OH_PixelMap_IsSupportAlpha(const NativePixelMap* native, int32_t* alpha)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t\* alpha | Pointer to the support for alpha channels. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

IsSupportAlpha


### OH_PixelMap_SetAlphaAble()

```c
int32_t OH_PixelMap_SetAlphaAble(const NativePixelMap* native, int32_t alpha)
```

**Description**

Sets an alpha channel for a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_SetAlphaAble(const NativePixelMap* native, int32_t alpha)--><!--Device-int32_t OH_PixelMap_SetAlphaAble(const NativePixelMap* native, int32_t alpha)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t alpha | Alpha channel to set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

SetAlphaAble


### OH_PixelMap_GetDensity()

```c
int32_t OH_PixelMap_GetDensity(const NativePixelMap* native, int32_t* density)
```

**Description**

Obtains the pixel density of a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_GetDensity(const NativePixelMap* native, int32_t* density)--><!--Device-int32_t OH_PixelMap_GetDensity(const NativePixelMap* native, int32_t* density)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t\* density | Pointer to the pixel density. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

GetDensity


### OH_PixelMap_SetDensity()

```c
int32_t OH_PixelMap_SetDensity(const NativePixelMap* native, int32_t density)
```

**Description**

Sets the pixel density for a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_SetDensity(const NativePixelMap* native, int32_t density)--><!--Device-int32_t OH_PixelMap_SetDensity(const NativePixelMap* native, int32_t density)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t density | Pixel density to set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

GetDensity


### OH_PixelMap_SetOpacity()

```c
int32_t OH_PixelMap_SetOpacity(const NativePixelMap* native, float opacity)
```

**Description**

Sets the opacity for a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_SetOpacity(const NativePixelMap* native, float opacity)--><!--Device-int32_t OH_PixelMap_SetOpacity(const NativePixelMap* native, float opacity)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| float opacity | Opacity to set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li></ul> |

**Reference**:

SetOpacity


### OH_PixelMap_Scale()

```c
int32_t OH_PixelMap_Scale(const NativePixelMap* native, float x, float y)
```

**Description**

Scales a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_Scale(const NativePixelMap* native, float x, float y)--><!--Device-int32_t OH_PixelMap_Scale(const NativePixelMap* native, float x, float y)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| float x | Scale ratio of the width. |
| float y | Scale ratio of the height. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_INIT_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image fails to be initialized.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

Scale


### OH_PixelMap_ScaleWithAntiAliasing()

```c
int32_t OH_PixelMap_ScaleWithAntiAliasing(const NativePixelMap* native, float x, float y, OH_PixelMap_AntiAliasingLevel level)
```

**Description**

Scales a NativePixelMap object based on the specified anti-aliasing level, width, and height.

<!--Device-int32_t OH_PixelMap_ScaleWithAntiAliasing(const NativePixelMap* native, float x, float y, OH_PixelMap_AntiAliasingLevel level)--><!--Device-int32_t OH_PixelMap_ScaleWithAntiAliasing(const NativePixelMap* native, float x, float y, OH_PixelMap_AntiAliasingLevel level)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| float x | Scale ratio of the width. |
| float y | Scale ratio of the height. |
| [OH_PixelMap_AntiAliasingLevel](capi-image-pixel-map-mdk-h.md#oh_pixelmap_antialiasinglevel) level | Anti-aliasing level. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li></ul> |

**Reference**:

Scale


### OH_PixelMap_Translate()

```c
int32_t OH_PixelMap_Translate(const NativePixelMap* native, float x, float y)
```

**Description**

Translates a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_Translate(const NativePixelMap* native, float x, float y)--><!--Device-int32_t OH_PixelMap_Translate(const NativePixelMap* native, float x, float y)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| float x | Horizontal distance to translate. |
| float y | Vertical distance to translate. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

Translate


### OH_PixelMap_Rotate()

```c
int32_t OH_PixelMap_Rotate(const NativePixelMap* native, float angle)
```

**Description**

Rotates a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_Rotate(const NativePixelMap* native, float angle)--><!--Device-int32_t OH_PixelMap_Rotate(const NativePixelMap* native, float angle)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| float angle | Angle to rotate. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

Rotate


### OH_PixelMap_Flip()

```c
int32_t OH_PixelMap_Flip(const NativePixelMap* native, int32_t x, int32_t y)
```

**Description**

Flips a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_Flip(const NativePixelMap* native, int32_t x, int32_t y)--><!--Device-int32_t OH_PixelMap_Flip(const NativePixelMap* native, int32_t x, int32_t y)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t x | Whether to flip around the x axis. |
| int32_t y | Whether to flip around the y axis. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

Flip


### OH_PixelMap_Crop()

```c
int32_t OH_PixelMap_Crop(const NativePixelMap* native, int32_t x, int32_t y, int32_t width, int32_t height)
```

**Description**

Crops a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_Crop(const NativePixelMap* native, int32_t x, int32_t y, int32_t width, int32_t height)--><!--Device-int32_t OH_PixelMap_Crop(const NativePixelMap* native, int32_t x, int32_t y, int32_t width, int32_t height)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| int32_t x | X-coordinate of the upper left corner of the target image. |
| int32_t y | Y-coordinate of the upper left corner of the target image. |
| int32_t width | Width of the cropped region. |
| int32_t height | Height of the cropped region. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

Crop


### OH_PixelMap_GetImageInfo()

```c
int32_t OH_PixelMap_GetImageInfo(const NativePixelMap* native, OhosPixelMapInfos *info)
```

**Description**

Obtains the image information of a NativePixelMap object.

<!--Device-int32_t OH_PixelMap_GetImageInfo(const NativePixelMap* native, OhosPixelMapInfos *info)--><!--Device-int32_t OH_PixelMap_GetImageInfo(const NativePixelMap* native, OhosPixelMapInfos *info)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| [OhosPixelMapInfos](capi-image-ohospixelmapinfos.md) \*info | Pointer to the image information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

[OhosPixelMapInfos](capi-image-ohospixelmapinfos.md)


### OH_PixelMap_AccessPixels()

```c
int32_t OH_PixelMap_AccessPixels(const NativePixelMap* native, void** addr)
```

**Description**

Obtains the memory address of a NativePixelMap object and locks the memory.

<!--Device-int32_t OH_PixelMap_AccessPixels(const NativePixelMap* native, void** addr)--><!--Device-int32_t OH_PixelMap_AccessPixels(const NativePixelMap* native, void** addr)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |
| void\*\* addr | Double pointer to the memory address. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

UnAccessPixels


### OH_PixelMap_UnAccessPixels()

```c
int32_t OH_PixelMap_UnAccessPixels(const NativePixelMap* native)
```

**Description**

Unlocks the memory of a NativePixelMap object. This function is used with [OH_PixelMap_AccessPixels](capi-image-pixel-map-mdk-h.md#oh_pixelmap_accesspixels) in pairs.

<!--Device-int32_t OH_PixelMap_UnAccessPixels(const NativePixelMap* native)--><!--Device-int32_t OH_PixelMap_UnAccessPixels(const NativePixelMap* native)-End-->

**System capability**: SystemCapability.Multimedia.Image.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const NativePixelMap](capi-image-nativepixelmap-.md)\* native | Pointer to a NativePixelMap object. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code defined in [IRNdkErrCode](capi-image-mdk-common-h.md#irndkerrcode): <ul><li>[IMAGE_RESULT_SUCCESS](capi-image-mdk-common-h.md#irndkerrcode): The operation is successful.</li> <li>[IMAGE_RESULT_BAD_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is incorrect.</li> <li>[IMAGE_RESULT_JNI_ENV_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The JNI environment is abnormal.</li> <li>[IMAGE_RESULT_INVALID_PARAMETER](capi-image-mdk-common-h.md#irndkerrcode): A parameter is invalid.</li> <li>[IMAGE_RESULT_GET_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during image data retrieval.</li> <li>[IMAGE_RESULT_DECODE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): Decoding fails.</li> <li>[IMAGE_RESULT_CHECK_FORMAT_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The format check fails.</li> <li>[IMAGE_RESULT_THIRDPART_SKIA_ERROR](capi-image-mdk-common-h.md#irndkerrcode): Skia decoding fails.</li> <li>[IMAGE_RESULT_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): The image input data is incorrect.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_NOT_EXIST](capi-image-mdk-common-h.md#irndkerrcode): Sharing the memory fails.</li> <li>[IMAGE_RESULT_ERR_SHAMEM_DATA_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): Data in the shared memory is incorrect.</li> <li>[IMAGE_RESULT_MALLOC_ABNORMAL](capi-image-mdk-common-h.md#irndkerrcode): An error occurs during memory allocation.</li> <li>[IMAGE_RESULT_DATA_UNSUPPORT](capi-image-mdk-common-h.md#irndkerrcode): The attribute is invalid or the image data is not supported.</li> <li>[IMAGE_RESULT_CROP](capi-image-mdk-common-h.md#irndkerrcode): Cropping fails.</li> <li>[IMAGE_RESULT_UNKNOWN_FORMAT](capi-image-mdk-common-h.md#irndkerrcode): The image format is unknown.</li> <li>[IMAGE_RESULT_PLUGIN_REGISTER_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be registered.</li> <li>[IMAGE_RESULT_PLUGIN_CREATE_FAILED](capi-image-mdk-common-h.md#irndkerrcode): The plugin fails to be created.</li> <li>[IMAGE_RESULT_ALPHA_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The alpha type is incorrect.</li> <li>[IMAGE_RESULT_ALLOCATER_TYPE_ERROR](capi-image-mdk-common-h.md#irndkerrcode): The memory allocator type is incorrect.</li></ul> |

**Reference**:

AccessPixels



