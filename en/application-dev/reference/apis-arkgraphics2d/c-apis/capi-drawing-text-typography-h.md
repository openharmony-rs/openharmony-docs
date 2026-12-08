# drawing_text_typography.h

## Overview

This file declares the functions related to typography in the drawing module.

**File to Include**: <native_drawing/drawing_text_typography.h>

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_PlaceholderSpan](capi-drawing-oh-drawing-placeholderspan.md) | OH_Drawing_PlaceholderSpan | This struct describes the placeholder that acts as a span. |
| [OH_Drawing_FontFallbackInfo](capi-drawing-oh-drawing-fontfallbackinfo.md) | OH_Drawing_FontFallbackInfo | This struct describes the information about a font fallback. |
| [OH_Drawing_FontFallbackGroup](capi-drawing-oh-drawing-fontfallbackgroup.md) | OH_Drawing_FontFallbackGroup | This struct describes the information about a font fallback group. |
| [OH_Drawing_FontAdjustInfo](capi-drawing-oh-drawing-fontadjustinfo.md) | OH_Drawing_FontAdjustInfo | This struct describes the information about a font weight mapping. |
| [OH_Drawing_FontAliasInfo](capi-drawing-oh-drawing-fontaliasinfo.md) | OH_Drawing_FontAliasInfo | This struct describes the information about a font alias. |
| [OH_Drawing_FontGenericInfo](capi-drawing-oh-drawing-fontgenericinfo.md) | OH_Drawing_FontGenericInfo | This struct describes the information about generic fonts supported by the system. |
| [OH_Drawing_FontConfigInfo](capi-drawing-oh-drawing-fontconfiginfo.md) | OH_Drawing_FontConfigInfo | This struct describes the information about a system font configuration. |
| [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md) | OH_Drawing_FontDescriptor | This struct describes the detailed information about a system font. |
| [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) | OH_Drawing_LineMetrics | This struct describes the measurement information about a line of text. |
| [OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md) | OH_Drawing_FontStyleStruct | This struct describes a font style. |
| [OH_Drawing_FontFeature](capi-drawing-oh-drawing-fontfeature.md) | OH_Drawing_FontFeature | This struct describes a font feature. |
| [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md) | OH_Drawing_StrutStyle | This struct describes a strut style. The strut style determines the line spacing, baseline alignment mode, and other properties related to the line height when drawing text. |
| [OH_Drawing_RectSize](capi-drawing-oh-drawing-rectsize.md) | OH_Drawing_RectSize | Defines a text rectangle structure. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_TextDirection](#oh_drawing_textdirection) | OH_Drawing_TextDirection | Enumerates the text directions. |
| [OH_Drawing_TextAlign](#oh_drawing_textalign) | OH_Drawing_TextAlign | Enumerates the text alignment modes. |
| [OH_Drawing_FontWeight](#oh_drawing_fontweight) | OH_Drawing_FontWeight | Enumerates the font weights. |
| [OH_Drawing_TextBaseline](#oh_drawing_textbaseline) | OH_Drawing_TextBaseline | Enumerates the text baselines. |
| [OH_Drawing_TextDecoration](#oh_drawing_textdecoration) | OH_Drawing_TextDecoration | Enumerates the text decorations. |
| [OH_Drawing_FontStyle](#oh_drawing_fontstyle) | OH_Drawing_FontStyle | Font styles, including non-italic, italic, and oblique. |
| [OH_Drawing_PlaceholderVerticalAlignment](#oh_drawing_placeholderverticalalignment) | OH_Drawing_PlaceholderVerticalAlignment | Enumerates the vertical alignment modes of placeholders. |
| [OH_Drawing_TextDecorationStyle](#oh_drawing_textdecorationstyle) | OH_Drawing_TextDecorationStyle | Enumerates the text decoration styles. |
| [OH_Drawing_EllipsisModal](#oh_drawing_ellipsismodal) | OH_Drawing_EllipsisModal | Enumerates the ellipsis styles. |
| [OH_Drawing_BreakStrategy](#oh_drawing_breakstrategy) | OH_Drawing_BreakStrategy | Enumerates the text break strategies. |
| [OH_Drawing_WordBreakType](#oh_drawing_wordbreaktype) | OH_Drawing_WordBreakType | Enumerates the word break types. |
| [OH_Drawing_RectHeightStyle](#oh_drawing_rectheightstyle) | OH_Drawing_RectHeightStyle | Enumerates the rectangle height styles. |
| [OH_Drawing_RectWidthStyle](#oh_drawing_rectwidthstyle) | OH_Drawing_RectWidthStyle | Enumerates the rectangle width styles. |
| [OH_Drawing_FontConfigInfoErrorCode](#oh_drawing_fontconfiginfoerrorcode) | OH_Drawing_FontConfigInfoErrorCode | Enumerates the error codes for the system font configuration information list. |
| [OH_Drawing_TextHeightBehavior](#oh_drawing_textheightbehavior) | OH_Drawing_TextHeightBehavior | Enumerates the text height modifier patterns. |
| [OH_Drawing_TextStyleType](#oh_drawing_textstyletype) | OH_Drawing_TextStyleType | Enumerates the text style types. |
| [OH_Drawing_FontWidth](#oh_drawing_fontwidth) | OH_Drawing_FontWidth | Enumerates the font widths. |
| [OH_Drawing_TextStyleAttributeId](#oh_drawing_textstyleattributeid) | OH_Drawing_TextStyleAttributeId | Enumerates the text style attributes. |
| [OH_Drawing_LineHeightStyle](#oh_drawing_lineheightstyle) | OH_Drawing_LineHeightStyle | Enumerates the scaling base styles of the line height. The default style is **TEXT_LINE_HEIGHT_BY_FONT_SIZE**. |
| [OH_Drawing_TypographyStyleAttributeId](#oh_drawing_typographystyleattributeid) | OH_Drawing_TypographyStyleAttributeId | Enumerates the typography style attributes. <br>For the common attributes of the typography styles and text styles, you are advised to use the text style attributes, which can be obtained from [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid). |
| [OH_Drawing_TypographyAttributeId](#oh_drawing_typographyattributeid) | OH_Drawing_TypographyAttributeId | Enumerates the typography attributes. |
| [OH_Drawing_TextBadgeType](#oh_drawing_textbadgetype) | OH_Drawing_TextBadgeType | Enumerates the text badge styles. |
| [OH_Drawing_TextVerticalAlignment](#oh_drawing_textverticalalignment) | OH_Drawing_TextVerticalAlignment | Enumerates the vertical alignment modes. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_ErrorCode OH_Drawing_GetTypographyAttributeBool(const OH_Drawing_Typography\* typography, OH_Drawing_TypographyAttributeId id, bool\* value)](#oh_drawing_gettypographyattributebool) | Obtains a bool-type typography attribute. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTypographyAttributeBool(OH_Drawing_Typography\* typography, OH_Drawing_TypographyAttributeId id, bool value)](#oh_drawing_settypographyattributebool) | Sets a bool-type typography attribute. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeDouble(OH_Drawing_TextStyle\* style, OH_Drawing_TextStyleAttributeId id, double value)](#oh_drawing_settextstyleattributedouble) | Sets the text style attribute of the **double** type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeDouble(OH_Drawing_TextStyle\* style, OH_Drawing_TextStyleAttributeId id, double\* value)](#oh_drawing_gettextstyleattributedouble) | Obtains the text style attribute of the **double** type. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeInt(OH_Drawing_TextStyle\* style, OH_Drawing_TextStyleAttributeId id, int value)](#oh_drawing_settextstyleattributeint) | Sets the text style attribute of the **int** type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeInt(OH_Drawing_TextStyle\* style, OH_Drawing_TextStyleAttributeId id, int\* value)](#oh_drawing_gettextstyleattributeint) | Obtains the text style attribute of the **int** type. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, double value)](#oh_drawing_settypographystyleattributedouble) | Sets the typography style attribute of the **double** type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, double\* value)](#oh_drawing_gettypographystyleattributedouble) | Obtains the typography style attribute of the **double** type. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, int value)](#oh_drawing_settypographystyleattributeint) | Sets the typography style attribute of the **int** type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, int\* value)](#oh_drawing_gettypographystyleattributeint) | Obtains the typography style attribute of the **int** type. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, bool value)](#oh_drawing_settypographystyleattributebool) | Sets the typography style attribute of the **bool** type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, bool\* value)](#oh_drawing_gettypographystyleattributebool) | Obtains the typography style attribute of the **bool** type. |
| [OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDoubleArray(OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, double\* arrayValue, size_t arrayLength)](#oh_drawing_settypographystyleattributedoublearray) | Sets the typography style attribute of the floating-point array type. |
| [OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDoubleArray(const OH_Drawing_TypographyStyle\* style, OH_Drawing_TypographyStyleAttributeId id, double\*\* arrayValue, size_t\* arrayLength)](#oh_drawing_gettypographystyleattributedoublearray) | Obtains the typography style attribute of the floating-point array type. |
| [OH_Drawing_TypographyStyle\* OH_Drawing_CreateTypographyStyle(void)](#oh_drawing_createtypographystyle) | Creates an **OH_Drawing_TypographyStyle** object. Release this pointer by calling [OH_Drawing_DestroyTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytypographystyle) when this object is no longer needed. |
| [void OH_Drawing_DestroyTypographyStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_destroytypographystyle) | Destroys an **OH_Drawing_TypographyStyle** object and reclaims the memory occupied by the object. |
| [void OH_Drawing_SetTypographyTextDirection(OH_Drawing_TypographyStyle\* style, int direction)](#oh_drawing_settypographytextdirection) | Sets the text direction in a typography style. |
| [void OH_Drawing_SetTypographyTextAlign(OH_Drawing_TypographyStyle\* style, int align)](#oh_drawing_settypographytextalign) | Text alignment mode. |
| [void OH_Drawing_SetTypographyTextMaxLines(OH_Drawing_TypographyStyle\* style, int lineNumber)](#oh_drawing_settypographytextmaxlines) | Sets the maximum number of lines in the text. |
| [OH_Drawing_TextStyle\* OH_Drawing_CreateTextStyle(void)](#oh_drawing_createtextstyle) | Creates a pointer to an **OH_Drawing_TextStyle** object. When the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) is no longer needed, use [OH_Drawing_DestroyTextStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytextstyle) to release the pointer to the object. |
| [void OH_Drawing_DestroyTextStyle(OH_Drawing_TextStyle\* style)](#oh_drawing_destroytextstyle) | Destroys an **OH_Drawing_TextStyle** object and reclaims the memory occupied by the object. |
| [void OH_Drawing_SetTextStyleColor(OH_Drawing_TextStyle\* style, uint32_t color)](#oh_drawing_settextstylecolor) | Sets the color for a text style. |
| [void OH_Drawing_SetTextStyleFontSize(OH_Drawing_TextStyle\* style, double fontSize)](#oh_drawing_settextstylefontsize) | Sets the font size for a text style. |
| [void OH_Drawing_SetTextStyleFontWeight(OH_Drawing_TextStyle\* style, int fontWeight)](#oh_drawing_settextstylefontweight) | Sets the font weight. Before <!--RP1-->OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!--RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non-variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo-bold effect may be triggered when the weight value is set to semi-bold or greater. |
| [void OH_Drawing_SetTextStyleBaseLine(OH_Drawing_TextStyle\* style, int baseline)](#oh_drawing_settextstylebaseline) | Sets the baseline for a text style. |
| [void OH_Drawing_SetTextStyleDecoration(OH_Drawing_TextStyle\* style, int decoration)](#oh_drawing_settextstyledecoration) | Sets the decoration for a text style. Only one decoration can be set. To add multiple decorations, use [OH_Drawing_AddTextStyleDecoration](capi-drawing-text-typography-h.md#oh_drawing_addtextstyledecoration). |
| [void OH_Drawing_AddTextStyleDecoration(OH_Drawing_TextStyle\* style, int decoration)](#oh_drawing_addtextstyledecoration) | Adds the decoration for a text style. Multiple decoration lines can be displayed. |
| [void OH_Drawing_RemoveTextStyleDecoration(OH_Drawing_TextStyle\* style, int decoration)](#oh_drawing_removetextstyledecoration) | Removes the decoration for a text style. |
| [void OH_Drawing_SetTextStyleDecorationColor(OH_Drawing_TextStyle\* style, uint32_t color)](#oh_drawing_settextstyledecorationcolor) | Sets the decoration color for a text style. If this API is not called or **color** is set to **0**, the decoration color follows the text color. |
| [void OH_Drawing_SetTextStyleFontHeight(OH_Drawing_TextStyle\* style, double fontHeight)](#oh_drawing_settextstylefontheight) | Sets the line height based on the multiple of the font size. |
| [void OH_Drawing_SetTextStyleFontFamilies(OH_Drawing_TextStyle\* style, int fontFamiliesNumber, const char\* fontFamilies[])](#oh_drawing_settextstylefontfamilies) | Sets the font families for a text style. |
| [void OH_Drawing_SetTextStyleFontStyle(OH_Drawing_TextStyle\* style, int fontStyle)](#oh_drawing_settextstylefontstyle) | Sets the font style for a text style. |
| [void OH_Drawing_SetTextStyleLocale(OH_Drawing_TextStyle\* style, const char\* locale)](#oh_drawing_settextstylelocale) | Sets the locale for a text style. |
| [void OH_Drawing_SetTextStyleForegroundBrush(OH_Drawing_TextStyle\* style, OH_Drawing_Brush\* foregroundBrush)](#oh_drawing_settextstyleforegroundbrush) | Sets the foreground brush for a text style. |
| [void OH_Drawing_TextStyleGetForegroundBrush(OH_Drawing_TextStyle\* style, OH_Drawing_Brush\* foregroundBrush)](#oh_drawing_textstylegetforegroundbrush) | Obtains the foreground brush of a text style. |
| [void OH_Drawing_SetTextStyleForegroundPen(OH_Drawing_TextStyle\* style, OH_Drawing_Pen\* foregroundPen)](#oh_drawing_settextstyleforegroundpen) | Sets the foreground pen for a text style. |
| [void OH_Drawing_TextStyleGetForegroundPen(OH_Drawing_TextStyle\* style, OH_Drawing_Pen\* foregroundPen)](#oh_drawing_textstylegetforegroundpen) | Obtains the foreground pen of a text style. |
| [void OH_Drawing_SetTextStyleBackgroundBrush(OH_Drawing_TextStyle\* style, OH_Drawing_Brush\* backgroundBrush)](#oh_drawing_settextstylebackgroundbrush) | Sets the background brush for a text style. |
| [void OH_Drawing_TextStyleGetBackgroundBrush(OH_Drawing_TextStyle\* style, OH_Drawing_Brush\* backgroundBrush)](#oh_drawing_textstylegetbackgroundbrush) | Obtains the background brush of a text style. |
| [void OH_Drawing_SetTextStyleBackgroundPen(OH_Drawing_TextStyle\* style, OH_Drawing_Pen\* backgroundPen)](#oh_drawing_settextstylebackgroundpen) | Sets the background pen for a text style. |
| [void OH_Drawing_TextStyleGetBackgroundPen(OH_Drawing_TextStyle\* style, OH_Drawing_Pen\* backgroundPen)](#oh_drawing_textstylegetbackgroundpen) | Obtains the background pen of a text style. |
| [OH_Drawing_TypographyCreate\* OH_Drawing_CreateTypographyHandler(OH_Drawing_TypographyStyle\* style, OH_Drawing_FontCollection\* fontCollection)](#oh_drawing_createtypographyhandler) | Creates an **OH_Drawing_TypographyCreate** object. Release this pointer by calling [OH_Drawing_DestroyTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_destroytypographyhandler) when this object is no longer needed. You are advised to use the [OH_Drawing_CreateSharedFontCollection](capi-drawing-font-collection-h.md#oh_drawing_createsharedfontcollection) function to create an [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object. |
| [void OH_Drawing_DestroyTypographyHandler(OH_Drawing_TypographyCreate\* handler)](#oh_drawing_destroytypographyhandler) | Destroys an **OH_Drawing_TypographyCreate** object and reclaims the memory occupied by the object. |
| [void OH_Drawing_TypographyHandlerPushTextStyle(OH_Drawing_TypographyCreate\* handler, OH_Drawing_TextStyle\* style)](#oh_drawing_typographyhandlerpushtextstyle) | Pushes a text style into the text style stack. Any text added afterward will use the style currently on top of the stack. |
| [void OH_Drawing_TypographyHandlerAddText(OH_Drawing_TypographyCreate\* handler, const char\* text)](#oh_drawing_typographyhandleraddtext) | Adds text. |
| [void OH_Drawing_TypographyHandlerPopTextStyle(OH_Drawing_TypographyCreate\* handler)](#oh_drawing_typographyhandlerpoptextstyle) | Pops the top text style out of the text style stack. |
| [OH_Drawing_Typography\* OH_Drawing_CreateTypography(OH_Drawing_TypographyCreate\* handler)](#oh_drawing_createtypography) | Creates an **OH_Drawing_Typography** object. Release this pointer by calling [OH_Drawing_DestroyTypography](capi-drawing-text-typography-h.md#oh_drawing_destroytypography) when this object is no longer needed. |
| [void OH_Drawing_DestroyTypography(OH_Drawing_Typography\* typography)](#oh_drawing_destroytypography) | Destroys an **OH_Drawing_Typography** object and reclaims the memory occupied by the object. |
| [void OH_Drawing_TypographyLayout(OH_Drawing_Typography\* typography, double maxWidth)](#oh_drawing_typographylayout) | Performs layout calculation on the typography object and wraps text based on the specified maximum width. After this API is called, the properties of the typography object can be correctly obtained. |
| [void OH_Drawing_TypographyPaint(OH_Drawing_Typography\* typography, OH_Drawing_Canvas\* canvas, double positionX, double positionY)](#oh_drawing_typographypaint) | Draws text from the upper left corner at a specified position. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and applied. |
| [void OH_Drawing_TypographyPaintOnPath(OH_Drawing_Typography\* typography, OH_Drawing_Canvas\* canvas, OH_Drawing_Path\* path, double hOffset, double vOffset)](#oh_drawing_typographypaintonpath) | Draws text along a specified path. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and takes effect. It is recommended to use [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines) to set the maximum number of lines to 1 to avoid overlapping issues caused by text width exceeding the typography width. |
| [OH_Drawing_RectSize OH_Drawing_TypographyLayoutWithConstraintsWithBuffer(OH_Drawing_Typography\* typography, OH_Drawing_RectSize constraintsRect, OH_Drawing_Array\*\* fitStrRangeArr, size_t\* fitStrRangeArrayLen)](#oh_drawing_typographylayoutwithconstraintswithbuffer) | Arranges the text in the constraint rectangle. |
| [OH_Drawing_Range\* OH_Drawing_GetRangeByArrayIndex(OH_Drawing_Array\* array, size_t index)](#oh_drawing_getrangebyarrayindex) | Obtains the pointer to the OH_Drawing_Range object based on the array index. |
| [OH_Drawing_ErrorCode OH_Drawing_ReleaseArrayBuffer(OH_Drawing_Array\* array)](#oh_drawing_releasearraybuffer) | Releases the memory occupied by the [OH_Drawing_Array](capi-drawing-oh-drawing-array.md) object. |
| [double OH_Drawing_TypographyGetMaxWidth(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetmaxwidth) | Obtains the typography width set by the user. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetHeight(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetheight) | Obtains the overall height of a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetLongestLine(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetlongestline) | Obtains the width of the longest line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. You are advised to round up the return value. If the text content is empty, **0.0** is returned. |
| [double OH_Drawing_TypographyGetLongestLineWithIndent(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetlongestlinewithindent) | Obtains the width of the longest line of a typography object, including its indentation. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. You are advised to round up the return value. If the text content is empty, **0.0** is returned. |
| [double OH_Drawing_TypographyGetMinIntrinsicWidth(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetminintrinsicwidth) | Obtains the minimum intrinsic width in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetMaxIntrinsicWidth(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetmaxintrinsicwidth) | Obtains the maximum intrinsic width in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetAlphabeticBaseline(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetalphabeticbaseline) | Obtains the alphabetic baseline position of the typography object. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetIdeographicBaseline(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetideographicbaseline) | Obtains the ideographic baseline position of the typography object. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [void OH_Drawing_TypographyHandlerAddPlaceholder(OH_Drawing_TypographyCreate\* handler, OH_Drawing_PlaceholderSpan\* span)](#oh_drawing_typographyhandleraddplaceholder) | Adds a placeholder. |
| [bool OH_Drawing_TypographyDidExceedMaxLines(OH_Drawing_Typography\* typography)](#oh_drawing_typographydidexceedmaxlines) | Checks whether the text in the typography object exceeds the line limit. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. It returns **false** if the line limit is not set using [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines). |
| [OH_Drawing_TextBox\* OH_Drawing_TypographyGetRectsForRange(OH_Drawing_Typography\* typography, size_t start, size_t end, OH_Drawing_RectHeightStyle heightStyle, OH_Drawing_RectWidthStyle widthStyle)](#oh_drawing_typographygetrectsforrange) | Obtains text boxes in a given range of a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_TypographyDestroyTextBox](capi-drawing-text-typography-h.md#oh_drawing_typographydestroytextbox) when this object is no longer needed. |
| [OH_Drawing_TextBox\* OH_Drawing_TypographyGetRectsForPlaceholders(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetrectsforplaceholders) | Obtains text boxes for placeholders in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_TypographyDestroyTextBox](capi-drawing-text-typography-h.md#oh_drawing_typographydestroytextbox) when this object is no longer needed. |
| [float OH_Drawing_GetLeftFromTextBox(OH_Drawing_TextBox\* textbox, int index)](#oh_drawing_getleftfromtextbox) | Obtains the left position of a text box. |
| [float OH_Drawing_GetRightFromTextBox(OH_Drawing_TextBox\* textbox, int index)](#oh_drawing_getrightfromtextbox) | Obtains the right position of a text box. |
| [float OH_Drawing_GetTopFromTextBox(OH_Drawing_TextBox\* textbox, int index)](#oh_drawing_gettopfromtextbox) | Obtains the top position of a text box. |
| [float OH_Drawing_GetBottomFromTextBox(OH_Drawing_TextBox\* textbox, int index)](#oh_drawing_getbottomfromtextbox) | Obtains the bottom position of a text box. |
| [int OH_Drawing_GetTextDirectionFromTextBox(OH_Drawing_TextBox\* textbox, int index)](#oh_drawing_gettextdirectionfromtextbox) | Obtains the text direction of a text box. |
| [size_t OH_Drawing_GetSizeOfTextBox(OH_Drawing_TextBox\* textBox)](#oh_drawing_getsizeoftextbox) | Obtains the number of text boxes. |
| [OH_Drawing_PositionAndAffinity\* OH_Drawing_TypographyGetGlyphPositionAtCoordinate(OH_Drawing_Typography\* typography, double dx, double dy)](#oh_drawing_typographygetglyphpositionatcoordinate) | Obtains the position and affinity of the glyph at the given coordinates.(Deprecated) |
| [OH_Drawing_PositionAndAffinity\* OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster(OH_Drawing_Typography\* typography, double dx, double dy)](#oh_drawing_typographygetglyphpositionatcoordinatewithcluster) | Obtains the index position and affinity of the character cluster to which the text at the coordinate belongs. A character cluster refers to a group of one or more characters. When the [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) is no longer needed, use [OH_Drawing_DestroyPositionAndAffinity](capi-drawing-text-typography-h.md#oh_drawing_destroypositionandaffinity) to release the pointer to the object. |
| [size_t OH_Drawing_GetPositionFromPositionAndAffinity(OH_Drawing_PositionAndAffinity\* positionAndAffinity)](#oh_drawing_getpositionfrompositionandaffinity) | Obtains the position attribute of an **OH_Drawing_PositionAndAffinity** object. |
| [int OH_Drawing_GetAffinityFromPositionAndAffinity(OH_Drawing_PositionAndAffinity\* positionAndAffinity)](#oh_drawing_getaffinityfrompositionandaffinity) | Obtains the affinity attribute of an **OH_Drawing_PositionAndAffinity** object. The affinity determines whether the font is close to the front text or rear text. |
| [OH_Drawing_Range\* OH_Drawing_TypographyGetWordBoundary(OH_Drawing_Typography\* typography, size_t offset)](#oh_drawing_typographygetwordboundary) | Obtains the word boundary in the typography object. When the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) is no longer needed, use [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) to release the pointer to the object. |
| [size_t OH_Drawing_GetStartFromRange(OH_Drawing_Range\* range)](#oh_drawing_getstartfromrange) | Obtains the start position of an **OH_Drawing_Range** object. |
| [size_t OH_Drawing_GetEndFromRange(OH_Drawing_Range\* range)](#oh_drawing_getendfromrange) | Obtains the end position of an **OH_Drawing_Range** object. |
| [size_t OH_Drawing_TypographyGetLineCount(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetlinecount) | Obtains the number of lines in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [void OH_Drawing_SetTextStyleDecorationStyle(OH_Drawing_TextStyle\* style, int decorationStyle)](#oh_drawing_settextstyledecorationstyle) | Sets the decoration style for a text style. |
| [void OH_Drawing_SetTextStyleDecorationThicknessScale(OH_Drawing_TextStyle\* style, double decorationThicknessScale)](#oh_drawing_settextstyledecorationthicknessscale) | Sets the thickness scale factor for the decoration style of a text style. |
| [void OH_Drawing_SetTextStyleLetterSpacing(OH_Drawing_TextStyle\* style, double letterSpacing)](#oh_drawing_settextstyleletterspacing) | Sets the letter spacing for a text style. |
| [void OH_Drawing_SetTextStyleWordSpacing(OH_Drawing_TextStyle\* style, double wordSpacing)](#oh_drawing_settextstylewordspacing) | Sets the word spacing for a text style. |
| [void OH_Drawing_SetTextStyleHalfLeading(OH_Drawing_TextStyle\* style, bool halfLeading)](#oh_drawing_settextstylehalfleading) | Sets whether to enable half leading for a text style. |
| [void OH_Drawing_SetTextStyleEllipsis(OH_Drawing_TextStyle\* style, const char\* ellipsis)](#oh_drawing_settextstyleellipsis) | Sets the ellipsis content for a text style.(Deprecated) |
| [void OH_Drawing_SetTextStyleEllipsisModal(OH_Drawing_TextStyle\* style, int ellipsisModal)](#oh_drawing_settextstyleellipsismodal) | Sets the ellipsis style for a text style.(Deprecated) |
| [void OH_Drawing_SetTypographyTextBreakStrategy(OH_Drawing_TypographyStyle\* style, int breakStrategy)](#oh_drawing_settypographytextbreakstrategy) | Sets the text break strategy. |
| [void OH_Drawing_SetTypographyTextWordBreakType(OH_Drawing_TypographyStyle\* style, int wordBreakType)](#oh_drawing_settypographytextwordbreaktype) | Sets the word break type. |
| [void OH_Drawing_SetTypographyTextEllipsisModal(OH_Drawing_TypographyStyle\* style, int ellipsisModal)](#oh_drawing_settypographytextellipsismodal) | Sets the ellipsis style for a text style. |
| [double OH_Drawing_TypographyGetLineHeight(OH_Drawing_Typography\* typography, int lineNumber)](#oh_drawing_typographygetlineheight) | Obtains the line height in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [double OH_Drawing_TypographyGetLineWidth(OH_Drawing_Typography\* typography, int lineNumber)](#oh_drawing_typographygetlinewidth) | Obtains the line width of a specified line. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [OH_Drawing_Range\* OH_Drawing_TypographyGetLineTextRange(OH_Drawing_Typography\* typography, int lineNumber, bool includeSpaces)](#oh_drawing_typographygetlinetextrange) | Obtains the line bounds in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. This function can only be used to obtain the bounds of existing lines. That is, the line index must start from 0, and the maximum index is [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) – 1. |
| [OH_Drawing_FontDescriptor\* OH_Drawing_CreateFontDescriptor(void)](#oh_drawing_createfontdescriptor) | Constructs a font descriptor object for describing detailed information about a system font. When the [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md) is no longer needed, use [OH_Drawing_DestroyFontDescriptor](capi-drawing-text-typography-h.md#oh_drawing_destroyfontdescriptor) to release the pointer to the object. |
| [void OH_Drawing_DestroyFontDescriptor(OH_Drawing_FontDescriptor\* descriptor)](#oh_drawing_destroyfontdescriptor) | Destroys an **OH_Drawing_FontDescriptor** object and reclaims the memory occupied by the object. |
| [OH_Drawing_FontParser\* OH_Drawing_CreateFontParser(void)](#oh_drawing_createfontparser) | Constructs a font parser object for parsing system fonts. When the [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) is no longer needed, use [OH_Drawing_DestroyFontParser](capi-drawing-text-typography-h.md#oh_drawing_destroyfontparser) to release the pointer to the object. |
| [void OH_Drawing_DestroyFontParser(OH_Drawing_FontParser\* parser)](#oh_drawing_destroyfontparser) | Destroys an **OH_Drawing_FontParser** object and reclaims the memory occupied by the object. |
| [char\*\* OH_Drawing_FontParserGetSystemFontList(OH_Drawing_FontParser\* fontParser, size_t\* num)](#oh_drawing_fontparsergetsystemfontlist) | Obtains the list of system font names. When the list is no longer needed, use [OH_Drawing_DestroySystemFontList](capi-drawing-text-typography-h.md#oh_drawing_destroysystemfontlist) to release the memory. This API is supported only on phones and PC/2-in-1 devices. |
| [void OH_Drawing_DestroySystemFontList(char\*\* fontList, size_t num)](#oh_drawing_destroysystemfontlist) | Reclaims the memory occupied by the system font list. |
| [OH_Drawing_FontDescriptor\* OH_Drawing_FontParserGetFontByName(OH_Drawing_FontParser\* fontParser, const char\* name)](#oh_drawing_fontparsergetfontbyname) | Obtains the information about a system font based on the given system font name. This API is supported only on phones and PC/2-in-1 devices. |
| [OH_Drawing_LineMetrics\* OH_Drawing_TypographyGetLineMetrics(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetlinemetrics) | Obtains the line metrics in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_DestroyLineMetrics](capi-drawing-text-typography-h.md#oh_drawing_destroylinemetrics) when this object is no longer needed. |
| [size_t OH_Drawing_LineMetricsGetSize(OH_Drawing_LineMetrics\* lineMetrics)](#oh_drawing_linemetricsgetsize) | Obtains the number of lines. |
| [void OH_Drawing_DestroyLineMetrics(OH_Drawing_LineMetrics\* lineMetrics)](#oh_drawing_destroylinemetrics) | Destroys an **OH_Drawing_LineMetrics** object and reclaims the memory occupied by the object. |
| [bool OH_Drawing_TypographyGetLineMetricsAt(OH_Drawing_Typography\* typography, int lineNumber, OH_Drawing_LineMetrics\* lineMetric)](#oh_drawing_typographygetlinemetricsat) | Obtains the position information of a specified line in the typography object. For details, see the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) struct. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [void OH_Drawing_SetTypographyTextEllipsis(OH_Drawing_TypographyStyle\* style, const char\* ellipsis)](#oh_drawing_settypographytextellipsis) | Sets the ellipsis text for a typography style. |
| [void OH_Drawing_SetTypographyTextLocale(OH_Drawing_TypographyStyle\* style, const char\* locale)](#oh_drawing_settypographytextlocale) | Sets the locale for a typography style. |
| [void OH_Drawing_SetTypographyTextSplitRatio(OH_Drawing_TypographyStyle\* style, float textSplitRatio)](#oh_drawing_settypographytextsplitratio) | Sets the text division ratio, which is used to determine the cursor position within a glyph when tapping to locate a character. |
| [OH_Drawing_TextStyle\* OH_Drawing_TypographyGetTextStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygettextstyle) | Obtains the default text style of a typography style. |
| [int OH_Drawing_TypographyGetEffectiveAlignment(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygeteffectivealignment) | Obtains the text alignment mode.(Deprecated) |
| [bool OH_Drawing_TypographyIsLineUnlimited(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographyislineunlimited) | Checks whether the maximum number of lines is limited for text. |
| [bool OH_Drawing_TypographyIsEllipsized(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographyisellipsized) | Checks whether an ellipsis is configured for a typography style. |
| [void OH_Drawing_SetTypographyTextStyle(OH_Drawing_TypographyStyle\* handler, OH_Drawing_TextStyle\* style)](#oh_drawing_settypographytextstyle) | Sets a text style. |
| [bool OH_Drawing_TextStyleGetFontMetrics(OH_Drawing_Typography\* typography, OH_Drawing_TextStyle\* style, OH_Drawing_Font_Metrics\* fontmetrics)](#oh_drawing_textstylegetfontmetrics) | Obtains the font metrics of a text style. |
| [bool OH_Drawing_TypographyGetLineInfo(OH_Drawing_Typography\* typography, int lineNumber, bool oneLine, bool includeWhitespace, OH_Drawing_LineMetrics\* drawingLineMetrics)](#oh_drawing_typographygetlineinfo) | Obtains the metrics of a given line or the metrics of the first character in a given line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. |
| [void OH_Drawing_SetTypographyTextFontWeight(OH_Drawing_TypographyStyle\* style, int weight)](#oh_drawing_settypographytextfontweight) | Sets the default font weight of the typography style. Before <!--RP1-->OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!--RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non- variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo- bold effect may be triggered when the weight value is set to semi-bold or greater. |
| [void OH_Drawing_SetTypographyTextFontStyle(OH_Drawing_TypographyStyle\* style, int fontStyle)](#oh_drawing_settypographytextfontstyle) | Sets the default font style for a typography style. |
| [void OH_Drawing_SetTypographyTextFontFamily(OH_Drawing_TypographyStyle\* style, const char\* fontFamily)](#oh_drawing_settypographytextfontfamily) | Sets the font family name for text. |
| [void OH_Drawing_SetTypographyTextFontSize(OH_Drawing_TypographyStyle\* style, double fontSize)](#oh_drawing_settypographytextfontsize) | Sets the font size for text. |
| [void OH_Drawing_SetTypographyTextFontHeight(OH_Drawing_TypographyStyle\* style, double fontHeight)](#oh_drawing_settypographytextfontheight) | Sets the font height for text typography as a multiple of the current font size. |
| [void OH_Drawing_SetTypographyTextHalfLeading(OH_Drawing_TypographyStyle\* style, bool halfLeading)](#oh_drawing_settypographytexthalfleading) | Sets whether to enable half leading for text. |
| [void OH_Drawing_SetTypographyTextUseLineStyle(OH_Drawing_TypographyStyle\* style, bool useLineStyle)](#oh_drawing_settypographytextuselinestyle) | Sets whether to enable the text line style. |
| [void OH_Drawing_SetTypographyTextLineStyleFontWeight(OH_Drawing_TypographyStyle\* style, int weight)](#oh_drawing_settypographytextlinestylefontweight) | Sets the font weight of the text style in the strut style of the typography style. Before <!--RP1--> OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!-- RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non-variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo-bold effect may be triggered when the weight value is set to semi-bold or greater. |
| [void OH_Drawing_SetTypographyTextLineStyleFontStyle(OH_Drawing_TypographyStyle\* style, int fontStyle)](#oh_drawing_settypographytextlinestylefontstyle) | Sets the font style of the strut style in a typography style. |
| [void OH_Drawing_SetTypographyTextLineStyleFontFamilies(OH_Drawing_TypographyStyle\* style, int fontFamiliesNumber, const char\* fontFamilies[])](#oh_drawing_settypographytextlinestylefontfamilies) | Sets the font family of the line style for text typography. |
| [void OH_Drawing_SetTypographyTextLineStyleFontSize(OH_Drawing_TypographyStyle\* style, double lineStyleFontSize)](#oh_drawing_settypographytextlinestylefontsize) | Sets the font size for a text line style. |
| [void OH_Drawing_SetTypographyTextLineStyleFontHeight(OH_Drawing_TypographyStyle\* style, double lineStyleFontHeight)](#oh_drawing_settypographytextlinestylefontheight) | Sets the font height of the line style for text typography as a multiple of the current font size. |
| [void OH_Drawing_SetTypographyTextLineStyleHalfLeading(OH_Drawing_TypographyStyle\* style, bool lineStyleHalfLeading)](#oh_drawing_settypographytextlinestylehalfleading) | Sets whether to enable half leading for a text line style. |
| [void OH_Drawing_SetTypographyTextLineStyleSpacingScale(OH_Drawing_TypographyStyle\* style, double spacingScale)](#oh_drawing_settypographytextlinestylespacingscale) | Sets the spacing scale factor for a text line style. |
| [void OH_Drawing_SetTypographyTextLineStyleOnly(OH_Drawing_TypographyStyle\* style, bool lineStyleOnly)](#oh_drawing_settypographytextlinestyleonly) | Sets whether to enable the text line style only. |
| [OH_Drawing_TextShadow\* OH_Drawing_CreateTextShadow(void)](#oh_drawing_createtextshadow) | Creates a pointer to a text shadow object. When the [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) is no longer needed, use [OH_Drawing_DestroyTextShadow](capi-drawing-text-typography-h.md#oh_drawing_destroytextshadow) to release the pointer to the object. |
| [void OH_Drawing_DestroyTextShadow(OH_Drawing_TextShadow\* shadow)](#oh_drawing_destroytextshadow) | Releases the memory occupied by the text shadow object. |
| [OH_Drawing_TextShadow\* OH_Drawing_TextStyleGetShadows(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetshadows) | Obtains the text shadow container. When the [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) is no longer needed, use [OH_Drawing_DestroyTextShadows](capi-drawing-text-typography-h.md#oh_drawing_destroytextshadows) to release the pointer to the object. |
| [int OH_Drawing_TextStyleGetShadowCount(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetshadowcount) | Obtains the size of the text shadow container. |
| [void OH_Drawing_TextStyleAddShadow(OH_Drawing_TextStyle\* style, const OH_Drawing_TextShadow\* shadow)](#oh_drawing_textstyleaddshadow) | Adds a text shadow element to the text shadow container. |
| [void OH_Drawing_TextStyleClearShadows(OH_Drawing_TextStyle\* style)](#oh_drawing_textstyleclearshadows) | Clears all elements in the text shadow container. |
| [OH_Drawing_TextShadow\* OH_Drawing_TextStyleGetShadowWithIndex(OH_Drawing_TextStyle\* style, int index)](#oh_drawing_textstylegetshadowwithindex) | Obtains the element at the specified index in the text shadow container. |
| [void OH_Drawing_TypographySetIndents(OH_Drawing_Typography\* typography, int indentsNumber, const float indents[])](#oh_drawing_typographysetindents) | Sets indents for typography. If this function is not called, texts will have no indentation applied. |
| [float OH_Drawing_TypographyGetIndentsWithIndex(OH_Drawing_Typography\* typography, int index)](#oh_drawing_typographygetindentswithindex) | Obtains indents with a given index in a typography object. The line index starts from 0. |
| [void OH_Drawing_DestroyTextShadows(OH_Drawing_TextShadow\* shadow)](#oh_drawing_destroytextshadows) | Releases the memory occupied by the vector composed of **OH_Drawing_TextShadow** objects. |
| [void OH_Drawing_TypographyTextSetHeightBehavior(OH_Drawing_TypographyStyle\* style, OH_Drawing_TextHeightBehavior heightMode)](#oh_drawing_typographytextsetheightbehavior) | Sets a text height modifier pattern. |
| [OH_Drawing_TextHeightBehavior OH_Drawing_TypographyTextGetHeightBehavior(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextgetheightbehavior) | Obtains the text height modifier pattern. |
| [void OH_Drawing_TextStyleSetBackgroundRect(OH_Drawing_TextStyle\* style, const OH_Drawing_RectStyle_Info\* rectStyleInfo, int styleId)](#oh_drawing_textstylesetbackgroundrect) | Sets a background rectangle and style ID for a text style. The style ID is valid only when the background box is a rounded rectangle. |
| [void OH_Drawing_TypographyHandlerAddSymbol(OH_Drawing_TypographyCreate\* handler, uint32_t symbol)](#oh_drawing_typographyhandleraddsymbol) | Adds the symbol to use in the typography creation process. |
| [void OH_Drawing_TextStyleAddFontFeature(OH_Drawing_TextStyle\* style, const char\* tag, int value)](#oh_drawing_textstyleaddfontfeature) | Adds a font feature for a text style. |
| [void OH_Drawing_TextStyleAddFontVariation(OH_Drawing_TextStyle\* style, const char\* axis, const float value)](#oh_drawing_textstyleaddfontvariation) | Adds a font variation. This function takes effect only when the corresponding font file (.ttf file) supports variable adjustment. Otherwise, calling this function does not take effect. |
| [void OH_Drawing_TextStyleAddFontVariationWithNormalization(OH_Drawing_TextStyle\* style, const char\* axis, const float normalizedValue)](#oh_drawing_textstyleaddfontvariationwithnormalization) | Adds the normalized variable font attributes. This function takes effect only when the corresponding font file (.ttf file) supports variable adjustment. |
| [OH_Drawing_FontFeature\* OH_Drawing_TextStyleGetFontFeatures(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontfeatures) | Obtains all the contents in a font feature map container of a text style. |
| [void OH_Drawing_TextStyleDestroyFontFeatures(OH_Drawing_FontFeature\* fontFeature, size_t fontFeatureSize)](#oh_drawing_textstyledestroyfontfeatures) | Reclaims the memory occupied by the struct array that holds all the font features. |
| [size_t OH_Drawing_TextStyleGetFontFeatureSize(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontfeaturesize) | Obtains the size of a font feature map container in a text style. |
| [void OH_Drawing_TextStyleClearFontFeature(OH_Drawing_TextStyle\* style)](#oh_drawing_textstyleclearfontfeature) | Clears all the contents in a font feature map container of a text style. |
| [void OH_Drawing_TextStyleSetBaselineShift(OH_Drawing_TextStyle\* style, double lineShift)](#oh_drawing_textstylesetbaselineshift) | Sets a baseline drift for a text style. |
| [double OH_Drawing_TextStyleGetBaselineShift(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetbaselineshift) | Obtains the baseline drift of a text style. |
| [uint32_t OH_Drawing_TextStyleGetColor(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetcolor) | Obtains the color of a text style. |
| [OH_Drawing_TextDecorationStyle OH_Drawing_TextStyleGetDecorationStyle(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetdecorationstyle) | Obtains the decoration style of a text style. |
| [OH_Drawing_FontWeight OH_Drawing_TextStyleGetFontWeight(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontweight) | Obtains the font weight of a text style. |
| [OH_Drawing_FontStyle OH_Drawing_TextStyleGetFontStyle(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontstyle) | Obtains the font style of a text style. |
| [OH_Drawing_TextBaseline OH_Drawing_TextStyleGetBaseline(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetbaseline) | Obtains the baseline of a text style. |
| [char\*\* OH_Drawing_TextStyleGetFontFamilies(OH_Drawing_TextStyle\* style, size_t\* num)](#oh_drawing_textstylegetfontfamilies) | Obtains the font family name list. |
| [void OH_Drawing_TextStyleDestroyFontFamilies(char\*\* fontFamilies, size_t num)](#oh_drawing_textstyledestroyfontfamilies) | Reclaims the memory occupied by the font families, where **num** specifies the number of font families. |
| [double OH_Drawing_TextStyleGetFontSize(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontsize) | Obtains the font size of a text style. |
| [double OH_Drawing_TextStyleGetLetterSpacing(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetletterspacing) | Obtains the letter spacing of a text style. |
| [double OH_Drawing_TextStyleGetWordSpacing(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetwordspacing) | Obtains the word spacing of a text style. |
| [double OH_Drawing_TextStyleGetFontHeight(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetfontheight) | Obtains the font height of a text style. |
| [bool OH_Drawing_TextStyleGetHalfLeading(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegethalfleading) | Checks whether half leading is enabled for a text style. |
| [void OH_Drawing_SetTypographyVerticalAlignment(OH_Drawing_TypographyStyle\* style, OH_Drawing_TextVerticalAlignment align)](#oh_drawing_settypographyverticalalignment) | Vertical alignment mode of the text. |
| [const char\* OH_Drawing_TextStyleGetLocale(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylegetlocale) | Obtains the locale of a text style. |
| [void OH_Drawing_SetTextStyleBadgeType(OH_Drawing_TextStyle\* style, OH_Drawing_TextBadgeType textBadgeType)](#oh_drawing_settextstylebadgetype) | Sets whether to enable superscript or subscript for text typography. If this API is not called, superscript and subscript are disabled by default. |
| [void OH_Drawing_SetTextStyleFontStyleStruct(OH_Drawing_TextStyle\* drawingTextStyle, OH_Drawing_FontStyleStruct fontStyle)](#oh_drawing_settextstylefontstylestruct) | Sets the font style, including the font weight, width, and slant, for a text style. |
| [OH_Drawing_FontStyleStruct OH_Drawing_TextStyleGetFontStyleStruct(OH_Drawing_TextStyle\* drawingTextStyle)](#oh_drawing_textstylegetfontstylestruct) | Obtains the font style, including the font weight, width, and slant, of a text style. |
| [void OH_Drawing_SetTypographyStyleFontStyleStruct(OH_Drawing_TypographyStyle\* drawingStyle, OH_Drawing_FontStyleStruct fontStyle)](#oh_drawing_settypographystylefontstylestruct) | Sets the font style, including the font weight, width, and slant, for the default text style of a typography style. |
| [OH_Drawing_FontStyleStruct OH_Drawing_TypographyStyleGetFontStyleStruct(OH_Drawing_TypographyStyle\* drawingStyle)](#oh_drawing_typographystylegetfontstylestruct) | Obtains the font style, including the font weight, width, and slant, of the default text style of a typography style. |
| [bool OH_Drawing_TextStyleIsEqual(const OH_Drawing_TextStyle\* style, const OH_Drawing_TextStyle\* comparedStyle)](#oh_drawing_textstyleisequal) | Checks whether two text styles are equal. The word width property is not involved in the comparison. |
| [bool OH_Drawing_TextStyleIsEqualByFont(const OH_Drawing_TextStyle\* style, const OH_Drawing_TextStyle\* comparedStyle)](#oh_drawing_textstyleisequalbyfont) | Checks whether the font style properties of two text styles are equal. |
| [bool OH_Drawing_TextStyleIsAttributeMatched(const OH_Drawing_TextStyle\* style, const OH_Drawing_TextStyle\* comparedStyle, OH_Drawing_TextStyleType textStyleType)](#oh_drawing_textstyleisattributematched) | Checks whether two text styles have the same font style type. |
| [void OH_Drawing_TextStyleSetPlaceholder(OH_Drawing_TextStyle\* style)](#oh_drawing_textstylesetplaceholder) | Adds a placeholder. |
| [bool OH_Drawing_TextStyleIsPlaceholder(OH_Drawing_TextStyle\* style)](#oh_drawing_textstyleisplaceholder) | Checks whether a placeholder is set for a text style. |
| [OH_Drawing_TextAlign OH_Drawing_TypographyStyleGetEffectiveAlignment(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographystylegeteffectivealignment) | Obtains the text alignment mode. |
| [bool OH_Drawing_TypographyStyleIsHintEnabled(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographystyleishintenabled) | Checks whether font hinting is enabled for a typography style. Font hinting is used to improve the readability and appearance of small-sized text when rendering it. |
| [OH_Drawing_FontConfigInfo\* OH_Drawing_GetSystemFontConfigInfo(OH_Drawing_FontConfigInfoErrorCode\* errorCode)](#oh_drawing_getsystemfontconfiginfo) | Obtains the system font configuration. |
| [void OH_Drawing_DestroySystemFontConfigInfo(OH_Drawing_FontConfigInfo\* drawFontCfgInfo)](#oh_drawing_destroysystemfontconfiginfo) | Reclaims the memory occupied by the system font configuration. |
| [void OH_Drawing_SetTypographyStyleTextStrutStyle(OH_Drawing_TypographyStyle\* style, OH_Drawing_StrutStyle\* strutstyle)](#oh_drawing_settypographystyletextstrutstyle) | Sets the strut style for a typography style. |
| [void OH_Drawing_TypographyStyleDestroyStrutStyle(OH_Drawing_StrutStyle\* strutstyle)](#oh_drawing_typographystyledestroystrutstyle) | Reclaims the memory occupied by a strut style. |
| [OH_Drawing_StrutStyle\* OH_Drawing_TypographyStyleGetStrutStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographystylegetstrutstyle) | Obtains the strut style of a typography style. |
| [bool OH_Drawing_TypographyStyleStrutStyleEquals(OH_Drawing_StrutStyle\* from, OH_Drawing_StrutStyle\* to)](#oh_drawing_typographystylestrutstyleequals) | Checks whether two strut styles are equal. |
| [void OH_Drawing_TypographyStyleSetHintsEnabled(OH_Drawing_TypographyStyle\* style, bool hintsEnabled)](#oh_drawing_typographystylesethintsenabled) | Sets whether to enable font hinting for a typography style. Font hinting is used to improve the readability and appearance of small-sized text when rendering it. |
| [OH_Drawing_Font_Metrics\* OH_Drawing_TypographyGetLineFontMetrics(OH_Drawing_Typography\* typography, size_t lineNumber, size_t\* fontMetricsSize)](#oh_drawing_typographygetlinefontmetrics) | Obtains all font metrics from a given line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Otherwise, a null pointer is returned. Release this pointer by calling [OH_Drawing_TypographyDestroyLineFontMetrics](capi-drawing-text-typography-h.md#oh_drawing_typographydestroylinefontmetrics) when this object is no longer needed. |
| [void OH_Drawing_TypographyDestroyLineFontMetrics(OH_Drawing_Font_Metrics\* lineFontMetric)](#oh_drawing_typographydestroylinefontmetrics) | Reclaims the memory occupied by the struct array that holds all the font metrics of a given line. |
| [void OH_Drawing_TypographyMarkDirty(OH_Drawing_Typography\* typography)](#oh_drawing_typographymarkdirty) | Marks a typography object as dirty data. This function is used to initialize the typography state. |
| [int32_t OH_Drawing_TypographyGetUnresolvedGlyphsCount(OH_Drawing_Typography\* typography)](#oh_drawing_typographygetunresolvedglyphscount) | Obtains the number of unresolved glyphs in a typography object. This function can be called only after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and applied. |
| [void OH_Drawing_TypographyUpdateFontSize(OH_Drawing_Typography\* typography, size_t from, size_t to, float fontSize)](#oh_drawing_typographyupdatefontsize) | Updates the font size in a typography object. |
| [void OH_Drawing_TypographyUpdateFontColor(OH_Drawing_Typography\* typography, uint32_t color)](#oh_drawing_typographyupdatefontcolor) | Updates the font color in a typography object. This API call also updates the decoration color if it hasn't been set yet. The updated font color takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text. |
| [void OH_Drawing_TypographyUpdateDecoration(OH_Drawing_Typography\* typography, OH_Drawing_TextDecoration decoration)](#oh_drawing_typographyupdatedecoration) | Updates the decoration type of a typography object. The updated decoration type takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text. |
| [void OH_Drawing_TypographyUpdateDecorationThicknessScale(OH_Drawing_Typography\* typography, double decorationThicknessScale)](#oh_drawing_typographyupdatedecorationthicknessscale) | Updates the decoration thickness scale of a typography object. The updated decoration thickness scale takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text. |
| [void OH_Drawing_TypographyUpdateDecorationStyle(OH_Drawing_Typography\* typography, OH_Drawing_TextDecorationStyle decorationStyle)](#oh_drawing_typographyupdatedecorationstyle) | Updates the decoration style of a typography object. The updated decoration style takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text. |
| [void OH_Drawing_TypographyUpdateDecorationColor(OH_Drawing_Typography\* typography, uint32_t color)](#oh_drawing_typographyupdatedecorationcolor) | Updates the decoration color of a typography object. <br> The updated decoration color takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text. |
| [bool OH_Drawing_TypographyTextGetLineStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextgetlinestyle) | Checks whether the text line style is enabled for a typography style. |
| [OH_Drawing_FontWeight OH_Drawing_TypographyTextlineStyleGetFontWeight(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetfontweight) | Obtains the font weight of a text line style. |
| [OH_Drawing_FontStyle OH_Drawing_TypographyTextlineStyleGetFontStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetfontstyle) | Obtains the font style of the strut style in a typography style. |
| [char\*\* OH_Drawing_TypographyTextlineStyleGetFontFamilies(OH_Drawing_TypographyStyle\* style, size_t\* num)](#oh_drawing_typographytextlinestylegetfontfamilies) | Obtains the font families of a text line style. |
| [void OH_Drawing_TypographyTextlineStyleDestroyFontFamilies(char\*\* fontFamilies, size_t fontFamiliesNum)](#oh_drawing_typographytextlinestyledestroyfontfamilies) | Releases the memory occupied by the font family name list. |
| [double OH_Drawing_TypographyTextlineStyleGetFontSize(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetfontsize) | Obtains the font size of a text line style. |
| [double OH_Drawing_TypographyTextlineStyleGetHeightScale(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetheightscale) | Obtains the height scale factor of a text line style. |
| [bool OH_Drawing_TypographyTextlineStyleGetHeightOnly(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetheightonly) | Checks whether only the font height is used for a text line style. |
| [bool OH_Drawing_TypographyTextlineStyleGetHalfLeading(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegethalfleading) | Checks whether half leading is enabled for a text line style. |
| [double OH_Drawing_TypographyTextlineStyleGetSpacingScale(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinestylegetspacingscale) | Obtains the spacing scale factor of a text line style. |
| [bool OH_Drawing_TypographyTextlineGetStyleOnly(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographytextlinegetstyleonly) | Checks whether only the text line style is enabled for a typography style. |
| [OH_Drawing_TextAlign OH_Drawing_TypographyGetTextAlign(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygettextalign) | Obtains the text alignment mode. |
| [OH_Drawing_TextDirection OH_Drawing_TypographyGetTextDirection(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygettextdirection) | Obtains the text direction of a typography style. |
| [size_t OH_Drawing_TypographyGetTextMaxLines(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygettextmaxlines) | Obtains the maximum number of lines. |
| [char\* OH_Drawing_TypographyGetTextEllipsis(OH_Drawing_TypographyStyle\* style)](#oh_drawing_typographygettextellipsis) | Obtains the text ellipsis content of a typography style. |
| [void OH_Drawing_TypographyDestroyEllipsis(char\* ellipsis)](#oh_drawing_typographydestroyellipsis) | Releases the memory occupied by the ellipsis text. |
| [bool OH_Drawing_TypographyStyleEquals(OH_Drawing_TypographyStyle\* from, OH_Drawing_TypographyStyle\* to)](#oh_drawing_typographystyleequals) | Checks whether two typography styles are the same. The text height modifier mode [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) is not involved in the comparison. |
| [void OH_Drawing_TypographyDestroyTextBox(OH_Drawing_TextBox\* textBox)](#oh_drawing_typographydestroytextbox) | Releases the memory occupied by a text box. |
| [void OH_Drawing_SetTextShadow(OH_Drawing_TextShadow\* shadow, uint32_t color, OH_Drawing_Point\* offset, double blurRadius)](#oh_drawing_settextshadow) | Sets the parameters of the text shadow object. |
| [OH_Drawing_TextTab\* OH_Drawing_CreateTextTab(OH_Drawing_TextAlign alignment, float location)](#oh_drawing_createtexttab) | Creates a text tab object. |
| [void OH_Drawing_DestroyTextTab(OH_Drawing_TextTab\* tab)](#oh_drawing_destroytexttab) | Releases the memory occupied by a text tab object. |
| [OH_Drawing_TextAlign OH_Drawing_GetTextTabAlignment(OH_Drawing_TextTab\* tab)](#oh_drawing_gettexttabalignment) | Obtains the alignment mode of a text tab. |
| [float OH_Drawing_GetTextTabLocation(OH_Drawing_TextTab\* tab)](#oh_drawing_gettexttablocation) | Obtains the location of a text tab. |
| [void OH_Drawing_SetTypographyTextTab(OH_Drawing_TypographyStyle\* style, OH_Drawing_TextTab\* tab)](#oh_drawing_settypographytexttab) | Sets the alignment mode and location of a text tab. When the text alignment mode or ellipsis style is set, the tab does not take effect. When the tab location is less than 1.0, the tab is replaced with a space. |
| [size_t OH_Drawing_GetDrawingArraySize(OH_Drawing_Array\* drawingArray)](#oh_drawing_getdrawingarraysize) | Obtains the number of objects in the input object array [OH_Drawing_Array](capi-drawing-oh-drawing-array.md). |
| [void OH_Drawing_SetTypographyTextTrailingSpaceOptimized(OH_Drawing_TypographyStyle\* style, bool trailingSpaceOptimized)](#oh_drawing_settypographytexttrailingspaceoptimized) | Sets whether to include the trailing spaces in alignment calculations during text typography. |
| [void OH_Drawing_TypographyHandlerAddEncodedText(OH_Drawing_TypographyCreate\* handler, const void\* text, size_t byteLength, OH_Drawing_TextEncoding textEncodingType)](#oh_drawing_typographyhandleraddencodedtext) | Adds text encoded in a specified format. |
| [void OH_Drawing_SetTypographyTextAutoSpace(OH_Drawing_TypographyStyle\* style, bool enableAutoSpace)](#oh_drawing_settypographytextautospace) | Sets whether to enable auto spacing for text typography. <br>Auto spacing is disabled by default. Once enabled, the spacing between CJK (Chinese, Japanese, and Korean characters) and Western characters (Latin, Cyrillic, and Greek letters), CJK and digits, CJK and copyright symbols, copyright symbols and digits, and copyright symbols and Western characters is automatically adjusted. |
| [OH_Drawing_TypographyStyle\* OH_Drawing_CopyTypographyStyle(OH_Drawing_TypographyStyle\* style)](#oh_drawing_copytypographystyle) | Creates a copy of an existing paragraph style object. |
| [OH_Drawing_TextStyle\* OH_Drawing_CopyTextStyle(OH_Drawing_TextStyle\* style)](#oh_drawing_copytextstyle) | Creates a copy of an existing text style object. |
| [OH_Drawing_TextShadow\* OH_Drawing_CopyTextShadow(OH_Drawing_TextShadow\* shadow)](#oh_drawing_copytextshadow) | Creates a copy of an existing text shadow object. |
| [void OH_Drawing_DestroyPositionAndAffinity(OH_Drawing_PositionAndAffinity\* positionAndAffinity)](#oh_drawing_destroypositionandaffinity) | Destroys an [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) object and reclaims the memory occupied by the object. |
| [OH_Drawing_Range\* OH_Drawing_TypographyGetCharacterRangeForGlyphRangeWithBuffer(OH_Drawing_Typography\* typography, size_t glyphRangeStart, size_t glyphRangeEnd, OH_Drawing_Range\*\* actualGlyphRange, OH_Drawing_TextEncoding textEncodingType)](#oh_drawing_typographygetcharacterrangeforglyphrangewithbuffer) | Obtains the character range corresponding to the specified glyph range. |
| [OH_Drawing_PositionAndAffinity\* OH_Drawing_TypographyGetCharacterPositionAtCoordinateWithBuffer(OH_Drawing_Typography\* typography, double dx, double dy, OH_Drawing_TextEncoding textEncodingType)](#oh_drawing_typographygetcharacterpositionatcoordinatewithbuffer) | Obtains the character position information closest to the specified coordinates. |
| [OH_Drawing_Range\* OH_Drawing_TypographyGetGlyphRangeForCharacterRangeWithBuffer(OH_Drawing_Typography\* typography, size_t characterRangeStart, size_t characterRangeEnd, OH_Drawing_Range\*\* actualCharacterRange, OH_Drawing_TextEncoding textEncodingType)](#oh_drawing_typographygetglyphrangeforcharacterrangewithbuffer) | Obtains the glyph range corresponding to the specified character range. |
| [void OH_Drawing_ReleaseRangeBuffer(OH_Drawing_Range\* range)](#oh_drawing_releaserangebuffer) | Releases the memory occupied by the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object. |

## Enum type description

### OH_Drawing_TextDirection

```c
enum OH_Drawing_TextDirection
```

**Description**

Enumerates the text directions.

<!--Device-enum OH_Drawing_TextDirection--><!--Device-enum OH_Drawing_TextDirection-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| TEXT_DIRECTION_RTL | Right to left (RTL).<br><!--Device-TEXT_DIRECTION_RTL--><!--Device-TEXT_DIRECTION_RTL-End--> |
| TEXT_DIRECTION_LTR | Left to right (LTR).<br><!--Device-TEXT_DIRECTION_LTR--><!--Device-TEXT_DIRECTION_LTR-End--> |

### OH_Drawing_TextAlign

```c
enum OH_Drawing_TextAlign
```

**Description**

Enumerates the text alignment modes.

<!--Device-enum OH_Drawing_TextAlign--><!--Device-enum OH_Drawing_TextAlign-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| TEXT_ALIGN_LEFT | Left-aligned.<br><!--Device-TEXT_ALIGN_LEFT--><!--Device-TEXT_ALIGN_LEFT-End--> |
| TEXT_ALIGN_RIGHT | Right-aligned.<br><!--Device-TEXT_ALIGN_RIGHT--><!--Device-TEXT_ALIGN_RIGHT-End--> |
| TEXT_ALIGN_CENTER | Center-aligned.<br><!--Device-TEXT_ALIGN_CENTER--><!--Device-TEXT_ALIGN_CENTER-End--> |
| TEXT_ALIGN_JUSTIFY | Justified, which means that each line (except the last line) is stretched so that every line has equal width, and the left and right margins are straight.<br><!--Device-TEXT_ALIGN_JUSTIFY--><!--Device-TEXT_ALIGN_JUSTIFY-End--> |
| TEXT_ALIGN_START | When **OH_Drawing_TextDirection** is set to **TEXT_DIRECTION_LTR**, **TEXT_ALIGN_START** and **TEXT_ALIGN_LEFT** are the same.<br>Similarly, when **OH_Drawing_TextDirection** is set to **TEXT_DIRECTION_RTL**, ** TEXT_ALIGN_START** and **TEXT_ALIGN_RIGHT** are the same.<br><!--Device-TEXT_ALIGN_START--><!--Device-TEXT_ALIGN_START-End--> |
| TEXT_ALIGN_END | When **OH_Drawing_TextDirection** is set to **TEXT_DIRECTION_LTR**, **TEXT_ALIGN_END** and **TEXT_ALIGN_RIGHT** are the same.<br>Similarly, when **OH_Drawing_TextDirection** is set to **TEXT_DIRECTION_RTL**, **TEXT_ALIGN_END* * and **TEXT_ALIGN_LEFT** are the same.<br><!--Device-TEXT_ALIGN_END--><!--Device-TEXT_ALIGN_END-End--> |

### OH_Drawing_FontWeight

```c
enum OH_Drawing_FontWeight
```

**Description**

Enumerates the font weights.

<!--Device-enum OH_Drawing_FontWeight--><!--Device-enum OH_Drawing_FontWeight-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| FONT_WEIGHT_100 | Thin.<br><!--Device-FONT_WEIGHT_100--><!--Device-FONT_WEIGHT_100-End--> |
| FONT_WEIGHT_200 | Extra-light.<br><!--Device-FONT_WEIGHT_200--><!--Device-FONT_WEIGHT_200-End--> |
| FONT_WEIGHT_300 | Light.<br><!--Device-FONT_WEIGHT_300--><!--Device-FONT_WEIGHT_300-End--> |
| FONT_WEIGHT_400 | Normal/Regular.<br><!--Device-FONT_WEIGHT_400--><!--Device-FONT_WEIGHT_400-End--> |
| FONT_WEIGHT_500 | Medium.<br><!--Device-FONT_WEIGHT_500--><!--Device-FONT_WEIGHT_500-End--> |
| FONT_WEIGHT_600 | Semi-bold.<br><!--Device-FONT_WEIGHT_600--><!--Device-FONT_WEIGHT_600-End--> |
| FONT_WEIGHT_700 | Bold.<br><!--Device-FONT_WEIGHT_700--><!--Device-FONT_WEIGHT_700-End--> |
| FONT_WEIGHT_800 | Extra-bold.<br><!--Device-FONT_WEIGHT_800--><!--Device-FONT_WEIGHT_800-End--> |
| FONT_WEIGHT_900 | Black.<br><!--Device-FONT_WEIGHT_900--><!--Device-FONT_WEIGHT_900-End--> |

### OH_Drawing_TextBaseline

```c
enum OH_Drawing_TextBaseline
```

**Description**

Enumerates the text baselines.

<!--Device-enum OH_Drawing_TextBaseline--><!--Device-enum OH_Drawing_TextBaseline-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| TEXT_BASELINE_ALPHABETIC | Alphabetic, where the letters in alphabets like English sit on.<br><!--Device-TEXT_BASELINE_ALPHABETIC--><!--Device-TEXT_BASELINE_ALPHABETIC-End--> |
| TEXT_BASELINE_IDEOGRAPHIC | Ideographic, where the baseline is at the bottom of the text area.<br><!--Device-TEXT_BASELINE_IDEOGRAPHIC--><!--Device-TEXT_BASELINE_IDEOGRAPHIC-End--> |

### OH_Drawing_TextDecoration

```c
enum OH_Drawing_TextDecoration
```

**Description**

Enumerates the text decorations.

<!--Device-enum OH_Drawing_TextDecoration--><!--Device-enum OH_Drawing_TextDecoration-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| TEXT_DECORATION_NONE = 0x0 | No decoration.<br><!--Device-TEXT_DECORATION_NONE = 0x0--><!--Device-TEXT_DECORATION_NONE = 0x0-End--> |
| TEXT_DECORATION_UNDERLINE = 0x1 | An underline is used for decoration.<br><!--Device-TEXT_DECORATION_UNDERLINE = 0x1--><!--Device-TEXT_DECORATION_UNDERLINE = 0x1-End--> |
| TEXT_DECORATION_OVERLINE = 0x2 | An overline is used for decoration.<br><!--Device-TEXT_DECORATION_OVERLINE = 0x2--><!--Device-TEXT_DECORATION_OVERLINE = 0x2-End--> |
| TEXT_DECORATION_LINE_THROUGH = 0x4 | A strikethrough is used for decoration.<br><!--Device-TEXT_DECORATION_LINE_THROUGH = 0x4--><!--Device-TEXT_DECORATION_LINE_THROUGH = 0x4-End--> |

### OH_Drawing_FontStyle

```c
enum OH_Drawing_FontStyle
```

**Description**

Font styles, including non-italic, italic, and oblique.

<!--Device-enum OH_Drawing_FontStyle--><!--Device-enum OH_Drawing_FontStyle-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

| Enum item | Description |
| -- | -- |
| FONT_STYLE_NORMAL | Normal style.<br><!--Device-FONT_STYLE_NORMAL--><!--Device-FONT_STYLE_NORMAL-End--> |
| FONT_STYLE_ITALIC | Italic.<br><!--Device-FONT_STYLE_ITALIC--><!--Device-FONT_STYLE_ITALIC-End--> |
| FONT_STYLE_OBLIQUE | Oblique.<br><!--Device-FONT_STYLE_OBLIQUE--><!--Device-FONT_STYLE_OBLIQUE-End--> |

### OH_Drawing_PlaceholderVerticalAlignment

```c
enum OH_Drawing_PlaceholderVerticalAlignment
```

**Description**

Enumerates the vertical alignment modes of placeholders.

<!--Device-enum OH_Drawing_PlaceholderVerticalAlignment--><!--Device-enum OH_Drawing_PlaceholderVerticalAlignment-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| ALIGNMENT_OFFSET_AT_BASELINE | Aligned to the baseline.<br><!--Device-ALIGNMENT_OFFSET_AT_BASELINE--><!--Device-ALIGNMENT_OFFSET_AT_BASELINE-End--> |
| ALIGNMENT_ABOVE_BASELINE | Aligned above the baseline.<br><!--Device-ALIGNMENT_ABOVE_BASELINE--><!--Device-ALIGNMENT_ABOVE_BASELINE-End--> |
| ALIGNMENT_BELOW_BASELINE | Aligned below the baseline.<br><!--Device-ALIGNMENT_BELOW_BASELINE--><!--Device-ALIGNMENT_BELOW_BASELINE-End--> |
| ALIGNMENT_TOP_OF_ROW_BOX | Aligned to the top of the row box.<br><!--Device-ALIGNMENT_TOP_OF_ROW_BOX--><!--Device-ALIGNMENT_TOP_OF_ROW_BOX-End--> |
| ALIGNMENT_BOTTOM_OF_ROW_BOX | Aligned to the bottom of the row box.<br><!--Device-ALIGNMENT_BOTTOM_OF_ROW_BOX--><!--Device-ALIGNMENT_BOTTOM_OF_ROW_BOX-End--> |
| ALIGNMENT_CENTER_OF_ROW_BOX | Aligned to the center of the row box.<br><!--Device-ALIGNMENT_CENTER_OF_ROW_BOX--><!--Device-ALIGNMENT_CENTER_OF_ROW_BOX-End--> |
| ALIGNMENT_FOLLOW_PARAGRAPH | Follows the text vertical alignment.<br>**Since**: 20<br><!--Device-ALIGNMENT_FOLLOW_PARAGRAPH--><!--Device-ALIGNMENT_FOLLOW_PARAGRAPH-End--> |

### OH_Drawing_TextDecorationStyle

```c
enum OH_Drawing_TextDecorationStyle
```

**Description**

Enumerates the text decoration styles.

<!--Device-enum OH_Drawing_TextDecorationStyle--><!--Device-enum OH_Drawing_TextDecorationStyle-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| TEXT_DECORATION_STYLE_SOLID | Solid style.<br><!--Device-TEXT_DECORATION_STYLE_SOLID--><!--Device-TEXT_DECORATION_STYLE_SOLID-End--> |
| TEXT_DECORATION_STYLE_DOUBLE | Double style.<br><!--Device-TEXT_DECORATION_STYLE_DOUBLE--><!--Device-TEXT_DECORATION_STYLE_DOUBLE-End--> |
| TEXT_DECORATION_STYLE_DOTTED | Dotted style.<br><!--Device-TEXT_DECORATION_STYLE_DOTTED--><!--Device-TEXT_DECORATION_STYLE_DOTTED-End--> |
| TEXT_DECORATION_STYLE_DASHED | Dashed style.<br><!--Device-TEXT_DECORATION_STYLE_DASHED--><!--Device-TEXT_DECORATION_STYLE_DASHED-End--> |
| TEXT_DECORATION_STYLE_WAVY | Wavy style.<br><!--Device-TEXT_DECORATION_STYLE_WAVY--><!--Device-TEXT_DECORATION_STYLE_WAVY-End--> |

### OH_Drawing_EllipsisModal

```c
enum OH_Drawing_EllipsisModal
```

**Description**

Enumerates the ellipsis styles.

<!--Device-enum OH_Drawing_EllipsisModal--><!--Device-enum OH_Drawing_EllipsisModal-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| ELLIPSIS_MODAL_HEAD = 0 | Header ellipsis mode, that is, the ellipsis appears at the beginning of a line. This enumerated value is valid only when the maximum number of text lines is set to **1** by calling [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).<br><!--Device-ELLIPSIS_MODAL_HEAD = 0--><!--Device-ELLIPSIS_MODAL_HEAD = 0-End--> |
| ELLIPSIS_MODAL_MIDDLE = 1 | Middle ellipsis mode, that is, the ellipsis appears in the middle of a line. This enumerated value is valid only when the maximum number of text lines is set to **1** by calling [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).<br><!--Device-ELLIPSIS_MODAL_MIDDLE = 1--><!--Device-ELLIPSIS_MODAL_MIDDLE = 1-End--> |
| ELLIPSIS_MODAL_TAIL = 2 | End ellipsis mode, that is, the ellipsis appears at the end of a line. This enumerated value is valid when the maximum number of text lines is set to any value by calling [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).<br><!--Device-ELLIPSIS_MODAL_TAIL = 2--><!--Device-ELLIPSIS_MODAL_TAIL = 2-End--> |
| ELLIPSIS_MODAL_MULTILINE_HEAD = 3 | Header ellipsis mode, that is, the ellipsis appears at the beginning of a line. This enumerated value is valid when the maximum number of text lines is set to any value by calling [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).<br>**Since**: 24<br><!--Device-ELLIPSIS_MODAL_MULTILINE_HEAD = 3--><!--Device-ELLIPSIS_MODAL_MULTILINE_HEAD = 3-End--> |
| ELLIPSIS_MODAL_MULTILINE_MIDDLE = 4 | Middle ellipsis mode, that is, the ellipsis appears in the middle of a line. This enumerated value is valid when the maximum number of text lines is set to any value by calling [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).<br>**Since**: 24<br><!--Device-ELLIPSIS_MODAL_MULTILINE_MIDDLE = 4--><!--Device-ELLIPSIS_MODAL_MULTILINE_MIDDLE = 4-End--> |

### OH_Drawing_BreakStrategy

```c
enum OH_Drawing_BreakStrategy
```

**Description**

Enumerates the text break strategies.

<!--Device-enum OH_Drawing_BreakStrategy--><!--Device-enum OH_Drawing_BreakStrategy-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| BREAK_STRATEGY_GREEDY = 0 | Each line is filled as much as possible during line break.<br><!--Device-BREAK_STRATEGY_GREEDY = 0--><!--Device-BREAK_STRATEGY_GREEDY = 0-End--> |
| BREAK_STRATEGY_HIGH_QUALITY = 1 | Text continuity is preferentially considered during line break.<br><!--Device-BREAK_STRATEGY_HIGH_QUALITY = 1--><!--Device-BREAK_STRATEGY_HIGH_QUALITY = 1-End--> |
| BREAK_STRATEGY_BALANCED = 2 | Line breaks are performed at the word boundary.<br><!--Device-BREAK_STRATEGY_BALANCED = 2--><!--Device-BREAK_STRATEGY_BALANCED = 2-End--> |

### OH_Drawing_WordBreakType

```c
enum OH_Drawing_WordBreakType
```

**Description**

Enumerates the word break types.

<!--Device-enum OH_Drawing_WordBreakType--><!--Device-enum OH_Drawing_WordBreakType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| WORD_BREAK_TYPE_NORMAL = 0 | Normal mode.<br><!--Device-WORD_BREAK_TYPE_NORMAL = 0--><!--Device-WORD_BREAK_TYPE_NORMAL = 0-End--> |
| WORD_BREAK_TYPE_BREAK_ALL = 1 | Breaks the words at any character to prevent overflow.<br><!--Device-WORD_BREAK_TYPE_BREAK_ALL = 1--><!--Device-WORD_BREAK_TYPE_BREAK_ALL = 1-End--> |
| WORD_BREAK_TYPE_BREAK_WORD = 2 | Breaks the words at arbitrary points to prevent overflow.<br><!--Device-WORD_BREAK_TYPE_BREAK_WORD = 2--><!--Device-WORD_BREAK_TYPE_BREAK_WORD = 2-End--> |
| WORD_BREAK_TYPE_BREAK_HYPHEN = 3 | Attempts to break words at the end of each line by inserting a hyphen ("-"). If a hyphen cannot be added, the behavior is the same as `WORD_BREAK_TYPE_BREAK_WORD`.<br>**Since**: 18<br><!--Device-WORD_BREAK_TYPE_BREAK_HYPHEN = 3--><!--Device-WORD_BREAK_TYPE_BREAK_HYPHEN = 3-End--> |

### OH_Drawing_RectHeightStyle

```c
enum OH_Drawing_RectHeightStyle
```

**Description**

Enumerates the rectangle height styles.

<!--Device-enum OH_Drawing_RectHeightStyle--><!--Device-enum OH_Drawing_RectHeightStyle-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| RECT_HEIGHT_STYLE_TIGHT | Tight style. The text box height closely fits the text content boundary.<br><!--Device-RECT_HEIGHT_STYLE_TIGHT--><!--Device-RECT_HEIGHT_STYLE_TIGHT-End--> |
| RECT_HEIGHT_STYLE_MAX | Max style. The text box height takes the maximum height among all lines.<br><!--Device-RECT_HEIGHT_STYLE_MAX--><!--Device-RECT_HEIGHT_STYLE_MAX-End--> |
| RECT_HEIGHT_STYLE_INCLUDELINESPACEMIDDLE | Include line spacing middle style. The text box height includes the middle portion of the line spacing.<br><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACEMIDDLE--><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACEMIDDLE-End--> |
| RECT_HEIGHT_STYLE_INCLUDELINESPACETOP | Include line spacing top style. The text box height includes the top portion of the line spacing.<br><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACETOP--><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACETOP-End--> |
| RECT_HEIGHT_STYLE_INCLUDELINESPACEBOTTOM | Include line spacing bottom style. The text box height includes the bottom portion of the line spacing.<br><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACEBOTTOM--><!--Device-RECT_HEIGHT_STYLE_INCLUDELINESPACEBOTTOM-End--> |
| RECT_HEIGHT_STYLE_STRUCT | Struct style. The Strut Style determines the text box height.<br><!--Device-RECT_HEIGHT_STYLE_STRUCT--><!--Device-RECT_HEIGHT_STYLE_STRUCT-End--> |

### OH_Drawing_RectWidthStyle

```c
enum OH_Drawing_RectWidthStyle
```

**Description**

Enumerates the rectangle width styles.

<!--Device-enum OH_Drawing_RectWidthStyle--><!--Device-enum OH_Drawing_RectWidthStyle-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

| Enum item | Description |
| -- | -- |
| RECT_WIDTH_STYLE_TIGHT | Tight style. The text box height closely fits the text content boundary.<br><!--Device-RECT_WIDTH_STYLE_TIGHT--><!--Device-RECT_WIDTH_STYLE_TIGHT-End--> |
| RECT_WIDTH_STYLE_MAX | Max style. The text box height takes the maximum height among all lines.<br><!--Device-RECT_WIDTH_STYLE_MAX--><!--Device-RECT_WIDTH_STYLE_MAX-End--> |

### OH_Drawing_FontConfigInfoErrorCode

```c
enum OH_Drawing_FontConfigInfoErrorCode
```

**Description**

Enumerates the error codes for the system font configuration information list.

<!--Device-enum OH_Drawing_FontConfigInfoErrorCode--><!--Device-enum OH_Drawing_FontConfigInfoErrorCode-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| SUCCESS_FONT_CONFIG_INFO = 0 | Operation successful.<br><!--Device-SUCCESS_FONT_CONFIG_INFO = 0--><!--Device-SUCCESS_FONT_CONFIG_INFO = 0-End--> |
| ERROR_FONT_CONFIG_INFO_UNKNOWN = 1 | Unknown error.<br><!--Device-ERROR_FONT_CONFIG_INFO_UNKNOWN = 1--><!--Device-ERROR_FONT_CONFIG_INFO_UNKNOWN = 1-End--> |
| ERROR_FONT_CONFIG_INFO_PARSE_FILE = 2 | Failed to parse the system configuration file.<br><!--Device-ERROR_FONT_CONFIG_INFO_PARSE_FILE = 2--><!--Device-ERROR_FONT_CONFIG_INFO_PARSE_FILE = 2-End--> |
| ERROR_FONT_CONFIG_INFO_ALLOC_MEMORY = 3 | Memory allocation fails.<br><!--Device-ERROR_FONT_CONFIG_INFO_ALLOC_MEMORY = 3--><!--Device-ERROR_FONT_CONFIG_INFO_ALLOC_MEMORY = 3-End--> |
| ERROR_FONT_CONFIG_INFO_COPY_STRING_DATA = 4 | Failed to copy the string data.<br><!--Device-ERROR_FONT_CONFIG_INFO_COPY_STRING_DATA = 4--><!--Device-ERROR_FONT_CONFIG_INFO_COPY_STRING_DATA = 4-End--> |

### OH_Drawing_TextHeightBehavior

```c
enum OH_Drawing_TextHeightBehavior
```

**Description**

Enumerates the text height modifier patterns.

<!--Device-enum OH_Drawing_TextHeightBehavior--><!--Device-enum OH_Drawing_TextHeightBehavior-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| TEXT_HEIGHT_ALL = 0x0 | Enables the height set by calling [OH_Drawing_SetTextStyleFontHeight](capi-drawing-text-typography-h.md#oh_drawing_settextstylefontheight) for the top of the first line and the bottom of the last line in a paragraph.<br><!--Device-TEXT_HEIGHT_ALL = 0x0--><!--Device-TEXT_HEIGHT_ALL = 0x0-End--> |
| TEXT_HEIGHT_DISABLE_FIRST_ASCENT = 0x1 | Disables the height set by calling [OH_Drawing_SetTextStyleFontHeight](capi-drawing-text-typography-h.md#oh_drawing_settextstylefontheight) for the top of the first line in a paragraph.<br><!--Device-TEXT_HEIGHT_DISABLE_FIRST_ASCENT = 0x1--><!--Device-TEXT_HEIGHT_DISABLE_FIRST_ASCENT = 0x1-End--> |
| TEXT_HEIGHT_DISABLE_LAST_ASCENT = 0x2 | Disables the height set by calling [OH_Drawing_SetTextStyleFontHeight](capi-drawing-text-typography-h.md#oh_drawing_settextstylefontheight) for the bottom of the last line in a paragraph.<br><!--Device-TEXT_HEIGHT_DISABLE_LAST_ASCENT = 0x2--><!--Device-TEXT_HEIGHT_DISABLE_LAST_ASCENT = 0x2-End--> |
| TEXT_HEIGHT_DISABLE_ALL = 0x1 \| 0x2 | Disables the height set by calling [OH_Drawing_SetTextStyleFontHeight](capi-drawing-text-typography-h.md#oh_drawing_settextstylefontheight) for both the top of the first line and the bottom of the last line in a paragraph.<br><!--Device-TEXT_HEIGHT_DISABLE_ALL = 0x1 \| 0x2--><!--Device-TEXT_HEIGHT_DISABLE_ALL = 0x1 \| 0x2-End--> |

### OH_Drawing_TextStyleType

```c
enum OH_Drawing_TextStyleType
```

**Description**

Enumerates the text style types.

<!--Device-enum OH_Drawing_TextStyleType--><!--Device-enum OH_Drawing_TextStyleType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| TEXT_STYLE_NONE | No text style.<br><!--Device-TEXT_STYLE_NONE--><!--Device-TEXT_STYLE_NONE-End--> |
| TEXT_STYLE_ALL_ATTRIBUTES | All text styles.<br><!--Device-TEXT_STYLE_ALL_ATTRIBUTES--><!--Device-TEXT_STYLE_ALL_ATTRIBUTES-End--> |
| TEXT_STYLE_FONT | Font style.<br><!--Device-TEXT_STYLE_FONT--><!--Device-TEXT_STYLE_FONT-End--> |
| TEXT_STYLE_FOREGROUND | Text foreground style.<br><!--Device-TEXT_STYLE_FOREGROUND--><!--Device-TEXT_STYLE_FOREGROUND-End--> |
| TEXT_STYLE_BACKGROUND | Text background style.<br><!--Device-TEXT_STYLE_BACKGROUND--><!--Device-TEXT_STYLE_BACKGROUND-End--> |
| TEXT_STYLE_SHADOW | Text shadow style.<br><!--Device-TEXT_STYLE_SHADOW--><!--Device-TEXT_STYLE_SHADOW-End--> |
| TEXT_STYLE_DECORATIONS | Text decoration style.<br><!--Device-TEXT_STYLE_DECORATIONS--><!--Device-TEXT_STYLE_DECORATIONS-End--> |
| TEXT_STYLE_LETTER_SPACING | Text letter spacing style.<br><!--Device-TEXT_STYLE_LETTER_SPACING--><!--Device-TEXT_STYLE_LETTER_SPACING-End--> |
| TEXT_STYLE_WORD_SPACING | Text word spacing style.<br><!--Device-TEXT_STYLE_WORD_SPACING--><!--Device-TEXT_STYLE_WORD_SPACING-End--> |

### OH_Drawing_FontWidth

```c
enum OH_Drawing_FontWidth
```

**Description**

Enumerates the font widths.

<!--Device-enum OH_Drawing_FontWidth--><!--Device-enum OH_Drawing_FontWidth-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

| Enum item | Description |
| -- | -- |
| FONT_WIDTH_ULTRA_CONDENSED = 1 | Ultra condensed font.<br><!--Device-FONT_WIDTH_ULTRA_CONDENSED = 1--><!--Device-FONT_WIDTH_ULTRA_CONDENSED = 1-End--> |
| FONT_WIDTH_EXTRA_CONDENSED = 2 | Extra condensed font.<br><!--Device-FONT_WIDTH_EXTRA_CONDENSED = 2--><!--Device-FONT_WIDTH_EXTRA_CONDENSED = 2-End--> |
| FONT_WIDTH_CONDENSED = 3 | Condensed font.<br><!--Device-FONT_WIDTH_CONDENSED = 3--><!--Device-FONT_WIDTH_CONDENSED = 3-End--> |
| FONT_WIDTH_SEMI_CONDENSED = 4 | Semi-condensed font.<br><!--Device-FONT_WIDTH_SEMI_CONDENSED = 4--><!--Device-FONT_WIDTH_SEMI_CONDENSED = 4-End--> |
| FONT_WIDTH_NORMAL = 5 | Normal font.<br><!--Device-FONT_WIDTH_NORMAL = 5--><!--Device-FONT_WIDTH_NORMAL = 5-End--> |
| FONT_WIDTH_SEMI_EXPANDED = 6 | Semi-expanded font.<br><!--Device-FONT_WIDTH_SEMI_EXPANDED = 6--><!--Device-FONT_WIDTH_SEMI_EXPANDED = 6-End--> |
| FONT_WIDTH_EXPANDED = 7 | Expanded font.<br><!--Device-FONT_WIDTH_EXPANDED = 7--><!--Device-FONT_WIDTH_EXPANDED = 7-End--> |
| FONT_WIDTH_EXTRA_EXPANDED = 8 | Extra expanded font.<br><!--Device-FONT_WIDTH_EXTRA_EXPANDED = 8--><!--Device-FONT_WIDTH_EXTRA_EXPANDED = 8-End--> |
| FONT_WIDTH_ULTRA_EXPANDED = 9 | Ultra expanded font.<br><!--Device-FONT_WIDTH_ULTRA_EXPANDED = 9--><!--Device-FONT_WIDTH_ULTRA_EXPANDED = 9-End--> |

### OH_Drawing_TextStyleAttributeId

```c
enum OH_Drawing_TextStyleAttributeId
```

**Description**

Enumerates the text style attributes.

<!--Device-enum OH_Drawing_TextStyleAttributeId--><!--Device-enum OH_Drawing_TextStyleAttributeId-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

| Enum item | Description |
| -- | -- |
| TEXT_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0 | Maximum line height.<br>If line height scaling is enabled, the maximum line height takes effect only when ** FontHeight** (which can be obtained from [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight)) is greater than 0.<br>The value is the positive part of a single-precision floating point number.<br><!--Device-TEXT_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0--><!--Device-TEXT_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0-End--> |
| TEXT_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1 | Minimum line height.<br>If line height scaling is enabled, the minimum line height takes effect only when ** FontHeight** (which can be obtained from [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight)) is greater than 0.<br>The value is the non-negative part of a single-precision floating point number. The default value is **0**.<br><!--Device-TEXT_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1--><!--Device-TEXT_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1-End--> |
| TEXT_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 2 | Scaling base style of the line height. For details, see [OH_Drawing_LineHeightStyle](capi-drawing-text-typography-h.md#oh_drawing_lineheightstyle).<br><!--Device-TEXT_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 2--><!--Device-TEXT_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 2-End--> |
| TEXT_STYLE_ATTR_I_FONT_WIDTH = 3 | Font width.<br><!--Device-TEXT_STYLE_ATTR_I_FONT_WIDTH = 3--><!--Device-TEXT_STYLE_ATTR_I_FONT_WIDTH = 3-End--> |
| TEXT_STYLE_ATTR_I_FONT_EDGING = 4 | Font edge processing mode. Anti-aliasing is used by default. For details about how to process font edges, see [OH_Drawing_FontEdging](capi-drawing-font-h.md#oh_drawing_fontedging).<br>**Since**: 24<br><!--Device-TEXT_STYLE_ATTR_I_FONT_EDGING = 4--><!--Device-TEXT_STYLE_ATTR_I_FONT_EDGING = 4-End--> |

### OH_Drawing_LineHeightStyle

```c
enum OH_Drawing_LineHeightStyle
```

**Description**

Enumerates the scaling base styles of the line height. The default style is **TEXT_LINE_HEIGHT_BY_FONT_SIZE**.

<!--Device-enum OH_Drawing_LineHeightStyle--><!--Device-enum OH_Drawing_LineHeightStyle-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

| Enum item | Description |
| -- | -- |
| TEXT_LINE_HEIGHT_BY_FONT_SIZE = 0 | Uses the font size as the scaling base.<br>Formula for calculating the line height: **FontSize** x **FontHeight** .<br>**FontSize** can be obtained from the [OH_Drawing_TextStyleGetFontSize](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontsize) API.<br>**FontHeight** can be obtained from the [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight) API.<br><!--Device-TEXT_LINE_HEIGHT_BY_FONT_SIZE = 0--><!--Device-TEXT_LINE_HEIGHT_BY_FONT_SIZE = 0-End--> |
| TEXT_LINE_HEIGHT_BY_FONT_HEIGHT = 1 | Uses the font height as the scaling base.<br>Formula for calculating the line height: font height x **FontHeight* *.<br>The font height is obtained after the text is shaped using the font file.<br>**FontHeight** can be obtained from the [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight) API.<br><!--Device-TEXT_LINE_HEIGHT_BY_FONT_HEIGHT = 1--><!--Device-TEXT_LINE_HEIGHT_BY_FONT_HEIGHT = 1-End--> |

### OH_Drawing_TypographyStyleAttributeId

```c
enum OH_Drawing_TypographyStyleAttributeId
```

**Description**

Enumerates the typography style attributes. <br>For the common attributes of the typography styles and text styles, you are advised to use the text style attributes, which can be obtained from [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid).

<!--Device-enum OH_Drawing_TypographyStyleAttributeId--><!--Device-enum OH_Drawing_TypographyStyleAttributeId-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

| Enum item | Description |
| -- | -- |
| TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0 | Maximum line height.<br>If line height scaling is enabled, the maximum line height takes effect only when ** FontHeight** (which can be obtained from [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight)) is greater than 0.<br>The value is the positive part of a single-precision floating point number.<br><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0--><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MAXIMUM = 0-End--> |
| TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1 | Minimum line height.<br>If line height scaling is enabled, the minimum line height takes effect only when ** FontHeight** (which can be obtained from [OH_Drawing_TextStyleGetFontHeight](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontheight)) is greater than 0.<br>The value is the non-negative part of a single-precision floating point number. The default value is **0**.<br><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1--><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_HEIGHT_MINIMUM = 1-End--> |
| TYPOGRAPHY_STYLE_ATTR_D_LINE_SPACING = 2 | Interline spacing.<br>**lineSpacing** is not restricted by the maximum and minimum line heights.<br>By default, line spacing is added to the last line.<br>You can set **textHeightBehavior** to **DISABLE_LAST_ASCENT** in [OH_Drawing_TypographyTextSetHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_typographytextsetheightbehavior) to disable the line spacing of the last line.<br>The default value is **0**.<br><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_SPACING = 2--><!--Device-TYPOGRAPHY_STYLE_ATTR_D_LINE_SPACING = 2-End--> |
| TYPOGRAPHY_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 3 | Scaling base style of the line height. For details, see [OH_Drawing_LineHeightStyle](capi-drawing-text-typography-h.md#oh_drawing_lineheightstyle).<br><!--Device-TYPOGRAPHY_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 3--><!--Device-TYPOGRAPHY_STYLE_ATTR_I_LINE_HEIGHT_STYLE = 3-End--> |
| TYPOGRAPHY_STYLE_ATTR_I_FONT_WIDTH = 4 | Font width.<br><!--Device-TYPOGRAPHY_STYLE_ATTR_I_FONT_WIDTH = 4--><!--Device-TYPOGRAPHY_STYLE_ATTR_I_FONT_WIDTH = 4-End--> |
| TYPOGRAPHY_STYLE_ATTR_B_COMPRESS_HEAD_PUNCTUATION = 5 | Whether to enable line-start punctuation compression during text typography.<br>**NOTE**<br>1. The font file must support the "ss08" feature in [OH_Drawing_FontFeature](capi-drawing-oh-drawing-fontfeature.md); otherwise, compression cannot be applied.<br> 2. Only punctuation within the line-start punctuation compression range is affected by this feature.<br>**Since**: 23<br><!--Device-TYPOGRAPHY_STYLE_ATTR_B_COMPRESS_HEAD_PUNCTUATION = 5--><!--Device-TYPOGRAPHY_STYLE_ATTR_B_COMPRESS_HEAD_PUNCTUATION = 5-End--> |
| TYPOGRAPHY_STYLE_ATTR_B_INCLUDE_FONT_PADDING = 6 | Whether to enable the internal padding of the font during text typography.<br>**Since**: 23<br><!--Device-TYPOGRAPHY_STYLE_ATTR_B_INCLUDE_FONT_PADDING = 6--><!--Device-TYPOGRAPHY_STYLE_ATTR_B_INCLUDE_FONT_PADDING = 6-End--> |
| TYPOGRAPHY_STYLE_ATTR_B_FALLBACK_LINE_SPACING = 7 | Whether to enable the line spacing fallback mechanism during text typography.<br>**Since**: 23<br><!--Device-TYPOGRAPHY_STYLE_ATTR_B_FALLBACK_LINE_SPACING = 7--><!--Device-TYPOGRAPHY_STYLE_ATTR_B_FALLBACK_LINE_SPACING = 7-End--> |
| TYPOGRAPHY_STYLE_ATTR_I_ELLIPSIS_MODAL = 8 | Ellipsis style. For details about the ellipsis style, see [OH_Drawing_EllipsisModal](capi-drawing-text-typography-h.md#oh_drawing_ellipsismodal).<br>**Since**: 24<br><!--Device-TYPOGRAPHY_STYLE_ATTR_I_ELLIPSIS_MODAL = 8--><!--Device-TYPOGRAPHY_STYLE_ATTR_I_ELLIPSIS_MODAL = 8-End--> |
| TYPOGRAPHY_STYLE_ATTR_DA_LINE_HEAD_INDENT = 9 | First-line indent array.<br>All values in the indent array must be greater than or equal to 0. Each element in the array represents the indentation value of a single line. If the actual number of text lines exceeds the length of the indent array, the last value of the array is applied to the extra lines.<br>**Since**: 26.0.0<br><!--Device-TYPOGRAPHY_STYLE_ATTR_DA_LINE_HEAD_INDENT = 9--><!--Device-TYPOGRAPHY_STYLE_ATTR_DA_LINE_HEAD_INDENT = 9-End--> |
| TYPOGRAPHY_STYLE_ATTR_D_FIRST_LINE_HEAD_INDENT = 10 | First-line indent of a paragraph. The indent value must be greater than or equal to 0.<br>**Since**: 26.0.0<br><!--Device-TYPOGRAPHY_STYLE_ATTR_D_FIRST_LINE_HEAD_INDENT = 10--><!--Device-TYPOGRAPHY_STYLE_ATTR_D_FIRST_LINE_HEAD_INDENT = 10-End--> |
| TYPOGRAPHY_STYLE_ATTR_DA_LINE_TAIL_INDENT = 11 | Last-line indent array.<br>All values in the indent array must be greater than or equal to 0. Each element in the array represents the indentation value of a single line. If the actual number of text lines exceeds the length of the indent array, the last value of the array is applied to the extra lines.<br>**Since**: 26.0.0<br><!--Device-TYPOGRAPHY_STYLE_ATTR_DA_LINE_TAIL_INDENT = 11--><!--Device-TYPOGRAPHY_STYLE_ATTR_DA_LINE_TAIL_INDENT = 11-End--> |

### OH_Drawing_TypographyAttributeId

```c
enum OH_Drawing_TypographyAttributeId
```

**Description**

Enumerates the typography attributes.

<!--Device-enum OH_Drawing_TypographyAttributeId--><!--Device-enum OH_Drawing_TypographyAttributeId-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| TYPOGRAPHY_ATTR_B_FORCE_REUSE_RASTER_RESULT = 0 | Whether to force reuse the rasterization result. True means to force reuse of the rasterization result. False means to allow updates to the rasterization result. The default value is false.<br>**Since**: 26.0.0<br><!--Device-TYPOGRAPHY_ATTR_B_FORCE_REUSE_RASTER_RESULT = 0--><!--Device-TYPOGRAPHY_ATTR_B_FORCE_REUSE_RASTER_RESULT = 0-End--> |

### OH_Drawing_TextBadgeType

```c
enum OH_Drawing_TextBadgeType
```

**Description**

Enumerates the text badge styles.

<!--Device-enum OH_Drawing_TextBadgeType--><!--Device-enum OH_Drawing_TextBadgeType-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

| Enum item | Description |
| -- | -- |
| TEXT_BADGE_NONE | Disable superscript or subscript.<br><!--Device-TEXT_BADGE_NONE--><!--Device-TEXT_BADGE_NONE-End--> |
| TEXT_SUPERSCRIPT | Enable superscript.<br><!--Device-TEXT_SUPERSCRIPT--><!--Device-TEXT_SUPERSCRIPT-End--> |
| TEXT_SUBSCRIPT | Enable subscript.<br><!--Device-TEXT_SUBSCRIPT--><!--Device-TEXT_SUBSCRIPT-End--> |

### OH_Drawing_TextVerticalAlignment

```c
enum OH_Drawing_TextVerticalAlignment
```

**Description**

Enumerates the vertical alignment modes.

<!--Device-enum OH_Drawing_TextVerticalAlignment--><!--Device-enum OH_Drawing_TextVerticalAlignment-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

| Enum item | Description |
| -- | -- |
| TEXT_VERTICAL_ALIGNMENT_BASELINE | Aligned to the baseline.<br><!--Device-TEXT_VERTICAL_ALIGNMENT_BASELINE--><!--Device-TEXT_VERTICAL_ALIGNMENT_BASELINE-End--> |
| TEXT_VERTICAL_ALIGNMENT_BOTTOM | Bottom aligned.<br><!--Device-TEXT_VERTICAL_ALIGNMENT_BOTTOM--><!--Device-TEXT_VERTICAL_ALIGNMENT_BOTTOM-End--> |
| TEXT_VERTICAL_ALIGNMENT_CENTER | Center-aligned.<br><!--Device-TEXT_VERTICAL_ALIGNMENT_CENTER--><!--Device-TEXT_VERTICAL_ALIGNMENT_CENTER-End--> |
| TEXT_VERTICAL_ALIGNMENT_TOP | Top aligned.<br><!--Device-TEXT_VERTICAL_ALIGNMENT_TOP--><!--Device-TEXT_VERTICAL_ALIGNMENT_TOP-End--> |


## Function description

### OH_Drawing_GetTypographyAttributeBool()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTypographyAttributeBool(const OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool* value)
```

**Description**

Obtains a bool-type typography attribute.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyAttributeBool(const OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyAttributeBool(const OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the typography object [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md), which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_TypographyAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographyattributeid) id | Typography style attribute ID. |
| bool\* value | Pointer to the bool-type attribute. Used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Result code. <br>Returns OH_DRAWING_SUCCESS, indicating that the execution is successful. <br>Returns OH_DRAWING_ERROR_INCORRECT_PARAMETER, indicating that the typography or value parameter is a null pointer. <br>Returns OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH, indicating that the attribute ID passed in does not match the called function. |

### OH_Drawing_SetTypographyAttributeBool()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTypographyAttributeBool(OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool value)
```

**Description**

Sets a bool-type typography attribute.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyAttributeBool(OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyAttributeBool(OH_Drawing_Typography* typography, OH_Drawing_TypographyAttributeId id, bool value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the typography object [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md), which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_TypographyAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographyattributeid) id | Typography attribute ID, which specifies the bool-type attribute to set. |
| bool value | Bool value to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Result code. <br>Returns OH_DRAWING_SUCCESS, indicating that the execution is successful. <br>Returns OH_DRAWING_ERROR_INCORRECT_PARAMETER, indicating that the typography parameter is a null pointer. <br>Returns OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH, indicating that the attribute ID passed in does not match the called function. |

### OH_Drawing_SetTextStyleAttributeDouble()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double value)
```

**Description**

Sets the text style attribute of the **double** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to an [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. |
| [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid) id | Text style attribute ID. |
| double value | Text style attribute value. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. <br>**OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** if the value corresponding to the attribute id exceeds the allowable range. |

### OH_Drawing_GetTextStyleAttributeDouble()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double* value)
```

**Description**

Obtains the text style attribute of the **double** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeDouble(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, double* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to an [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. |
| [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid) id | Text style attribute ID. |
| double\* value | Pointer to the attribute of the **double** type. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_SetTextStyleAttributeInt()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int value)
```

**Description**

Sets the text style attribute of the **int** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to an [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. |
| [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid) id | Text style attribute ID. |
| int value | Attribute value to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. <br>**OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** if the input value exceeds the value range of the attribute to be set. |

### OH_Drawing_GetTextStyleAttributeInt()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int* value)
```

**Description**

Obtains the text style attribute of the **int** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTextStyleAttributeInt(OH_Drawing_TextStyle* style, OH_Drawing_TextStyleAttributeId id, int* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to an [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. |
| [OH_Drawing_TextStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_textstyleattributeid) id | Text style attribute ID. |
| int\* value | Pointer to the attribute of the **int** type. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_SetTypographyStyleAttributeDouble()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double value)
```

**Description**

Sets the typography style attribute of the **double** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| double value | Attribute value to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. <br>**OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** if the value corresponding to the attribute id exceeds the allowable range. |

### OH_Drawing_GetTypographyStyleAttributeDouble()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* value)
```

**Description**

Obtains the typography style attribute of the **double** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDouble(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| double\* value | Pointer to the attribute of the **double** type. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_SetTypographyStyleAttributeInt()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int value)
```

**Description**

Sets the typography style attribute of the **int** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| int value | Attribute value to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. <br>**OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** if the input value exceeds the value range of the attribute to be set. |

### OH_Drawing_GetTypographyStyleAttributeInt()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int* value)
```

**Description**

Obtains the typography style attribute of the **int** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeInt(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, int* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| int\* value | Pointer to the attribute of the **int** type. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INVALID_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_SetTypographyStyleAttributeBool()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool value)
```

**Description**

Sets the typography style attribute of the **bool** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| bool value | Attribute value to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **style** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_GetTypographyStyleAttributeBool()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool* value)
```

**Description**

Obtains the typography style attribute of the **bool** type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool* value)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeBool(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, bool* value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| bool\* value | Pointer to the bool attribute. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **style** or **value** is NULL. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_SetTypographyStyleAttributeDoubleArray()

```c
OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDoubleArray(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* arrayValue, size_t arrayLength)
```

**Description**

Sets the typography style attribute of the floating-point array type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDoubleArray(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* arrayValue, size_t arrayLength)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_SetTypographyStyleAttributeDoubleArray(OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double* arrayValue, size_t arrayLength)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| double\* arrayValue | Pointer to the floating-point array. |
| size_t arrayLength | Length of the floating-point array. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if the parameter **style** or **arrayValue** is a null pointer or **arrayLength** is 0. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_GetTypographyStyleAttributeDoubleArray()

```c
OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDoubleArray(const OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double** arrayValue, size_t* arrayLength)
```

**Description**

Obtains the typography style attribute of the floating-point array type.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDoubleArray(const OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double** arrayValue, size_t* arrayLength)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_GetTypographyStyleAttributeDoubleArray(const OH_Drawing_TypographyStyle* style, OH_Drawing_TypographyStyleAttributeId id, double** arrayValue, size_t* arrayLength)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |
| [OH_Drawing_TypographyStyleAttributeId](capi-drawing-text-typography-h.md#oh_drawing_typographystyleattributeid) id | Attribute ID of the text style. |
| double\*\* arrayValue | Pointer to the floating-point array. It is used as an output parameter. |
| size_t\* arrayLength | Length of the floating-point array. It is used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if the parameter **style** or **arrayValue** is a null pointer or ** arrayLength** is 0. <br>**OH_DRAWING_ERROR_ATTRIBUTE_ID_MISMATCH** if the input attribute ID does not match the called function. |

### OH_Drawing_CreateTypographyStyle()

```c
OH_Drawing_TypographyStyle* OH_Drawing_CreateTypographyStyle(void)
```

**Description**

Creates an **OH_Drawing_TypographyStyle** object. Release this pointer by calling [OH_Drawing_DestroyTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytypographystyle) when this object is no longer needed.

<!--Device-OH_Drawing_TypographyStyle* OH_Drawing_CreateTypographyStyle(void)--><!--Device-OH_Drawing_TypographyStyle* OH_Drawing_CreateTypographyStyle(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle\*](capi-drawing-oh-drawing-typographystyle.md) | Pointer to the created [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. |

### OH_Drawing_DestroyTypographyStyle()

```c
void OH_Drawing_DestroyTypographyStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Destroys an **OH_Drawing_TypographyStyle** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyTypographyStyle(OH_Drawing_TypographyStyle* style)--><!--Device-void OH_Drawing_DestroyTypographyStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

### OH_Drawing_SetTypographyTextDirection()

```c
void OH_Drawing_SetTypographyTextDirection(OH_Drawing_TypographyStyle* style, int direction)
```

**Description**

Sets the text direction in a typography style.

<!--Device-void OH_Drawing_SetTypographyTextDirection(OH_Drawing_TypographyStyle* style, int direction)--><!--Device-void OH_Drawing_SetTypographyTextDirection(OH_Drawing_TypographyStyle* style, int direction)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int direction | Text direction. For details about the available options, see [OH_Drawing_TextDirection](capi-drawing-text-typography-h.md#oh_drawing_textdirection). |

### OH_Drawing_SetTypographyTextAlign()

```c
void OH_Drawing_SetTypographyTextAlign(OH_Drawing_TypographyStyle* style, int align)
```

**Description**

Text alignment mode.

<!--Device-void OH_Drawing_SetTypographyTextAlign(OH_Drawing_TypographyStyle* style, int align)--><!--Device-void OH_Drawing_SetTypographyTextAlign(OH_Drawing_TypographyStyle* style, int align)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int align | Text alignment mode. For details about the available options, see [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign). |

### OH_Drawing_SetTypographyTextMaxLines()

```c
void OH_Drawing_SetTypographyTextMaxLines(OH_Drawing_TypographyStyle* style, int lineNumber)
```

**Description**

Sets the maximum number of lines in the text.

<!--Device-void OH_Drawing_SetTypographyTextMaxLines(OH_Drawing_TypographyStyle* style, int lineNumber)--><!--Device-void OH_Drawing_SetTypographyTextMaxLines(OH_Drawing_TypographyStyle* style, int lineNumber)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int lineNumber | Max lines, which is an integer. If 0 or a negative number is passed, no text is displayed. |

### OH_Drawing_CreateTextStyle()

```c
OH_Drawing_TextStyle* OH_Drawing_CreateTextStyle(void)
```

**Description**

Creates a pointer to an **OH_Drawing_TextStyle** object. When the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) is no longer needed, use [OH_Drawing_DestroyTextStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytextstyle) to release the pointer to the object.

<!--Device-OH_Drawing_TextStyle* OH_Drawing_CreateTextStyle(void)--><!--Device-OH_Drawing_TextStyle* OH_Drawing_CreateTextStyle(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextStyle\*](capi-drawing-oh-drawing-textstyle.md) | Pointer to the created [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. |

### OH_Drawing_DestroyTextStyle()

```c
void OH_Drawing_DestroyTextStyle(OH_Drawing_TextStyle* style)
```

**Description**

Destroys an **OH_Drawing_TextStyle** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyTextStyle(OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_DestroyTextStyle(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_SetTextStyleColor()

```c
void OH_Drawing_SetTextStyleColor(OH_Drawing_TextStyle* style, uint32_t color)
```

**Description**

Sets the color for a text style.

<!--Device-void OH_Drawing_SetTextStyleColor(OH_Drawing_TextStyle* style, uint32_t color)--><!--Device-void OH_Drawing_SetTextStyleColor(OH_Drawing_TextStyle* style, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| uint32_t color | Text color in ARGB format. For example, an input parameter of 0xFFFF0000 indicates opaque red. |

### OH_Drawing_SetTextStyleFontSize()

```c
void OH_Drawing_SetTextStyleFontSize(OH_Drawing_TextStyle* style, double fontSize)
```

**Description**

Sets the font size for a text style.

<!--Device-void OH_Drawing_SetTextStyleFontSize(OH_Drawing_TextStyle* style, double fontSize)--><!--Device-void OH_Drawing_SetTextStyleFontSize(OH_Drawing_TextStyle* style, double fontSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double fontSize | Font size, in physical pixels (px). |

### OH_Drawing_SetTextStyleFontWeight()

```c
void OH_Drawing_SetTextStyleFontWeight(OH_Drawing_TextStyle* style, int fontWeight)
```

**Description**

Sets the font weight. Before <!--RP1-->OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!--RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non-variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo-bold effect may be triggered when the weight value is set to semi-bold or greater.

<!--Device-void OH_Drawing_SetTextStyleFontWeight(OH_Drawing_TextStyle* style, int fontWeight)--><!--Device-void OH_Drawing_SetTextStyleFontWeight(OH_Drawing_TextStyle* style, int fontWeight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int fontWeight | Font weight. <br>For details about the available options, see [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight). |

### OH_Drawing_SetTextStyleBaseLine()

```c
void OH_Drawing_SetTextStyleBaseLine(OH_Drawing_TextStyle* style, int baseline)
```

**Description**

Sets the baseline for a text style.

<!--Device-void OH_Drawing_SetTextStyleBaseLine(OH_Drawing_TextStyle* style, int baseline)--><!--Device-void OH_Drawing_SetTextStyleBaseLine(OH_Drawing_TextStyle* style, int baseline)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int baseline | Text baseline. For details about the available options, see [OH_Drawing_TextBaseline](capi-drawing-text-typography-h.md#oh_drawing_textbaseline). |

### OH_Drawing_SetTextStyleDecoration()

```c
void OH_Drawing_SetTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)
```

**Description**

Sets the decoration for a text style. Only one decoration can be set. To add multiple decorations, use [OH_Drawing_AddTextStyleDecoration](capi-drawing-text-typography-h.md#oh_drawing_addtextstyledecoration).

<!--Device-void OH_Drawing_SetTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)--><!--Device-void OH_Drawing_SetTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int decoration | Text decoration. For details about the available options, see [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration). |

### OH_Drawing_AddTextStyleDecoration()

```c
void OH_Drawing_AddTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)
```

**Description**

Adds the decoration for a text style. Multiple decoration lines can be displayed.

<!--Device-void OH_Drawing_AddTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)--><!--Device-void OH_Drawing_AddTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int decoration | Decoration to add. The value **1** means to add an underline, **2** means to add an overline, and *<br>*4** means to add a strikethrough. You can add various decoration lines at a time via bitwise OR operations. <br>If a decoration style that is not in the [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration) enumeration is set, the original decoration is retained. |

### OH_Drawing_RemoveTextStyleDecoration()

```c
void OH_Drawing_RemoveTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)
```

**Description**

Removes the decoration for a text style.

<!--Device-void OH_Drawing_RemoveTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)--><!--Device-void OH_Drawing_RemoveTextStyleDecoration(OH_Drawing_TextStyle* style, int decoration)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int decoration | Decoration to remove. The value **1** means to remove an underline, **2** means to remove an overline, and **4** means to remove a strikethrough. You can remove various text decorations at a time via bitwise OR operations. <br>If a decoration style that is not in the [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration) enumeration is set, the original decoration is retained. |

### OH_Drawing_SetTextStyleDecorationColor()

```c
void OH_Drawing_SetTextStyleDecorationColor(OH_Drawing_TextStyle* style, uint32_t color)
```

**Description**

Sets the decoration color for a text style. If this API is not called or **color** is set to **0**, the decoration color follows the text color.

<!--Device-void OH_Drawing_SetTextStyleDecorationColor(OH_Drawing_TextStyle* style, uint32_t color)--><!--Device-void OH_Drawing_SetTextStyleDecorationColor(OH_Drawing_TextStyle* style, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| uint32_t color | Color of the decoration line, in ARGB format. For example, 0xFFFF0000 indicates opaque red. If this API is not called or color is set to 0, the decoration line color follows the text color. |

### OH_Drawing_SetTextStyleFontHeight()

```c
void OH_Drawing_SetTextStyleFontHeight(OH_Drawing_TextStyle* style, double fontHeight)
```

**Description**

Sets the line height based on the multiple of the font size.

<!--Device-void OH_Drawing_SetTextStyleFontHeight(OH_Drawing_TextStyle* style, double fontHeight)--><!--Device-void OH_Drawing_SetTextStyleFontHeight(OH_Drawing_TextStyle* style, double fontHeight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double fontHeight | Multiple of the font size. |

### OH_Drawing_SetTextStyleFontFamilies()

```c
void OH_Drawing_SetTextStyleFontFamilies(OH_Drawing_TextStyle* style, int fontFamiliesNumber, const char* fontFamilies[])
```

**Description**

Sets the font families for a text style.

<!--Device-void OH_Drawing_SetTextStyleFontFamilies(OH_Drawing_TextStyle* style, int fontFamiliesNumber, const char* fontFamilies[])--><!--Device-void OH_Drawing_SetTextStyleFontFamilies(OH_Drawing_TextStyle* style, int fontFamiliesNumber, const char* fontFamilies[])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int fontFamiliesNumber | Number of font families. A negative number is not allowed. |
| const char\* fontFamilies[] | Pointer to the font families. |

### OH_Drawing_SetTextStyleFontStyle()

```c
void OH_Drawing_SetTextStyleFontStyle(OH_Drawing_TextStyle* style, int fontStyle)
```

**Description**

Sets the font style for a text style.

<!--Device-void OH_Drawing_SetTextStyleFontStyle(OH_Drawing_TextStyle* style, int fontStyle)--><!--Device-void OH_Drawing_SetTextStyleFontStyle(OH_Drawing_TextStyle* style, int fontStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int fontStyle | Font style. The value **1** indicates italic, **2** indicates oblique, and **0** or other values indicate non-italic. For details, see the [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle) enum. |

### OH_Drawing_SetTextStyleLocale()

```c
void OH_Drawing_SetTextStyleLocale(OH_Drawing_TextStyle* style, const char* locale)
```

**Description**

Sets the locale for a text style.

<!--Device-void OH_Drawing_SetTextStyleLocale(OH_Drawing_TextStyle* style, const char* locale)--><!--Device-void OH_Drawing_SetTextStyleLocale(OH_Drawing_TextStyle* style, const char* locale)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| const char\* locale | Language type. The data type is a pointer to char. The format follows the BCP 47 language tag standard. For example, 'en' represents English, 'zh-Hans' represents Simplified Chinese, and 'zh-Hant' represents Traditional Chinese. If not specified, the default locale is 'zh-Hans'. |

### OH_Drawing_SetTextStyleForegroundBrush()

```c
void OH_Drawing_SetTextStyleForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)
```

**Description**

Sets the foreground brush for a text style.

<!--Device-void OH_Drawing_SetTextStyleForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)--><!--Device-void OH_Drawing_SetTextStyleForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* foregroundBrush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object, which is obtained from [OH_Drawing_BrushCreate](capi-drawing-brush-h.md#oh_drawing_brushcreate). |

### OH_Drawing_TextStyleGetForegroundBrush()

```c
void OH_Drawing_TextStyleGetForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)
```

**Description**

Obtains the foreground brush of a text style.

<!--Device-void OH_Drawing_TextStyleGetForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)--><!--Device-void OH_Drawing_TextStyleGetForegroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* foregroundBrush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* foregroundBrush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object, which is obtained from [OH_Drawing_BrushCreate](capi-drawing-brush-h.md#oh_drawing_brushcreate). |

### OH_Drawing_SetTextStyleForegroundPen()

```c
void OH_Drawing_SetTextStyleForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)
```

**Description**

Sets the foreground pen for a text style.

<!--Device-void OH_Drawing_SetTextStyleForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)--><!--Device-void OH_Drawing_SetTextStyleForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* foregroundPen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object, which is obtained from [OH_Drawing_PenCreate](capi-drawing-pen-h.md#oh_drawing_pencreate). |

### OH_Drawing_TextStyleGetForegroundPen()

```c
void OH_Drawing_TextStyleGetForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)
```

**Description**

Obtains the foreground pen of a text style.

<!--Device-void OH_Drawing_TextStyleGetForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)--><!--Device-void OH_Drawing_TextStyleGetForegroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* foregroundPen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* foregroundPen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object, which is obtained from [OH_Drawing_PenCreate](capi-drawing-pen-h.md#oh_drawing_pencreate). |

### OH_Drawing_SetTextStyleBackgroundBrush()

```c
void OH_Drawing_SetTextStyleBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)
```

**Description**

Sets the background brush for a text style.

<!--Device-void OH_Drawing_SetTextStyleBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)--><!--Device-void OH_Drawing_SetTextStyleBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* backgroundBrush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object, which is obtained from [OH_Drawing_BrushCreate](capi-drawing-brush-h.md#oh_drawing_brushcreate). |

### OH_Drawing_TextStyleGetBackgroundBrush()

```c
void OH_Drawing_TextStyleGetBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)
```

**Description**

Obtains the background brush of a text style.

<!--Device-void OH_Drawing_TextStyleGetBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)--><!--Device-void OH_Drawing_TextStyleGetBackgroundBrush(OH_Drawing_TextStyle* style, OH_Drawing_Brush* backgroundBrush)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)\* backgroundBrush | Pointer to the [OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md) object, which is obtained from [OH_Drawing_BrushCreate](capi-drawing-brush-h.md#oh_drawing_brushcreate). |

### OH_Drawing_SetTextStyleBackgroundPen()

```c
void OH_Drawing_SetTextStyleBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)
```

**Description**

Sets the background pen for a text style.

<!--Device-void OH_Drawing_SetTextStyleBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)--><!--Device-void OH_Drawing_SetTextStyleBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* backgroundPen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object, which is obtained from [OH_Drawing_PenCreate](capi-drawing-pen-h.md#oh_drawing_pencreate). |

### OH_Drawing_TextStyleGetBackgroundPen()

```c
void OH_Drawing_TextStyleGetBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)
```

**Description**

Obtains the background pen of a text style.

<!--Device-void OH_Drawing_TextStyleGetBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)--><!--Device-void OH_Drawing_TextStyleGetBackgroundPen(OH_Drawing_TextStyle* style, OH_Drawing_Pen* backgroundPen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)\* backgroundPen | Pointer to the [OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md) object, which is obtained from [OH_Drawing_PenCreate](capi-drawing-pen-h.md#oh_drawing_pencreate). |

### OH_Drawing_CreateTypographyHandler()

```c
OH_Drawing_TypographyCreate* OH_Drawing_CreateTypographyHandler(OH_Drawing_TypographyStyle* style, OH_Drawing_FontCollection* fontCollection)
```

**Description**

Creates an **OH_Drawing_TypographyCreate** object. Release this pointer by calling [OH_Drawing_DestroyTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_destroytypographyhandler) when this object is no longer needed. You are advised to use the [OH_Drawing_CreateSharedFontCollection](capi-drawing-font-collection-h.md#oh_drawing_createsharedfontcollection) function to create an [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object.

<!--Device-OH_Drawing_TypographyCreate* OH_Drawing_CreateTypographyHandler(OH_Drawing_TypographyStyle* style, OH_Drawing_FontCollection* fontCollection)--><!--Device-OH_Drawing_TypographyCreate* OH_Drawing_CreateTypographyHandler(OH_Drawing_TypographyStyle* style, OH_Drawing_FontCollection* fontCollection)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* fontCollection | Pointer to the [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md) object, which is obtained from [OH_Drawing_CreateFontCollection](capi-drawing-font-collection-h.md#oh_drawing_createfontcollection). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate\*](capi-drawing-oh-drawing-typographycreate.md) | Pointer to the **OH_Drawing_TypographyCreate** object created. |

### OH_Drawing_DestroyTypographyHandler()

```c
void OH_Drawing_DestroyTypographyHandler(OH_Drawing_TypographyCreate* handler)
```

**Description**

Destroys an **OH_Drawing_TypographyCreate** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyTypographyHandler(OH_Drawing_TypographyCreate* handler)--><!--Device-void OH_Drawing_DestroyTypographyHandler(OH_Drawing_TypographyCreate* handler)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |

### OH_Drawing_TypographyHandlerPushTextStyle()

```c
void OH_Drawing_TypographyHandlerPushTextStyle(OH_Drawing_TypographyCreate* handler, OH_Drawing_TextStyle* style)
```

**Description**

Pushes a text style into the text style stack. Any text added afterward will use the style currently on top of the stack.

<!--Device-void OH_Drawing_TypographyHandlerPushTextStyle(OH_Drawing_TypographyCreate* handler, OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_TypographyHandlerPushTextStyle(OH_Drawing_TypographyCreate* handler, OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_TypographyHandlerAddText()

```c
void OH_Drawing_TypographyHandlerAddText(OH_Drawing_TypographyCreate* handler, const char* text)
```

**Description**

Adds text.

<!--Device-void OH_Drawing_TypographyHandlerAddText(OH_Drawing_TypographyCreate* handler, const char* text)--><!--Device-void OH_Drawing_TypographyHandlerAddText(OH_Drawing_TypographyCreate* handler, const char* text)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |
| const char\* text | Pointer to the text content. |

### OH_Drawing_TypographyHandlerPopTextStyle()

```c
void OH_Drawing_TypographyHandlerPopTextStyle(OH_Drawing_TypographyCreate* handler)
```

**Description**

Pops the top text style out of the text style stack.

<!--Device-void OH_Drawing_TypographyHandlerPopTextStyle(OH_Drawing_TypographyCreate* handler)--><!--Device-void OH_Drawing_TypographyHandlerPopTextStyle(OH_Drawing_TypographyCreate* handler)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |

### OH_Drawing_CreateTypography()

```c
OH_Drawing_Typography* OH_Drawing_CreateTypography(OH_Drawing_TypographyCreate* handler)
```

**Description**

Creates an **OH_Drawing_Typography** object. Release this pointer by calling [OH_Drawing_DestroyTypography](capi-drawing-text-typography-h.md#oh_drawing_destroytypography) when this object is no longer needed.

<!--Device-OH_Drawing_Typography* OH_Drawing_CreateTypography(OH_Drawing_TypographyCreate* handler)--><!--Device-OH_Drawing_Typography* OH_Drawing_CreateTypography(OH_Drawing_TypographyCreate* handler)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Typography\*](capi-drawing-oh-drawing-typography.md) | Pointer to the **OH_Drawing_Typography** object created. |

### OH_Drawing_DestroyTypography()

```c
void OH_Drawing_DestroyTypography(OH_Drawing_Typography* typography)
```

**Description**

Destroys an **OH_Drawing_Typography** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyTypography(OH_Drawing_Typography* typography)--><!--Device-void OH_Drawing_DestroyTypography(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

### OH_Drawing_TypographyLayout()

```c
void OH_Drawing_TypographyLayout(OH_Drawing_Typography* typography, double maxWidth)
```

**Description**

Performs layout calculation on the typography object and wraps text based on the specified maximum width. After this API is called, the properties of the typography object can be correctly obtained.

<!--Device-void OH_Drawing_TypographyLayout(OH_Drawing_Typography* typography, double maxWidth)--><!--Device-void OH_Drawing_TypographyLayout(OH_Drawing_Typography* typography, double maxWidth)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| double maxWidth | Maximum width of a single line in text typography, in physical pixels (px). The value must be greater than 0. |

### OH_Drawing_TypographyPaint()

```c
void OH_Drawing_TypographyPaint(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, double positionX, double positionY)
```

**Description**

Draws text from the upper left corner at a specified position. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and applied.

<!--Device-void OH_Drawing_TypographyPaint(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, double positionX, double positionY)--><!--Device-void OH_Drawing_TypographyPaint(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, double positionX, double positionY)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 8

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_Canvas](capi-drawing-oh-drawing-canvas.md)\* canvas | Pointer to the **OH_Drawing_Canvas** object, which is obtained from [OH_Drawing_CanvasCreate](capi-drawing-canvas-h.md#oh_drawing_canvascreate). |
| double positionX | Horizontal coordinate of the starting position for text drawing (that is, the x-coordinate of the upper left corner of the text area), in physical pixels (px). The upper left corner of the canvas serves as the coordinate origin, with the positive direction to the right. |
| double positionY | Vertical coordinate of the starting position for text drawing (that is, the y-coordinate of the upper left corner of the text area), in physical pixels (px). The upper left corner of the canvas serves as the coordinate origin, with the positive direction downward. |

### OH_Drawing_TypographyPaintOnPath()

```c
void OH_Drawing_TypographyPaintOnPath(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, OH_Drawing_Path* path, double hOffset, double vOffset)
```

**Description**

Draws text along a specified path. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and takes effect. It is recommended to use [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines) to set the maximum number of lines to 1 to avoid overlapping issues caused by text width exceeding the typography width.

<!--Device-void OH_Drawing_TypographyPaintOnPath(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, OH_Drawing_Path* path, double hOffset, double vOffset)--><!--Device-void OH_Drawing_TypographyPaintOnPath(OH_Drawing_Typography* typography, OH_Drawing_Canvas* canvas, OH_Drawing_Path* path, double hOffset, double vOffset)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_Canvas](capi-drawing-oh-drawing-canvas.md)\* canvas | Pointer to the **OH_Drawing_Canvas** object, which is obtained from [OH_Drawing_CanvasCreate](capi-drawing-canvas-h.md#oh_drawing_canvascreate). |
| [OH_Drawing_Path](capi-drawing-oh-drawing-path.md)\* path | Pointer to the **OH_Drawing_Path** object, which is obtained from [OH_Drawing_PathCreate](capi-drawing-path-h.md#oh_drawing_pathcreate). |
| double hOffset | Horizontal offset, in physical pixels (px). The horizontal offset of the text along the path (X-axis), positive to the right and negative to the left. |
| double vOffset | Vertical offset, in physical pixels (px). The vertical offset of the text along the path (Y-axis), positive downward and negative upward. |

### OH_Drawing_TypographyLayoutWithConstraintsWithBuffer()

```c
OH_Drawing_RectSize OH_Drawing_TypographyLayoutWithConstraintsWithBuffer(OH_Drawing_Typography* typography, OH_Drawing_RectSize constraintsRect, OH_Drawing_Array** fitStrRangeArr, size_t* fitStrRangeArrayLen)
```

**Description**

Arranges the text in the constraint rectangle.

<!--Device-OH_Drawing_RectSize OH_Drawing_TypographyLayoutWithConstraintsWithBuffer(OH_Drawing_Typography* typography, OH_Drawing_RectSize constraintsRect, OH_Drawing_Array** fitStrRangeArr, size_t* fitStrRangeArrayLen)--><!--Device-OH_Drawing_RectSize OH_Drawing_TypographyLayoutWithConstraintsWithBuffer(OH_Drawing_Typography* typography, OH_Drawing_RectSize constraintsRect, OH_Drawing_Array** fitStrRangeArr, size_t* fitStrRangeArrayLen)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_RectSize](capi-drawing-oh-drawing-rectsize.md) constraintsRect | Height and width of the constrained layout. |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\*\* fitStrRangeArr | As an output parameter, it contains the character range of the paragraph text that is actually contained. Pointer to array object [OH_Drawing_Array](capi-drawing-oh-drawing-array.md). <br>Releases the memory through [OH_Drawing_ReleaseArrayBuffer](capi-drawing-text-typography-h.md#oh_drawing_releasearraybuffer). |
| size_t\* fitStrRangeArrayLen | As an output parameter, it indicates the size of the contained string array. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_RectSize](capi-drawing-oh-drawing-rectsize.md) | Actual text size after layout, including width and height information. |

### OH_Drawing_GetRangeByArrayIndex()

```c
OH_Drawing_Range* OH_Drawing_GetRangeByArrayIndex(OH_Drawing_Array* array, size_t index)
```

**Description**

Obtains the pointer to the OH_Drawing_Range object based on the array index.

<!--Device-OH_Drawing_Range* OH_Drawing_GetRangeByArrayIndex(OH_Drawing_Array* array, size_t index)--><!--Device-OH_Drawing_Range* OH_Drawing_GetRangeByArrayIndex(OH_Drawing_Array* array, size_t index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\* array | Pointer to array object [OH_Drawing_Array](capi-drawing-oh-drawing-array.md). |
| size_t index | Index of the target [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object in the array. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Range\*](capi-drawing-oh-drawing-range.md) | Returns the pointer to the OH_Drawing_Range object. |

### OH_Drawing_ReleaseArrayBuffer()

```c
OH_Drawing_ErrorCode OH_Drawing_ReleaseArrayBuffer(OH_Drawing_Array* array)
```

**Description**

Releases the memory occupied by the [OH_Drawing_Array](capi-drawing-oh-drawing-array.md) object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_ReleaseArrayBuffer(OH_Drawing_Array* array)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_ReleaseArrayBuffer(OH_Drawing_Array* array)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\* array | Pointer to array object [OH_Drawing_Array](capi-drawing-oh-drawing-array.md). <br>Supported array types: <br>Array of full font names, which is obtained through [OH_Drawing_GetSystemFontFullNamesByType](capi-drawing-text-font-descriptor-h.md#oh_drawing_getsystemfontfullnamesbytype). <br>Array of text lines, which is obtained through [OH_Drawing_TypographyGetTextLines](capi-drawing-text-line-h.md#oh_drawing_typographygettextlines). <br>Array of string indexes, which is obtained through [OH_Drawing_GetRunStringIndices](capi-drawing-text-run-h.md#oh_drawing_getrunstringindices). <br>Array of rectangles, which is obtained through [OH_Drawing_RectCreateArray](capi-drawing-rect-h.md#oh_drawing_rectcreatearray). <br>Array of font descriptors, which is obtained through [OH_Drawing_GetFontFullDescriptorsFromStream](capi-drawing-text-font-descriptor-h.md#oh_drawing_getfontfulldescriptorsfromstream) or [OH_Drawing_GetFontFullDescriptorsFromPath](capi-drawing-text-font-descriptor-h.md#oh_drawing_getfontfulldescriptorsfrompath). <br>Array of text ranges, which is obtained through [OH_Drawing_TypographyLayoutWithConstraintsWithBuffer](capi-drawing-text-typography-h.md#oh_drawing_typographylayoutwithconstraintswithbuffer). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns the execution result. <br>**OH_DRAWING_SUCCESS** if the operation is successful. <br>**OH_DRAWING_ERROR_INCORRECT_PARAMETER** if array is a null pointer or the type is not supported. |

### OH_Drawing_TypographyGetMaxWidth()

```c
double OH_Drawing_TypographyGetMaxWidth(OH_Drawing_Typography* typography)
```

**Description**

Obtains the typography width set by the user. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetMaxWidth(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetMaxWidth(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Maximum width, in physical pixels (px). |

### OH_Drawing_TypographyGetHeight()

```c
double OH_Drawing_TypographyGetHeight(OH_Drawing_Typography* typography)
```

**Description**

Obtains the overall height of a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetHeight(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetHeight(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Returns the height, in physical pixels (px). |

### OH_Drawing_TypographyGetLongestLine()

```c
double OH_Drawing_TypographyGetLongestLine(OH_Drawing_Typography* typography)
```

**Description**

Obtains the width of the longest line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. You are advised to round up the return value. If the text content is empty, **0.0** is returned.

<!--Device-double OH_Drawing_TypographyGetLongestLine(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetLongestLine(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Longest line width, in physical pixels (px). |

### OH_Drawing_TypographyGetLongestLineWithIndent()

```c
double OH_Drawing_TypographyGetLongestLineWithIndent(OH_Drawing_Typography* typography)
```

**Description**

Obtains the width of the longest line of a typography object, including its indentation. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. You are advised to round up the return value. If the text content is empty, **0.0** is returned.

<!--Device-double OH_Drawing_TypographyGetLongestLineWithIndent(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetLongestLineWithIndent(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Returns the width of the longest line (including the current line indent), in physical pixels (px). |

### OH_Drawing_TypographyGetMinIntrinsicWidth()

```c
double OH_Drawing_TypographyGetMinIntrinsicWidth(OH_Drawing_Typography* typography)
```

**Description**

Obtains the minimum intrinsic width in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetMinIntrinsicWidth(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetMinIntrinsicWidth(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Minimum intrinsic width, in physical pixels (px). |

### OH_Drawing_TypographyGetMaxIntrinsicWidth()

```c
double OH_Drawing_TypographyGetMaxIntrinsicWidth(OH_Drawing_Typography* typography)
```

**Description**

Obtains the maximum intrinsic width in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetMaxIntrinsicWidth(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetMaxIntrinsicWidth(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Maximum intrinsic width, in physical pixels (px). |

### OH_Drawing_TypographyGetAlphabeticBaseline()

```c
double OH_Drawing_TypographyGetAlphabeticBaseline(OH_Drawing_Typography* typography)
```

**Description**

Obtains the alphabetic baseline position of the typography object. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetAlphabeticBaseline(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetAlphabeticBaseline(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Alphabetic baseline, in physical pixels (px). |

### OH_Drawing_TypographyGetIdeographicBaseline()

```c
double OH_Drawing_TypographyGetIdeographicBaseline(OH_Drawing_Typography* typography)
```

**Description**

Obtains the ideographic baseline position of the typography object. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetIdeographicBaseline(OH_Drawing_Typography* typography)--><!--Device-double OH_Drawing_TypographyGetIdeographicBaseline(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 9

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Returns the ideographic baseline, in physical pixel px. |

### OH_Drawing_TypographyHandlerAddPlaceholder()

```c
void OH_Drawing_TypographyHandlerAddPlaceholder(OH_Drawing_TypographyCreate* handler, OH_Drawing_PlaceholderSpan* span)
```

**Description**

Adds a placeholder.

<!--Device-void OH_Drawing_TypographyHandlerAddPlaceholder(OH_Drawing_TypographyCreate* handler, OH_Drawing_PlaceholderSpan* span)--><!--Device-void OH_Drawing_TypographyHandlerAddPlaceholder(OH_Drawing_TypographyCreate* handler, OH_Drawing_PlaceholderSpan* span)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |
| [OH_Drawing_PlaceholderSpan](capi-drawing-oh-drawing-placeholderspan.md)\* span | Pointer to the [OH_Drawing_PlaceholderSpan](capi-drawing-oh-drawing-placeholderspan.md) object. |

### OH_Drawing_TypographyDidExceedMaxLines()

```c
bool OH_Drawing_TypographyDidExceedMaxLines(OH_Drawing_Typography* typography)
```

**Description**

Checks whether the text in the typography object exceeds the line limit. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. It returns **false** if the line limit is not set using [OH_Drawing_SetTypographyTextMaxLines](capi-drawing-text-typography-h.md#oh_drawing_settypographytextmaxlines).

<!--Device-bool OH_Drawing_TypographyDidExceedMaxLines(OH_Drawing_Typography* typography)--><!--Device-bool OH_Drawing_TypographyDidExceedMaxLines(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if the maximum number of lines is exceeded; returns **false** otherwise. |

### OH_Drawing_TypographyGetRectsForRange()

```c
OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForRange(OH_Drawing_Typography* typography, size_t start, size_t end, OH_Drawing_RectHeightStyle heightStyle, OH_Drawing_RectWidthStyle widthStyle)
```

**Description**

Obtains text boxes in a given range of a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_TypographyDestroyTextBox](capi-drawing-text-typography-h.md#oh_drawing_typographydestroytextbox) when this object is no longer needed.

<!--Device-OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForRange(OH_Drawing_Typography* typography, size_t start, size_t end, OH_Drawing_RectHeightStyle heightStyle, OH_Drawing_RectWidthStyle widthStyle)--><!--Device-OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForRange(OH_Drawing_Typography* typography, size_t start, size_t end, OH_Drawing_RectHeightStyle heightStyle, OH_Drawing_RectWidthStyle widthStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t start | Start position. The value ranges from 0 to the text length, counted in UTF-16 code units. Must be less than end; otherwise, an empty result is returned. |
| size_t end | End position. The value ranges from 0 to the text length, counted in UTF-16 code units. If the value exceeds the text length, the text length is used. If the value is 0, an empty result is returned. |
| [OH_Drawing_RectHeightStyle](capi-drawing-text-typography-h.md#oh_drawing_rectheightstyle) heightStyle | Height style. For details about the available options, see [OH_Drawing_RectHeightStyle](capi-drawing-text-typography-h.md#oh_drawing_rectheightstyle). |
| [OH_Drawing_RectWidthStyle](capi-drawing-text-typography-h.md#oh_drawing_rectwidthstyle) widthStyle | Width style. For details about the available options, see [OH_Drawing_RectWidthStyle](capi-drawing-text-typography-h.md#oh_drawing_rectwidthstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextBox\*](capi-drawing-oh-drawing-textbox.md) | Text box in the specified range. For details, see [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md). |

### OH_Drawing_TypographyGetRectsForPlaceholders()

```c
OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForPlaceholders(OH_Drawing_Typography* typography)
```

**Description**

Obtains text boxes for placeholders in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_TypographyDestroyTextBox](capi-drawing-text-typography-h.md#oh_drawing_typographydestroytextbox) when this object is no longer needed.

<!--Device-OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForPlaceholders(OH_Drawing_Typography* typography)--><!--Device-OH_Drawing_TextBox* OH_Drawing_TypographyGetRectsForPlaceholders(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextBox\*](capi-drawing-oh-drawing-textbox.md) | Placeholder text box. The return type is [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md). |

### OH_Drawing_GetLeftFromTextBox()

```c
float OH_Drawing_GetLeftFromTextBox(OH_Drawing_TextBox* textbox, int index)
```

**Description**

Obtains the left position of a text box.

<!--Device-float OH_Drawing_GetLeftFromTextBox(OH_Drawing_TextBox* textbox, int index)--><!--Device-float OH_Drawing_GetLeftFromTextBox(OH_Drawing_TextBox* textbox, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textbox | Pointer to the **OH_Drawing_TextBox** object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |
| int index | Index of the text box. The value ranges from 0 to the number of text boxes minus 1. The number of text boxes can be obtained through [OH_Drawing_GetSizeOfTextBox](capi-drawing-text-typography-h.md#oh_drawing_getsizeoftextbox). 0.0 is returned when the index is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Left position. |

### OH_Drawing_GetRightFromTextBox()

```c
float OH_Drawing_GetRightFromTextBox(OH_Drawing_TextBox* textbox, int index)
```

**Description**

Obtains the right position of a text box.

<!--Device-float OH_Drawing_GetRightFromTextBox(OH_Drawing_TextBox* textbox, int index)--><!--Device-float OH_Drawing_GetRightFromTextBox(OH_Drawing_TextBox* textbox, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textbox | Pointer to the **OH_Drawing_TextBox** object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |
| int index | Index of the text box. The value ranges from 0 to the number of text boxes minus 1. The number of text boxes can be obtained through [OH_Drawing_GetSizeOfTextBox](capi-drawing-text-typography-h.md#oh_drawing_getsizeoftextbox). 0.0 is returned when the value is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Right position. |

### OH_Drawing_GetTopFromTextBox()

```c
float OH_Drawing_GetTopFromTextBox(OH_Drawing_TextBox* textbox, int index)
```

**Description**

Obtains the top position of a text box.

<!--Device-float OH_Drawing_GetTopFromTextBox(OH_Drawing_TextBox* textbox, int index)--><!--Device-float OH_Drawing_GetTopFromTextBox(OH_Drawing_TextBox* textbox, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textbox | Pointer to the **OH_Drawing_TextBox** object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |
| int index | Index of the text box. The value ranges from 0 to the number of text boxes minus 1. The number of text boxes can be obtained through [OH_Drawing_GetSizeOfTextBox](capi-drawing-text-typography-h.md#oh_drawing_getsizeoftextbox). 0.0 is returned when the value is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Top position. |

### OH_Drawing_GetBottomFromTextBox()

```c
float OH_Drawing_GetBottomFromTextBox(OH_Drawing_TextBox* textbox, int index)
```

**Description**

Obtains the bottom position of a text box.

<!--Device-float OH_Drawing_GetBottomFromTextBox(OH_Drawing_TextBox* textbox, int index)--><!--Device-float OH_Drawing_GetBottomFromTextBox(OH_Drawing_TextBox* textbox, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textbox | Pointer to the **OH_Drawing_TextBox** object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |
| int index | Index of the text box. The value ranges from 0 to the number of text boxes minus 1. The number of text boxes can be obtained through [OH_Drawing_GetSizeOfTextBox](capi-drawing-text-typography-h.md#oh_drawing_getsizeoftextbox). 0.0 is returned when the value is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Bottom position. |

### OH_Drawing_GetTextDirectionFromTextBox()

```c
int OH_Drawing_GetTextDirectionFromTextBox(OH_Drawing_TextBox* textbox, int index)
```

**Description**

Obtains the text direction of a text box.

<!--Device-int OH_Drawing_GetTextDirectionFromTextBox(OH_Drawing_TextBox* textbox, int index)--><!--Device-int OH_Drawing_GetTextDirectionFromTextBox(OH_Drawing_TextBox* textbox, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textbox | Pointer to the [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md) object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |
| int index | Index of the text box. The value ranges from 0 to the number of text boxes minus 1. The number of text boxes can be obtained through [OH_Drawing_GetSizeOfTextBox](capi-drawing-text-typography-h.md#oh_drawing_getsizeoftextbox). If the index is out of range, 0 is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Text direction. |

### OH_Drawing_GetSizeOfTextBox()

```c
size_t OH_Drawing_GetSizeOfTextBox(OH_Drawing_TextBox* textBox)
```

**Description**

Obtains the number of text boxes.

<!--Device-size_t OH_Drawing_GetSizeOfTextBox(OH_Drawing_TextBox* textBox)--><!--Device-size_t OH_Drawing_GetSizeOfTextBox(OH_Drawing_TextBox* textBox)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textBox | Pointer to the **OH_Drawing_TextBox** object, which is obtained from [OH_Drawing_TypographyGetRectsForRange](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforrange) or [OH_Drawing_TypographyGetRectsForPlaceholders](capi-drawing-text-typography-h.md#oh_drawing_typographygetrectsforplaceholders). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Number of text boxes. |

### OH_Drawing_TypographyGetGlyphPositionAtCoordinate()

```c
OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinate(OH_Drawing_Typography* typography, double dx, double dy)
```

**Description**

Obtains the position and affinity of the glyph at the given coordinates.

<!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinate(OH_Drawing_Typography* typography, double dx, double dy)--><!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinate(OH_Drawing_Typography* typography, double dx, double dy)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Deprecated**: 18

**Replaced by**: OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| double dx | X coordinate. |
| double dy | Y coordinate. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity\*](capi-drawing-oh-drawing-positionandaffinity.md) | [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) struct that holds the position and affinity of the glyph cluster. |

### OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster()

```c
OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster(OH_Drawing_Typography* typography, double dx, double dy)
```

**Description**

Obtains the index position and affinity of the character cluster to which the text at the coordinate belongs. A character cluster refers to a group of one or more characters. When the [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) is no longer needed, use [OH_Drawing_DestroyPositionAndAffinity](capi-drawing-text-typography-h.md#oh_drawing_destroypositionandaffinity) to release the pointer to the object.

<!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster(OH_Drawing_Typography* typography, double dx, double dy)--><!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster(OH_Drawing_Typography* typography, double dx, double dy)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| double dx | X coordinate of the cursor, in px. |
| double dy | Y coordinate of the cursor, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity\*](capi-drawing-oh-drawing-positionandaffinity.md) | [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) struct that holds the position and affinity of the glyph cluster. |

### OH_Drawing_GetPositionFromPositionAndAffinity()

```c
size_t OH_Drawing_GetPositionFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)
```

**Description**

Obtains the position attribute of an **OH_Drawing_PositionAndAffinity** object.

<!--Device-size_t OH_Drawing_GetPositionFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)--><!--Device-size_t OH_Drawing_GetPositionFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md)\* positionAndAffinity | Pointer to the OH_Drawing_PositionAndAffinity object, obtained by [OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster](capi-drawing-text-typography-h.md#oh_drawing_typographygetglyphpositionatcoordinatewithcluster). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Position attribute. |

### OH_Drawing_GetAffinityFromPositionAndAffinity()

```c
int OH_Drawing_GetAffinityFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)
```

**Description**

Obtains the affinity attribute of an **OH_Drawing_PositionAndAffinity** object. The affinity determines whether the font is close to the front text or rear text.

<!--Device-int OH_Drawing_GetAffinityFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)--><!--Device-int OH_Drawing_GetAffinityFromPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md)\* positionAndAffinity | Pointer to the OH_Drawing_PositionAndAffinity object, obtained by [OH_Drawing_TypographyGetGlyphPositionAtCoordinateWithCluster](capi-drawing-text-typography-h.md#oh_drawing_typographygetglyphpositionatcoordinatewithcluster). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Affinity attribute. |

### OH_Drawing_TypographyGetWordBoundary()

```c
OH_Drawing_Range* OH_Drawing_TypographyGetWordBoundary(OH_Drawing_Typography* typography, size_t offset)
```

**Description**

Obtains the word boundary in the typography object. When the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) is no longer needed, use [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) to release the pointer to the object.

<!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetWordBoundary(OH_Drawing_Typography* typography, size_t offset)--><!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetWordBoundary(OH_Drawing_Typography* typography, size_t offset)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t offset | Word index. The value ranges from 0 to n-1, where n is the text length. If the value is out of range, the default value is returned or an exception is thrown. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Range\*](capi-drawing-oh-drawing-range.md) | [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) struct that holds the word boundary. |

### OH_Drawing_GetStartFromRange()

```c
size_t OH_Drawing_GetStartFromRange(OH_Drawing_Range* range)
```

**Description**

Obtains the start position of an **OH_Drawing_Range** object.

<!--Device-size_t OH_Drawing_GetStartFromRange(OH_Drawing_Range* range)--><!--Device-size_t OH_Drawing_GetStartFromRange(OH_Drawing_Range* range)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md)\* range | Pointer to the **OH_Drawing_Range** object, which is obtained from [OH_Drawing_TypographyGetWordBoundary](capi-drawing-text-typography-h.md#oh_drawing_typographygetwordboundary). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Start position. |

### OH_Drawing_GetEndFromRange()

```c
size_t OH_Drawing_GetEndFromRange(OH_Drawing_Range* range)
```

**Description**

Obtains the end position of an **OH_Drawing_Range** object.

<!--Device-size_t OH_Drawing_GetEndFromRange(OH_Drawing_Range* range)--><!--Device-size_t OH_Drawing_GetEndFromRange(OH_Drawing_Range* range)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md)\* range | Pointer to the **OH_Drawing_Range** object, which is obtained from [OH_Drawing_TypographyGetWordBoundary](capi-drawing-text-typography-h.md#oh_drawing_typographygetwordboundary). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | End position. |

### OH_Drawing_TypographyGetLineCount()

```c
size_t OH_Drawing_TypographyGetLineCount(OH_Drawing_Typography* typography)
```

**Description**

Obtains the number of lines in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-size_t OH_Drawing_TypographyGetLineCount(OH_Drawing_Typography* typography)--><!--Device-size_t OH_Drawing_TypographyGetLineCount(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Number of rows obtained. |

### OH_Drawing_SetTextStyleDecorationStyle()

```c
void OH_Drawing_SetTextStyleDecorationStyle(OH_Drawing_TextStyle* style, int decorationStyle)
```

**Description**

Sets the decoration style for a text style.

<!--Device-void OH_Drawing_SetTextStyleDecorationStyle(OH_Drawing_TextStyle* style, int decorationStyle)--><!--Device-void OH_Drawing_SetTextStyleDecorationStyle(OH_Drawing_TextStyle* style, int decorationStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int decorationStyle | Text decoration style. For details about the available options, see [OH_Drawing_TextDecorationStyle](capi-drawing-text-typography-h.md#oh_drawing_textdecorationstyle). |

### OH_Drawing_SetTextStyleDecorationThicknessScale()

```c
void OH_Drawing_SetTextStyleDecorationThicknessScale(OH_Drawing_TextStyle* style, double decorationThicknessScale)
```

**Description**

Sets the thickness scale factor for the decoration style of a text style.

<!--Device-void OH_Drawing_SetTextStyleDecorationThicknessScale(OH_Drawing_TextStyle* style, double decorationThicknessScale)--><!--Device-void OH_Drawing_SetTextStyleDecorationThicknessScale(OH_Drawing_TextStyle* style, double decorationThicknessScale)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double decorationThicknessScale | Thickness scaling ratio. The default value is **1**. If the value is less than or equal to 0, no decoration line is drawn. |

### OH_Drawing_SetTextStyleLetterSpacing()

```c
void OH_Drawing_SetTextStyleLetterSpacing(OH_Drawing_TextStyle* style, double letterSpacing)
```

**Description**

Sets the letter spacing for a text style.

<!--Device-void OH_Drawing_SetTextStyleLetterSpacing(OH_Drawing_TextStyle* style, double letterSpacing)--><!--Device-void OH_Drawing_SetTextStyleLetterSpacing(OH_Drawing_TextStyle* style, double letterSpacing)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double letterSpacing | Letter spacing value. A positive value increases the spacing, a negative value decreases it. The default value is **0**, in px. |

### OH_Drawing_SetTextStyleWordSpacing()

```c
void OH_Drawing_SetTextStyleWordSpacing(OH_Drawing_TextStyle* style, double wordSpacing)
```

**Description**

Sets the word spacing for a text style.

<!--Device-void OH_Drawing_SetTextStyleWordSpacing(OH_Drawing_TextStyle* style, double wordSpacing)--><!--Device-void OH_Drawing_SetTextStyleWordSpacing(OH_Drawing_TextStyle* style, double wordSpacing)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double wordSpacing | Spacing size. A positive value increases the spacing, and a negative value decreases the spacing. The default value is **0**, in px. |

### OH_Drawing_SetTextStyleHalfLeading()

```c
void OH_Drawing_SetTextStyleHalfLeading(OH_Drawing_TextStyle* style, bool halfLeading)
```

**Description**

Sets whether to enable half leading for a text style.

<!--Device-void OH_Drawing_SetTextStyleHalfLeading(OH_Drawing_TextStyle* style, bool halfLeading)--><!--Device-void OH_Drawing_SetTextStyleHalfLeading(OH_Drawing_TextStyle* style, bool halfLeading)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| bool halfLeading | Whether the half leading takes effect. **true** means yes; **false** otherwise. |

### OH_Drawing_SetTextStyleEllipsis()

```c
void OH_Drawing_SetTextStyleEllipsis(OH_Drawing_TextStyle* style, const char* ellipsis)
```

**Description**

Sets the ellipsis content for a text style.

<!--Device-void OH_Drawing_SetTextStyleEllipsis(OH_Drawing_TextStyle* style, const char* ellipsis)--><!--Device-void OH_Drawing_SetTextStyleEllipsis(OH_Drawing_TextStyle* style, const char* ellipsis)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Deprecated**: 18

**Replaced by**: OH_Drawing_SetTypographyTextEllipsis

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| const char\* ellipsis | Pointer to the ellipsis content. The data type is a pointer pointing to char. |

### OH_Drawing_SetTextStyleEllipsisModal()

```c
void OH_Drawing_SetTextStyleEllipsisModal(OH_Drawing_TextStyle* style, int ellipsisModal)
```

**Description**

Sets the ellipsis style for a text style.

<!--Device-void OH_Drawing_SetTextStyleEllipsisModal(OH_Drawing_TextStyle* style, int ellipsisModal)--><!--Device-void OH_Drawing_SetTextStyleEllipsisModal(OH_Drawing_TextStyle* style, int ellipsisModal)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Deprecated**: 18

**Replaced by**: OH_Drawing_SetTypographyTextEllipsisModal

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int ellipsisModal | Ellipsis style. For details about the available options, see [OH_Drawing_EllipsisModal](capi-drawing-text-typography-h.md#oh_drawing_ellipsismodal). |

### OH_Drawing_SetTypographyTextBreakStrategy()

```c
void OH_Drawing_SetTypographyTextBreakStrategy(OH_Drawing_TypographyStyle* style, int breakStrategy)
```

**Description**

Sets the text break strategy.

<!--Device-void OH_Drawing_SetTypographyTextBreakStrategy(OH_Drawing_TypographyStyle* style, int breakStrategy)--><!--Device-void OH_Drawing_SetTypographyTextBreakStrategy(OH_Drawing_TypographyStyle* style, int breakStrategy)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int breakStrategy | Break strategy. For details about the available options, see [OH_Drawing_BreakStrategy](capi-drawing-text-typography-h.md#oh_drawing_breakstrategy). |

### OH_Drawing_SetTypographyTextWordBreakType()

```c
void OH_Drawing_SetTypographyTextWordBreakType(OH_Drawing_TypographyStyle* style, int wordBreakType)
```

**Description**

Sets the word break type.

<!--Device-void OH_Drawing_SetTypographyTextWordBreakType(OH_Drawing_TypographyStyle* style, int wordBreakType)--><!--Device-void OH_Drawing_SetTypographyTextWordBreakType(OH_Drawing_TypographyStyle* style, int wordBreakType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int wordBreakType | Word break type. For details about the available options, see [OH_Drawing_WordBreakType](capi-drawing-text-typography-h.md#oh_drawing_wordbreaktype). |

### OH_Drawing_SetTypographyTextEllipsisModal()

```c
void OH_Drawing_SetTypographyTextEllipsisModal(OH_Drawing_TypographyStyle* style, int ellipsisModal)
```

**Description**

Sets the ellipsis style for a text style.

<!--Device-void OH_Drawing_SetTypographyTextEllipsisModal(OH_Drawing_TypographyStyle* style, int ellipsisModal)--><!--Device-void OH_Drawing_SetTypographyTextEllipsisModal(OH_Drawing_TypographyStyle* style, int ellipsisModal)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the **OH_Drawing_TypographyStyle** object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int ellipsisModal | Ellipsis style. For details about the available options, see [OH_Drawing_EllipsisModal](capi-drawing-text-typography-h.md#oh_drawing_ellipsismodal). |

### OH_Drawing_TypographyGetLineHeight()

```c
double OH_Drawing_TypographyGetLineHeight(OH_Drawing_Typography* typography, int lineNumber)
```

**Description**

Obtains the line height in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetLineHeight(OH_Drawing_Typography* typography, int lineNumber)--><!--Device-double OH_Drawing_TypographyGetLineHeight(OH_Drawing_Typography* typography, int lineNumber)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int lineNumber | Index of the line number to obtain, starting from 0, with a maximum value of [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) - 1. 0.0 is returned when the index is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| double | Line height of the specified line, in physical pixels (px). |

### OH_Drawing_TypographyGetLineWidth()

```c
double OH_Drawing_TypographyGetLineWidth(OH_Drawing_Typography* typography, int lineNumber)
```

**Description**

Obtains the line width of a specified line. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-double OH_Drawing_TypographyGetLineWidth(OH_Drawing_Typography* typography, int lineNumber)--><!--Device-double OH_Drawing_TypographyGetLineWidth(OH_Drawing_Typography* typography, int lineNumber)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int lineNumber | Index of the line to obtain, starting from 0. The maximum value is [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) - 1. Returns 0.0 when the index is out of range. |

**Returns**:

| Type | Description |
| -- | -- |
| double | Width of the specified line, in physical pixels (px). |

### OH_Drawing_TypographyGetLineTextRange()

```c
OH_Drawing_Range* OH_Drawing_TypographyGetLineTextRange(OH_Drawing_Typography* typography, int lineNumber, bool includeSpaces)
```

**Description**

Obtains the line bounds in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. This function can only be used to obtain the bounds of existing lines. That is, the line index must start from 0, and the maximum index is [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) – 1.

<!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetLineTextRange(OH_Drawing_Typography* typography, int lineNumber, bool includeSpaces)--><!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetLineTextRange(OH_Drawing_Typography* typography, int lineNumber, bool includeSpaces)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int lineNumber | Row index. |
| bool includeSpaces | Whether the returned bounds contain spaces. The value **true** means that the bounds contain spaces, and **false** means the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Range\*](capi-drawing-oh-drawing-range.md) | Pointer to the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object. If the line index is invalid, **start** and **end** in the result value are both **0**. |

### OH_Drawing_CreateFontDescriptor()

```c
OH_Drawing_FontDescriptor* OH_Drawing_CreateFontDescriptor(void)
```

**Description**

Constructs a font descriptor object for describing detailed information about a system font. When the [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md) is no longer needed, use [OH_Drawing_DestroyFontDescriptor](capi-drawing-text-typography-h.md#oh_drawing_destroyfontdescriptor) to release the pointer to the object.

<!--Device-OH_Drawing_FontDescriptor* OH_Drawing_CreateFontDescriptor(void)--><!--Device-OH_Drawing_FontDescriptor* OH_Drawing_CreateFontDescriptor(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontDescriptor\*](capi-drawing-oh-drawing-fontdescriptor.md) | Pointer to the created [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md) object. |

### OH_Drawing_DestroyFontDescriptor()

```c
void OH_Drawing_DestroyFontDescriptor(OH_Drawing_FontDescriptor* descriptor)
```

**Description**

Destroys an **OH_Drawing_FontDescriptor** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyFontDescriptor(OH_Drawing_FontDescriptor* descriptor)--><!--Device-void OH_Drawing_DestroyFontDescriptor(OH_Drawing_FontDescriptor* descriptor)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md)\* descriptor | Pointer to the [OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md) object, which is obtained from [OH_Drawing_CreateFontDescriptor](capi-drawing-text-typography-h.md#oh_drawing_createfontdescriptor). |

### OH_Drawing_CreateFontParser()

```c
OH_Drawing_FontParser* OH_Drawing_CreateFontParser(void)
```

**Description**

Constructs a font parser object for parsing system fonts. When the [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) is no longer needed, use [OH_Drawing_DestroyFontParser](capi-drawing-text-typography-h.md#oh_drawing_destroyfontparser) to release the pointer to the object.

<!--Device-OH_Drawing_FontParser* OH_Drawing_CreateFontParser(void)--><!--Device-OH_Drawing_FontParser* OH_Drawing_CreateFontParser(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontParser\*](capi-drawing-oh-drawing-fontparser.md) | Pointer to the created [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) object. |

### OH_Drawing_DestroyFontParser()

```c
void OH_Drawing_DestroyFontParser(OH_Drawing_FontParser* parser)
```

**Description**

Destroys an **OH_Drawing_FontParser** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyFontParser(OH_Drawing_FontParser* parser)--><!--Device-void OH_Drawing_DestroyFontParser(OH_Drawing_FontParser* parser)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md)\* parser | Pointer to the [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) object, which is obtained from [OH_Drawing_CreateFontParser](capi-drawing-text-typography-h.md#oh_drawing_createfontparser). |

### OH_Drawing_FontParserGetSystemFontList()

```c
char** OH_Drawing_FontParserGetSystemFontList(OH_Drawing_FontParser* fontParser, size_t* num)
```

**Description**

Obtains the list of system font names. When the list is no longer needed, use [OH_Drawing_DestroySystemFontList](capi-drawing-text-typography-h.md#oh_drawing_destroysystemfontlist) to release the memory. This API is supported only on phones and PC/2-in-1 devices.

<!--Device-char** OH_Drawing_FontParserGetSystemFontList(OH_Drawing_FontParser* fontParser, size_t* num)--><!--Device-char** OH_Drawing_FontParserGetSystemFontList(OH_Drawing_FontParser* fontParser, size_t* num)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md)\* fontParser | Pointer to the [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) object, which is obtained from [OH_Drawing_CreateFontParser](capi-drawing-text-typography-h.md#oh_drawing_createfontparser). |
| size_t\* num | Pointer to the number of system font names. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | System font list. |

### OH_Drawing_DestroySystemFontList()

```c
void OH_Drawing_DestroySystemFontList(char** fontList, size_t num)
```

**Description**

Reclaims the memory occupied by the system font list.

<!--Device-void OH_Drawing_DestroySystemFontList(char** fontList, size_t num)--><!--Device-void OH_Drawing_DestroySystemFontList(char** fontList, size_t num)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| char\*\* fontList | Double pointer to the list of system font names. |
| size_t num | Number of system font names. |

### OH_Drawing_FontParserGetFontByName()

```c
OH_Drawing_FontDescriptor* OH_Drawing_FontParserGetFontByName(OH_Drawing_FontParser* fontParser, const char* name)
```

**Description**

Obtains the information about a system font based on the given system font name. This API is supported only on phones and PC/2-in-1 devices.

<!--Device-OH_Drawing_FontDescriptor* OH_Drawing_FontParserGetFontByName(OH_Drawing_FontParser* fontParser, const char* name)--><!--Device-OH_Drawing_FontDescriptor* OH_Drawing_FontParserGetFontByName(OH_Drawing_FontParser* fontParser, const char* name)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md)\* fontParser | Pointer to the [OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md) object, which is obtained from [OH_Drawing_CreateFontParser](capi-drawing-text-typography-h.md#oh_drawing_createfontparser). |
| const char\* name | Name of the system font. For details about valid system font names, see [OH_Drawing_FontParserGetSystemFontList](capi-drawing-text-typography-h.md#oh_drawing_fontparsergetsystemfontlist). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontDescriptor\*](capi-drawing-oh-drawing-fontdescriptor.md) | Pointer to the system font descriptor object. When no longer needed, use [OH_Drawing_DestroyFontDescriptor](capi-drawing-text-typography-h.md#oh_drawing_destroyfontdescriptor) to release the pointer. |

### OH_Drawing_TypographyGetLineMetrics()

```c
OH_Drawing_LineMetrics* OH_Drawing_TypographyGetLineMetrics(OH_Drawing_Typography* typography)
```

**Description**

Obtains the line metrics in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Release this pointer by calling [OH_Drawing_DestroyLineMetrics](capi-drawing-text-typography-h.md#oh_drawing_destroylinemetrics) when this object is no longer needed.

<!--Device-OH_Drawing_LineMetrics* OH_Drawing_TypographyGetLineMetrics(OH_Drawing_Typography* typography)--><!--Device-OH_Drawing_LineMetrics* OH_Drawing_TypographyGetLineMetrics(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_LineMetrics\*](capi-drawing-oh-drawing-linemetrics.md) | Pointer to the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) object. |

### OH_Drawing_LineMetricsGetSize()

```c
size_t OH_Drawing_LineMetricsGetSize(OH_Drawing_LineMetrics* lineMetrics)
```

**Description**

Obtains the number of lines.

<!--Device-size_t OH_Drawing_LineMetricsGetSize(OH_Drawing_LineMetrics* lineMetrics)--><!--Device-size_t OH_Drawing_LineMetricsGetSize(OH_Drawing_LineMetrics* lineMetrics)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md)\* lineMetrics | Pointer to the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) object, which is obtained from [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Number of lines. |

### OH_Drawing_DestroyLineMetrics()

```c
void OH_Drawing_DestroyLineMetrics(OH_Drawing_LineMetrics* lineMetrics)
```

**Description**

Destroys an **OH_Drawing_LineMetrics** object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyLineMetrics(OH_Drawing_LineMetrics* lineMetrics)--><!--Device-void OH_Drawing_DestroyLineMetrics(OH_Drawing_LineMetrics* lineMetrics)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md)\* lineMetrics | Pointer to the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) object, which is obtained from [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md). |

### OH_Drawing_TypographyGetLineMetricsAt()

```c
bool OH_Drawing_TypographyGetLineMetricsAt(OH_Drawing_Typography* typography, int lineNumber, OH_Drawing_LineMetrics* lineMetric)
```

**Description**

Obtains the position information of a specified line in the typography object. For details, see the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) struct. This API must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-bool OH_Drawing_TypographyGetLineMetricsAt(OH_Drawing_Typography* typography, int lineNumber, OH_Drawing_LineMetrics* lineMetric)--><!--Device-bool OH_Drawing_TypographyGetLineMetricsAt(OH_Drawing_Typography* typography, int lineNumber, OH_Drawing_LineMetrics* lineMetric)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int lineNumber | Index of the line to obtain, starting from 0 and up to [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) - 1. Returns false when the index is out of range. |
| [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md)\* lineMetric | Pointer to the line metrics object [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md), used as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the metrics of the given line is obtained. **true** means yes; **false** otherwise. |

### OH_Drawing_SetTypographyTextEllipsis()

```c
void OH_Drawing_SetTypographyTextEllipsis(OH_Drawing_TypographyStyle* style, const char* ellipsis)
```

**Description**

Sets the ellipsis text for a typography style.

<!--Device-void OH_Drawing_SetTypographyTextEllipsis(OH_Drawing_TypographyStyle* style, const char* ellipsis)--><!--Device-void OH_Drawing_SetTypographyTextEllipsis(OH_Drawing_TypographyStyle* style, const char* ellipsis)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| const char\* ellipsis | Ellipsis text. |

### OH_Drawing_SetTypographyTextLocale()

```c
void OH_Drawing_SetTypographyTextLocale(OH_Drawing_TypographyStyle* style, const char* locale)
```

**Description**

Sets the locale for a typography style.

<!--Device-void OH_Drawing_SetTypographyTextLocale(OH_Drawing_TypographyStyle* style, const char* locale)--><!--Device-void OH_Drawing_SetTypographyTextLocale(OH_Drawing_TypographyStyle* style, const char* locale)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| const char\* locale | Locale. The data type is a pointer to char. The format follows the BCP 47 language tag standard, for example, 'en' for English, 'zh-Hans' for Simplified Chinese, and 'zh-Hant' for Traditional Chinese. If not specified, the default locale is 'zh-Hans'. |

### OH_Drawing_SetTypographyTextSplitRatio()

```c
void OH_Drawing_SetTypographyTextSplitRatio(OH_Drawing_TypographyStyle* style, float textSplitRatio)
```

**Description**

Sets the text division ratio, which is used to determine the cursor position within a glyph when tapping to locate a character.

<!--Device-void OH_Drawing_SetTypographyTextSplitRatio(OH_Drawing_TypographyStyle* style, float textSplitRatio)--><!--Device-void OH_Drawing_SetTypographyTextSplitRatio(OH_Drawing_TypographyStyle* style, float textSplitRatio)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| float textSplitRatio | Text split ratio. The value range is [0, 1], and the default value is 0.5. When mapping click coordinates to character positions, this is the threshold within a glyph for determining whether the position belongs to the current character or the next character. A larger value favors the current character, and a smaller value favors the next character. |

### OH_Drawing_TypographyGetTextStyle()

```c
OH_Drawing_TextStyle* OH_Drawing_TypographyGetTextStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the default text style of a typography style.

<!--Device-OH_Drawing_TextStyle* OH_Drawing_TypographyGetTextStyle(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TextStyle* OH_Drawing_TypographyGetTextStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextStyle\*](capi-drawing-oh-drawing-textstyle.md) | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. Release this pointer by calling [OH_Drawing_DestroyTextStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytextstyle) when this object is no longer needed. |

### OH_Drawing_TypographyGetEffectiveAlignment()

```c
int OH_Drawing_TypographyGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text alignment mode.

<!--Device-int OH_Drawing_TypographyGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)--><!--Device-int OH_Drawing_TypographyGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Deprecated**: 18

**Replaced by**: OH_Drawing_TypographyStyleGetEffectiveAlignment

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Text alignment mode. |

### OH_Drawing_TypographyIsLineUnlimited()

```c
bool OH_Drawing_TypographyIsLineUnlimited(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether the maximum number of lines is limited for text.

<!--Device-bool OH_Drawing_TypographyIsLineUnlimited(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyIsLineUnlimited(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the text has a maximum line limit. The value **true** means there is no maximum line limit, and ** false** means there is a maximum line limit. |

### OH_Drawing_TypographyIsEllipsized()

```c
bool OH_Drawing_TypographyIsEllipsized(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether an ellipsis is configured for a typography style.

<!--Device-bool OH_Drawing_TypographyIsEllipsized(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyIsEllipsized(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether ellipsis is configured for the specified typography style. **true** means yes; **false** otherwise. |

### OH_Drawing_SetTypographyTextStyle()

```c
void OH_Drawing_SetTypographyTextStyle(OH_Drawing_TypographyStyle* handler, OH_Drawing_TextStyle* style)
```

**Description**

Sets a text style.

<!--Device-void OH_Drawing_SetTypographyTextStyle(OH_Drawing_TypographyStyle* handler, OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_SetTypographyTextStyle(OH_Drawing_TypographyStyle* handler, OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* handler | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_TextStyleGetFontMetrics()

```c
bool OH_Drawing_TextStyleGetFontMetrics(OH_Drawing_Typography* typography, OH_Drawing_TextStyle* style, OH_Drawing_Font_Metrics* fontmetrics)
```

**Description**

Obtains the font metrics of a text style.

<!--Device-bool OH_Drawing_TextStyleGetFontMetrics(OH_Drawing_Typography* typography, OH_Drawing_TextStyle* style, OH_Drawing_Font_Metrics* fontmetrics)--><!--Device-bool OH_Drawing_TextStyleGetFontMetrics(OH_Drawing_Typography* typography, OH_Drawing_TextStyle* style, OH_Drawing_Font_Metrics* fontmetrics)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md)\* fontmetrics | Pointer to the [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md) object, which is obtained from [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the font attributes are obtained. **true** means yes; **false** otherwise. |

### OH_Drawing_TypographyGetLineInfo()

```c
bool OH_Drawing_TypographyGetLineInfo(OH_Drawing_Typography* typography, int lineNumber, bool oneLine, bool includeWhitespace, OH_Drawing_LineMetrics* drawingLineMetrics)
```

**Description**

Obtains the metrics of a given line or the metrics of the first character in a given line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called.

<!--Device-bool OH_Drawing_TypographyGetLineInfo(OH_Drawing_Typography* typography, int lineNumber, bool oneLine, bool includeWhitespace, OH_Drawing_LineMetrics* drawingLineMetrics)--><!--Device-bool OH_Drawing_TypographyGetLineInfo(OH_Drawing_Typography* typography, int lineNumber, bool oneLine, bool includeWhitespace, OH_Drawing_LineMetrics* drawingLineMetrics)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int lineNumber | Index of the line number to obtain, starting from 0 and up to [OH_Drawing_TypographyGetLineCount](capi-drawing-text-typography-h.md#oh_drawing_typographygetlinecount) - 1. Returns false when out of range. |
| bool oneLine | Whether to obtain the metrics of the entire line. The value **true** means to obtain the metrics of the entire line, and **false** means to obtain the metrics of the first character in the line. |
| bool includeWhitespace | Whether the text width includes whitespace. The value true means whitespace is included, and false means whitespace is not included. |
| [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md)\* drawingLineMetrics | Pointer to the [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md) object, which is obtained from [OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if the metrics of the given line or the metrics of the first character in the given line is obtained; returns **false** otherwise. |

### OH_Drawing_SetTypographyTextFontWeight()

```c
void OH_Drawing_SetTypographyTextFontWeight(OH_Drawing_TypographyStyle* style, int weight)
```

**Description**

Sets the default font weight of the typography style. Before <!--RP1-->OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!--RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non- variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo- bold effect may be triggered when the weight value is set to semi-bold or greater.

<!--Device-void OH_Drawing_SetTypographyTextFontWeight(OH_Drawing_TypographyStyle* style, int weight)--><!--Device-void OH_Drawing_SetTypographyTextFontWeight(OH_Drawing_TypographyStyle* style, int weight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int weight | Font weight. <br>For details about the available options, see [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight). |

### OH_Drawing_SetTypographyTextFontStyle()

```c
void OH_Drawing_SetTypographyTextFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)
```

**Description**

Sets the default font style for a typography style.

<!--Device-void OH_Drawing_SetTypographyTextFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)--><!--Device-void OH_Drawing_SetTypographyTextFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int fontStyle | Font style. The value **1** indicates italic, and **0** or other values indicate non-italic. For details about the available options, see [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle). |

### OH_Drawing_SetTypographyTextFontFamily()

```c
void OH_Drawing_SetTypographyTextFontFamily(OH_Drawing_TypographyStyle* style, const char* fontFamily)
```

**Description**

Sets the font family name for text.

<!--Device-void OH_Drawing_SetTypographyTextFontFamily(OH_Drawing_TypographyStyle* style, const char* fontFamily)--><!--Device-void OH_Drawing_SetTypographyTextFontFamily(OH_Drawing_TypographyStyle* style, const char* fontFamily)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| const char\* fontFamily | Pointer to the name of the font family. |

### OH_Drawing_SetTypographyTextFontSize()

```c
void OH_Drawing_SetTypographyTextFontSize(OH_Drawing_TypographyStyle* style, double fontSize)
```

**Description**

Sets the font size for text.

<!--Device-void OH_Drawing_SetTypographyTextFontSize(OH_Drawing_TypographyStyle* style, double fontSize)--><!--Device-void OH_Drawing_SetTypographyTextFontSize(OH_Drawing_TypographyStyle* style, double fontSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| double fontSize | Font size (greater than 0), in px. |

### OH_Drawing_SetTypographyTextFontHeight()

```c
void OH_Drawing_SetTypographyTextFontHeight(OH_Drawing_TypographyStyle* style, double fontHeight)
```

**Description**

Sets the font height for text typography as a multiple of the current font size.

<!--Device-void OH_Drawing_SetTypographyTextFontHeight(OH_Drawing_TypographyStyle* style, double fontHeight)--><!--Device-void OH_Drawing_SetTypographyTextFontHeight(OH_Drawing_TypographyStyle* style, double fontHeight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| double fontHeight | Font height, which is a multiple of the current font size. If the value is less than 0, it is treated as 0. |

### OH_Drawing_SetTypographyTextHalfLeading()

```c
void OH_Drawing_SetTypographyTextHalfLeading(OH_Drawing_TypographyStyle* style, bool halfLeading)
```

**Description**

Sets whether to enable half leading for text.

<!--Device-void OH_Drawing_SetTypographyTextHalfLeading(OH_Drawing_TypographyStyle* style, bool halfLeading)--><!--Device-void OH_Drawing_SetTypographyTextHalfLeading(OH_Drawing_TypographyStyle* style, bool halfLeading)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool halfLeading | Whether to enable half leading. The value **true** means to enable half leading, and **false**<br>means the opposite. |

### OH_Drawing_SetTypographyTextUseLineStyle()

```c
void OH_Drawing_SetTypographyTextUseLineStyle(OH_Drawing_TypographyStyle* style, bool useLineStyle)
```

**Description**

Sets whether to enable the text line style.

<!--Device-void OH_Drawing_SetTypographyTextUseLineStyle(OH_Drawing_TypographyStyle* style, bool useLineStyle)--><!--Device-void OH_Drawing_SetTypographyTextUseLineStyle(OH_Drawing_TypographyStyle* style, bool useLineStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool useLineStyle | Whether to enable the line style. The value **true** means to enable the line style, and **false*<br> means the opposite. |

### OH_Drawing_SetTypographyTextLineStyleFontWeight()

```c
void OH_Drawing_SetTypographyTextLineStyleFontWeight(OH_Drawing_TypographyStyle* style, int weight)
```

**Description**

Sets the font weight of the text style in the strut style of the typography style. Before <!--RP1--> OpenHarmony 6.1<!--RP1End-->, only variable fonts in system fonts support font weight adjustment. Starting from <!-- RP1-->OpenHarmony 6.1<!--RP1End-->, both system fonts and variable fonts in third-party registered fonts support font weight adjustment. For non-variable fonts, the font weight does not change when the weight value is set to less than semi-bold, and a pseudo-bold effect may be triggered when the weight value is set to semi-bold or greater.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleFontWeight(OH_Drawing_TypographyStyle* style, int weight)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleFontWeight(OH_Drawing_TypographyStyle* style, int weight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int weight | Font weight. For details about the available options, see [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight). |

### OH_Drawing_SetTypographyTextLineStyleFontStyle()

```c
void OH_Drawing_SetTypographyTextLineStyleFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)
```

**Description**

Sets the font style of the strut style in a typography style.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleFontStyle(OH_Drawing_TypographyStyle* style, int fontStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int fontStyle | Font style. For details about the available options, see [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle). |

### OH_Drawing_SetTypographyTextLineStyleFontFamilies()

```c
void OH_Drawing_SetTypographyTextLineStyleFontFamilies(OH_Drawing_TypographyStyle* style, int fontFamiliesNumber, const char* fontFamilies[])
```

**Description**

Sets the font family of the line style for text typography.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleFontFamilies(OH_Drawing_TypographyStyle* style, int fontFamiliesNumber, const char* fontFamilies[])--><!--Device-void OH_Drawing_SetTypographyTextLineStyleFontFamilies(OH_Drawing_TypographyStyle* style, int fontFamiliesNumber, const char* fontFamilies[])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to a typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| int fontFamiliesNumber | Number of font family names. Negative values are not allowed. |
| const char\* fontFamilies[] | Pointer to an array of font family types. |

### OH_Drawing_SetTypographyTextLineStyleFontSize()

```c
void OH_Drawing_SetTypographyTextLineStyleFontSize(OH_Drawing_TypographyStyle* style, double lineStyleFontSize)
```

**Description**

Sets the font size for a text line style.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleFontSize(OH_Drawing_TypographyStyle* style, double lineStyleFontSize)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleFontSize(OH_Drawing_TypographyStyle* style, double lineStyleFontSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| double lineStyleFontSize | Font size (greater than 0), in physical pixels (px). |

### OH_Drawing_SetTypographyTextLineStyleFontHeight()

```c
void OH_Drawing_SetTypographyTextLineStyleFontHeight(OH_Drawing_TypographyStyle* style, double lineStyleFontHeight)
```

**Description**

Sets the font height of the line style for text typography as a multiple of the current font size.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleFontHeight(OH_Drawing_TypographyStyle* style, double lineStyleFontHeight)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleFontHeight(OH_Drawing_TypographyStyle* style, double lineStyleFontHeight)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| double lineStyleFontHeight | Font height. The value must be greater than 0. |

### OH_Drawing_SetTypographyTextLineStyleHalfLeading()

```c
void OH_Drawing_SetTypographyTextLineStyleHalfLeading(OH_Drawing_TypographyStyle* style, bool lineStyleHalfLeading)
```

**Description**

Sets whether to enable half leading for a text line style.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleHalfLeading(OH_Drawing_TypographyStyle* style, bool lineStyleHalfLeading)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleHalfLeading(OH_Drawing_TypographyStyle* style, bool lineStyleHalfLeading)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool lineStyleHalfLeading | Whether the half leading takes effect. **true** means yes; **false** otherwise. |

### OH_Drawing_SetTypographyTextLineStyleSpacingScale()

```c
void OH_Drawing_SetTypographyTextLineStyleSpacingScale(OH_Drawing_TypographyStyle* style, double spacingScale)
```

**Description**

Sets the spacing scale factor for a text line style.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleSpacingScale(OH_Drawing_TypographyStyle* style, double spacingScale)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleSpacingScale(OH_Drawing_TypographyStyle* style, double spacingScale)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| double spacingScale | Line style spacing scale for scaling line spacing. A value greater than 1.0 increases the line spacing, a value less than 1.0 decreases it, and 1.0 indicates the original spacing. |

### OH_Drawing_SetTypographyTextLineStyleOnly()

```c
void OH_Drawing_SetTypographyTextLineStyleOnly(OH_Drawing_TypographyStyle* style, bool lineStyleOnly)
```

**Description**

Sets whether to enable the text line style only.

<!--Device-void OH_Drawing_SetTypographyTextLineStyleOnly(OH_Drawing_TypographyStyle* style, bool lineStyleOnly)--><!--Device-void OH_Drawing_SetTypographyTextLineStyleOnly(OH_Drawing_TypographyStyle* style, bool lineStyleOnly)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool lineStyleOnly | Whether to enable the line style only. **true** means yes; **false** otherwise. |

### OH_Drawing_CreateTextShadow()

```c
OH_Drawing_TextShadow* OH_Drawing_CreateTextShadow(void)
```

**Description**

Creates a pointer to a text shadow object. When the [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) is no longer needed, use [OH_Drawing_DestroyTextShadow](capi-drawing-text-typography-h.md#oh_drawing_destroytextshadow) to release the pointer to the object.

<!--Device-OH_Drawing_TextShadow* OH_Drawing_CreateTextShadow(void)--><!--Device-OH_Drawing_TextShadow* OH_Drawing_CreateTextShadow(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextShadow\*](capi-drawing-oh-drawing-textshadow.md) | Pointer to the created text shadow object. |

### OH_Drawing_DestroyTextShadow()

```c
void OH_Drawing_DestroyTextShadow(OH_Drawing_TextShadow* shadow)
```

**Description**

Releases the memory occupied by the text shadow object.

<!--Device-void OH_Drawing_DestroyTextShadow(OH_Drawing_TextShadow* shadow)--><!--Device-void OH_Drawing_DestroyTextShadow(OH_Drawing_TextShadow* shadow)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)\* shadow | Pointer to the text shadow object [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md), obtained by [OH_Drawing_CreateTextShadow](capi-drawing-text-typography-h.md#oh_drawing_createtextshadow). |

### OH_Drawing_TextStyleGetShadows()

```c
OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadows(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the text shadow container. When the [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) is no longer needed, use [OH_Drawing_DestroyTextShadows](capi-drawing-text-typography-h.md#oh_drawing_destroytextshadows) to release the pointer to the object.

<!--Device-OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadows(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadows(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextShadow\*](capi-drawing-oh-drawing-textshadow.md) | Pointer to the text shadow container [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md). |

### OH_Drawing_TextStyleGetShadowCount()

```c
int OH_Drawing_TextStyleGetShadowCount(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the size of the text shadow container.

<!--Device-int OH_Drawing_TextStyleGetShadowCount(OH_Drawing_TextStyle* style)--><!--Device-int OH_Drawing_TextStyleGetShadowCount(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Size of the text shadow container. |

### OH_Drawing_TextStyleAddShadow()

```c
void OH_Drawing_TextStyleAddShadow(OH_Drawing_TextStyle* style, const OH_Drawing_TextShadow* shadow)
```

**Description**

Adds a text shadow element to the text shadow container.

<!--Device-void OH_Drawing_TextStyleAddShadow(OH_Drawing_TextStyle* style, const OH_Drawing_TextShadow* shadow)--><!--Device-void OH_Drawing_TextStyleAddShadow(OH_Drawing_TextStyle* style, const OH_Drawing_TextShadow* shadow)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [const OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)\* shadow | Pointer to the text shadow object [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md), created by [OH_Drawing_CreateTextShadow](capi-drawing-text-typography-h.md#oh_drawing_createtextshadow). |

### OH_Drawing_TextStyleClearShadows()

```c
void OH_Drawing_TextStyleClearShadows(OH_Drawing_TextStyle* style)
```

**Description**

Clears all elements in the text shadow container.

<!--Device-void OH_Drawing_TextStyleClearShadows(OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_TextStyleClearShadows(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_TextStyleGetShadowWithIndex()

```c
OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadowWithIndex(OH_Drawing_TextStyle* style, int index)
```

**Description**

Obtains the element at the specified index in the text shadow container.

<!--Device-OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadowWithIndex(OH_Drawing_TextStyle* style, int index)--><!--Device-OH_Drawing_TextShadow* OH_Drawing_TextStyleGetShadowWithIndex(OH_Drawing_TextStyle* style, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| int index | Subscript index, ranging from 0 to the number of shadows minus 1. The number of shadows can be obtained via [OH_Drawing_TextStyleGetShadowCount](capi-drawing-text-typography-h.md#oh_drawing_textstylegetshadowcount). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextShadow\*](capi-drawing-oh-drawing-textshadow.md) | Pointer to the text shadow object [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md). |

### OH_Drawing_TypographySetIndents()

```c
void OH_Drawing_TypographySetIndents(OH_Drawing_Typography* typography, int indentsNumber, const float indents[])
```

**Description**

Sets indents for typography. If this function is not called, texts will have no indentation applied.

<!--Device-void OH_Drawing_TypographySetIndents(OH_Drawing_Typography* typography, int indentsNumber, const float indents[])--><!--Device-void OH_Drawing_TypographySetIndents(OH_Drawing_Typography* typography, int indentsNumber, const float indents[])-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int indentsNumber | Number of indents. The value must be less than or equal to the length of the indents array to avoid display exceptions caused by access to the out-of-bounds array. |
| const float indents[] | Pointer to a floating-point array, in which each element indicates an indentation width, in px. Before calling [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) API, you need to declare and initialize the floating-point array. |

### OH_Drawing_TypographyGetIndentsWithIndex()

```c
float OH_Drawing_TypographyGetIndentsWithIndex(OH_Drawing_Typography* typography, int index)
```

**Description**

Obtains indents with a given index in a typography object. The line index starts from 0.

<!--Device-float OH_Drawing_TypographyGetIndentsWithIndex(OH_Drawing_Typography* typography, int index)--><!--Device-float OH_Drawing_TypographyGetIndentsWithIndex(OH_Drawing_Typography* typography, int index)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| int index | Subscript index of the indentation value. Returns 0.0 if index is less than 0. Returns the last indentation value if index is greater than or equal to the number of indentation values. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Value of the element corresponding to the index. |

### OH_Drawing_DestroyTextShadows()

```c
void OH_Drawing_DestroyTextShadows(OH_Drawing_TextShadow* shadow)
```

**Description**

Releases the memory occupied by the vector composed of **OH_Drawing_TextShadow** objects.

<!--Device-void OH_Drawing_DestroyTextShadows(OH_Drawing_TextShadow* shadow)--><!--Device-void OH_Drawing_DestroyTextShadows(OH_Drawing_TextShadow* shadow)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)\* shadow | Pointer to the text shadow object [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md), obtained by [OH_Drawing_CreateTextShadow](capi-drawing-text-typography-h.md#oh_drawing_createtextshadow). |

### OH_Drawing_TypographyTextSetHeightBehavior()

```c
void OH_Drawing_TypographyTextSetHeightBehavior(OH_Drawing_TypographyStyle* style, OH_Drawing_TextHeightBehavior heightMode)
```

**Description**

Sets a text height modifier pattern.

<!--Device-void OH_Drawing_TypographyTextSetHeightBehavior(OH_Drawing_TypographyStyle* style, OH_Drawing_TextHeightBehavior heightMode)--><!--Device-void OH_Drawing_TypographyTextSetHeightBehavior(OH_Drawing_TypographyStyle* style, OH_Drawing_TextHeightBehavior heightMode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) heightMode | Text height modifier mode. The value is an enumerated value of the [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) type. |

### OH_Drawing_TypographyTextGetHeightBehavior()

```c
OH_Drawing_TextHeightBehavior OH_Drawing_TypographyTextGetHeightBehavior(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text height modifier pattern.

<!--Device-OH_Drawing_TextHeightBehavior OH_Drawing_TypographyTextGetHeightBehavior(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TextHeightBehavior OH_Drawing_TypographyTextGetHeightBehavior(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) | Text height modifier mode, which is an enumerated value of the [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) type. |

### OH_Drawing_TextStyleSetBackgroundRect()

```c
void OH_Drawing_TextStyleSetBackgroundRect(OH_Drawing_TextStyle* style, const OH_Drawing_RectStyle_Info* rectStyleInfo, int styleId)
```

**Description**

Sets a background rectangle and style ID for a text style. The style ID is valid only when the background box is a rounded rectangle.

<!--Device-void OH_Drawing_TextStyleSetBackgroundRect(OH_Drawing_TextStyle* style, const OH_Drawing_RectStyle_Info* rectStyleInfo, int styleId)--><!--Device-void OH_Drawing_TextStyleSetBackgroundRect(OH_Drawing_TextStyle* style, const OH_Drawing_RectStyle_Info* rectStyleInfo, int styleId)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [const OH_Drawing_RectStyle_Info](capi-drawing-oh-drawing-rectstyle-info.md)\* rectStyleInfo | Pointer to the [OH_Drawing_RectStyle_Info](capi-drawing-oh-drawing-rectstyle-info.md) object. |
| int styleId | Style ID. The style ID is valid only when the background box is a rounded rectangle. Text processing is divided into multiple segments. Each segment has its own text style. **id** indicates the sequence number of the background box in which the segment is drawn. <br>If the ID of each segment in a row is **0**, all segments are drawn in the same background box. If a row contains segments with IDs **0** and **1**, the segment with ID **0** is drawn in a background box, and the segment with ID **1** is drawn in another background box. Other cases can be deduced in the same way. |

### OH_Drawing_TypographyHandlerAddSymbol()

```c
void OH_Drawing_TypographyHandlerAddSymbol(OH_Drawing_TypographyCreate* handler, uint32_t symbol)
```

**Description**

Adds the symbol to use in the typography creation process.

<!--Device-void OH_Drawing_TypographyHandlerAddSymbol(OH_Drawing_TypographyCreate* handler, uint32_t symbol)--><!--Device-void OH_Drawing_TypographyHandlerAddSymbol(OH_Drawing_TypographyCreate* handler, uint32_t symbol)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |
| uint32_t symbol | Symbol value. For details, see the Unicode value in the HarmonyOS Symbol library. |

### OH_Drawing_TextStyleAddFontFeature()

```c
void OH_Drawing_TextStyleAddFontFeature(OH_Drawing_TextStyle* style, const char* tag, int value)
```

**Description**

Adds a font feature for a text style.

<!--Device-void OH_Drawing_TextStyleAddFontFeature(OH_Drawing_TextStyle* style, const char* tag, int value)--><!--Device-void OH_Drawing_TextStyleAddFontFeature(OH_Drawing_TextStyle* style, const char* tag, int value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| const char\* tag | Pointer to the string identified by the keyword in the font feature key-value pair. |
| int value | Value of the font feature key-value pair. |

### OH_Drawing_TextStyleAddFontVariation()

```c
void OH_Drawing_TextStyleAddFontVariation(OH_Drawing_TextStyle* style, const char* axis, const float value)
```

**Description**

Adds a font variation. This function takes effect only when the corresponding font file (.ttf file) supports variable adjustment. Otherwise, calling this function does not take effect.

<!--Device-void OH_Drawing_TextStyleAddFontVariation(OH_Drawing_TextStyle* style, const char* axis, const float value)--><!--Device-void OH_Drawing_TextStyleAddFontVariation(OH_Drawing_TextStyle* style, const char* axis, const float value)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| const char\* axis | Pointer to the key in the font variation key-value pair. Currently, only **'wght'** is supported, indicating the font weight. |
| const float value | Value of the font variation key-value pair. Currently, the value range of **'wght'** for the default font is \[0,900\]. |

### OH_Drawing_TextStyleAddFontVariationWithNormalization()

```c
void OH_Drawing_TextStyleAddFontVariationWithNormalization(OH_Drawing_TextStyle* style, const char* axis, const float normalizedValue)
```

**Description**

Adds the normalized variable font attributes. This function takes effect only when the corresponding font file (.ttf file) supports variable adjustment.

<!--Device-void OH_Drawing_TextStyleAddFontVariationWithNormalization(OH_Drawing_TextStyle* style, const char* axis, const float normalizedValue)--><!--Device-void OH_Drawing_TextStyleAddFontVariationWithNormalization(OH_Drawing_TextStyle* style, const char* axis, const float normalizedValue)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| const char\* axis | Pointer to the key in the font variation key-value pair. |
| const float normalizedValue | Value of the font variation key-value pair. The normalized value range is [-1,1], mapping the range from the minimum value to the maximum value configured in the font file. **0** indicates the default value configured in the font file. |

### OH_Drawing_TextStyleGetFontFeatures()

```c
OH_Drawing_FontFeature* OH_Drawing_TextStyleGetFontFeatures(OH_Drawing_TextStyle* style)
```

**Description**

Obtains all the contents in a font feature map container of a text style.

<!--Device-OH_Drawing_FontFeature* OH_Drawing_TextStyleGetFontFeatures(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_FontFeature* OH_Drawing_TextStyleGetFontFeatures(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontFeature\*](capi-drawing-oh-drawing-fontfeature.md) | Pointer to the font feature struct, which stores all the contents obtained. |

### OH_Drawing_TextStyleDestroyFontFeatures()

```c
void OH_Drawing_TextStyleDestroyFontFeatures(OH_Drawing_FontFeature* fontFeature, size_t fontFeatureSize)
```

**Description**

Reclaims the memory occupied by the struct array that holds all the font features.

<!--Device-void OH_Drawing_TextStyleDestroyFontFeatures(OH_Drawing_FontFeature* fontFeature, size_t fontFeatureSize)--><!--Device-void OH_Drawing_TextStyleDestroyFontFeatures(OH_Drawing_FontFeature* fontFeature, size_t fontFeatureSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontFeature](capi-drawing-oh-drawing-fontfeature.md)\* fontFeature | Pointer to the struct array that holds all the font features, which is obtained from [OH_Drawing_TextStyleGetFontFeatures](capi-drawing-text-typography-h.md#oh_drawing_textstylegetfontfeatures). |
| size_t fontFeatureSize | Size of the struct array that holds all the font features. |

### OH_Drawing_TextStyleGetFontFeatureSize()

```c
size_t OH_Drawing_TextStyleGetFontFeatureSize(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the size of a font feature map container in a text style.

<!--Device-size_t OH_Drawing_TextStyleGetFontFeatureSize(OH_Drawing_TextStyle* style)--><!--Device-size_t OH_Drawing_TextStyleGetFontFeatureSize(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Size of a font feature map container. |

### OH_Drawing_TextStyleClearFontFeature()

```c
void OH_Drawing_TextStyleClearFontFeature(OH_Drawing_TextStyle* style)
```

**Description**

Clears all the contents in a font feature map container of a text style.

<!--Device-void OH_Drawing_TextStyleClearFontFeature(OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_TextStyleClearFontFeature(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_TextStyleSetBaselineShift()

```c
void OH_Drawing_TextStyleSetBaselineShift(OH_Drawing_TextStyle* style, double lineShift)
```

**Description**

Sets a baseline drift for a text style.

<!--Device-void OH_Drawing_TextStyleSetBaselineShift(OH_Drawing_TextStyle* style, double lineShift)--><!--Device-void OH_Drawing_TextStyleSetBaselineShift(OH_Drawing_TextStyle* style, double lineShift)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| double lineShift | Baseline offset of the text. A positive value shifts upward, and a negative value shifts downward, in px. |

### OH_Drawing_TextStyleGetBaselineShift()

```c
double OH_Drawing_TextStyleGetBaselineShift(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the baseline drift of a text style.

<!--Device-double OH_Drawing_TextStyleGetBaselineShift(OH_Drawing_TextStyle* style)--><!--Device-double OH_Drawing_TextStyleGetBaselineShift(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the **OH_Drawing_TextStyle** object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Baseline shift. |

### OH_Drawing_TextStyleGetColor()

```c
uint32_t OH_Drawing_TextStyleGetColor(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the color of a text style.

<!--Device-uint32_t OH_Drawing_TextStyleGetColor(OH_Drawing_TextStyle* style)--><!--Device-uint32_t OH_Drawing_TextStyleGetColor(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| uint32_t | Text color. |

### OH_Drawing_TextStyleGetDecorationStyle()

```c
OH_Drawing_TextDecorationStyle OH_Drawing_TextStyleGetDecorationStyle(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the decoration style of a text style.

<!--Device-OH_Drawing_TextDecorationStyle OH_Drawing_TextStyleGetDecorationStyle(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_TextDecorationStyle OH_Drawing_TextStyleGetDecorationStyle(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextDecorationStyle](capi-drawing-text-typography-h.md#oh_drawing_textdecorationstyle) | Text decoration style. For details, see [OH_Drawing_TextDecorationStyle](capi-drawing-text-typography-h.md#oh_drawing_textdecorationstyle). |

### OH_Drawing_TextStyleGetFontWeight()

```c
OH_Drawing_FontWeight OH_Drawing_TextStyleGetFontWeight(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the font weight of a text style.

<!--Device-OH_Drawing_FontWeight OH_Drawing_TextStyleGetFontWeight(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_FontWeight OH_Drawing_TextStyleGetFontWeight(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight) | Font weight. For details, see [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight). |

### OH_Drawing_TextStyleGetFontStyle()

```c
OH_Drawing_FontStyle OH_Drawing_TextStyleGetFontStyle(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the font style of a text style.

<!--Device-OH_Drawing_FontStyle OH_Drawing_TextStyleGetFontStyle(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_FontStyle OH_Drawing_TextStyleGetFontStyle(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle) | Font style. For details, see [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle). |

### OH_Drawing_TextStyleGetBaseline()

```c
OH_Drawing_TextBaseline OH_Drawing_TextStyleGetBaseline(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the baseline of a text style.

<!--Device-OH_Drawing_TextBaseline OH_Drawing_TextStyleGetBaseline(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_TextBaseline OH_Drawing_TextStyleGetBaseline(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextBaseline](capi-drawing-text-typography-h.md#oh_drawing_textbaseline) | Font baseline position. For details, see [OH_Drawing_TextBaseline](capi-drawing-text-typography-h.md#oh_drawing_textbaseline). |

### OH_Drawing_TextStyleGetFontFamilies()

```c
char** OH_Drawing_TextStyleGetFontFamilies(OH_Drawing_TextStyle* style, size_t* num)
```

**Description**

Obtains the font family name list.

<!--Device-char** OH_Drawing_TextStyleGetFontFamilies(OH_Drawing_TextStyle* style, size_t* num)--><!--Device-char** OH_Drawing_TextStyleGetFontFamilies(OH_Drawing_TextStyle* style, size_t* num)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| size_t\* num | Pointer to the number of font families. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | Pointer to the obtained font family name list. |

### OH_Drawing_TextStyleDestroyFontFamilies()

```c
void OH_Drawing_TextStyleDestroyFontFamilies(char** fontFamilies, size_t num)
```

**Description**

Reclaims the memory occupied by the font families, where **num** specifies the number of font families.

<!--Device-void OH_Drawing_TextStyleDestroyFontFamilies(char** fontFamilies, size_t num)--><!--Device-void OH_Drawing_TextStyleDestroyFontFamilies(char** fontFamilies, size_t num)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| char\*\* fontFamilies | Double pointer to the font families. |
| size_t num | Number of font families. |

### OH_Drawing_TextStyleGetFontSize()

```c
double OH_Drawing_TextStyleGetFontSize(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the font size of a text style.

<!--Device-double OH_Drawing_TextStyleGetFontSize(OH_Drawing_TextStyle* style)--><!--Device-double OH_Drawing_TextStyleGetFontSize(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Font size. |

### OH_Drawing_TextStyleGetLetterSpacing()

```c
double OH_Drawing_TextStyleGetLetterSpacing(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the letter spacing of a text style.

<!--Device-double OH_Drawing_TextStyleGetLetterSpacing(OH_Drawing_TextStyle* style)--><!--Device-double OH_Drawing_TextStyleGetLetterSpacing(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Letter spacing. |

### OH_Drawing_TextStyleGetWordSpacing()

```c
double OH_Drawing_TextStyleGetWordSpacing(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the word spacing of a text style.

<!--Device-double OH_Drawing_TextStyleGetWordSpacing(OH_Drawing_TextStyle* style)--><!--Device-double OH_Drawing_TextStyleGetWordSpacing(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Word spacing. |

### OH_Drawing_TextStyleGetFontHeight()

```c
double OH_Drawing_TextStyleGetFontHeight(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the font height of a text style.

<!--Device-double OH_Drawing_TextStyleGetFontHeight(OH_Drawing_TextStyle* style)--><!--Device-double OH_Drawing_TextStyleGetFontHeight(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Font height of a text style. |

### OH_Drawing_TextStyleGetHalfLeading()

```c
bool OH_Drawing_TextStyleGetHalfLeading(OH_Drawing_TextStyle* style)
```

**Description**

Checks whether half leading is enabled for a text style.

<!--Device-bool OH_Drawing_TextStyleGetHalfLeading(OH_Drawing_TextStyle* style)--><!--Device-bool OH_Drawing_TextStyleGetHalfLeading(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether half leading is enabled for a text style. **true** means enabled; **false** otherwise. |

### OH_Drawing_SetTypographyVerticalAlignment()

```c
void OH_Drawing_SetTypographyVerticalAlignment(OH_Drawing_TypographyStyle* style, OH_Drawing_TextVerticalAlignment align)
```

**Description**

Vertical alignment mode of the text.

<!--Device-void OH_Drawing_SetTypographyVerticalAlignment(OH_Drawing_TypographyStyle* style, OH_Drawing_TextVerticalAlignment align)--><!--Device-void OH_Drawing_SetTypographyVerticalAlignment(OH_Drawing_TypographyStyle* style, OH_Drawing_TextVerticalAlignment align)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_TextVerticalAlignment](capi-drawing-text-typography-h.md#oh_drawing_textverticalalignment) align | Vertical alignment mode of the text. The default mode is baseline alignment. For details about other options, see [OH_Drawing_TextVerticalAlignment](capi-drawing-text-typography-h.md#oh_drawing_textverticalalignment). |

### OH_Drawing_TextStyleGetLocale()

```c
const char* OH_Drawing_TextStyleGetLocale(OH_Drawing_TextStyle* style)
```

**Description**

Obtains the locale of a text style.

<!--Device-const char* OH_Drawing_TextStyleGetLocale(OH_Drawing_TextStyle* style)--><!--Device-const char* OH_Drawing_TextStyleGetLocale(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Pointer to the locale in the format of language-country. For example, zh-CN indicates Chinese (China), and en-US indicates English (United States). For details, see BCP 47. |

### OH_Drawing_SetTextStyleBadgeType()

```c
void OH_Drawing_SetTextStyleBadgeType(OH_Drawing_TextStyle* style, OH_Drawing_TextBadgeType textBadgeType)
```

**Description**

Sets whether to enable superscript or subscript for text typography. If this API is not called, superscript and subscript are disabled by default.

<!--Device-void OH_Drawing_SetTextStyleBadgeType(OH_Drawing_TextStyle* style, OH_Drawing_TextBadgeType textBadgeType)--><!--Device-void OH_Drawing_SetTextStyleBadgeType(OH_Drawing_TextStyle* style, OH_Drawing_TextBadgeType textBadgeType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_TextBadgeType](capi-drawing-text-typography-h.md#oh_drawing_textbadgetype) textBadgeType | Whether to enable superscript or subscript in text typography. TEXT_SUPERSCRIPT enables superscript, TEXT_SUBSCRIPT enables subscript, and the default value TEXT_BADGE_NONE disables both. |

### OH_Drawing_SetTextStyleFontStyleStruct()

```c
void OH_Drawing_SetTextStyleFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle, OH_Drawing_FontStyleStruct fontStyle)
```

**Description**

Sets the font style, including the font weight, width, and slant, for a text style.

<!--Device-void OH_Drawing_SetTextStyleFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle, OH_Drawing_FontStyleStruct fontStyle)--><!--Device-void OH_Drawing_SetTextStyleFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle, OH_Drawing_FontStyleStruct fontStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* drawingTextStyle | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |
| [OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md) fontStyle | Font style, including the font weight, width, and slant. |

### OH_Drawing_TextStyleGetFontStyleStruct()

```c
OH_Drawing_FontStyleStruct OH_Drawing_TextStyleGetFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle)
```

**Description**

Obtains the font style, including the font weight, width, and slant, of a text style.

<!--Device-OH_Drawing_FontStyleStruct OH_Drawing_TextStyleGetFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle)--><!--Device-OH_Drawing_FontStyleStruct OH_Drawing_TextStyleGetFontStyleStruct(OH_Drawing_TextStyle* drawingTextStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* drawingTextStyle | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md) | Returns the obtained font style object. |

### OH_Drawing_SetTypographyStyleFontStyleStruct()

```c
void OH_Drawing_SetTypographyStyleFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle, OH_Drawing_FontStyleStruct fontStyle)
```

**Description**

Sets the font style, including the font weight, width, and slant, for the default text style of a typography style.

<!--Device-void OH_Drawing_SetTypographyStyleFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle, OH_Drawing_FontStyleStruct fontStyle)--><!--Device-void OH_Drawing_SetTypographyStyleFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle, OH_Drawing_FontStyleStruct fontStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* drawingStyle | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md) fontStyle | Font style, including the font weight, width, and slant. |

### OH_Drawing_TypographyStyleGetFontStyleStruct()

```c
OH_Drawing_FontStyleStruct OH_Drawing_TypographyStyleGetFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle)
```

**Description**

Obtains the font style, including the font weight, width, and slant, of the default text style of a typography style.

<!--Device-OH_Drawing_FontStyleStruct OH_Drawing_TypographyStyleGetFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle)--><!--Device-OH_Drawing_FontStyleStruct OH_Drawing_TypographyStyleGetFontStyleStruct(OH_Drawing_TypographyStyle* drawingStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* drawingStyle | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md) | Font style, including the font weight, width, and slant. |

### OH_Drawing_TextStyleIsEqual()

```c
bool OH_Drawing_TextStyleIsEqual(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)
```

**Description**

Checks whether two text styles are equal. The word width property is not involved in the comparison.

<!--Device-bool OH_Drawing_TextStyleIsEqual(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)--><!--Device-bool OH_Drawing_TextStyleIsEqual(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the first text style. |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* comparedStyle | Pointer to the first text style. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether two text style objects are equal. **true** if the source rectangle is equal to the destination rectangle; **false** otherwise. |

### OH_Drawing_TextStyleIsEqualByFont()

```c
bool OH_Drawing_TextStyleIsEqualByFont(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)
```

**Description**

Checks whether the font style properties of two text styles are equal.

<!--Device-bool OH_Drawing_TextStyleIsEqualByFont(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)--><!--Device-bool OH_Drawing_TextStyleIsEqualByFont(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the first text style. |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* comparedStyle | Pointer to the first text style. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | true if the font style attributes of the two text style objects are equal; false otherwise. |

### OH_Drawing_TextStyleIsAttributeMatched()

```c
bool OH_Drawing_TextStyleIsAttributeMatched(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle, OH_Drawing_TextStyleType textStyleType)
```

**Description**

Checks whether two text styles have the same font style type.

<!--Device-bool OH_Drawing_TextStyleIsAttributeMatched(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle, OH_Drawing_TextStyleType textStyleType)--><!--Device-bool OH_Drawing_TextStyleIsAttributeMatched(const OH_Drawing_TextStyle* style, const OH_Drawing_TextStyle* comparedStyle, OH_Drawing_TextStyleType textStyleType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the first text style. |
| [const OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* comparedStyle | Pointer to the first text style. |
| [OH_Drawing_TextStyleType](capi-drawing-text-typography-h.md#oh_drawing_textstyletype) textStyleType | Text style types as in [OH_Drawing_TextStyleType](capi-drawing-text-typography-h.md#oh_drawing_textstyletype). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether two text styles have the same font style type. **true** means yes; **false** otherwise. |

### OH_Drawing_TextStyleSetPlaceholder()

```c
void OH_Drawing_TextStyleSetPlaceholder(OH_Drawing_TextStyle* style)
```

**Description**

Adds a placeholder.

<!--Device-void OH_Drawing_TextStyleSetPlaceholder(OH_Drawing_TextStyle* style)--><!--Device-void OH_Drawing_TextStyleSetPlaceholder(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

### OH_Drawing_TextStyleIsPlaceholder()

```c
bool OH_Drawing_TextStyleIsPlaceholder(OH_Drawing_TextStyle* style)
```

**Description**

Checks whether a placeholder is set for a text style.

<!--Device-bool OH_Drawing_TextStyleIsPlaceholder(OH_Drawing_TextStyle* style)--><!--Device-bool OH_Drawing_TextStyleIsPlaceholder(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object, which is obtained from [OH_Drawing_CreateTextStyle](capi-drawing-text-typography-h.md#oh_drawing_createtextstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Checks whether a placeholder is set for a text style. **true** means yes; **false** otherwise. |

### OH_Drawing_TypographyStyleGetEffectiveAlignment()

```c
OH_Drawing_TextAlign OH_Drawing_TypographyStyleGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text alignment mode.

<!--Device-OH_Drawing_TextAlign OH_Drawing_TypographyStyleGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TextAlign OH_Drawing_TypographyStyleGetEffectiveAlignment(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign) | Text alignment modes as in [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign). |

### OH_Drawing_TypographyStyleIsHintEnabled()

```c
bool OH_Drawing_TypographyStyleIsHintEnabled(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether font hinting is enabled for a typography style. Font hinting is used to improve the readability and appearance of small-sized text when rendering it.

<!--Device-bool OH_Drawing_TypographyStyleIsHintEnabled(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyStyleIsHintEnabled(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether to enable font hinting for a typography style. **true**: enabled; **false**: disabled. |

### OH_Drawing_GetSystemFontConfigInfo()

```c
OH_Drawing_FontConfigInfo* OH_Drawing_GetSystemFontConfigInfo(OH_Drawing_FontConfigInfoErrorCode* errorCode)
```

**Description**

Obtains the system font configuration.

<!--Device-OH_Drawing_FontConfigInfo* OH_Drawing_GetSystemFontConfigInfo(OH_Drawing_FontConfigInfoErrorCode* errorCode)--><!--Device-OH_Drawing_FontConfigInfo* OH_Drawing_GetSystemFontConfigInfo(OH_Drawing_FontConfigInfoErrorCode* errorCode)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontConfigInfoErrorCode](capi-drawing-text-typography-h.md#oh_drawing_fontconfiginfoerrorcode)\* errorCode | Error code. For details, see [OH_Drawing_FontConfigInfoErrorCode](capi-drawing-text-typography-h.md#oh_drawing_fontconfiginfoerrorcode). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontConfigInfo\*](capi-drawing-oh-drawing-fontconfiginfo.md) | Pointer to the system font configuration. When it is no longer required, call [OH_Drawing_DestroySystemFontConfigInfo](capi-drawing-text-typography-h.md#oh_drawing_destroysystemfontconfiginfo) to release the pointer to the object. |

### OH_Drawing_DestroySystemFontConfigInfo()

```c
void OH_Drawing_DestroySystemFontConfigInfo(OH_Drawing_FontConfigInfo* drawFontCfgInfo)
```

**Description**

Reclaims the memory occupied by the system font configuration.

<!--Device-void OH_Drawing_DestroySystemFontConfigInfo(OH_Drawing_FontConfigInfo* drawFontCfgInfo)--><!--Device-void OH_Drawing_DestroySystemFontConfigInfo(OH_Drawing_FontConfigInfo* drawFontCfgInfo)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_FontConfigInfo](capi-drawing-oh-drawing-fontconfiginfo.md)\* drawFontCfgInfo | Pointer to the [OH_Drawing_FontConfigInfo](capi-drawing-oh-drawing-fontconfiginfo.md) object, which is obtained from [OH_Drawing_GetSystemFontConfigInfo](capi-drawing-text-typography-h.md#oh_drawing_getsystemfontconfiginfo). |

### OH_Drawing_SetTypographyStyleTextStrutStyle()

```c
void OH_Drawing_SetTypographyStyleTextStrutStyle(OH_Drawing_TypographyStyle* style, OH_Drawing_StrutStyle* strutstyle)
```

**Description**

Sets the strut style for a typography style.

<!--Device-void OH_Drawing_SetTypographyStyleTextStrutStyle(OH_Drawing_TypographyStyle* style, OH_Drawing_StrutStyle* strutstyle)--><!--Device-void OH_Drawing_SetTypographyStyleTextStrutStyle(OH_Drawing_TypographyStyle* style, OH_Drawing_StrutStyle* strutstyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md)\* strutstyle | Pointer to the [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md) object, which is obtained from [OH_Drawing_TypographyStyleGetStrutStyle](capi-drawing-text-typography-h.md#oh_drawing_typographystylegetstrutstyle). |

### OH_Drawing_TypographyStyleDestroyStrutStyle()

```c
void OH_Drawing_TypographyStyleDestroyStrutStyle(OH_Drawing_StrutStyle* strutstyle)
```

**Description**

Reclaims the memory occupied by a strut style.

<!--Device-void OH_Drawing_TypographyStyleDestroyStrutStyle(OH_Drawing_StrutStyle* strutstyle)--><!--Device-void OH_Drawing_TypographyStyleDestroyStrutStyle(OH_Drawing_StrutStyle* strutstyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md)\* strutstyle | Pointer to the [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md) object, which is obtained from [OH_Drawing_TypographyStyleGetStrutStyle](capi-drawing-text-typography-h.md#oh_drawing_typographystylegetstrutstyle). |

### OH_Drawing_TypographyStyleGetStrutStyle()

```c
OH_Drawing_StrutStyle* OH_Drawing_TypographyStyleGetStrutStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the strut style of a typography style.

<!--Device-OH_Drawing_StrutStyle* OH_Drawing_TypographyStyleGetStrutStyle(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_StrutStyle* OH_Drawing_TypographyStyleGetStrutStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_StrutStyle\*](capi-drawing-oh-drawing-strutstyle.md) | Pointer to the [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md) object. |

### OH_Drawing_TypographyStyleStrutStyleEquals()

```c
bool OH_Drawing_TypographyStyleStrutStyleEquals(OH_Drawing_StrutStyle* from, OH_Drawing_StrutStyle* to)
```

**Description**

Checks whether two strut styles are equal.

<!--Device-bool OH_Drawing_TypographyStyleStrutStyleEquals(OH_Drawing_StrutStyle* from, OH_Drawing_StrutStyle* to)--><!--Device-bool OH_Drawing_TypographyStyleStrutStyleEquals(OH_Drawing_StrutStyle* from, OH_Drawing_StrutStyle* to)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md)\* from | Pointer to the first strut style. |
| [OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md)\* to | Pointer to the second strut style. |

### OH_Drawing_TypographyStyleSetHintsEnabled()

```c
void OH_Drawing_TypographyStyleSetHintsEnabled(OH_Drawing_TypographyStyle* style, bool hintsEnabled)
```

**Description**

Sets whether to enable font hinting for a typography style. Font hinting is used to improve the readability and appearance of small-sized text when rendering it.

<!--Device-void OH_Drawing_TypographyStyleSetHintsEnabled(OH_Drawing_TypographyStyle* style, bool hintsEnabled)--><!--Device-void OH_Drawing_TypographyStyleSetHintsEnabled(OH_Drawing_TypographyStyle* style, bool hintsEnabled)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md), obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool hintsEnabled | Whether to enable font hinting. **true**: enabled; **false**: disabled. |

### OH_Drawing_TypographyGetLineFontMetrics()

```c
OH_Drawing_Font_Metrics* OH_Drawing_TypographyGetLineFontMetrics(OH_Drawing_Typography* typography, size_t lineNumber, size_t* fontMetricsSize)
```

**Description**

Obtains all font metrics from a given line in a typography object. This function must be called after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called. Otherwise, a null pointer is returned. Release this pointer by calling [OH_Drawing_TypographyDestroyLineFontMetrics](capi-drawing-text-typography-h.md#oh_drawing_typographydestroylinefontmetrics) when this object is no longer needed.

<!--Device-OH_Drawing_Font_Metrics* OH_Drawing_TypographyGetLineFontMetrics(OH_Drawing_Typography* typography, size_t lineNumber, size_t* fontMetricsSize)--><!--Device-OH_Drawing_Font_Metrics* OH_Drawing_TypographyGetLineFontMetrics(OH_Drawing_Typography* typography, size_t lineNumber, size_t* fontMetricsSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t lineNumber | Line number, which is an integer. The minimum value is 1, and the maximum value depends on the number of lines parsed by the font engine after text input. If a value greater than the maximum number is passed in, an error value is returned and an error message is printed. |
| size_t\* fontMetricsSize | Pointer to the size of the struct. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Font_Metrics\*](capi-drawing-oh-drawing-font-metrics.md) | Returns all the font metrics. |

### OH_Drawing_TypographyDestroyLineFontMetrics()

```c
void OH_Drawing_TypographyDestroyLineFontMetrics(OH_Drawing_Font_Metrics* lineFontMetric)
```

**Description**

Reclaims the memory occupied by the struct array that holds all the font metrics of a given line.

<!--Device-void OH_Drawing_TypographyDestroyLineFontMetrics(OH_Drawing_Font_Metrics* lineFontMetric)--><!--Device-void OH_Drawing_TypographyDestroyLineFontMetrics(OH_Drawing_Font_Metrics* lineFontMetric)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md)\* lineFontMetric | Pointer to the first address of the struct array. |

### OH_Drawing_TypographyMarkDirty()

```c
void OH_Drawing_TypographyMarkDirty(OH_Drawing_Typography* typography)
```

**Description**

Marks a typography object as dirty data. This function is used to initialize the typography state.

<!--Device-void OH_Drawing_TypographyMarkDirty(OH_Drawing_Typography* typography)--><!--Device-void OH_Drawing_TypographyMarkDirty(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

### OH_Drawing_TypographyGetUnresolvedGlyphsCount()

```c
int32_t OH_Drawing_TypographyGetUnresolvedGlyphsCount(OH_Drawing_Typography* typography)
```

**Description**

Obtains the number of unresolved glyphs in a typography object. This function can be called only after [OH_Drawing_TypographyLayout](capi-drawing-text-typography-h.md#oh_drawing_typographylayout) is called and applied.

<!--Device-int32_t OH_Drawing_TypographyGetUnresolvedGlyphsCount(OH_Drawing_Typography* typography)--><!--Device-int32_t OH_Drawing_TypographyGetUnresolvedGlyphsCount(OH_Drawing_Typography* typography)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Number of unresolved glyphs. |

### OH_Drawing_TypographyUpdateFontSize()

```c
void OH_Drawing_TypographyUpdateFontSize(OH_Drawing_Typography* typography, size_t from, size_t to, float fontSize)
```

**Description**

Updates the font size in a typography object.

<!--Device-void OH_Drawing_TypographyUpdateFontSize(OH_Drawing_Typography* typography, size_t from, size_t to, float fontSize)--><!--Device-void OH_Drawing_TypographyUpdateFontSize(OH_Drawing_Typography* typography, size_t from, size_t to, float fontSize)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t from | Reserved field, which is not used. |
| size_t to | Reserved field, which is not used. |
| float fontSize | Updated font size. The value must be greater than 0, in px. |

### OH_Drawing_TypographyUpdateFontColor()

```c
void OH_Drawing_TypographyUpdateFontColor(OH_Drawing_Typography* typography, uint32_t color)
```

**Description**

Updates the font color in a typography object. This API call also updates the decoration color if it hasn't been set yet. The updated font color takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text.

<!--Device-void OH_Drawing_TypographyUpdateFontColor(OH_Drawing_Typography* typography, uint32_t color)--><!--Device-void OH_Drawing_TypographyUpdateFontColor(OH_Drawing_Typography* typography, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| uint32_t color | New font color. |

### OH_Drawing_TypographyUpdateDecoration()

```c
void OH_Drawing_TypographyUpdateDecoration(OH_Drawing_Typography* typography, OH_Drawing_TextDecoration decoration)
```

**Description**

Updates the decoration type of a typography object. The updated decoration type takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text.

<!--Device-void OH_Drawing_TypographyUpdateDecoration(OH_Drawing_Typography* typography, OH_Drawing_TextDecoration decoration)--><!--Device-void OH_Drawing_TypographyUpdateDecoration(OH_Drawing_Typography* typography, OH_Drawing_TextDecoration decoration)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration) decoration | Updated decoration type. For details, see [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration). You can set multiple text decoration types at a time via bitwise OR operations. If a decoration type that is not in the [OH_Drawing_TextDecoration](capi-drawing-text-typography-h.md#oh_drawing_textdecoration) enumeration is set, the original decoration is retained. |

### OH_Drawing_TypographyUpdateDecorationThicknessScale()

```c
void OH_Drawing_TypographyUpdateDecorationThicknessScale(OH_Drawing_Typography* typography, double decorationThicknessScale)
```

**Description**

Updates the decoration thickness scale of a typography object. The updated decoration thickness scale takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text.

<!--Device-void OH_Drawing_TypographyUpdateDecorationThicknessScale(OH_Drawing_Typography* typography, double decorationThicknessScale)--><!--Device-void OH_Drawing_TypographyUpdateDecorationThicknessScale(OH_Drawing_Typography* typography, double decorationThicknessScale)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| double decorationThicknessScale | Thickness scaling ratio of the updated text decoration line. The thickness of the decoration line increases as the ratio increases. If the value is less than or equal to 0, the decoration line will not be drawn. |

### OH_Drawing_TypographyUpdateDecorationStyle()

```c
void OH_Drawing_TypographyUpdateDecorationStyle(OH_Drawing_Typography* typography, OH_Drawing_TextDecorationStyle decorationStyle)
```

**Description**

Updates the decoration style of a typography object. The updated decoration style takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text.

<!--Device-void OH_Drawing_TypographyUpdateDecorationStyle(OH_Drawing_Typography* typography, OH_Drawing_TextDecorationStyle decorationStyle)--><!--Device-void OH_Drawing_TypographyUpdateDecorationStyle(OH_Drawing_Typography* typography, OH_Drawing_TextDecorationStyle decorationStyle)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| [OH_Drawing_TextDecorationStyle](capi-drawing-text-typography-h.md#oh_drawing_textdecorationstyle) decorationStyle | Updated text decoration style. For details about the available options, see [OH_Drawing_TextDecorationStyle](capi-drawing-text-typography-h.md#oh_drawing_textdecorationstyle). |

### OH_Drawing_TypographyUpdateDecorationColor()

```c
void OH_Drawing_TypographyUpdateDecorationColor(OH_Drawing_Typography* typography, uint32_t color)
```

**Description**

Updates the decoration color of a typography object. <br> The updated decoration color takes effect after you call [OH_Drawing_TypographyPaint](capi-drawing-text-typography-h.md#oh_drawing_typographypaint) to draw the text.

<!--Device-void OH_Drawing_TypographyUpdateDecorationColor(OH_Drawing_Typography* typography, uint32_t color)--><!--Device-void OH_Drawing_TypographyUpdateDecorationColor(OH_Drawing_Typography* typography, uint32_t color)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md) object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| uint32_t color | Updated text decoration color. |

### OH_Drawing_TypographyTextGetLineStyle()

```c
bool OH_Drawing_TypographyTextGetLineStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether the text line style is enabled for a typography style.

<!--Device-bool OH_Drawing_TypographyTextGetLineStyle(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyTextGetLineStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the line style is enabled. **true**: enabled; **false**: disabled. |

### OH_Drawing_TypographyTextlineStyleGetFontWeight()

```c
OH_Drawing_FontWeight OH_Drawing_TypographyTextlineStyleGetFontWeight(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the font weight of a text line style.

<!--Device-OH_Drawing_FontWeight OH_Drawing_TypographyTextlineStyleGetFontWeight(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_FontWeight OH_Drawing_TypographyTextlineStyleGetFontWeight(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight) | Font weight. <br> For details about the available options, see [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight). |

### OH_Drawing_TypographyTextlineStyleGetFontStyle()

```c
OH_Drawing_FontStyle OH_Drawing_TypographyTextlineStyleGetFontStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the font style of the strut style in a typography style.

<!--Device-OH_Drawing_FontStyle OH_Drawing_TypographyTextlineStyleGetFontStyle(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_FontStyle OH_Drawing_TypographyTextlineStyleGetFontStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle) | Font style of the strut style in a typography style. **1** indicates italic, and **0** or others indicate non-italic. For details, see the [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle) enumeration. |

### OH_Drawing_TypographyTextlineStyleGetFontFamilies()

```c
char** OH_Drawing_TypographyTextlineStyleGetFontFamilies(OH_Drawing_TypographyStyle* style, size_t* num)
```

**Description**

Obtains the font families of a text line style.

<!--Device-char** OH_Drawing_TypographyTextlineStyleGetFontFamilies(OH_Drawing_TypographyStyle* style, size_t* num)--><!--Device-char** OH_Drawing_TypographyTextlineStyleGetFontFamilies(OH_Drawing_TypographyStyle* style, size_t* num)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| size_t\* num | Pointer to the number of font families. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | Font families. |

### OH_Drawing_TypographyTextlineStyleDestroyFontFamilies()

```c
void OH_Drawing_TypographyTextlineStyleDestroyFontFamilies(char** fontFamilies, size_t fontFamiliesNum)
```

**Description**

Releases the memory occupied by the font family name list.

<!--Device-void OH_Drawing_TypographyTextlineStyleDestroyFontFamilies(char** fontFamilies, size_t fontFamiliesNum)--><!--Device-void OH_Drawing_TypographyTextlineStyleDestroyFontFamilies(char** fontFamilies, size_t fontFamiliesNum)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| char\*\* fontFamilies | Pointer to the font families. |
| size_t fontFamiliesNum | Number of font families. |

### OH_Drawing_TypographyTextlineStyleGetFontSize()

```c
double OH_Drawing_TypographyTextlineStyleGetFontSize(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the font size of a text line style.

<!--Device-double OH_Drawing_TypographyTextlineStyleGetFontSize(OH_Drawing_TypographyStyle* style)--><!--Device-double OH_Drawing_TypographyTextlineStyleGetFontSize(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Font size. |

### OH_Drawing_TypographyTextlineStyleGetHeightScale()

```c
double OH_Drawing_TypographyTextlineStyleGetHeightScale(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the height scale factor of a text line style.

<!--Device-double OH_Drawing_TypographyTextlineStyleGetHeightScale(OH_Drawing_TypographyStyle* style)--><!--Device-double OH_Drawing_TypographyTextlineStyleGetHeightScale(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Height scale factor. |

### OH_Drawing_TypographyTextlineStyleGetHeightOnly()

```c
bool OH_Drawing_TypographyTextlineStyleGetHeightOnly(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether only the font height is used for a text line style.

<!--Device-bool OH_Drawing_TypographyTextlineStyleGetHeightOnly(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyTextlineStyleGetHeightOnly(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Method for calculating the height of a font block. **true** means that the height is calculated based on the font size; **false** means that the height is calculated based on the line spacing. |

### OH_Drawing_TypographyTextlineStyleGetHalfLeading()

```c
bool OH_Drawing_TypographyTextlineStyleGetHalfLeading(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether half leading is enabled for a text line style.

<!--Device-bool OH_Drawing_TypographyTextlineStyleGetHalfLeading(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyTextlineStyleGetHalfLeading(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | **true** if half leading is enabled; returns **false** otherwise. |

### OH_Drawing_TypographyTextlineStyleGetSpacingScale()

```c
double OH_Drawing_TypographyTextlineStyleGetSpacingScale(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the spacing scale factor of a text line style.

<!--Device-double OH_Drawing_TypographyTextlineStyleGetSpacingScale(OH_Drawing_TypographyStyle* style)--><!--Device-double OH_Drawing_TypographyTextlineStyleGetSpacingScale(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| double | Spacing scale factor. |

### OH_Drawing_TypographyTextlineGetStyleOnly()

```c
bool OH_Drawing_TypographyTextlineGetStyleOnly(OH_Drawing_TypographyStyle* style)
```

**Description**

Checks whether only the text line style is enabled for a typography style.

<!--Device-bool OH_Drawing_TypographyTextlineGetStyleOnly(OH_Drawing_TypographyStyle* style)--><!--Device-bool OH_Drawing_TypographyTextlineGetStyleOnly(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether only the text line style is enabled for a typography style. **true**: enabled; **false**: disabled. |

### OH_Drawing_TypographyGetTextAlign()

```c
OH_Drawing_TextAlign OH_Drawing_TypographyGetTextAlign(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text alignment mode.

<!--Device-OH_Drawing_TextAlign OH_Drawing_TypographyGetTextAlign(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TextAlign OH_Drawing_TypographyGetTextAlign(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign) | Alignment mode. For details about the available options, see [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign). |

### OH_Drawing_TypographyGetTextDirection()

```c
OH_Drawing_TextDirection OH_Drawing_TypographyGetTextDirection(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text direction of a typography style.

<!--Device-OH_Drawing_TextDirection OH_Drawing_TypographyGetTextDirection(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TextDirection OH_Drawing_TypographyGetTextDirection(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextDirection](capi-drawing-text-typography-h.md#oh_drawing_textdirection) | Text direction. **0** means right-to-left; **1** means left-to-right. For details, see [OH_Drawing_TextDirection](capi-drawing-text-typography-h.md#oh_drawing_textdirection). |

### OH_Drawing_TypographyGetTextMaxLines()

```c
size_t OH_Drawing_TypographyGetTextMaxLines(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the maximum number of lines.

<!--Device-size_t OH_Drawing_TypographyGetTextMaxLines(OH_Drawing_TypographyStyle* style)--><!--Device-size_t OH_Drawing_TypographyGetTextMaxLines(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Maximum number of lines. |

### OH_Drawing_TypographyGetTextEllipsis()

```c
char* OH_Drawing_TypographyGetTextEllipsis(OH_Drawing_TypographyStyle* style)
```

**Description**

Obtains the text ellipsis content of a typography style.

<!--Device-char* OH_Drawing_TypographyGetTextEllipsis(OH_Drawing_TypographyStyle* style)--><!--Device-char* OH_Drawing_TypographyGetTextEllipsis(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, which is obtained from [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |

**Returns**:

| Type | Description |
| -- | -- |
| char\* | Ellipsis text. |

### OH_Drawing_TypographyDestroyEllipsis()

```c
void OH_Drawing_TypographyDestroyEllipsis(char* ellipsis)
```

**Description**

Releases the memory occupied by the ellipsis text.

<!--Device-void OH_Drawing_TypographyDestroyEllipsis(char* ellipsis)--><!--Device-void OH_Drawing_TypographyDestroyEllipsis(char* ellipsis)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| char\* ellipsis | Pointer to the ellipsis text. |

### OH_Drawing_TypographyStyleEquals()

```c
bool OH_Drawing_TypographyStyleEquals(OH_Drawing_TypographyStyle* from, OH_Drawing_TypographyStyle* to)
```

**Description**

Checks whether two typography styles are the same. The text height modifier mode [OH_Drawing_TextHeightBehavior](capi-drawing-text-typography-h.md#oh_drawing_textheightbehavior) is not involved in the comparison.

<!--Device-bool OH_Drawing_TypographyStyleEquals(OH_Drawing_TypographyStyle* from, OH_Drawing_TypographyStyle* to)--><!--Device-bool OH_Drawing_TypographyStyleEquals(OH_Drawing_TypographyStyle* from, OH_Drawing_TypographyStyle* to)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* from | Pointer to the first typography style. |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* to | Pointer to the second typography style. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns **true** if the two are the same; returns **false** otherwise. |

### OH_Drawing_TypographyDestroyTextBox()

```c
void OH_Drawing_TypographyDestroyTextBox(OH_Drawing_TextBox* textBox)
```

**Description**

Releases the memory occupied by a text box.

<!--Device-void OH_Drawing_TypographyDestroyTextBox(OH_Drawing_TextBox* textBox)--><!--Device-void OH_Drawing_TypographyDestroyTextBox(OH_Drawing_TextBox* textBox)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)\* textBox | Pointer to the [OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md) object. |

### OH_Drawing_SetTextShadow()

```c
void OH_Drawing_SetTextShadow(OH_Drawing_TextShadow* shadow, uint32_t color, OH_Drawing_Point* offset, double blurRadius)
```

**Description**

Sets the parameters of the text shadow object.

<!--Device-void OH_Drawing_SetTextShadow(OH_Drawing_TextShadow* shadow, uint32_t color, OH_Drawing_Point* offset, double blurRadius)--><!--Device-void OH_Drawing_SetTextShadow(OH_Drawing_TextShadow* shadow, uint32_t color, OH_Drawing_Point* offset, double blurRadius)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)\* shadow | Pointer to the text shadow object [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md), obtained by [OH_Drawing_CreateTextShadow](capi-drawing-text-typography-h.md#oh_drawing_createtextshadow). |
| uint32_t color | Color of the text shadow. For example, if the input parameter is 0xAABBCCDD, AA represents the alpha value, BB represents the red component, CC represents the green component, and DD represents the blue component. |
| [OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* offset | Pointer to the coordinate point object [OH_Drawing_Point](capi-drawing-oh-drawing-point.md), which indicates the offset of the text shadow relative to the current text. |
| double blurRadius | Blur radius. The value is a floating point number and has no unit. The value **0.0** means that there is no blur effect. |

### OH_Drawing_CreateTextTab()

```c
OH_Drawing_TextTab* OH_Drawing_CreateTextTab(OH_Drawing_TextAlign alignment, float location)
```

**Description**

Creates a text tab object.

<!--Device-OH_Drawing_TextTab* OH_Drawing_CreateTextTab(OH_Drawing_TextAlign alignment, float location)--><!--Device-OH_Drawing_TextTab* OH_Drawing_CreateTextTab(OH_Drawing_TextAlign alignment, float location)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign) alignment | Alignment mode of the text following the tab character. The value **1** means right alignment, **2**<br>means center alignment, and **0** or other values mean left alignment. |
| float location | Alignment position of the text following the tab character. The unit is px. The minimum value is **1. 0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextTab\*](capi-drawing-oh-drawing-texttab.md) | Pointer to the **OH_Drawing_TextTab** object created. If a null pointer is returned, the creation fails. A possible cause is that no memory is available. |

### OH_Drawing_DestroyTextTab()

```c
void OH_Drawing_DestroyTextTab(OH_Drawing_TextTab* tab)
```

**Description**

Releases the memory occupied by a text tab object.

<!--Device-void OH_Drawing_DestroyTextTab(OH_Drawing_TextTab* tab)--><!--Device-void OH_Drawing_DestroyTextTab(OH_Drawing_TextTab* tab)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md)\* tab | Pointer to an **OH_Drawing_TextTab** object. |

### OH_Drawing_GetTextTabAlignment()

```c
OH_Drawing_TextAlign OH_Drawing_GetTextTabAlignment(OH_Drawing_TextTab* tab)
```

**Description**

Obtains the alignment mode of a text tab.

<!--Device-OH_Drawing_TextAlign OH_Drawing_GetTextTabAlignment(OH_Drawing_TextTab* tab)--><!--Device-OH_Drawing_TextAlign OH_Drawing_GetTextTabAlignment(OH_Drawing_TextTab* tab)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md)\* tab | Pointer to an **OH_Drawing_TextTab** object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextAlign](capi-drawing-text-typography-h.md#oh_drawing_textalign) | Alignment mode. The value **1** means right alignment, **2** means center alignment, and **0** or other values mean left alignment. |

### OH_Drawing_GetTextTabLocation()

```c
float OH_Drawing_GetTextTabLocation(OH_Drawing_TextTab* tab)
```

**Description**

Obtains the location of a text tab.

<!--Device-float OH_Drawing_GetTextTabLocation(OH_Drawing_TextTab* tab)--><!--Device-float OH_Drawing_GetTextTabLocation(OH_Drawing_TextTab* tab)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md)\* tab | Pointer to an **OH_Drawing_TextTab** object. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Position of the text tab. |

### OH_Drawing_SetTypographyTextTab()

```c
void OH_Drawing_SetTypographyTextTab(OH_Drawing_TypographyStyle* style, OH_Drawing_TextTab* tab)
```

**Description**

Sets the alignment mode and location of a text tab. When the text alignment mode or ellipsis style is set, the tab does not take effect. When the tab location is less than 1.0, the tab is replaced with a space.

<!--Device-void OH_Drawing_SetTypographyTextTab(OH_Drawing_TypographyStyle* style, OH_Drawing_TextTab* tab)--><!--Device-void OH_Drawing_SetTypographyTextTab(OH_Drawing_TypographyStyle* style, OH_Drawing_TextTab* tab)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 18

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md). |
| [OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md)\* tab | Pointer to an **OH_Drawing_TextTab** object. |

### OH_Drawing_GetDrawingArraySize()

```c
size_t OH_Drawing_GetDrawingArraySize(OH_Drawing_Array* drawingArray)
```

**Description**

Obtains the number of objects in the input object array [OH_Drawing_Array](capi-drawing-oh-drawing-array.md).

<!--Device-size_t OH_Drawing_GetDrawingArraySize(OH_Drawing_Array* drawingArray)--><!--Device-size_t OH_Drawing_GetDrawingArraySize(OH_Drawing_Array* drawingArray)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 14

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Array](capi-drawing-oh-drawing-array.md)\* drawingArray | Pointer to the [OH_Drawing_Array](capi-drawing-oh-drawing-array.md) object array. |

**Returns**:

| Type | Description |
| -- | -- |
| size_t | Number of objects in the array. |

### OH_Drawing_SetTypographyTextTrailingSpaceOptimized()

```c
void OH_Drawing_SetTypographyTextTrailingSpaceOptimized(OH_Drawing_TypographyStyle* style, bool trailingSpaceOptimized)
```

**Description**

Sets whether to include the trailing spaces in alignment calculations during text typography.

<!--Device-void OH_Drawing_SetTypographyTextTrailingSpaceOptimized(OH_Drawing_TypographyStyle* style, bool trailingSpaceOptimized)--><!--Device-void OH_Drawing_SetTypographyTextTrailingSpaceOptimized(OH_Drawing_TypographyStyle* style, bool trailingSpaceOptimized)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the typography style object [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md). |
| bool trailingSpaceOptimized | Whether trailing spaces participate in alignment calculation during text typography. The value true means trailing spaces do not participate in calculation, and false means they do. The default value is false. It is recommended to set this parameter to true for center-aligned text. |

### OH_Drawing_TypographyHandlerAddEncodedText()

```c
void OH_Drawing_TypographyHandlerAddEncodedText(OH_Drawing_TypographyCreate* handler, const void* text, size_t byteLength, OH_Drawing_TextEncoding textEncodingType)
```

**Description**

Adds text encoded in a specified format.

<!--Device-void OH_Drawing_TypographyHandlerAddEncodedText(OH_Drawing_TypographyCreate* handler, const void* text, size_t byteLength, OH_Drawing_TextEncoding textEncodingType)--><!--Device-void OH_Drawing_TypographyHandlerAddEncodedText(OH_Drawing_TypographyCreate* handler, const void* text, size_t byteLength, OH_Drawing_TextEncoding textEncodingType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)\* handler | Pointer to the [OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md) object, which is obtained from [OH_Drawing_CreateTypographyHandler](capi-drawing-text-typography-h.md#oh_drawing_createtypographyhandler). |
| const void\* text | Pointer to the text content. |
| size_t byteLength | Length of the text, in bytes. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) textEncodingType | Text encoding type, which is an enumerated value of [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). Only **<br>TEXT_ENCODING_UTF8**, **TEXT_ENCODING_UTF16**, and **TEXT_ENCODING_UTF32** are supported. |

### OH_Drawing_SetTypographyTextAutoSpace()

```c
void OH_Drawing_SetTypographyTextAutoSpace(OH_Drawing_TypographyStyle* style, bool enableAutoSpace)
```

**Description**

Sets whether to enable auto spacing for text typography. <br>Auto spacing is disabled by default. Once enabled, the spacing between CJK (Chinese, Japanese, and Korean characters) and Western characters (Latin, Cyrillic, and Greek letters), CJK and digits, CJK and copyright symbols, copyright symbols and digits, and copyright symbols and Western characters is automatically adjusted.

<!--Device-void OH_Drawing_SetTypographyTextAutoSpace(OH_Drawing_TypographyStyle* style, bool enableAutoSpace)--><!--Device-void OH_Drawing_SetTypographyTextAutoSpace(OH_Drawing_TypographyStyle* style, bool enableAutoSpace)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to an [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object, obtained by [OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle). |
| bool enableAutoSpace | Whether to enable automatic spacing in text typography. The value `true` means to enable automatic spacing, and `false` means the opposite. The default value is `false`. |

### OH_Drawing_CopyTypographyStyle()

```c
OH_Drawing_TypographyStyle* OH_Drawing_CopyTypographyStyle(OH_Drawing_TypographyStyle* style)
```

**Description**

Creates a copy of an existing paragraph style object.

<!--Device-OH_Drawing_TypographyStyle* OH_Drawing_CopyTypographyStyle(OH_Drawing_TypographyStyle* style)--><!--Device-OH_Drawing_TypographyStyle* OH_Drawing_CopyTypographyStyle(OH_Drawing_TypographyStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | Pointer to the [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object to be copied. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TypographyStyle\*](capi-drawing-oh-drawing-typographystyle.md) | Pointer to the copied [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md) object. If a null pointer is returned, the creation fails. The possible cause is that no memory is available or **style** is a null pointer. Release this pointer by calling [OH_Drawing_DestroyTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytypographystyle) when this object is no longer needed. |

### OH_Drawing_CopyTextStyle()

```c
OH_Drawing_TextStyle* OH_Drawing_CopyTextStyle(OH_Drawing_TextStyle* style)
```

**Description**

Creates a copy of an existing text style object.

<!--Device-OH_Drawing_TextStyle* OH_Drawing_CopyTextStyle(OH_Drawing_TextStyle* style)--><!--Device-OH_Drawing_TextStyle* OH_Drawing_CopyTextStyle(OH_Drawing_TextStyle* style)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | Pointer to the [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object to be copied. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextStyle\*](capi-drawing-oh-drawing-textstyle.md) | Pointer to the copied [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md) object. If a null pointer is returned, the creation fails. The possible cause is that no memory is available or **style** is a null pointer. Release this pointer by calling [OH_Drawing_DestroyTextStyle](capi-drawing-text-typography-h.md#oh_drawing_destroytextstyle) when this object is no longer needed. |

### OH_Drawing_CopyTextShadow()

```c
OH_Drawing_TextShadow* OH_Drawing_CopyTextShadow(OH_Drawing_TextShadow* shadow)
```

**Description**

Creates a copy of an existing text shadow object.

<!--Device-OH_Drawing_TextShadow* OH_Drawing_CopyTextShadow(OH_Drawing_TextShadow* shadow)--><!--Device-OH_Drawing_TextShadow* OH_Drawing_CopyTextShadow(OH_Drawing_TextShadow* shadow)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)\* shadow | Pointer to the [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) object to be copied. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_TextShadow\*](capi-drawing-oh-drawing-textshadow.md) | Pointer to the copied [OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md) object. If a null pointer is returned, the creation fails. The possible cause is that no memory is available or **shadow** is a null pointer. Release this pointer by calling [OH_Drawing_DestroyTextShadow](capi-drawing-text-typography-h.md#oh_drawing_destroytextshadow) when this object is no longer needed. |

### OH_Drawing_DestroyPositionAndAffinity()

```c
void OH_Drawing_DestroyPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)
```

**Description**

Destroys an [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) object and reclaims the memory occupied by the object.

<!--Device-void OH_Drawing_DestroyPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)--><!--Device-void OH_Drawing_DestroyPositionAndAffinity(OH_Drawing_PositionAndAffinity* positionAndAffinity)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md)\* positionAndAffinity | Pointer to the [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) object. |

### OH_Drawing_TypographyGetCharacterRangeForGlyphRangeWithBuffer()

```c
OH_Drawing_Range* OH_Drawing_TypographyGetCharacterRangeForGlyphRangeWithBuffer(OH_Drawing_Typography* typography, size_t glyphRangeStart, size_t glyphRangeEnd, OH_Drawing_Range** actualGlyphRange, OH_Drawing_TextEncoding textEncodingType)
```

**Description**

Obtains the character range corresponding to the specified glyph range.

<!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetCharacterRangeForGlyphRangeWithBuffer(OH_Drawing_Typography* typography, size_t glyphRangeStart, size_t glyphRangeEnd, OH_Drawing_Range** actualGlyphRange, OH_Drawing_TextEncoding textEncodingType)--><!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetCharacterRangeForGlyphRangeWithBuffer(OH_Drawing_Typography* typography, size_t glyphRangeStart, size_t glyphRangeEnd, OH_Drawing_Range** actualGlyphRange, OH_Drawing_TextEncoding textEncodingType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t glyphRangeStart | Start position of the glyph range. |
| size_t glyphRangeEnd | End position of the glyph range. |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md)\*\* actualGlyphRange | Returns the actual font range, indicating the level-2 pointer to [OH_Drawing_Range](capi-drawing-oh-drawing-range.md). It is used as an output parameter. <br>When the requested glyph range contains only a part of a complex glyph sequence, this parameter returns the corresponding complete glyph range. <br>For example, ligatures and combined emojis may consist of multiple atomic glyphs and must be processed as a whole. <br>If this parameter is NULL, the actual glyph range is not returned, indicating that the caller does not care about the actual glyph range information. <br>After use, release the object through the [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) API. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) textEncodingType | Text encoding type [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). <br>Currently, only UTF-8 and UTF-16 encoding types are supported. <br>For UTF-8 encoding, the returned character range indicates the byte range. <br>For UTF-16 encoding, the returned character range indicates the UTF-16 code unit range. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Range\*](capi-drawing-oh-drawing-range.md) | Returns the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object pointer that indicates the character range. When the object is no longer needed, use the [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) API to release it. |

### OH_Drawing_TypographyGetCharacterPositionAtCoordinateWithBuffer()

```c
OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetCharacterPositionAtCoordinateWithBuffer(OH_Drawing_Typography* typography, double dx, double dy, OH_Drawing_TextEncoding textEncodingType)
```

**Description**

Obtains the character position information closest to the specified coordinates.

<!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetCharacterPositionAtCoordinateWithBuffer(OH_Drawing_Typography* typography, double dx, double dy, OH_Drawing_TextEncoding textEncodingType)--><!--Device-OH_Drawing_PositionAndAffinity* OH_Drawing_TypographyGetCharacterPositionAtCoordinateWithBuffer(OH_Drawing_Typography* typography, double dx, double dy, OH_Drawing_TextEncoding textEncodingType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| double dx | Horizontal coordinate in the text layout area, in physical pixels (px). <br>X offset relative to the top-left corner of the text layout area, with the right direction as positive. <br>Supports floating-point values and accepts negative values, which indicate positions to the left of the text layout area. <br>If the coordinates are beyond the text layout area, the nearest character position is returned. It can be obtained through a touch event or click event. |
| double dy | Vertical coordinate in the text layout area, in physical pixels (px). <br>Y offset relative to the top-left corner of the text layout area, with the downward direction as positive. <br>Supports floating-point values and accepts negative values, which indicate positions above the text layout area. <br>If the coordinates are beyond the text layout area, the nearest character position is returned. It can be obtained through a touch event or click event. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) textEncodingType | Text encoding type [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). <br>Currently, only UTF-8 and UTF-16 encoding types are supported. <br>For UTF-8 encoding, the returned position indicates the byte offset. For UTF-16 encoding, the returned position indicates the UTF-16 code unit offset. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_PositionAndAffinity\*](capi-drawing-oh-drawing-positionandaffinity.md) | Returns the character index position and affinity at the coordinate. The return type is the [OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md) structure. <br>When the object is no longer needed, call [OH_Drawing_DestroyPositionAndAffinity](capi-drawing-text-typography-h.md#oh_drawing_destroypositionandaffinity) to release it. |

### OH_Drawing_TypographyGetGlyphRangeForCharacterRangeWithBuffer()

```c
OH_Drawing_Range* OH_Drawing_TypographyGetGlyphRangeForCharacterRangeWithBuffer(OH_Drawing_Typography* typography, size_t characterRangeStart, size_t characterRangeEnd, OH_Drawing_Range** actualCharacterRange, OH_Drawing_TextEncoding textEncodingType)
```

**Description**

Obtains the glyph range corresponding to the specified character range.

<!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetGlyphRangeForCharacterRangeWithBuffer(OH_Drawing_Typography* typography, size_t characterRangeStart, size_t characterRangeEnd, OH_Drawing_Range** actualCharacterRange, OH_Drawing_TextEncoding textEncodingType)--><!--Device-OH_Drawing_Range* OH_Drawing_TypographyGetGlyphRangeForCharacterRangeWithBuffer(OH_Drawing_Typography* typography, size_t characterRangeStart, size_t characterRangeEnd, OH_Drawing_Range** actualCharacterRange, OH_Drawing_TextEncoding textEncodingType)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* typography | Pointer to the **OH_Drawing_Typography** object, which is obtained from [OH_Drawing_CreateTypography](capi-drawing-text-typography-h.md#oh_drawing_createtypography). |
| size_t characterRangeStart | Start position of the character range. |
| size_t characterRangeEnd | End position of the character range. |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md)\*\* actualCharacterRange | Returns the actual character range, indicating the level-2 pointer to [OH_Drawing_Range](capi-drawing-oh-drawing-range.md). It is used as an output parameter. <br>When the requested character range contains only a part of the combined character sequence, this parameter returns the corresponding complete character range. <br>For example, a combined character consisting of a base character and a diacritical mark must be processed as a whole. <br>If this parameter is NULL, the actual character range is not returned, indicating that the caller does not care about the actual character range information. <br>After use, release the object through the [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) API. |
| [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding) textEncodingType | Text encoding type [OH_Drawing_TextEncoding](capi-drawing-types-h.md#oh_drawing_textencoding). <br>Currently, only UTF-8 and UTF-16 encoding types are supported. <br>For UTF-8 encoding, the input character range should be interpreted as a byte range. For UTF-16 encoding, the input character range should be interpreted as a UTF-16 code unit range. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_Range\*](capi-drawing-oh-drawing-range.md) | Returns the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object pointer that indicates the font range. If the object is no longer needed, use the [OH_Drawing_ReleaseRangeBuffer](capi-drawing-text-typography-h.md#oh_drawing_releaserangebuffer) API to release it. |

### OH_Drawing_ReleaseRangeBuffer()

```c
void OH_Drawing_ReleaseRangeBuffer(OH_Drawing_Range* range)
```

**Description**

Releases the memory occupied by the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object.

<!--Device-void OH_Drawing_ReleaseRangeBuffer(OH_Drawing_Range* range)--><!--Device-void OH_Drawing_ReleaseRangeBuffer(OH_Drawing_Range* range)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_Range](capi-drawing-oh-drawing-range.md)\* range | Pointer to the [OH_Drawing_Range](capi-drawing-oh-drawing-range.md) object. |


