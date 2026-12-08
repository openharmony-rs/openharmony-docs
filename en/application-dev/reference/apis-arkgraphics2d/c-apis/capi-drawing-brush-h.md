# drawing_brush.h

## Overview

This file declares the functions related to the brush in the drawing module.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_NativeColorSpaceManager](capi-drawing-oh-nativecolorspacemanager.md) | OH_NativeColorSpaceManager | Provides the declaration of an **OH_NativeColorSpaceManager** struct. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_Brush\* OH_Drawing_BrushCreate(void)](#oh_drawing_brushcreate) | Creates an **OH_Drawing_Brush** object. |
| [OH_Drawing_Brush\* OH_Drawing_BrushCopy(OH_Drawing_Brush\* brush)](#oh_drawing_brushcopy) | Copies an existing [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object to create a new one. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushDestroy(OH_Drawing_Brush\* brush)](#oh_drawing_brushdestroy) | Destroys an **OH_Drawing_Brush** object and reclaims the memory occupied by the object. |
| [bool OH_Drawing_BrushIsAntiAlias(const OH_Drawing_Brush\* brush)](#oh_drawing_brushisantialias) | Checks whether anti-aliasing is enabled for a brush. Anti-aliasing makes the pixels around the shape edges semi-transparent. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetAntiAlias(OH_Drawing_Brush\* brush, bool antiAlias)](#oh_drawing_brushsetantialias) | Enables or disables anti-aliasing for a brush. Anti-aliasing makes the pixels around the shape edges semi- transparent. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [uint32_t OH_Drawing_BrushGetColor(const OH_Drawing_Brush\* brush)](#oh_drawing_brushgetcolor) | Obtains the color of a brush. The color is used by the brush to fill in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetColor(OH_Drawing_Brush\* brush, uint32_t color)](#oh_drawing_brushsetcolor) | Sets the color for a brush. The color is used by the brush to fill in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [uint8_t OH_Drawing_BrushGetAlpha(const OH_Drawing_Brush\* brush)](#oh_drawing_brushgetalpha) | Obtains the alpha value of a brush. This value is used by the alpha channel when the brush fills in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetAlpha(OH_Drawing_Brush\* brush, uint8_t alpha)](#oh_drawing_brushsetalpha) | Sets the alpha value for a brush. This value is used by the alpha channel when the brush fills in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [OH_Drawing_ErrorCode OH_Drawing_BrushSetColor4f(OH_Drawing_Brush\* brush, float a, float r, float g, float b, OH_NativeColorSpaceManager\* colorSpaceManager)](#oh_drawing_brushsetcolor4f) | Sets a color for this brush. The color will be used by the brush to fill in a shape. The color is in ARGB format represented by floating-point numbers. The color space is specified by [OH_NativeColorSpaceManager](capi-drawing-oh-nativecolorspacemanager.md). If **colorSpaceManager** is a null pointer, the SRGB (standard red, green, and blue color space based on IEC 61966-2. 1:1999) color space is used as the default value. |
| [OH_Drawing_ErrorCode OH_Drawing_BrushGetAlphaFloat(const OH_Drawing_Brush\* brush, float\* a)](#oh_drawing_brushgetalphafloat) | Obtains the alpha value of the brush color. |
| [OH_Drawing_ErrorCode OH_Drawing_BrushGetRedFloat(const OH_Drawing_Brush\* brush, float\* r)](#oh_drawing_brushgetredfloat) | Obtains the red component of the brush color. |
| [OH_Drawing_ErrorCode OH_Drawing_BrushGetGreenFloat(const OH_Drawing_Brush\* brush, float\* g)](#oh_drawing_brushgetgreenfloat) | Obtains the green component of the brush color. |
| [OH_Drawing_ErrorCode OH_Drawing_BrushGetBlueFloat(const OH_Drawing_Brush\* brush, float\* b)](#oh_drawing_brushgetbluefloat) | Obtains the blue component of the brush color. |
| [void OH_Drawing_BrushSetShaderEffect(OH_Drawing_Brush\* brush, OH_Drawing_ShaderEffect\* shaderEffect)](#oh_drawing_brushsetshadereffect) | Sets the shader effect for a brush. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetShadowLayer(OH_Drawing_Brush\* brush, OH_Drawing_ShadowLayer\* shadowLayer)](#oh_drawing_brushsetshadowlayer) | Sets the shadow layer for a brush. The shadow layer effect takes effect only when text is drawn. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetFilter(OH_Drawing_Brush\* brush, OH_Drawing_Filter\* filter)](#oh_drawing_brushsetfilter) | Sets the filter [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md) for a brush. The filter is a container that holds a mask filter and color filter. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushGetFilter(OH_Drawing_Brush\* brush, OH_Drawing_Filter\* filter)](#oh_drawing_brushgetfilter) | Obtains the [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md) object from the brush. The filter is a container that holds a mask filter and color filter. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **brush** or **filter** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_BrushSetBlendMode(OH_Drawing_Brush\* brush, OH_Drawing_BlendMode blendMode)](#oh_drawing_brushsetblendmode) | Sets a blender for a brush. The blender implements the specified blend mode. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **blendMode** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned. |
| [void OH_Drawing_BrushReset(OH_Drawing_Brush\* brush)](#oh_drawing_brushreset) | Resets a brush to the initial state. All configured attributes are cleared. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |

## Function description

### OH_Drawing_BrushCreate()

```c
OH_Drawing_Brush* OH_Drawing_BrushCreate(void)
```

**Description**

Creates an **OH_Drawing_Brush** object.

<!--Device-OH_Drawing_Brush* OH_Drawing_BrushCreate(void)--><!--Device-OH_Drawing_Brush* OH_Drawing_BrushCreate(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Brush\*](capi-drawing-oh-drawing-brush.md) | Returns the pointer to the **OH_Drawing_Brush** object created. |

### OH_Drawing_BrushCopy()

```c
OH_Drawing_Brush* OH_Drawing_BrushCopy(OH_Drawing_Brush* brush)
```

**Description**

Copies an existing [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object to create a new one. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-OH_Drawing_Brush* OH_Drawing_BrushCopy(OH_Drawing_Brush* brush)--><!--Device-OH_Drawing_Brush* OH_Drawing_BrushCopy(OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Brush\*](capi-drawing-oh-drawing-brush.md) | Returns a pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object created. If NULL is returned, the creation fails. The possible failure cause is that no memory is available or **brush** is NULL. |

### OH_Drawing_BrushDestroy()

```c
void OH_Drawing_BrushDestroy(OH_Drawing_Brush* brush)
```

**Description**

Destroys an **OH_Drawing_Brush** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_BrushDestroy(OH_Drawing_Brush* brush)--><!--Device-void OH_Drawing_BrushDestroy(OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |

### OH_Drawing_BrushIsAntiAlias()

```c
bool OH_Drawing_BrushIsAntiAlias(const OH_Drawing_Brush* brush)
```

**Description**

Checks whether anti-aliasing is enabled for a brush. Anti-aliasing makes the pixels around the shape edges semi-transparent. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_BrushIsAntiAlias(const OH_Drawing_Brush* brush)--><!--Device-bool OH_Drawing_BrushIsAntiAlias(const OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if anti-aliasing is enabled; returns **false** otherwise. |

### OH_Drawing_BrushSetAntiAlias()

```c
void OH_Drawing_BrushSetAntiAlias(OH_Drawing_Brush* brush, bool antiAlias)
```

**Description**

Enables or disables anti-aliasing for a brush. Anti-aliasing makes the pixels around the shape edges semi- transparent. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetAntiAlias(OH_Drawing_Brush* brush, bool antiAlias)--><!--Device-void OH_Drawing_BrushSetAntiAlias(OH_Drawing_Brush* brush, bool antiAlias)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| bool antiAlias | Whether to enable anti-aliasing. The value **true** means to enable anti-aliasing, and **false**<br>means the opposite. |

### OH_Drawing_BrushGetColor()

```c
uint32_t OH_Drawing_BrushGetColor(const OH_Drawing_Brush* brush)
```

**Description**

Obtains the color of a brush. The color is used by the brush to fill in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-uint32_t OH_Drawing_BrushGetColor(const OH_Drawing_Brush* brush)--><!--Device-uint32_t OH_Drawing_BrushGetColor(const OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Returns a 32-bit (ARGB) variable that describes the color. |

### OH_Drawing_BrushSetColor()

```c
void OH_Drawing_BrushSetColor(OH_Drawing_Brush* brush, uint32_t color)
```

**Description**

Sets the color for a brush. The color is used by the brush to fill in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetColor(OH_Drawing_Brush* brush, uint32_t color)--><!--Device-void OH_Drawing_BrushSetColor(OH_Drawing_Brush* brush, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| uint32_t color | Color, which is a 32-bit (ARGB) variable. |

### OH_Drawing_BrushGetAlpha()

```c
uint8_t OH_Drawing_BrushGetAlpha(const OH_Drawing_Brush* brush)
```

**Description**

Obtains the alpha value of a brush. This value is used by the alpha channel when the brush fills in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-uint8_t OH_Drawing_BrushGetAlpha(const OH_Drawing_Brush* brush)--><!--Device-uint8_t OH_Drawing_BrushGetAlpha(const OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |

**Returns**:

| Type | Description |
| -- | -- |
| uint8_t | Returns an 8-bit variable that describes the alpha value. |

### OH_Drawing_BrushSetAlpha()

```c
void OH_Drawing_BrushSetAlpha(OH_Drawing_Brush* brush, uint8_t alpha)
```

**Description**

Sets the alpha value for a brush. This value is used by the alpha channel when the brush fills in a shape. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetAlpha(OH_Drawing_Brush* brush, uint8_t alpha)--><!--Device-void OH_Drawing_BrushSetAlpha(OH_Drawing_Brush* brush, uint8_t alpha)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| uint8_t alpha | Alpha value, which is an 8-bit variable. |

### OH_Drawing_BrushSetColor4f()

```c
OH_Drawing_ErrorCode OH_Drawing_BrushSetColor4f(OH_Drawing_Brush* brush, float a, float r, float g, float b, OH_NativeColorSpaceManager* colorSpaceManager)
```

**Description**

Sets a color for this brush. The color will be used by the brush to fill in a shape. The color is in ARGB format represented by floating-point numbers. The color space is specified by [OH_NativeColorSpaceManager](capi-drawing-oh-nativecolorspacemanager.md). If **colorSpaceManager** is a null pointer, the SRGB (standard red, green, and blue color space based on IEC 61966-2. 1:1999) color space is used as the default value.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushSetColor4f(OH_Drawing_Brush* brush, float a, float r, float g, float b, OH_NativeColorSpaceManager* colorSpaceManager)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushSetColor4f(OH_Drawing_Brush* brush, float a, float r, float g, float b, OH_NativeColorSpaceManager* colorSpaceManager)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| float a | Alpha value of the color, which is a floating-point number ranging from 0.0 to 1.0. Values above 1.0 default to 1.0, while values below 0.0 default to 0.0. |
| float r | Red component of the color, which is a floating-point number ranging from 0.0 to 1.0. Values above 1.0 default to 1.0, while values below 0.0 default to 0.0. |
| float g | Green component of the color, which is a floating-point number ranging from 0.0 to 1.0. Values above 1.0 default to 1.0, while values below 0.0 default to 0.0. |
| float b | Blue component of the color, which is a floating-point number ranging from 0.0 to 1.0. Values above 1.0 default to 1.0, while values below 0.0 default to 0.0. |
| [OH_NativeColorSpaceManager](capi-drawing-oh-nativecolorspacemanager.md)\* colorSpaceManager | Pointer to an [OH_NativeColorSpaceManager](capi-drawing-oh-nativecolorspacemanager.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **brush** is NULL. |

### OH_Drawing_BrushGetAlphaFloat()

```c
OH_Drawing_ErrorCode OH_Drawing_BrushGetAlphaFloat(const OH_Drawing_Brush* brush, float* a)
```

**Description**

Obtains the alpha value of the brush color.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetAlphaFloat(const OH_Drawing_Brush* brush, float* a)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetAlphaFloat(const OH_Drawing_Brush* brush, float* a)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| float\* a | Alpha value of the color. The value is a floating-point number ranging from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **brush** or **a** is NULL. |

### OH_Drawing_BrushGetRedFloat()

```c
OH_Drawing_ErrorCode OH_Drawing_BrushGetRedFloat(const OH_Drawing_Brush* brush, float* r)
```

**Description**

Obtains the red component of the brush color.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetRedFloat(const OH_Drawing_Brush* brush, float* r)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetRedFloat(const OH_Drawing_Brush* brush, float* r)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| float\* r | Red component of the pen color. The value is a floating-point number ranging from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **brush** or **r** is NULL. |

### OH_Drawing_BrushGetGreenFloat()

```c
OH_Drawing_ErrorCode OH_Drawing_BrushGetGreenFloat(const OH_Drawing_Brush* brush, float* g)
```

**Description**

Obtains the green component of the brush color.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetGreenFloat(const OH_Drawing_Brush* brush, float* g)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetGreenFloat(const OH_Drawing_Brush* brush, float* g)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| float\* g | Green component of the pen color. The value is a floating-point number ranging from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **brush** or **g** is NULL. |

### OH_Drawing_BrushGetBlueFloat()

```c
OH_Drawing_ErrorCode OH_Drawing_BrushGetBlueFloat(const OH_Drawing_Brush* brush, float* b)
```

**Description**

Obtains the blue component of the brush color.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetBlueFloat(const OH_Drawing_Brush* brush, float* b)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_BrushGetBlueFloat(const OH_Drawing_Brush* brush, float* b)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| float\* b | Blue component of the pen color. The value is a floating-point number ranging from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **brush** or **b** is NULL. |

### OH_Drawing_BrushSetShaderEffect()

```c
void OH_Drawing_BrushSetShaderEffect(OH_Drawing_Brush* brush, OH_Drawing_ShaderEffect* shaderEffect)
```

**Description**

Sets the shader effect for a brush. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetShaderEffect(OH_Drawing_Brush* brush, OH_Drawing_ShaderEffect* shaderEffect)--><!--Device-void OH_Drawing_BrushSetShaderEffect(OH_Drawing_Brush* brush, OH_Drawing_ShaderEffect* shaderEffect)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| [OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)\* shaderEffect | Pointer to an **OH_Drawing_ShaderEffect** object. If NULL is passed in, the shader effect of the brush will be cleared. |

### OH_Drawing_BrushSetShadowLayer()

```c
void OH_Drawing_BrushSetShadowLayer(OH_Drawing_Brush* brush, OH_Drawing_ShadowLayer* shadowLayer)
```

**Description**

Sets the shadow layer for a brush. The shadow layer effect takes effect only when text is drawn. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetShadowLayer(OH_Drawing_Brush* brush, OH_Drawing_ShadowLayer* shadowLayer)--><!--Device-void OH_Drawing_BrushSetShadowLayer(OH_Drawing_Brush* brush, OH_Drawing_ShadowLayer* shadowLayer)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| [OH_Drawing_ShadowLayer](capi-drawing-oh-drawing-shadowlayer.md)\* shadowLayer | Pointer to an **OH_Drawing_ShadowLayer** object. If NULL is passed in, the shadow layer effect of the brush will be cleared. |

### OH_Drawing_BrushSetFilter()

```c
void OH_Drawing_BrushSetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)
```

**Description**

Sets the filter [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md) for a brush. The filter is a container that holds a mask filter and color filter. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushSetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)--><!--Device-void OH_Drawing_BrushSetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to an **OH_Drawing_Brush** object. |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | Pointer to an **OH_Drawing_Filter** object. If null is passed in, the filter will be cleared. |

### OH_Drawing_BrushGetFilter()

```c
void OH_Drawing_BrushGetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)
```

**Description**

Obtains the [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md) object from the brush. The filter is a container that holds a mask filter and color filter. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **brush** or **filter** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushGetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)--><!--Device-void OH_Drawing_BrushGetFilter(OH_Drawing_Brush* brush, OH_Drawing_Filter* filter)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | Pointer to an [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md) object. |

### OH_Drawing_BrushSetBlendMode()

```c
void OH_Drawing_BrushSetBlendMode(OH_Drawing_Brush* brush, OH_Drawing_BlendMode blendMode)
```

**Description**

Sets a blender for a brush. The blender implements the specified blend mode. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **blendMode** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned.

<!--Device-void OH_Drawing_BrushSetBlendMode(OH_Drawing_Brush* brush, OH_Drawing_BlendMode blendMode)--><!--Device-void OH_Drawing_BrushSetBlendMode(OH_Drawing_Brush* brush, OH_Drawing_BlendMode blendMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| [OH_Drawing_BlendMode](capi-drawing-types-h.md#oh_drawing_blendmode) blendMode | Enumeration of blend modes. |

### OH_Drawing_BrushReset()

```c
void OH_Drawing_BrushReset(OH_Drawing_Brush* brush)
```

**Description**

Resets a brush to the initial state. All configured attributes are cleared. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **brush** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_BrushReset(OH_Drawing_Brush* brush)--><!--Device-void OH_Drawing_BrushReset(OH_Drawing_Brush* brush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |


