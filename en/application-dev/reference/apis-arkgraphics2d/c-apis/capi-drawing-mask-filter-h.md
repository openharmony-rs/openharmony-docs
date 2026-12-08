# drawing_mask_filter.h

## Overview

This file declares the functions related to the mask filter in the drawing module.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_BlurType](#oh_drawing_blurtype) | OH_Drawing_BlurType | Defines an enum for the blur types. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_MaskFilter\* OH_Drawing_MaskFilterCreateBlur(OH_Drawing_BlurType blurType, float sigma, bool respectCTM)](#oh_drawing_maskfiltercreateblur) | Creates an **OH_Drawing_MaskFilter** object with a blur type. |
| [void OH_Drawing_MaskFilterDestroy(OH_Drawing_MaskFilter\* maskFilter)](#oh_drawing_maskfilterdestroy) | Destroys an **OH_Drawing_MaskFilter** object and reclaims the memory occupied by the object. |

## Enum type description

### OH_Drawing_BlurType

```c
enum OH_Drawing_BlurType
```

**Description**

Defines an enum for the blur types.

<!--Device-enum OH_Drawing_BlurType--><!--Device-enum OH_Drawing_BlurType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| NORMAL | Blurs both inside and outside the original border.<br><!--Device-NORMAL--><!--Device-NORMAL-End--> |
| SOLID | Draws solid inside the border, and blurs outside.<br><!--Device-SOLID--><!--Device-SOLID-End--> |
| OUTER | Draws nothing inside the border, and blurs outside.<br><!--Device-OUTER--><!--Device-OUTER-End--> |
| INNER | Blurs inside the border, and draws nothing outside.<br><!--Device-INNER--><!--Device-INNER-End--> |


## Function description

### OH_Drawing_MaskFilterCreateBlur()

```c
OH_Drawing_MaskFilter* OH_Drawing_MaskFilterCreateBlur(OH_Drawing_BlurType blurType, float sigma, bool respectCTM)
```

**Description**

Creates an **OH_Drawing_MaskFilter** object with a blur type.

<!--Device-OH_Drawing_MaskFilter* OH_Drawing_MaskFilterCreateBlur(OH_Drawing_BlurType blurType, float sigma, bool respectCTM)--><!--Device-OH_Drawing_MaskFilter* OH_Drawing_MaskFilterCreateBlur(OH_Drawing_BlurType blurType, float sigma, bool respectCTM)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_BlurType](capi-drawing-mask-filter-h.md#oh_drawing_blurtype) blurType | Blur type. |
| float sigma | Standard deviation of the Gaussian blur to apply. The value must be greater than 0. |
| bool respectCTM | Whether the blur standard deviation is modified by the current transformation matrix (CTM). The default value is **true**. **true**: The blur standard deviation is affected by the CTM. **false**: The blur standard deviation is fixed and not affected by the CTM. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_MaskFilter\*](capi-drawing-oh-drawing-maskfilter.md) | Returns the pointer to the **OH_Drawing_MaskFilter** object created. |

### OH_Drawing_MaskFilterDestroy()

```c
void OH_Drawing_MaskFilterDestroy(OH_Drawing_MaskFilter* maskFilter)
```

**Description**

Destroys an **OH_Drawing_MaskFilter** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_MaskFilterDestroy(OH_Drawing_MaskFilter* maskFilter)--><!--Device-void OH_Drawing_MaskFilterDestroy(OH_Drawing_MaskFilter* maskFilter)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_MaskFilter](capi-drawing-oh-drawing-maskfilter.md)\* maskFilter | Pointer to an **OH_Drawing_MaskFilter** object. |


