# OH_Drawing_FontFallbackGroup

```c
typedef struct OH_Drawing_FontFallbackGroup {...} OH_Drawing_FontFallbackGroup
```

## Overview

This struct describes the information about a font fallback group.

<!--Device-struct OH_Drawing_FontFallbackGroup {...}--><!--Device-struct OH_Drawing_FontFallbackGroup {...}-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

**Header file**: [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char\* groupName | Name of the font set corresponding to the fallback font group. If the value is empty, all fonts in the fallback font set list can be used.<br><!--Device-char* groupName--><!--Device-char* groupName-End--> |
| size_t fallbackInfoSize | Number of font fallbacks.<br><!--Device-size_t fallbackInfoSize--><!--Device-size_t fallbackInfoSize-End--> |
| [OH_Drawing_FontFallbackInfo\*](capi-drawing-oh-drawing-fontfallbackinfo.md) fallbackInfoSet | List of fallback font sets.<br><!--Device-OH_Drawing_FontFallbackInfo* fallbackInfoSet--><!--Device-OH_Drawing_FontFallbackInfo* fallbackInfoSet-End--> |


