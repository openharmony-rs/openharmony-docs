# drawing_register_font.h
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @gmiao522-->
<!--Designer: @liumingxiang-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=200e4a8caa4aacea6efeb32eed7479a8e49b0f0b translatedAt=2026-11-25T12:23:19.543Z pushedAt=2026-11-28T06:22:17.254Z nl=2 -->

## Overview

Defines functions related to the font manager in the drawing module, providing capabilities for registering and unregistering custom fonts as well as detecting font formats, and supporting multiple font file formats such as ttf, otf, ttc, and otc.

**File to include**: <native_drawing/drawing_register_font.h>

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Related module**: [Drawing](capi-drawing.md)

## Summary

### Functions

| Name| Description|
| -- | -- |
| [uint32_t OH_Drawing_RegisterFont(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, const char* familySrc)](#oh_drawing_registerfont) | Registers a custom font with the font manager. The supported font file formats are .ttf and .otf. |
| [uint32_t OH_Drawing_RegisterFontBuffer(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, uint8_t* fontBuffer, size_t length)](#oh_drawing_registerfontbuffer) | Registers a font buffer in the font manager, supporting data read from ttf and otf files. |
| [uint32_t OH_Drawing_UnregisterFont(OH_Drawing_FontCollection* fontCollection, const char* fontFamily)](#oh_drawing_unregisterfont) | Unregisters a custom font by font name.<br> Unregistering a font that is currently in use may cause text rendering exceptions, including garbled characters or missing glyphs.<br> All typesetting objects that use the font name of the unregistered font should be destroyed and rebuilt. |
| [uint32_t OH_Drawing_RegisterFontByIndex(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, const char* familySrc, uint32_t index)](#oh_drawing_registerfontbyindex) | Registers a custom font using a ttc/otc file, with the index parameter specifying the font index to register. |
| [uint32_t OH_Drawing_RegisterFontBufferByIndex(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, uint8_t* fontBuffer, size_t length, uint32_t index)](#oh_drawing_registerfontbufferbyindex) | Registers a font using the font buffer of a TTC/OTC file.|
| [bool OH_Drawing_IsFontSupportedFromPath(const char* path)](#oh_drawing_isfontsupportedfrompath) | Checks whether the system supports the font format of the specified path.|
| [bool OH_Drawing_IsFontSupportedFromBuffer(uint8_t* data, size_t dataLength)](#oh_drawing_isfontsupportedfrombuffer) | Checks whether the system supports the font format specified in the buffer.|

## Function Description

### OH_Drawing_RegisterFont()

```c
uint32_t OH_Drawing_RegisterFont(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, const char* familySrc)
```

**Description**

Registers a custom font with the font manager. The supported font file formats are .ttf and .otf.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)* fontCollection | Pointer to the [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object. |
| const char* fontFamily | Font name of the font to be registered. |
| const char* familySrc | Path of the font file to be registered. |

**Returns**

| Type| Description|
| -- | -- |
| uint32_t | Result code.<br>Returns 0 if the interface is executed successfully.<br>Returns 1 if the file does not exist.<br>Returns 2 if opening the file fails.<br>Returns 3 if reading the file fails.<br>Returns 4 if seeking the file fails.<br>Returns 5 if obtaining the file size fails.<br>Returns 8 if fontCollection is NULL.<br>Returns 9 if the file is corrupted. |

### OH_Drawing_RegisterFontBuffer()

```c
uint32_t OH_Drawing_RegisterFontBuffer(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, uint8_t* fontBuffer, size_t length)
```

**Description**

Registers a font buffer in the font manager, supporting data read from ttf and otf files.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)* fontCollection | Pointer to the [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object. |
| const char* fontFamily | Font name to be registered. |
| uint8_t* fontBuffer | Buffer of the font file to be registered. |
| size_t length | Length of the font file to be registered. It must be consistent with the actual length of fontBuffer. |

**Returns**

| Type| Description|
| -- | -- |
| uint32_t | Function execution result. 0 indicates that the interface is executed successfully; 6 indicates that fontBuffer is NULL; 7 indicates that the buffer size is zero; 8 indicates that fontCollection is NULL. |

### OH_Drawing_UnregisterFont()

```c
uint32_t OH_Drawing_UnregisterFont(OH_Drawing_FontCollection* fontCollection, const char* fontFamily)
```

**Description**

Unregisters a custom font by font name.

Unregistering a font that is currently in use may lead to text rendering exceptions (such as garbled characters or missing glyphs).

All typesetting objects that use the unregistered font name should be destroyed and recreated.

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20


**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)* fontCollection | Pointer to an [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object.|
| const char* fontFamily | Font name of the font that needs to be unregistered. |

**Returns**

| Type| Description|
| -- | -- |
| uint32_t | Result code. Returns 0 if the function is executed successfully, 8 if the input parameter is invalid, and 1 if the unregistration fails. |

### OH_Drawing_RegisterFontByIndex()

```c
uint32_t OH_Drawing_RegisterFontByIndex(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, const char* familySrc, uint32_t index)
```

**Description**

Registers a custom font using a ttc/otc file, with the index parameter specifying the font index to register.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)* fontCollection | Pointer to an [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object.|
| const char* fontFamily | Pointer to the font name to be registered. |
| const char* familySrc | Path of the font file to register.|
| uint32_t index | Index of the font in the ttc/otc file. The value range is [0, number of fonts - 1]. For a file in a format other than ttc/otc, set this parameter to 0. |

**Returns**

| Type| Description|
| -- | -- |
| uint32_t | Function execution result. 0 indicates that the function is executed successfully, 1 indicates that the file does not exist, 2 indicates that opening the file fails, 3 indicates that reading the file fails, 4 indicates that seeking the file fails, 5 indicates that obtaining the size fails, 8 indicates that fontCollection is NULL, and 9 indicates that the file is corrupted. |

### OH_Drawing_RegisterFontBufferByIndex()

```c
uint32_t OH_Drawing_RegisterFontBufferByIndex(OH_Drawing_FontCollection* fontCollection, const char* fontFamily, uint8_t* fontBuffer, size_t length, uint32_t index)
```

**Description**

Registers a font using the font buffer of a TTC/OTC file.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)* fontCollection | Pointer to an [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object.|
| const char* fontFamily | Family name of the font to register.|
| uint8_t* fontBuffer | Font buffer of the font file to register.|
| size_t length | Length of the byte stream data, which must be consistent with the actual length of fontBuffer. |
| uint32_t index | Index of the font in the ttc/otc file. The value range is [0, number of fonts - 1]. For non-ttc/otc format files, the value needs to be set to 0. |

**Returns**

| Type| Description|
| -- | -- |
| uint32_t | Function execution result. 0 indicates that the function is executed successfully, 6 indicates that fontBuffer is NULL, 7 indicates that the buffer size is 0, 8 indicates that fontCollection is NULL, 9 indicates that the file is corrupted. |

### OH_Drawing_IsFontSupportedFromPath()

```c
bool OH_Drawing_IsFontSupportedFromPath(const char* path)
```

**Description**

Checks whether the system supports the font format of the specified path.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| const char* path | Absolute path of the font file.|

**Returns**

| Type| Description|
| -- | -- |
| bool | Returns **true** if the font is supported; returns **false** otherwise.|

### OH_Drawing_IsFontSupportedFromBuffer()

```c
bool OH_Drawing_IsFontSupportedFromBuffer(uint8_t* data, size_t dataLength)
```

**Description**

Checks whether the system supports the font format specified in the buffer.

**Since**: 23

**Parameters**

| Name| Description|
| -- | -- |
| uint8_t* data | Pointer to the buffer that contains the font data.|
| size_t dataLength | Size of the font data (in bytes). The value must be consistent with the actual length of data. |

**Returns**

| Type| Description|
| -- | -- |
| bool | Returns **true** if the font is supported; returns **false** otherwise.|