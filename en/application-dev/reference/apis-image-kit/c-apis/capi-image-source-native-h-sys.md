# image_source_native.h(System API)

## Overview

The file declares the APIs for image decoding.

**Library**: libimage_source.so

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 12

**System API:** This is a system API.

**Related module**: [Image_NativeModule](capi-image-kit-image-nativemodule.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_ImageSource_SVGResourceLimitLevel(System API)](#oh_imagesource_svgresourcelimitlevel) | OH_ImageSource_SVGResourceLimitLevel | Indicates the enumeration of SVG resource restriction levels. Higher levels allow fewer resources to be used when parsing and rendering SVG images. System resource limits are enforced regardless of the level specified.<br>**System API:** This is a system API. |

### Functions

| Name | Description |
| -- | -- |
| [Image_ErrorCode OH_ImageSourceNative_SetSvgResourceLimitLevel(OH_ImageSourceNative \*source, OH_ImageSource_SVGResourceLimitLevel level)(System API)](#oh_imagesourcenative_setsvgresourcelimitlevel) | Sets the SVG resource limit level for the image source. This only takes effect for SVG format images. For non-SVG images, this function has no effect. Must be called before [OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap) to ensure the limit takes effect on both DOM parsing and rendering stages.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_ImageSourceNative_GetSvgResourceLimitLevel(OH_ImageSourceNative \*source, OH_ImageSource_SVGResourceLimitLevel \*level)(System API)](#oh_imagesourcenative_getsvgresourcelimitlevel) | Gets the SVG resource limit level of the image source.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_GetNeedsDecodeDfxData(OH_DecodingOptionsForPicture \*options, bool \*needsDecodeDfxData)(System API)](#oh_decodingoptionsforpicture_getneedsdecodedfxdata) | Obtains the **needsDecodeDfxData** parameter in the decoding options.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_SetNeedsDecodeDfxData(OH_DecodingOptionsForPicture \*options, bool needsDecodeDfxData)(System API)](#oh_decodingoptionsforpicture_setneedsdecodedfxdata) | Sets the **needsDecodeDfxData** parameter in the decoding options.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture \*options, Image_Size \*desiredSizeForMainPixelmap)(System API)](#oh_decodingoptionsforpicture_getdesiredsizeformainpixelmap) | Gets the desiredSizeForMainPixelMap number for DecodingOptionsForPicture struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture \*options, Image_Size desiredSizeForMainPixelmap)(System API)](#oh_decodingoptionsforpicture_setdesiredsizeformainpixelmap) | Sets the desiredSizeForMainPixelMap number for DecodingOptionsForPicture struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredPixelFormat(OH_DecodingOptionsForPicture \*options, PIXEL_FORMAT \*desiredPixelFormat)(System API)](#oh_decodingoptionsforpicture_getdesiredpixelformat) | Get pixelFormat number for DecodingOptionsForPicture struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredPixelFormat(OH_DecodingOptionsForPicture \*options, PIXEL_FORMAT desiredPixelFormat)(System API)](#oh_decodingoptionsforpicture_setdesiredpixelformat) | Set pixelFormat number for DecodingOptionsForPicture struct.<br>**System API:** This is a system API. |
| [Image_ErrorCode OH_ImageSourceNative_ReadImageMetadataByType(OH_ImageSourceNative \*source, uint32_t index, Image_MetadataType \*metadataTypes, size_t typeCount, OH_PictureMetadata \*\*outMetadataArray, size_t \*metadataCount)(System API)](#oh_imagesourcenative_readimagemetadatabytype) | Read metadata of the image source, use metadatatype to specify metadata of interest. If metadataType is not specified, all supported metadata will be returned.<br>**System API:** This is a system API. |

## Enum type description

### OH_ImageSource_SVGResourceLimitLevel

```c
enum OH_ImageSource_SVGResourceLimitLevel
```

**Description**

Indicates the enumeration of SVG resource restriction levels. Higher levels allow fewer resources to be used when parsing and rendering SVG images. System resource limits are enforced regardless of the level specified.

<!--Device-enum OH_ImageSource_SVGResourceLimitLevel--><!--Device-enum OH_ImageSource_SVGResourceLimitLevel-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.1

**System API:** This is a system API.

| Enum item | Description |
| -- | -- |
| OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_NONE = 0 | Use the default SVG resource limit. This level does not disable SVG resource protection.<br>**Since**: 26.0.1<br><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_NONE = 0--><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_NONE = 0-End--> |
| OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_LOW = 1 | Use low-level restrictions to allow more SVG resource budgets to be used for complex SVG images.<br>**Since**: 26.0.1<br><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_LOW = 1--><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_LOW = 1-End--> |
| OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_MEDIUM = 2 | Allows a moderate SVG resource budget with a medium-level limit, which balances SVG compatibility and resource consumption for most SVG images.<br>**Since**: 26.0.1<br><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_MEDIUM = 2--><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_MEDIUM = 2-End--> |
| OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_HIGH = 3 | Allows a smaller SVG resource budget with a high level limit, which applies to simple SVG images, such as icons and basic UI resources.<br>**Since**: 26.0.1<br><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_HIGH = 3--><!--Device-OH_IMAGESOURCE_SVG_RESOURCE_LIMIT_LEVEL_HIGH = 3-End--> |


## Function description

### OH_ImageSourceNative_SetSvgResourceLimitLevel()

```c
Image_ErrorCode OH_ImageSourceNative_SetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel level)
```

**Description**

Sets the SVG resource limit level for the image source. This only takes effect for SVG format images. For non-SVG images, this function has no effect. Must be called before [OH_ImageSourceNative_CreatePixelmap](capi-image-source-native-h.md#oh_imagesourcenative_createpixelmap) to ensure the limit takes effect on both DOM parsing and rendering stages.

<!--Device-Image_ErrorCode OH_ImageSourceNative_SetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel level)--><!--Device-Image_ErrorCode OH_ImageSourceNative_SetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel level)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.1

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | Indicates a pointer to the image source. |
| OH_ImageSource_SVGResourceLimitLevel level | Indicates the SVG resource limit level. For details, see [OH_ImageSource_SVGResourceLimitLevel](capi-image-source-native-h-sys.md#oh_imagesource_svgresourcelimitlevel). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>[OH_IMAGE_ERROR_NOT_SYSTEM_APPLICATION](capi-image-common-h.md#image_errorcode) if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) source is nullptr.</li> </ul> |

### OH_ImageSourceNative_GetSvgResourceLimitLevel()

```c
Image_ErrorCode OH_ImageSourceNative_GetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel *level)
```

**Description**

Gets the SVG resource limit level of the image source.

<!--Device-Image_ErrorCode OH_ImageSourceNative_GetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel *level)--><!--Device-Image_ErrorCode OH_ImageSourceNative_GetSvgResourceLimitLevel(OH_ImageSourceNative *source, OH_ImageSource_SVGResourceLimitLevel *level)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.1

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | Indicates a pointer to the image source. |
| OH_ImageSource_SVGResourceLimitLevel \*level | Indicates the pointer to receive the SVG resource limit level. For details, see [OH_ImageSource_SVGResourceLimitLevel](capi-image-source-native-h-sys.md#oh_imagesource_svgresourcelimitlevel). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>[OH_IMAGE_ERROR_NOT_SYSTEM_APPLICATION](capi-image-common-h.md#image_errorcode) if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) source or level is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_GetNeedsDecodeDfxData()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_GetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool *needsDecodeDfxData)
```

**Description**

Obtains the **needsDecodeDfxData** parameter in the decoding options.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool *needsDecodeDfxData)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool *needsDecodeDfxData)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | Pointer to an OH_DecodingOptionsForPicture object. |
| bool \*needsDecodeDfxData | Whether to decode image DFX data. The values include **true** (yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options or needsDecodeDfxData is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_SetNeedsDecodeDfxData()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_SetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool needsDecodeDfxData)
```

**Description**

Sets the **needsDecodeDfxData** parameter in the decoding options.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool needsDecodeDfxData)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetNeedsDecodeDfxData(OH_DecodingOptionsForPicture *options, bool needsDecodeDfxData)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | Pointer to an OH_DecodingOptionsForPicture object. |
| bool needsDecodeDfxData | Whether to decode image DFX data. The values include **true** (yes) and **false** (no). |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_GetDesiredSizeForMainPixelmap()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size *desiredSizeForMainPixelmap)
```

**Description**

Gets the desiredSizeForMainPixelMap number for DecodingOptionsForPicture struct.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size *desiredSizeForMainPixelmap)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size *desiredSizeForMainPixelmap)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | The OH_DecodingOptionsForPicture pointer will be operated. |
| [Image_Size](capi-image-nativemodule-image-size.md) \*desiredSizeForMainPixelmap | On output, the number of main pixelMap desiredSize. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_SetDesiredSizeForMainPixelmap()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size desiredSizeForMainPixelmap)
```

**Description**

Sets the desiredSizeForMainPixelMap number for DecodingOptionsForPicture struct.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size desiredSizeForMainPixelmap)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredSizeForMainPixelmap(OH_DecodingOptionsForPicture *options, Image_Size desiredSizeForMainPixelmap)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | The OH_DecodingOptionsForPicture pointer will be operated. |
| [Image_Size](capi-image-nativemodule-image-size.md) desiredSizeForMainPixelmap | the number of main pixelMap desiredSize. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_GetDesiredPixelFormat()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT *desiredPixelFormat)
```

**Description**

Get pixelFormat number for DecodingOptionsForPicture struct.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT *desiredPixelFormat)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_GetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT *desiredPixelFormat)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | The OH_DecodingOptionsForPicture pointer will be operated. |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) \*desiredPixelFormat | the number of image pixelFormat. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_DecodingOptionsForPicture_SetDesiredPixelFormat()

```c
Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT desiredPixelFormat)
```

**Description**

Set pixelFormat number for DecodingOptionsForPicture struct.

<!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT desiredPixelFormat)--><!--Device-Image_ErrorCode OH_DecodingOptionsForPicture_SetDesiredPixelFormat(OH_DecodingOptionsForPicture *options, PIXEL_FORMAT desiredPixelFormat)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_DecodingOptionsForPicture](capi-image-nativemodule-oh-decodingoptionsforpicture.md) \*options | The OH_DecodingOptionsForPicture pointer will be operated. |
| [PIXEL_FORMAT](capi-pixelmap-native-h.md#pixel_format) desiredPixelFormat | Image pixel format. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) options is nullptr.</li> </ul> |

### OH_ImageSourceNative_ReadImageMetadataByType()

```c
Image_ErrorCode OH_ImageSourceNative_ReadImageMetadataByType(OH_ImageSourceNative *source, uint32_t index, Image_MetadataType *metadataTypes, size_t typeCount, OH_PictureMetadata **outMetadataArray, size_t *metadataCount)
```

**Description**

Read metadata of the image source, use metadatatype to specify metadata of interest. If metadataType is not specified, all supported metadata will be returned.

<!--Device-Image_ErrorCode OH_ImageSourceNative_ReadImageMetadataByType(OH_ImageSourceNative *source, uint32_t index, Image_MetadataType *metadataTypes, size_t typeCount, OH_PictureMetadata **outMetadataArray, size_t *metadataCount)--><!--Device-Image_ErrorCode OH_ImageSourceNative_ReadImageMetadataByType(OH_ImageSourceNative *source, uint32_t index, Image_MetadataType *metadataTypes, size_t typeCount, OH_PictureMetadata **outMetadataArray, size_t *metadataCount)-End-->

**System capability**: SystemCapability.Multimedia.Image.ImageSource

**Since**: 26.0.0

**Resource release**: [OH_PictureMetadatas_Release](capi-image-common-h-sys.md#oh_picturemetadatas_release)

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md) \*source | Pointer to the image source. |
| uint32_t index | Image index. |
| [Image_MetadataType](capi-image-common-h.md#image_metadatatype) \*metadataTypes | Metadata types of interest. |
| size_t typeCount | Count of metadataTypes. |
| [OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md) \*\*outMetadataArray | Output parameter used to receive a metadata array allocated by this function. The caller is required to release this object. |
| size_t \*metadataCount | Number of OH_PictureMetadata elements returned in outMetadataArray. |

**Returns**:

| Type | Description |
| -- | -- |
| [Image_ErrorCode](capi-image-common-h.md#image_errorcode) | <ul> <li>[IMAGE_SUCCESS](capi-image-common-h.md#image_errorcode) if the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[IMAGE_SOURCE_INVALID_PARAMETER](capi-image-common-h.md#image_errorcode) if source, outMetadataArray or metadataCount is nullptr.</li> <li>[IMAGE_SOURCE_UNSUPPORTED_METADATA](capi-image-common-h.md#image_errorcode) if metadata doesn't exist, or types are unsupported.</li> <li>[IMAGE_SOURCE_ALLOC_FAILED](capi-image-common-h.md#image_errorcode) memory allocation failed.</li> </ul> |


