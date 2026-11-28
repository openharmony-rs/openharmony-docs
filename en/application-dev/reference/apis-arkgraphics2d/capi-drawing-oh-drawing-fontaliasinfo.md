# OH_Drawing_FontAliasInfo
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @gmiao522-->
<!--Designer: @liumingxiang-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=0876b7ba2fa1777332890da7f5059310feded633 translatedAt=2026-11-25T12:05:10.209Z pushedAt=2026-11-27T02:50:35.731Z nl=2 -->

```
typedef struct {...} OH_Drawing_FontAliasInfo
```

## Overview

This struct describes the information about a font alias.

**Since**: 12

**Related module**: [Drawing](capi-drawing.md)

**Header file**: [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| char* familyName | Pointer to the name of a font family.|
| int weight | Font weight value. If the value is greater than 0, the font family contains only the font with the specified weight. If the value is 0, the font family contains all fonts. |


