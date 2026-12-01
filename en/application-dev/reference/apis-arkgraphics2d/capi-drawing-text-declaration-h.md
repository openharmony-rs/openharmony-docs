# drawing_text_declaration.h
<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @gmiao522-->
<!--Designer: @liumingxiang-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=2bbe6df6a28d7733b9137857f04d7d74399a47a9 translatedAt=2026-11-25T12:29:04.884Z pushedAt=2026-11-27T02:50:58.965Z nl=2 -->

## Overview

Provides declarations of data structures related to 2D text drawing.

**File to include**: <native_drawing/drawing_text_declaration.h>

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Related module**: [Drawing](capi-drawing.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) | OH_Drawing_FontCollection | Defines a struct used to load fonts.|
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) | OH_Drawing_Typography | Defines a struct used to manage the typography layout and display.|
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) | OH_Drawing_TextStyle | Defines a struct used to manage text colors and decorations.|
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) | OH_Drawing_TypographyStyle | Defines a struct used to manage the typography style, such as the text direction.|
| [OH_Drawing_LineTypography](capi-drawing-oh-drawing-linetypography.md) | OH_Drawing_LineTypography | Defines a struct used to extract a single line of data from a piece of text for typography.|
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) | OH_Drawing_TypographyCreate | Creates an [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object.|
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md) | OH_Drawing_TextBox | Defines a struct for a text box, which is used to receive the rectangle size, direction, and quantity.|
| [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) | OH_Drawing_PositionAndAffinity | Used to receive the position of text and the affinity of the cursor. |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) | OH_Drawing_Range | Used to receive the start and end positions of text. |
| [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) | OH_Drawing_TextShadow | Defines a struct used to manage text shadows.|
| [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) | OH_Drawing_FontParser | Parses system font files. |
| [OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md) | OH_Drawing_TextTab | Defines a struct used to manage text tabs.|
| [OH_Drawing_TextLine](capi-drawing-oh-drawing-textline.md) | OH_Drawing_TextLine | Defines a struct used to manage text lines.|
| [OH_Drawing_Run](capi-drawing-oh-drawing-run.md) | OH_Drawing_Run | Defines a struct used to manage runs.|
| [OH_Drawing_FontFullDescriptor](capi-drawing-oh-drawing-fontfulldescriptor.md) | OH_Drawing_FontFullDescriptor | Describes the detailed information about a font. |
| [OH_Drawing_FontVariationAxis](capi-drawing-oh-drawing-fontvariationaxis.md) | OH_Drawing_FontVariationAxis | Describes the variable axis of the font.|
| [OH_Drawing_FontVariationInstance](capi-drawing-oh-drawing-fontvariationinstance.md) | OH_Drawing_FontVariationInstance | Describes a variable font instance and stores the preset variable font style information.|