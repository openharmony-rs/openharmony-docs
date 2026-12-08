# drawing_image.h

## Overview

This file declares the functions related to the image in the drawing module.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_Image\* OH_Drawing_ImageCreate(void)](#oh_drawing_imagecreate) | Creates an **OH_Drawing_Image** object that describes an array of two-dimensional pixels to draw. |
| [void OH_Drawing_ImageDestroy(OH_Drawing_Image\* image)](#oh_drawing_imagedestroy) | Destroys an **OH_Drawing_Image** object and reclaims the memory occupied by the object. |
| [bool OH_Drawing_ImageBuildFromBitmap(OH_Drawing_Image\* image, OH_Drawing_Bitmap\* bitmap)](#oh_drawing_imagebuildfrombitmap) | Builds an image from a bitmap by sharing or copying bitmap pixels. If the bitmap is marked as immutable, the pixel memory is shared, not copied. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **image** or **bitmap** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [int32_t OH_Drawing_ImageGetWidth(OH_Drawing_Image\* image)](#oh_drawing_imagegetwidth) | Obtains the image width, that is, the number of pixels in each line. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **image** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [int32_t OH_Drawing_ImageGetHeight(OH_Drawing_Image\* image)](#oh_drawing_imagegetheight) | Obtains the image height, that is, the number of pixel lines. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **image** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_ImageGetImageInfo(OH_Drawing_Image\* image, OH_Drawing_Image_Info\* imageInfo)](#oh_drawing_imagegetimageinfo) | Obtains the image information. After this function is called, the passed-in image information object is filled. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **image** or **imageInfo** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |

## Function description

### OH_Drawing_ImageCreate()

```c
OH_Drawing_Image* OH_Drawing_ImageCreate(void)
```

**Description**

Creates an **OH_Drawing_Image** object that describes an array of two-dimensional pixels to draw.

<!--Device-OH_Drawing_Image* OH_Drawing_ImageCreate(void)--><!--Device-OH_Drawing_Image* OH_Drawing_ImageCreate(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Image\*](capi-drawing-oh-drawing-image.md) | Returns a pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object created. |

### OH_Drawing_ImageDestroy()

```c
void OH_Drawing_ImageDestroy(OH_Drawing_Image* image)
```

**Description**

Destroys an **OH_Drawing_Image** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_ImageDestroy(OH_Drawing_Image* image)--><!--Device-void OH_Drawing_ImageDestroy(OH_Drawing_Image* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | Pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object. |

### OH_Drawing_ImageBuildFromBitmap()

```c
bool OH_Drawing_ImageBuildFromBitmap(OH_Drawing_Image* image, OH_Drawing_Bitmap* bitmap)
```

**Description**

Builds an image from a bitmap by sharing or copying bitmap pixels. If the bitmap is marked as immutable, the pixel memory is shared, not copied. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **image** or **bitmap** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_ImageBuildFromBitmap(OH_Drawing_Image* image, OH_Drawing_Bitmap* bitmap)--><!--Device-bool OH_Drawing_ImageBuildFromBitmap(OH_Drawing_Image* image, OH_Drawing_Bitmap* bitmap)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | Pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object. |
| [OH_Drawing_Bitmap](capi-drawing-oh-drawing-bitmap.md)\* bitmap | Pointer to the [OH_Drawing_Bitmap](capi-drawing-oh-drawing-bitmap.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if the image is built; returns **false** otherwise. |

### OH_Drawing_ImageGetWidth()

```c
int32_t OH_Drawing_ImageGetWidth(OH_Drawing_Image* image)
```

**Description**

Obtains the image width, that is, the number of pixels in each line. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **image** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-int32_t OH_Drawing_ImageGetWidth(OH_Drawing_Image* image)--><!--Device-int32_t OH_Drawing_ImageGetWidth(OH_Drawing_Image* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | Pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the width. |

### OH_Drawing_ImageGetHeight()

```c
int32_t OH_Drawing_ImageGetHeight(OH_Drawing_Image* image)
```

**Description**

Obtains the image height, that is, the number of pixel lines. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **image** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-int32_t OH_Drawing_ImageGetHeight(OH_Drawing_Image* image)--><!--Device-int32_t OH_Drawing_ImageGetHeight(OH_Drawing_Image* image)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | Pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the height. |

### OH_Drawing_ImageGetImageInfo()

```c
void OH_Drawing_ImageGetImageInfo(OH_Drawing_Image* image, OH_Drawing_Image_Info* imageInfo)
```

**Description**

Obtains the image information. After this function is called, the passed-in image information object is filled. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **image** or **imageInfo** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_ImageGetImageInfo(OH_Drawing_Image* image, OH_Drawing_Image_Info* imageInfo)--><!--Device-void OH_Drawing_ImageGetImageInfo(OH_Drawing_Image* image, OH_Drawing_Image_Info* imageInfo)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | Pointer to the [OH_Drawing_Image](capi-drawing-oh-drawing-image.md) object. |
| [OH_Drawing_Image_Info](capi-drawing-oh-drawing-image-info.md)\* imageInfo | Pointer to an  [OH_Drawing_Image_Info](capi-drawing-oh-drawing-image-info.md)  object, which can be created by calling [OH_Drawing_Image_Info](capi-drawing-oh-drawing-image-info.md) . |


