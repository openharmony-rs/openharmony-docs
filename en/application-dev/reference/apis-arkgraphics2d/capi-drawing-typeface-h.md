# drawing_typeface.h
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @dreamyhhh-->
<!--Designer: @wanyanglan-->
<!--Tester: @nobuggers-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=62bc4f23d24b83a1b01a0a5be01e7684232ae4a4 translatedAt=2026-11-25T12:39:14.632Z pushedAt=2026-11-28T06:43:02.796Z nl=1 -->

## Overview

The file defines functions related to fonts, supporting the creation of a default font, the creation of a specified font from a file or memory stream, the customization of variable dimensions of a font through typeface arguments, and the query of font attributes such as bold and italic.<br>Different platforms have their own default fonts, and third-party specified fonts, such as SimSun and SimHei, can also be parsed from TTF files.<br>This module uses a single-thread model, and the caller must manage thread safety and context state switching.

**File to include**: <native_drawing/drawing_typeface.h>

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Related module**: [Drawing](capi-drawing.md)

## Summary

### Functions

| Name| Description|
| -- | -- |
| [OH_Drawing_Typeface* OH_Drawing_TypefaceCreateDefault(void)](#oh_drawing_typefacecreatedefault) | Creates a default font object. |
| [OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromFile(const char* path, int index)](#oh_drawing_typefacecreatefromfile) | Creates a font object from a file.<br>This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget).<br>If **path** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromFileWithArguments(const char* path, const OH_Drawing_FontArguments* fontArguments)](#oh_drawing_typefacecreatefromfilewitharguments) | Creates an **OH_Drawing_Typeface** object with font arguments through a file.<br>If the **OH_Drawing_Typeface** object does not support the variation described in the font arguments, this function creates an **OH_Drawing_Typeface** object with the default font arguments.<br>In this case, this function provides the same capability as [OH_Drawing_TypefaceCreateFromFile](capi-drawing-typeface-h.md#oh_drawing_typefacecreatefromfile). |
| [OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromCurrent(const OH_Drawing_Typeface* current, const OH_Drawing_FontArguments* fontArguments)](#oh_drawing_typefacecreatefromcurrent) | Creates an **OH_Drawing_Typeface** object with font arguments based on an existing **OH_Drawing_Typeface** object. |
| [OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromStream(OH_Drawing_MemoryStream* memoryStream, int32_t index)](#oh_drawing_typefacecreatefromstream) | Creates a font object from a memory stream. If the memory stream is an invalid font file, a null pointer is returned. After the memory stream is passed in, ownership is transferred, and the developer must not release it again.<br>This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget).<br>If **memoryStream** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_TypefaceDestroy(OH_Drawing_Typeface* typeface)](#oh_drawing_typefacedestroy) | Destroys a font object and reclaims the memory occupied by it. |
| [OH_Drawing_FontArguments* OH_Drawing_FontArgumentsCreate(void)](#oh_drawing_fontargumentscreate) | Creates an **OH_Drawing_FontArguments** object. The font arguments are used to create an **OH_Drawing_Typeface** object with custom attributes.|
| [OH_Drawing_ErrorCode OH_Drawing_FontArgumentsAddVariation(OH_Drawing_FontArguments* fontArguments,const char* axis, float value)](#oh_drawing_fontargumentsaddvariation) | Adds a variation to an **OH_Drawing_FontArguments** object.|
| [OH_Drawing_ErrorCode OH_Drawing_FontArgumentsDestroy(OH_Drawing_FontArguments* fontArguments)](#oh_drawing_fontargumentsdestroy) | Destroys an **OH_Drawing_FontArguments** object.|
| [OH_Drawing_ErrorCode OH_Drawing_TypefaceIsBold(const OH_Drawing_Typeface* typeface, bool* isBold)](#oh_drawing_typefaceisbold) | Checks whether the font is bold. |
| [OH_Drawing_ErrorCode OH_Drawing_TypefaceIsItalic(const OH_Drawing_Typeface* typeface, bool* isItalic)](#oh_drawing_typefaceisitalic) | Checks whether the font is italic. |

## Function Description

### OH_Drawing_TypefaceCreateDefault()

```c
OH_Drawing_Typeface* OH_Drawing_TypefaceCreateDefault(void)
```

**Description**

Creates a default font object.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* | The function returns a pointer that points to the created font object. |

### OH_Drawing_TypefaceCreateFromFile()

```c
OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromFile(const char* path, int index)
```

**Description**

Creates a font object through a file.<br>This API may generate error codes. For details about error codes, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget).<br>If **path** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| const char* path | Pointer to the font file path. Absolute paths are supported, and font files in ttf, otf, ttc, and other formats are supported. |
| int index | File index, a non-negative integer that indicates the font index in the font file. The value is 0 for a single-font file, and ranges from [0, number of fonts - 1] for a font collection file. If an invalid index is passed, the font object fails to be created and a null pointer is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* | The function returns a pointer to the created font object OH_Drawing_Typeface. |

### OH_Drawing_TypefaceCreateFromFileWithArguments()

```c
OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromFileWithArguments(const char* path, const OH_Drawing_FontArguments* fontArguments)
```

**Description**

Creates an **OH_Drawing_Typeface** object with font arguments through a file.<br>If the **OH_Drawing_Typeface** object does not support the variation described in the font arguments, this function creates an **OH_Drawing_Typeface** object with the default font arguments.<br>In this case, this function provides the same capability as [OH_Drawing_TypefaceCreateFromFile](capi-drawing-typeface-h.md#oh_drawing_typefacecreatefromfile).

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13


**Parameters**

| Name| Description|
| -- | -- |
| const char* path | Pointer to the file path.|
| const [OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)* fontArguments | Pointer to the typeface arguments object OH_Drawing_FontArguments. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* | The function returns a pointer that points to the created font object OH_Drawing_Typeface.<br> If the returned object pointer is null, it indicates that the font object creation failed. The failure may be caused by: no memory available, a null passed-in file path object pointer or typeface arguments, or an invalid passed-in path. |

### OH_Drawing_TypefaceCreateFromCurrent()

```c
OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromCurrent(const OH_Drawing_Typeface* current, const OH_Drawing_FontArguments* fontArguments)
```

**Description**

Creates an **OH_Drawing_Typeface** object with font arguments based on an existing **OH_Drawing_Typeface** object.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13


**Parameters**

| Name| Description|
| -- | -- |
| const [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* current | Pointer to the font object OH_Drawing_Typeface. |
| const [OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)* fontArguments | Pointer to the typeface arguments object OH_Drawing_FontArguments. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* | The function returns a pointer that points to the created font object OH_Drawing_Typeface.<br> If the returned object pointer is null, it indicates that the font object failed to be created. The failure may be caused by: no memory available, a null font object pointer or typeface arguments passed in, or the passed-in font object not supporting the variable dimensions described in the typeface arguments object. |

### OH_Drawing_TypefaceCreateFromStream()

```c
OH_Drawing_Typeface* OH_Drawing_TypefaceCreateFromStream(OH_Drawing_MemoryStream* memoryStream, int32_t index)
```

**Description**

Creates an **OH_Drawing_Typeface** object through a memory stream. If the memory stream is an invalid font file, a null pointer is returned. After the memory stream is passed in, the ownership is transferred and you cannot release it.<br>This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget).<br>If **memoryStream** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_MemoryStream](capi-drawing-oh-drawing-memorystream.md)* memoryStream | Pointer to the memory stream object OH_Drawing_MemoryStream. |
| int32_t index | Index of the memory stream.|

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* | Returns a pointer to the created font object. |

### OH_Drawing_TypefaceDestroy()

```c
void OH_Drawing_TypefaceDestroy(OH_Drawing_Typeface* typeface)
```

**Description**

Destroys a font object and reclaims the memory occupied by it.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* typeface | Pointer to the font object. |

### OH_Drawing_FontArgumentsCreate()

```c
OH_Drawing_FontArguments* OH_Drawing_FontArgumentsCreate(void)
```

**Description**

Creates an **OH_Drawing_FontArguments** object. The font arguments are used to create an **OH_Drawing_Typeface** object with custom attributes.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)* | The function returns a pointer that points to the created typeface arguments object. |

### OH_Drawing_FontArgumentsAddVariation()

```c
OH_Drawing_ErrorCode OH_Drawing_FontArgumentsAddVariation(OH_Drawing_FontArguments* fontArguments, const char* axis, float value)
```

**Description**

Adds a variation to an **OH_Drawing_FontArguments** object.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)* fontArguments | Pointer to the typeface arguments object OH_Drawing_FontArguments. |
| const char* axis | Pointer to the label of the variation. The value must contain four ASCII characters. The supported labels depend on the loaded font file. For example, **'wght'** is the font weight label.|
| float value | Value corresponding to the variable dimension tag. The value range depends on the axis tag and the minimum and maximum values defined for the variable dimension tag in the loaded font file. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes:<br> **OH_DRAWING_SUCCESS** if the operation is successful.<br> **OH_DRAWING_ERROR_INVALID_PARAMETER** if either **fontArguments** or **axis** is NULL or the length of **axis** is not 4.|

### OH_Drawing_FontArgumentsDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_FontArgumentsDestroy(OH_Drawing_FontArguments* fontArguments)
```

**Description**

Destroys an **OH_Drawing_FontArguments** object.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)* fontArguments | Pointer to the typeface arguments object OH_Drawing_FontArguments. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes:<br> **OH_DRAWING_SUCCESS** if the operation is successful.<br> **OH_DRAWING_ERROR_INVALID_PARAMETER** if **fontArguments** is NULL.|


### OH_Drawing_TypefaceIsBold()

```c
OH_Drawing_ErrorCode OH_Drawing_TypefaceIsBold(const OH_Drawing_Typeface* typeface, bool* isBold)
```

**Description**

Checks whether the font is bold.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| const [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* typeface | Pointer to the font object OH_Drawing_Typeface. |
| bool* isBold | Pointer to the parameter indicating whether the font is bold. Used as an output parameter. The value true indicates that the font is bold, and the value false indicates that the font is not bold. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | The function returns the execution result.<br>Returns OH_DRAWING_SUCCESS, which indicates successful execution.<br>Returns OH_DRAWING_ERROR_INCORRECT_PARAMETER, which indicates that typeface or isBold is a null pointer. |

### OH_Drawing_TypefaceIsItalic()

```c
OH_Drawing_ErrorCode OH_Drawing_TypefaceIsItalic(const OH_Drawing_Typeface* typeface, bool* isItalic)
```

**Description**

Checks whether the font is italic.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| const [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)* typeface | Pointer to the font object OH_Drawing_Typeface. |
| bool* isItalic | Pointer to the parameter indicating whether the font is italic. Used as an output parameter. The value true indicates that the font is italic, and the value false indicates that the font is not italic. |

**Returns**

| Type| Description|
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result.<br>**OH_DRAWING_SUCCESS** if the operation is successful.<br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **typeface** or **isItalic** is a null pointer.|
