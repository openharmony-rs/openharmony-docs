# drawing_font.h

## Overview

This file declares the functions related to the font in the drawing module.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_TypefaceFallbackInfo](capi-drawing-oh-drawing-typefacefallbackinfo.md) | OH_Drawing_TypefaceFallbackInfo | Defines the typeface fallback info structure for a run of glyphs that share the same fallback typeface. |
| [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md) | OH_Drawing_Font_Metrics | This struct describes the measurement information about a font. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_FontHinting](#oh_drawing_fonthinting) | OH_Drawing_FontHinting | Defines an enum for the font hinting types. |
| [OH_Drawing_FontEdging](#oh_drawing_fontedging) | OH_Drawing_FontEdging | Enumerates the font edging types. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_Font\* OH_Drawing_FontCreate(void)](#oh_drawing_fontcreate) | Creates an **OH_Drawing_Font** object. |
| [void OH_Drawing_FontSetBaselineSnap(OH_Drawing_Font\* font, bool baselineSnap)](#oh_drawing_fontsetbaselinesnap) | Sets whether the font baselines and pixels alignment when the transformation matrix is axis aligned. |
| [bool OH_Drawing_FontIsBaselineSnap(const OH_Drawing_Font\* font)](#oh_drawing_fontisbaselinesnap) | Gets whether the font baselines and pixels alignment when the transformation matrix is axis aligned. |
| [void OH_Drawing_FontSetSubpixel(OH_Drawing_Font\* font, bool isSubpixel)](#oh_drawing_fontsetsubpixel) | Sets whether to use sub-pixel rendering for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [bool OH_Drawing_FontIsSubpixel(const OH_Drawing_Font\* font)](#oh_drawing_fontissubpixel) | Checks whether sub-pixel rendering is used for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetForceAutoHinting(OH_Drawing_Font\* font, bool isForceAutoHinting)](#oh_drawing_fontsetforceautohinting) | Sets whether to forcibly use auto hinting, that is, whether to always hint glyphs. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [bool OH_Drawing_FontIsForceAutoHinting(const OH_Drawing_Font\* font)](#oh_drawing_fontisforceautohinting) | Checks whether auto hinting is forcibly used. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetTypeface(OH_Drawing_Font\* font, OH_Drawing_Typeface\* typeface)](#oh_drawing_fontsettypeface) | Sets a typeface for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [OH_Drawing_Typeface\* OH_Drawing_FontGetTypeface(OH_Drawing_Font\* font)](#oh_drawing_fontgettypeface) | Obtains the typeface of a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetTextSize(OH_Drawing_Font\* font, float textSize)](#oh_drawing_fontsettextsize) | Sets the text size for a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [float OH_Drawing_FontGetTextSize(const OH_Drawing_Font\* font)](#oh_drawing_fontgettextsize) | Obtains the text size of a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [int OH_Drawing_FontCountText(OH_Drawing_Font\* font, const void\* text, size_t byteLength, OH_Drawing_TextEncoding encoding)](#oh_drawing_fontcounttext) | Obtains the number of glyphs represented by text. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **font** or **text** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [uint32_t OH_Drawing_FontTextToGlyphs(const OH_Drawing_Font\* font, const void\* text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, uint16_t\* glyphs, int maxGlyphCount)](#oh_drawing_fonttexttoglyphs) | Converts text into glyph indices. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If any of **font**, **text**, and **glyphs** is NULL, **byteLength** is **0**, or **maxGlyphCount** is less than or equal to 0, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [OH_Drawing_ErrorCode OH_Drawing_FontTextToGlyphsWithFallback(const OH_Drawing_Font \*font, const void \*text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_TypefaceFallbackInfo \*\*typefaceFallbackInfo, uint32_t \*infosCount)](#oh_drawing_fonttexttoglyphswithfallback) | Converts text into glyph indices with font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used. |
| [void OH_Drawing_FontGetWidths(const OH_Drawing_Font\* font, const uint16_t\* glyphs, int count, float\* widths)](#oh_drawing_fontgetwidths) | Obtains the width of each glyph in a string of text. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If any of **font**, **glyphs**, and **widths** is NULL, or **count** is **0**, **OH_DRAWING_ERROR_INVALID_PARAMETER**<br>is returned. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacter(const OH_Drawing_Font\* font, const char\* str, float\* textWidth)](#oh_drawing_fontmeasuresinglecharacter) | Measures the width of a single character. If the typeface of the current font does not support the character to measure, the system typeface is used to measure the character width. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacterWithFeatures(const OH_Drawing_Font\* font, const char\* str, const OH_Drawing_FontFeatures\* fontFeatures, float\* textWidth)](#oh_drawing_fontmeasuresinglecharacterwithfeatures) | Measures the width of a single character with font features. If the typeface of the current font does not support the character to measure, the system typeface is used to measure the character width. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureText(const OH_Drawing_Font\* font, const void\* text, size_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect\* bounds, float\* textWidth)](#oh_drawing_fontmeasuretext) | Obtains the text width and bounding box. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithFallback(const OH_Drawing_Font \*font, const void \*text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect \*bounds, float \*textWidth)](#oh_drawing_fontmeasuretextwithfallback) | Obtains the text width and bounding box with font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPen(const OH_Drawing_Font\* font, const void\* text, size_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush\* brush, const OH_Drawing_Pen\* pen, OH_Drawing_Rect\* bounds, float\* textWidth)](#oh_drawing_fontmeasuretextwithbrushorpen) | Obtains the width and bounding box of the text with a brush or pen. |
| [OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback(const OH_Drawing_Font \*font, const void \*text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush \*brush, const OH_Drawing_Pen \*pen, OH_Drawing_Rect \*bounds, float \*textWidth)](#oh_drawing_fontmeasuretextwithbrushorpenwithfallback) | Obtains the width and bounding box of the text with a brush or pen and font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetWidthsBounds(const OH_Drawing_Font\* font, const uint16_t\* glyphs, int count, const OH_Drawing_Brush\* brush, const OH_Drawing_Pen\* pen, float\* widths, OH_Drawing_Array\* bounds)](#oh_drawing_fontgetwidthsbounds) | Obtains the width and bounding box of each glyph in a glyph array. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetPos(const OH_Drawing_Font\* font, const uint16_t\* glyphs, int count, const OH_Drawing_Point\* origin, OH_Drawing_Point2D\* points)](#oh_drawing_fontgetpos) | Obtains the relative position of each glyph from the specified origin. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetSpacing(const OH_Drawing_Font\* font, float\* spacing)](#oh_drawing_fontgetspacing) | Obtains the recommended line spacing for a font. |
| [void OH_Drawing_FontSetLinearText(OH_Drawing_Font\* font, bool isLinearText)](#oh_drawing_fontsetlineartext) | Sets linear scaling for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [bool OH_Drawing_FontIsLinearText(const OH_Drawing_Font\* font)](#oh_drawing_fontislineartext) | Checks whether linear scaling is used for a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetTextSkewX(OH_Drawing_Font\* font, float skewX)](#oh_drawing_fontsettextskewx) | Sets a horizontal skew factor for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [float OH_Drawing_FontGetTextSkewX(const OH_Drawing_Font\* font)](#oh_drawing_fontgettextskewx) | Obtains the horizontal skew factor of a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetFakeBoldText(OH_Drawing_Font\* font, bool isFakeBoldText)](#oh_drawing_fontsetfakeboldtext) | Sets fake bold for a font by increasing the stroke width. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [bool OH_Drawing_FontIsFakeBoldText(const OH_Drawing_Font\* font)](#oh_drawing_fontisfakeboldtext) | Checks whether fake bold is used for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetScaleX(OH_Drawing_Font\* font, float scaleX)](#oh_drawing_fontsetscalex) | Sets a horizontal scale factor for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [float OH_Drawing_FontGetScaleX(const OH_Drawing_Font\* font)](#oh_drawing_fontgetscalex) | Obtains the horizontal scale ratio of this font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetHinting(OH_Drawing_Font\* font, OH_Drawing_FontHinting fontHinting)](#oh_drawing_fontsethinting) | Sets a font hinting effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **fontHinting** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned. |
| [OH_Drawing_FontHinting OH_Drawing_FontGetHinting(const OH_Drawing_Font\* font)](#oh_drawing_fontgethinting) | Obtains the font hinting effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetEmbeddedBitmaps(OH_Drawing_Font\* font, bool isEmbeddedBitmaps)](#oh_drawing_fontsetembeddedbitmaps) | Sets whether to use bitmaps in a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [bool OH_Drawing_FontIsEmbeddedBitmaps(const OH_Drawing_Font\* font)](#oh_drawing_fontisembeddedbitmaps) | Checks whether bitmaps are used in a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontSetEdging(OH_Drawing_Font\* font, OH_Drawing_FontEdging fontEdging)](#oh_drawing_fontsetedging) | Sets a font edging effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **fontEdging** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned. |
| [OH_Drawing_FontEdging OH_Drawing_FontGetEdging(const OH_Drawing_Font\* font)](#oh_drawing_fontgetedging) | Obtains the font edging effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [void OH_Drawing_FontDestroy(OH_Drawing_Font\* font)](#oh_drawing_fontdestroy) | Destroys an **OH_Drawing_Font** object and reclaims the memory occupied by the object. |
| [float OH_Drawing_FontGetMetrics(OH_Drawing_Font\* font, OH_Drawing_Font_Metrics\* fontMetrics)](#oh_drawing_fontgetmetrics) | Obtains the measurement information about a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **font** or **fontMetrics** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetBounds(const OH_Drawing_Font\* font, const uint16_t\* glyphs, uint32_t count, OH_Drawing_Array\* bounds)](#oh_drawing_fontgetbounds) | Obtains the rectangular bounding box for each glyph in the glyph array. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetPathForGlyph(const OH_Drawing_Font\* font, uint16_t glyph, OH_Drawing_Path\* path)](#oh_drawing_fontgetpathforglyph) | Obtains the path of a glyph. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetTextPath(const OH_Drawing_Font\* font, const void\* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path\* path)](#oh_drawing_fontgettextpath) | Obtains the text outline path. |
| [OH_Drawing_ErrorCode OH_Drawing_FontGetTextPathWithFallback(const OH_Drawing_Font\* font, const void\* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path\* path)](#oh_drawing_fontgettextpathwithfallback) | Gets the path outline for the given text with font fallback support. |
| [OH_Drawing_FontFeatures\* OH_Drawing_FontFeaturesCreate(void)](#oh_drawing_fontfeaturescreate) | Creates an **OH_Drawing_FontFeatures** object. |
| [OH_Drawing_ErrorCode OH_Drawing_FontFeaturesAddFeature(OH_Drawing_FontFeatures\* fontFeatures, const char\* name, float value)](#oh_drawing_fontfeaturesaddfeature) | Adds a font feature to an **OH_Drawing_FontFeatures** object. |
| [OH_Drawing_ErrorCode OH_Drawing_FontFeaturesDestroy(OH_Drawing_FontFeatures\* fontFeatures)](#oh_drawing_fontfeaturesdestroy) | Destroys an **OH_Drawing_FontFeatures** object and reclaims the memory occupied by the object. |
| [OH_Drawing_ErrorCode OH_Drawing_FontTypefaceFallbackInfoDestroy(OH_Drawing_TypefaceFallbackInfo \*infos, uint32_t count)](#oh_drawing_fonttypefacefallbackinfodestroy) | Releases an array of <b>OH_Drawing_TypefaceFallbackInfo</b> objects and reclaims the memory occupied by the array. This function destroys every typeface and glyphIds in the array and releases the array itself; <b>count</b> must be exactly the number reported when the array was created; passing any other value results in undefined behavior. |
| [OH_Drawing_ErrorCode OH_Drawing_FontSetThemeFontFollowed(OH_Drawing_Font\* font, bool followed)](#oh_drawing_fontsetthemefontfollowed) | Sets whether to follow the theme font. When **followed** is set to **true**, the theme font is used if it is enabled by the system and no typeface is set. |
| [OH_Drawing_ErrorCode OH_Drawing_FontIsThemeFontFollowed(const OH_Drawing_Font\* font, bool\* followed)](#oh_drawing_fontisthemefontfollowed) | Checks whether the font follows the theme font. By default, the theme font is not followed. |

## Enum type description

### OH_Drawing_FontHinting

```c
enum OH_Drawing_FontHinting
```

**Description**

Defines an enum for the font hinting types.

<!--Device-enum OH_Drawing_FontHinting--><!--Device-enum OH_Drawing_FontHinting-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| FONT_HINTING_NONE | No font hinting is used.<br>**Since**: 12<br><!--Device-FONT_HINTING_NONE--><!--Device-FONT_HINTING_NONE-End--> |
| FONT_HINTING_SLIGHT | Slight font hinting is used to improve contrast.<br>**Since**: 12<br><!--Device-FONT_HINTING_SLIGHT--><!--Device-FONT_HINTING_SLIGHT-End--> |
| FONT_HINTING_NORMAL | Normal font hinting is used to improve contrast.<br>**Since**: 12<br><!--Device-FONT_HINTING_NORMAL--><!--Device-FONT_HINTING_NORMAL-End--> |
| FONT_HINTING_FULL | Full font hinting is used to improve contrast.<br>**Since**: 12<br><!--Device-FONT_HINTING_FULL--><!--Device-FONT_HINTING_FULL-End--> |

### OH_Drawing_FontEdging

```c
enum OH_Drawing_FontEdging
```

**Description**

Enumerates the font edging types.

<!--Device-enum OH_Drawing_FontEdging--><!--Device-enum OH_Drawing_FontEdging-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| FONT_EDGING_ALIAS | No anti-aliasing processing is used.<br>**Since**: 12<br><!--Device-FONT_EDGING_ALIAS--><!--Device-FONT_EDGING_ALIAS-End--> |
| FONT_EDGING_ANTI_ALIAS | Uses anti-aliasing to smooth the jagged edges.<br>**Since**: 12<br><!--Device-FONT_EDGING_ANTI_ALIAS--><!--Device-FONT_EDGING_ANTI_ALIAS-End--> |
| FONT_EDGING_SUBPIXEL_ANTI_ALIAS | Uses sub-pixel anti-aliasing to provide a smoother effect for jagged edges.<br>**Since**: 12<br><!--Device-FONT_EDGING_SUBPIXEL_ANTI_ALIAS--><!--Device-FONT_EDGING_SUBPIXEL_ANTI_ALIAS-End--> |


## Function description

### OH_Drawing_FontCreate()

```c
OH_Drawing_Font* OH_Drawing_FontCreate(void)
```

**Description**

Creates an **OH_Drawing_Font** object.

<!--Device-OH_Drawing_Font* OH_Drawing_FontCreate(void)--><!--Device-OH_Drawing_Font* OH_Drawing_FontCreate(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Font\*](capi-drawing-oh-drawing-font.md) | Returns the pointer to the **OH_Drawing_Font** object created. |

### OH_Drawing_FontSetBaselineSnap()

```c
void OH_Drawing_FontSetBaselineSnap(OH_Drawing_Font* font, bool baselineSnap)
```

**Description**

Sets whether the font baselines and pixels alignment when the transformation matrix is axis aligned.

<!--Device-void OH_Drawing_FontSetBaselineSnap(OH_Drawing_Font* font, bool baselineSnap)--><!--Device-void OH_Drawing_FontSetBaselineSnap(OH_Drawing_Font* font, bool baselineSnap)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Indicates the pointer to an <b>OH_Drawing_Font</b> object. |
| bool baselineSnap | Indicates whether the font baselines and pixels alignment. |

### OH_Drawing_FontIsBaselineSnap()

```c
bool OH_Drawing_FontIsBaselineSnap(const OH_Drawing_Font* font)
```

**Description**

Gets whether the font baselines and pixels alignment when the transformation matrix is axis aligned.

<!--Device-bool OH_Drawing_FontIsBaselineSnap(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsBaselineSnap(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Indicates the pointer to an <b>OH_Drawing_Font</b> object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns <b>true</b> if the font baselines and pixels alignment; returns <b>false</b> otherwise. |

### OH_Drawing_FontSetSubpixel()

```c
void OH_Drawing_FontSetSubpixel(OH_Drawing_Font* font, bool isSubpixel)
```

**Description**

Sets whether to use sub-pixel rendering for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetSubpixel(OH_Drawing_Font* font, bool isSubpixel)--><!--Device-void OH_Drawing_FontSetSubpixel(OH_Drawing_Font* font, bool isSubpixel)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| bool isSubpixel | Whether sub-pixel rendering is used for a font. **true** means yes; **false** otherwise. |

### OH_Drawing_FontIsSubpixel()

```c
bool OH_Drawing_FontIsSubpixel(const OH_Drawing_Font* font)
```

**Description**

Checks whether sub-pixel rendering is used for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_FontIsSubpixel(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsSubpixel(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether sub-pixel rendering is used for a font. **true** means yes; **false** otherwise. |

### OH_Drawing_FontSetForceAutoHinting()

```c
void OH_Drawing_FontSetForceAutoHinting(OH_Drawing_Font* font, bool isForceAutoHinting)
```

**Description**

Sets whether to forcibly use auto hinting, that is, whether to always hint glyphs. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetForceAutoHinting(OH_Drawing_Font* font, bool isForceAutoHinting)--><!--Device-void OH_Drawing_FontSetForceAutoHinting(OH_Drawing_Font* font, bool isForceAutoHinting)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| bool isForceAutoHinting | Whether to forcibly use auto hinting, that is, whether to always hint glyphs. **true**<br>means yes; **false** otherwise. |

### OH_Drawing_FontIsForceAutoHinting()

```c
bool OH_Drawing_FontIsForceAutoHinting(const OH_Drawing_Font* font)
```

**Description**

Checks whether auto hinting is forcibly used. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_FontIsForceAutoHinting(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsForceAutoHinting(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether auto hinting is forcibly used. **true** means yes; **false** otherwise. |

### OH_Drawing_FontSetTypeface()

```c
void OH_Drawing_FontSetTypeface(OH_Drawing_Font* font, OH_Drawing_Typeface* typeface)
```

**Description**

Sets a typeface for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetTypeface(OH_Drawing_Font* font, OH_Drawing_Typeface* typeface)--><!--Device-void OH_Drawing_FontSetTypeface(OH_Drawing_Font* font, OH_Drawing_Typeface* typeface)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)\* typeface | Pointer to an **OH_Drawing_Typeface** object. If NULL is passed in, the default **<br>OH_Drawing_Typeface** object is used. |

### OH_Drawing_FontGetTypeface()

```c
OH_Drawing_Typeface* OH_Drawing_FontGetTypeface(OH_Drawing_Font* font)
```

**Description**

Obtains the typeface of a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-OH_Drawing_Typeface* OH_Drawing_FontGetTypeface(OH_Drawing_Font* font)--><!--Device-OH_Drawing_Typeface* OH_Drawing_FontGetTypeface(OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Typeface\*](capi-drawing-oh-drawing-typeface.md) | Returns a pointer to the [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md) object. |

### OH_Drawing_FontSetTextSize()

```c
void OH_Drawing_FontSetTextSize(OH_Drawing_Font* font, float textSize)
```

**Description**

Sets the text size for a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetTextSize(OH_Drawing_Font* font, float textSize)--><!--Device-void OH_Drawing_FontSetTextSize(OH_Drawing_Font* font, float textSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |
| float textSize | Text size. The value is a floating point number. If a negative number is passed in, the size is set to 0. If the size is 0, the text drawn will not be displayed. |

### OH_Drawing_FontGetTextSize()

```c
float OH_Drawing_FontGetTextSize(const OH_Drawing_Font* font)
```

**Description**

Obtains the text size of a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-float OH_Drawing_FontGetTextSize(const OH_Drawing_Font* font)--><!--Device-float OH_Drawing_FontGetTextSize(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Returns a floating point number representing the text size. |

### OH_Drawing_FontCountText()

```c
int OH_Drawing_FontCountText(OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding)
```

**Description**

Obtains the number of glyphs represented by text. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **font** or **text** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-int OH_Drawing_FontCountText(OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding)--><!--Device-int OH_Drawing_FontCountText(OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void\* text | Pointer to the start address of the storage. |
| size_t byteLength | Text length, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Text encoding type [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the number of characters represented by the text (non-negative integer) on success; |

### OH_Drawing_FontTextToGlyphs()

```c
uint32_t OH_Drawing_FontTextToGlyphs(const OH_Drawing_Font* font, const void* text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, uint16_t* glyphs, int maxGlyphCount)
```

**Description**

Converts text into glyph indices. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If any of **font**, **text**, and **glyphs** is NULL, **byteLength** is **0**, or **maxGlyphCount** is less than or equal to 0, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-uint32_t OH_Drawing_FontTextToGlyphs(const OH_Drawing_Font* font, const void* text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, uint16_t* glyphs, int maxGlyphCount)--><!--Device-uint32_t OH_Drawing_FontTextToGlyphs(const OH_Drawing_Font* font, const void* text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, uint16_t* glyphs, int maxGlyphCount)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void\* text | Pointer to the start address of the storage. |
| uint32_t byteLength | Text length, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Text encoding type [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). |
| uint16_t\* glyphs | Pointer to the start address for storing the glyph indices. |
| int maxGlyphCount | Maximum number of glyphs. |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Returns the number of glyph indices. |

### OH_Drawing_FontTextToGlyphsWithFallback()

```c
OH_Drawing_ErrorCode OH_Drawing_FontTextToGlyphsWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_TypefaceFallbackInfo **typefaceFallbackInfo, uint32_t *infosCount)
```

**Description**

Converts text into glyph indices with font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontTextToGlyphsWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_TypefaceFallbackInfo **typefaceFallbackInfo, uint32_t *infosCount)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontTextToGlyphsWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_TypefaceFallbackInfo **typefaceFallbackInfo, uint32_t *infosCount)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Resource release**: [OH_Drawing_FontTypefaceFallbackInfoDestroy](#oh_drawing_fonttypefacefallbackinfodestroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md) \*font | [in] Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void \*text | [in] Pointer to the start address of the storage. |
| uint32_t byteLength | [in] Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | [in] Encoding type of the text. |
| [OH_Drawing_TypefaceFallbackInfo](capi-drawing-oh-drawing-typefacefallbackinfo.md) \*\*typefaceFallbackInfo | [out] Pointer to the first element of an <b>OH_Drawing_TypefaceFallbackInfo</b> array. It is used as an output parameter. Uses [OH_Drawing_FontTypefaceFallbackInfoDestroy](capi-drawing-font-h.md#oh_drawing_fonttypefacefallbackinfodestroy) to release the array when it is no longer needed. |
| uint32_t \*infosCount | [out] The size of typefaceFallbackInfo array. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if any of font, text, typefaceFallbackInfo and infosCount is NULL, or byteLength is 0.</li> <li>[OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE](capi-drawing-error-code-h.md#oh_drawing_errorcode) if encoding is not set to one of the enumerated values.</li> </ul> |

### OH_Drawing_FontGetWidths()

```c
void OH_Drawing_FontGetWidths(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, float* widths)
```

**Description**

Obtains the width of each glyph in a string of text. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If any of **font**, **glyphs**, and **widths** is NULL, or **count** is **0**, **OH_DRAWING_ERROR_INVALID_PARAMETER**<br>is returned.

<!--Device-void OH_Drawing_FontGetWidths(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, float* widths)--><!--Device-void OH_Drawing_FontGetWidths(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, float* widths)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const uint16_t\* glyphs | Pointer to the start address for storing the glyph indices. |
| int count | Number of glyph indices. |
| float\* widths | Pointer to the start address for storing the glyph widths. |

### OH_Drawing_FontMeasureSingleCharacter()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacter(const OH_Drawing_Font* font, const char* str, float* textWidth)
```

**Description**

Measures the width of a single character. If the typeface of the current font does not support the character to measure, the system typeface is used to measure the character width.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacter(const OH_Drawing_Font* font, const char* str, float* textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacter(const OH_Drawing_Font* font, const char* str, float* textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const char\* str | Pointer to the single character to measure. A string can be passed in, but only the first character in the string is parsed and measured in UTF-8 encoding. |
| float\* textWidth | Pointer to the character width obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if at least one of the parameters **font**, **str**, or **textWidth** is NULL, or the length of **str** is **0**. |

### OH_Drawing_FontMeasureSingleCharacterWithFeatures()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacterWithFeatures(const OH_Drawing_Font* font, const char* str, const OH_Drawing_FontFeatures* fontFeatures, float* textWidth)
```

**Description**

Measures the width of a single character with font features. If the typeface of the current font does not support the character to measure, the system typeface is used to measure the character width.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacterWithFeatures(const OH_Drawing_Font* font, const char* str, const OH_Drawing_FontFeatures* fontFeatures, float* textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureSingleCharacterWithFeatures(const OH_Drawing_Font* font, const char* str, const OH_Drawing_FontFeatures* fontFeatures, float* textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const char\* str | Pointer to the single character to measure. A string can be passed in, but only the first character in the string is parsed and measured in UTF-8 encoding. |
| [const OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md)\* fontFeatures | Pointer to the [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md) object. If no font feature is set, the preset font feature in the TrueType fonts (TTF) file is used. |
| float\* textWidth | Pointer to the obtained text width, which is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if at least one of the parameters **font**, **str**, **fontFeatures**, or **textWidth** is NULL, or the length of **str** is **0**. |

### OH_Drawing_FontMeasureText()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureText(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect* bounds, float* textWidth)
```

**Description**

Obtains the text width and bounding box.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureText(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect* bounds, float* textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureText(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect* bounds, float* textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void\* text | Pointer to the text. |
| size_t byteLength | Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Encoding type of the text. |
| [OH_Drawing_Rect](capi-drawing-oh-drawing-rect.md)\* bounds | Pointer to the bounding box. The value can be NULL. |
| float\* textWidth | Pointer to the text width. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if at least one of the parameters **font**, **text**, and **textWidth** is NULL, or **byteLength** is **0**. |

### OH_Drawing_FontMeasureTextWithFallback()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect *bounds, float *textWidth)
```

**Description**

Obtains the text width and bounding box with font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect *bounds, float *textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, OH_Drawing_Rect *bounds, float *textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md) \*font | [in] Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void \*text | [in] Pointer to the text. |
| uint32_t byteLength | [in] Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | [in] Encoding type of the text. |
| [OH_Drawing_Rect](capi-drawing-oh-drawing-rect.md) \*bounds | [out] Used to carry the obtained bounding box. The value can be NULL. When it is NULL, the bounding box information is not returned, and only the text width is returned. It is used as an output parameter. |
| float \*textWidth | [out] Used to store the obtained text width as an output parameter. The unit is physical pixel (px). It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if any of font, text, and textWidth is NULL, or byteLength is 0.</li> <li>[OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE](capi-drawing-error-code-h.md#oh_drawing_errorcode) if encoding is not set to one of the enumerated values.</li> </ul> |

### OH_Drawing_FontMeasureTextWithBrushOrPen()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPen(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, OH_Drawing_Rect* bounds, float* textWidth)
```

**Description**

Obtains the width and bounding box of the text with a brush or pen.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPen(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, OH_Drawing_Rect* bounds, float* textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPen(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, OH_Drawing_Rect* bounds, float* textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void\* text | Pointer to the text. |
| size_t byteLength | Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Encoding type of the text. |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| [const OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* pen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object. |
| [OH_Drawing_Rect](capi-drawing-oh-drawing-rect.md)\* bounds | Pointer to the bounding box. The value can be NULL. |
| float\* textWidth | Pointer to the text width. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Operation code. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if any of **font**, **text**, or **textWidth** is NULL, **byteLength** is **0**, or a brush and a pen both exist. |

### OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback()

```c
OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush *brush, const OH_Drawing_Pen *pen, OH_Drawing_Rect *bounds, float *textWidth)
```

**Description**

Obtains the width and bounding box of the text with a brush or pen and font fallback support. When the typeface of the current font does not support certain characters, it automatically finds fallback typefaces from the system. If no fallback typeface is found, the typeface of the current font is still used.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush *brush, const OH_Drawing_Pen *pen, OH_Drawing_Rect *bounds, float *textWidth)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontMeasureTextWithBrushOrPenWithFallback(const OH_Drawing_Font *font, const void *text, uint32_t byteLength, OH_Drawing_TextEncoding encoding, const OH_Drawing_Brush *brush, const OH_Drawing_Pen *pen, OH_Drawing_Rect *bounds, float *textWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md) \*font | [in] Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void \*text | [in] Pointer to the text. |
| uint32_t byteLength | [in] Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | [in] Encoding type of the text. |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) \*brush | [in] Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| [const OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) \*pen | [in] Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object. |
| [OH_Drawing_Rect](capi-drawing-oh-drawing-rect.md) \*bounds | [out] Used to carry the obtained bounding box. The value can be NULL. When it is NULL, the bounding box information is not returned, and only the text width is returned. It is used as an output parameter. |
| float \*textWidth | [out] Used to store the obtained text width as an output parameter. The unit is physical pixel (px). It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if any of font, text, and textWidth is NULL, byteLength is 0, or a brush and a pen both exist.</li> <li>[OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE](capi-drawing-error-code-h.md#oh_drawing_errorcode) if encoding is not set to one of the enumerated values.</li> </ul> |

### OH_Drawing_FontGetWidthsBounds()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetWidthsBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, float* widths, OH_Drawing_Array* bounds)
```

**Description**

Obtains the width and bounding box of each glyph in a glyph array.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetWidthsBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, float* widths, OH_Drawing_Array* bounds)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetWidthsBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Brush* brush, const OH_Drawing_Pen* pen, float* widths, OH_Drawing_Array* bounds)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const uint16_t\* glyphs | Pointer to the start address for storing the glyph indices. |
| int count | Number of glyph indices, which must be the same as the size of glyphs array. |
| [const OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* brush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object. |
| [const OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* pen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object. |
| float\* widths | Start address for storing the glyph width. |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\* bounds | Start address for storing the glyph bounding box. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Operation code. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if either **font** or **glyphs** is NULL, **count** is not greater than **0**, a brush and a pen both exist, or both **widths** and **bounds** are NULL. |

### OH_Drawing_FontGetPos()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetPos(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Point* origin, OH_Drawing_Point2D* points)
```

**Description**

Obtains the relative position of each glyph from the specified origin.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetPos(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Point* origin, OH_Drawing_Point2D* points)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetPos(const OH_Drawing_Font* font, const uint16_t* glyphs, int count, const OH_Drawing_Point* origin, OH_Drawing_Point2D* points)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const uint16_t\* glyphs | Pointer to the start address for storing the glyph indices. |
| int count | Number of glyph indices, which must be the same as the size of glyphs array. |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* origin | Position of the first glyph. The value can be NULL, which means that the default value **(0, 0)** is used. |
| [OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* points | Start address for storing the relative position of a glyph. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Operation code. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if any of **font**, **glyphs**, and **points** is NULL, or **count** is less than or equal to **0**. |

### OH_Drawing_FontGetSpacing()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetSpacing(const OH_Drawing_Font* font, float* spacing)
```

**Description**

Obtains the recommended line spacing for a font.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetSpacing(const OH_Drawing_Font* font, float* spacing)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetSpacing(const OH_Drawing_Font* font, float* spacing)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| float\* spacing | Recommended line spacing for a font. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Operation code. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if either **font** or **spacing** is NULL. |

### OH_Drawing_FontSetLinearText()

```c
void OH_Drawing_FontSetLinearText(OH_Drawing_Font* font, bool isLinearText)
```

**Description**

Sets linear scaling for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetLinearText(OH_Drawing_Font* font, bool isLinearText)--><!--Device-void OH_Drawing_FontSetLinearText(OH_Drawing_Font* font, bool isLinearText)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |
| bool isLinearText | Whether to enable linear scaling. The value **true** means to enable linear scaling, and **false*<br> means the opposite. |

### OH_Drawing_FontIsLinearText()

```c
bool OH_Drawing_FontIsLinearText(const OH_Drawing_Font* font)
```

**Description**

Checks whether linear scaling is used for a font object. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_FontIsLinearText(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsLinearText(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if linear scaling is used; returns **false** otherwise. |

### OH_Drawing_FontSetTextSkewX()

```c
void OH_Drawing_FontSetTextSkewX(OH_Drawing_Font* font, float skewX)
```

**Description**

Sets a horizontal skew factor for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetTextSkewX(OH_Drawing_Font* font, float skewX)--><!--Device-void OH_Drawing_FontSetTextSkewX(OH_Drawing_Font* font, float skewX)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |
| float skewX | Skew of the X axis relative to the Y axis. |

### OH_Drawing_FontGetTextSkewX()

```c
float OH_Drawing_FontGetTextSkewX(const OH_Drawing_Font* font)
```

**Description**

Obtains the horizontal skew factor of a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-float OH_Drawing_FontGetTextSkewX(const OH_Drawing_Font* font)--><!--Device-float OH_Drawing_FontGetTextSkewX(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Returns a floating point number representing the horizontal skew factor. |

### OH_Drawing_FontSetFakeBoldText()

```c
void OH_Drawing_FontSetFakeBoldText(OH_Drawing_Font* font, bool isFakeBoldText)
```

**Description**

Sets fake bold for a font by increasing the stroke width. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetFakeBoldText(OH_Drawing_Font* font, bool isFakeBoldText)--><!--Device-void OH_Drawing_FontSetFakeBoldText(OH_Drawing_Font* font, bool isFakeBoldText)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |
| bool isFakeBoldText | Whether to set fake bold. The value **true** means to set fake bold, and **false** means the opposite. |

### OH_Drawing_FontIsFakeBoldText()

```c
bool OH_Drawing_FontIsFakeBoldText(const OH_Drawing_Font* font)
```

**Description**

Checks whether fake bold is used for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_FontIsFakeBoldText(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsFakeBoldText(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether fake bold is used for a font. **true** means yes; **false** otherwise. |

### OH_Drawing_FontSetScaleX()

```c
void OH_Drawing_FontSetScaleX(OH_Drawing_Font* font, float scaleX)
```

**Description**

Sets a horizontal scale factor for a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetScaleX(OH_Drawing_Font* font, float scaleX)--><!--Device-void OH_Drawing_FontSetScaleX(OH_Drawing_Font* font, float scaleX)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| float scaleX | Horizontal scale factor. |

### OH_Drawing_FontGetScaleX()

```c
float OH_Drawing_FontGetScaleX(const OH_Drawing_Font* font)
```

**Description**

Obtains the horizontal scale ratio of this font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-float OH_Drawing_FontGetScaleX(const OH_Drawing_Font* font)--><!--Device-float OH_Drawing_FontGetScaleX(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Returns the horizontal scale factor. |

### OH_Drawing_FontSetHinting()

```c
void OH_Drawing_FontSetHinting(OH_Drawing_Font* font, OH_Drawing_FontHinting fontHinting)
```

**Description**

Sets a font hinting effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **fontHinting** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned.

<!--Device-void OH_Drawing_FontSetHinting(OH_Drawing_Font* font, OH_Drawing_FontHinting fontHinting)--><!--Device-void OH_Drawing_FontSetHinting(OH_Drawing_Font* font, OH_Drawing_FontHinting fontHinting)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| [OH_Drawing_FontHinting](capi-drawing-font-h.md#oh_drawing_fonthinting) fontHinting | Enumeration of font hinting types [OH_Drawing_FontHinting](capi-drawing-font-h.md#oh_drawing_fonthinting). |

### OH_Drawing_FontGetHinting()

```c
OH_Drawing_FontHinting OH_Drawing_FontGetHinting(const OH_Drawing_Font* font)
```

**Description**

Obtains the font hinting effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-OH_Drawing_FontHinting OH_Drawing_FontGetHinting(const OH_Drawing_Font* font)--><!--Device-OH_Drawing_FontHinting OH_Drawing_FontGetHinting(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontHinting](capi-drawing-font-h.md#oh_drawing_fonthinting) | Returns the enumeration of font hinting types [OH_Drawing_FontHinting](capi-drawing-font-h.md#oh_drawing_fonthinting). |

### OH_Drawing_FontSetEmbeddedBitmaps()

```c
void OH_Drawing_FontSetEmbeddedBitmaps(OH_Drawing_Font* font, bool isEmbeddedBitmaps)
```

**Description**

Sets whether to use bitmaps in a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-void OH_Drawing_FontSetEmbeddedBitmaps(OH_Drawing_Font* font, bool isEmbeddedBitmaps)--><!--Device-void OH_Drawing_FontSetEmbeddedBitmaps(OH_Drawing_Font* font, bool isEmbeddedBitmaps)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| bool isEmbeddedBitmaps | Whether to use bitmaps in the font. The value **true** means to use bitmaps in the font, and **false** means the opposite. |

### OH_Drawing_FontIsEmbeddedBitmaps()

```c
bool OH_Drawing_FontIsEmbeddedBitmaps(const OH_Drawing_Font* font)
```

**Description**

Checks whether bitmaps are used in a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-bool OH_Drawing_FontIsEmbeddedBitmaps(const OH_Drawing_Font* font)--><!--Device-bool OH_Drawing_FontIsEmbeddedBitmaps(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if bitmaps are used; returns **false** otherwise. |

### OH_Drawing_FontSetEdging()

```c
void OH_Drawing_FontSetEdging(OH_Drawing_Font* font, OH_Drawing_FontEdging fontEdging)
```

**Description**

Sets a font edging effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned. If **fontEdging** is not set to one of the enumerated values, **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** is returned.

<!--Device-void OH_Drawing_FontSetEdging(OH_Drawing_Font* font, OH_Drawing_FontEdging fontEdging)--><!--Device-void OH_Drawing_FontSetEdging(OH_Drawing_Font* font, OH_Drawing_FontEdging fontEdging)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| [OH_Drawing_FontEdging](capi-drawing-font-h.md#oh_drawing_fontedging) fontEdging | Font edging effect. |

### OH_Drawing_FontGetEdging()

```c
OH_Drawing_FontEdging OH_Drawing_FontGetEdging(const OH_Drawing_Font* font)
```

**Description**

Obtains the font edging effect. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If **font** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-OH_Drawing_FontEdging OH_Drawing_FontGetEdging(const OH_Drawing_Font* font)--><!--Device-OH_Drawing_FontEdging OH_Drawing_FontGetEdging(const OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontEdging](capi-drawing-font-h.md#oh_drawing_fontedging) | Font edging effect. |

### OH_Drawing_FontDestroy()

```c
void OH_Drawing_FontDestroy(OH_Drawing_Font* font)
```

**Description**

Destroys an **OH_Drawing_Font** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_FontDestroy(OH_Drawing_Font* font)--><!--Device-void OH_Drawing_FontDestroy(OH_Drawing_Font* font)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to an **OH_Drawing_Font** object. |

### OH_Drawing_FontGetMetrics()

```c
float OH_Drawing_FontGetMetrics(OH_Drawing_Font* font, OH_Drawing_Font_Metrics* fontMetrics)
```

**Description**

Obtains the measurement information about a font. This API may return an error code. For details, call [OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget). If either **font** or **fontMetrics** is NULL, **OH_DRAWING_ERROR_INVALID_PARAMETER** is returned.

<!--Device-float OH_Drawing_FontGetMetrics(OH_Drawing_Font* font, OH_Drawing_Font_Metrics* fontMetrics)--><!--Device-float OH_Drawing_FontGetMetrics(OH_Drawing_Font* font, OH_Drawing_Font_Metrics* fontMetrics)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md)\* fontMetrics | Pointer to the [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Returns a floating-point variable that indicates the recommended interline spacing. |

### OH_Drawing_FontGetBounds()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, uint32_t count, OH_Drawing_Array* bounds)
```

**Description**

Obtains the rectangular bounding box for each glyph in the glyph array.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, uint32_t count, OH_Drawing_Array* bounds)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetBounds(const OH_Drawing_Font* font, const uint16_t* glyphs, uint32_t count, OH_Drawing_Array* bounds)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const uint16_t\* glyphs | Pointer to a glyph array. |
| uint32_t count | Length of the glyph array. |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\* bounds | Pointer to a rectangular bounding box array. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if any of **font**, **glyphs**, or **bounds** is NULL or **count** is **0**. |

### OH_Drawing_FontGetPathForGlyph()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetPathForGlyph(const OH_Drawing_Font* font, uint16_t glyph, OH_Drawing_Path* path)
```

**Description**

Obtains the path of a glyph.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetPathForGlyph(const OH_Drawing_Font* font, uint16_t glyph, OH_Drawing_Path* path)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetPathForGlyph(const OH_Drawing_Font* font, uint16_t glyph, OH_Drawing_Path* path)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| uint16_t glyph | Glyph index. |
| [OH_Drawing_Path](capi-drawing-oh-drawing-path.md)\* path | Pointer to the [OH_Drawing_Path](capi-drawing-oh-drawing-path.md) object, which is used to store the glyph path. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **font** or **path** is NULL or the specified glyph does not exist. |

### OH_Drawing_FontGetTextPath()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetTextPath(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)
```

**Description**

Obtains the text outline path.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetTextPath(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetTextPath(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| const void\* text | Pointer to the text string. |
| size_t byteLength | Length of the text path. If the length is greater than the length of the text string, undefined behavior occurs. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Text encoding format. UTF-8, UTF-16, UTF-32, and glyph indices are supported. For details about the format, see [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). |
| float x | X coordinate of the text in the drawing area, with the origin as the start point. |
| float y | Y coordinate of the text in the drawing area, with the origin as the start point. |
| [OH_Drawing_Path](capi-drawing-oh-drawing-path.md)\* path | Pointer to the text outline path. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following error codes: Returns [OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful. Returns [OH_DRAWING_ERROR_INVALID_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if any of **font**, **text**, or **path** is NULL. |

### OH_Drawing_FontGetTextPathWithFallback()

```c
OH_Drawing_ErrorCode OH_Drawing_FontGetTextPathWithFallback(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)
```

**Description**

Gets the path outline for the given text with font fallback support.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetTextPathWithFallback(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontGetTextPathWithFallback(const OH_Drawing_Font* font, const void* text, size_t byteLength, OH_Drawing_TextEncoding encoding, float x, float y, OH_Drawing_Path* path)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Indicates the pointer to an <b>OH_Drawing_Font</b> object. |
| const void\* text | Indicates the pointer to the text data. |
| size_t byteLength | Indicates the length of the text in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) encoding | Indicates the text encoding type. |
| float x | Indicates the x coordinate for the text path. |
| float y | Indicates the y coordinate for the text path. |
| [OH_Drawing_Path](capi-drawing-oh-drawing-path.md)\* path | Indicates the pointer to an <b>OH_Drawing_Path</b> object to store the text path outline. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the error code. Returns [OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful. Returns [OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if any of font, text or path is nullptr, or byteLength is 0. |

### OH_Drawing_FontFeaturesCreate()

```c
OH_Drawing_FontFeatures* OH_Drawing_FontFeaturesCreate(void)
```

**Description**

Creates an **OH_Drawing_FontFeatures** object.

<!--Device-OH_Drawing_FontFeatures* OH_Drawing_FontFeaturesCreate(void)--><!--Device-OH_Drawing_FontFeatures* OH_Drawing_FontFeaturesCreate(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontFeatures\*](capi-drawing-oh-drawing-fontfeatures.md) | Returns a pointer to the created [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md) object. If a null pointer is returned, the creation fails. A possible cause is that no memory is available. |

### OH_Drawing_FontFeaturesAddFeature()

```c
OH_Drawing_ErrorCode OH_Drawing_FontFeaturesAddFeature(OH_Drawing_FontFeatures* fontFeatures, const char* name, float value)
```

**Description**

Adds a font feature to an **OH_Drawing_FontFeatures** object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontFeaturesAddFeature(OH_Drawing_FontFeatures* fontFeatures, const char* name, float value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontFeaturesAddFeature(OH_Drawing_FontFeatures* fontFeatures, const char* name, float value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md)\* fontFeatures | Pointer to the [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md) object. |
| const char\* name | Name of a font feature. Common font feature names include **liga**, **frac**, and **case**. A font feature needs a TTF file to work. |
| float value | Value of the font feature. You are advised to determine the valid value range by using a font viewing tool or referring to the font document. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if **fontFeatures** or **name** is a null pointer. |

### OH_Drawing_FontFeaturesDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_FontFeaturesDestroy(OH_Drawing_FontFeatures* fontFeatures)
```

**Description**

Destroys an **OH_Drawing_FontFeatures** object and reclaims the memory occupied by the object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontFeaturesDestroy(OH_Drawing_FontFeatures* fontFeatures)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontFeaturesDestroy(OH_Drawing_FontFeatures* fontFeatures)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md)\* fontFeatures | Pointer to the [OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if **fontFeatures** is NULL. |

### OH_Drawing_FontTypefaceFallbackInfoDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_FontTypefaceFallbackInfoDestroy(OH_Drawing_TypefaceFallbackInfo *infos, uint32_t count)
```

**Description**

Releases an array of <b>OH_Drawing_TypefaceFallbackInfo</b> objects and reclaims the memory occupied by the array. This function destroys every typeface and glyphIds in the array and releases the array itself; <b>count</b> must be exactly the number reported when the array was created; passing any other value results in undefined behavior.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontTypefaceFallbackInfoDestroy(OH_Drawing_TypefaceFallbackInfo *infos, uint32_t count)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontTypefaceFallbackInfoDestroy(OH_Drawing_TypefaceFallbackInfo *infos, uint32_t count)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypefaceFallbackInfo](capi-drawing-oh-drawing-typefacefallbackinfo.md) \*infos | [in] Pointer to the array of <b>OH_Drawing_TypefaceFallbackInfo</b> objects. |
| uint32_t count | [in] The size of infos array. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if infos is NULL or count is 0.</li> </ul> |

### OH_Drawing_FontSetThemeFontFollowed()

```c
OH_Drawing_ErrorCode OH_Drawing_FontSetThemeFontFollowed(OH_Drawing_Font* font, bool followed)
```

**Description**

Sets whether to follow the theme font. When **followed** is set to **true**, the theme font is used if it is enabled by the system and no typeface is set.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontSetThemeFontFollowed(OH_Drawing_Font* font, bool followed)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontSetThemeFontFollowed(OH_Drawing_Font* font, bool followed)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| bool followed | Whether to follow the theme font. The value **true** means to follow the theme font, and **false**<br>means the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if **font** is NULL. |

### OH_Drawing_FontIsThemeFontFollowed()

```c
OH_Drawing_ErrorCode OH_Drawing_FontIsThemeFontFollowed(const OH_Drawing_Font* font, bool* followed)
```

**Description**

Checks whether the font follows the theme font. By default, the theme font is not followed.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_FontIsThemeFontFollowed(const OH_Drawing_Font* font, bool* followed)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_FontIsThemeFontFollowed(const OH_Drawing_Font* font, bool* followed)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Font](capi-drawing-oh-drawing-font.md)\* font | Pointer to the [OH_Drawing_Font](capi-drawing-oh-drawing-font.md) object. |
| bool\* followed | Check result. The value **true** means that the theme font is followed, and **false** means the opposite. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. Returns **OH_DRAWING_ERROR_INVALID_PARAMETER** if either **font** or **followed** is NULL. |


