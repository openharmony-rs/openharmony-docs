# OH_Drawing_FontDescriptor
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @gmiao522-->
<!--Designer: @liumingxiang-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=0876b7ba2fa1777332890da7f5059310feded633 translatedAt=2026-11-25T12:05:10.793Z pushedAt=2026-11-27T02:50:42.732Z nl=2 -->

```
typedef struct {...} OH_Drawing_FontDescriptor
```

## Overview

This struct describes the detailed information about a system font.

**Since**: 12

**Related module**: [Drawing](capi-drawing.md)

**Header file**: [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## Total

### Member Variables

| Name                | Description                                                        |
| -------------------- | ------------------------------------------------------------ |
| char* path           | File path of the system font.                                        |
| char* postScriptName | PostScript name that uniquely identifies the system font.                                        |
| char* fullName       | Full name of the system font.                                            |
| char* fontFamily     | Family of the system font.                                        |
| char* fontSubfamily  | Subfamily of the system font.                                      |
| int weight           | Weight of the system font.                                        |
| int width            | Width of the system font.                                    |
| int italic           | Slope of the system font.                                            |
| bool monoSpace       | Whether the system font is monospaced. The value true indicates a monospaced font, and false indicates a non-monospaced font.    |
| bool symbolic        | Whether the system font supports symbols. **true** means yes; **false** otherwise.|

