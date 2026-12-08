# OH_Drawing_TypefaceFallbackInfo

```c
typedef struct OH_Drawing_TypefaceFallbackInfo {...} OH_Drawing_TypefaceFallbackInfo
```

## Overview

Defines the typeface fallback info structure for a run of glyphs that share the same fallback typeface.

<!--Device-typedef struct OH_Drawing_TypefaceFallbackInfo {...} OH_Drawing_TypefaceFallbackInfo--><!--Device-typedef struct OH_Drawing_TypefaceFallbackInfo {...} OH_Drawing_TypefaceFallbackInfo-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

**Header file**: [drawing_font.h](capi-drawing-font-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md) \*typeface | Pointer to the matched typeface.<br>**Since**: 26.0.1<br><!--Device-OH_Drawing_Typeface *typeface--><!--Device-OH_Drawing_Typeface *typeface-End--> |
| uint16_t \*glyphIds | Pointer to the glyph ID array.<br>**Since**: 26.0.1<br><!--Device-uint16_t *glyphIds--><!--Device-uint16_t *glyphIds-End--> |
| uint32_t glyphCount | Number of glyph IDs in the glyphIds array.<br>**Since**: 26.0.1<br><!--Device-uint32_t glyphCount--><!--Device-uint32_t glyphCount-End--> |


