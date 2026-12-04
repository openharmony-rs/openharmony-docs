# styled_string(A styled string is an object that associates text styles with text content. Styles specify text ranges through)

## Summary

### Classes

| Name | Description |
| --- | --- |
| [BackgroundColorStyle](arkts-arkui-backgroundcolorstyle-c.md) | Describes the text background color style. |
| [BaselineOffsetStyle](arkts-arkui-baselineoffsetstyle-c.md) | Describes the text baseline offset object. It is suitable for scenarios that require fine-tuning the vertical position of text, such as aligning superscript and subscript text with normal text in chemical formulas and mathematical expressions. |
| [CustomSpan](arkts-arkui-customspan-c.md) | Defines a custom drawing span that provides only a base class, with the specific implementation defined by developers. It is suitable for scenarios that require embedding custom drawing content in the text flow, such as drawing custom icons, progress bars, and special decoration effects in text. |
| [DecorationStyle](arkts-arkui-decorationstyle-c.md) | Describes the text decorative line style. |
| [GestureStyle](arkts-arkui-gesturestyle-c.md) | Describes the event gesture style. |
| [ImageAttachment](arkts-arkui-imageattachment-c.md) | Describes the image attachment. |
| [LeadingMarginSpan](arkts-arkui-leadingmarginspan-c.md) | Defines the custom indentation of a text paragraph, which provides only a base class, with the specific implementation defined by developers. It is suitable for scenarios that require drawing custom markers, icons, and other content at the beginning of the first line or each line of a paragraph, such as custom symbols before list items and decoration patterns at the beginning of a paragraph. |
| [LetterSpacingStyle](arkts-arkui-letterspacingstyle-c.md) | Describes the text character spacing object. It is suitable for scenarios that require adjusting character spacing, such as widening the spacing of title text to enhance the visual effect and narrowing the spacing of dense text to save space. |
| [LineHeightStyle](arkts-arkui-lineheightstyle-c.md) | Describes the text line height style. |
| [LineSpacingStyle](arkts-arkui-linespacingstyle-c.md) | Describes the text line spacing object. It is suitable for scenarios that require adjusting the spacing between lines within a paragraph, such as improving text reading comfort and adjusting document layout density. |
| [MutableStyledString](arkts-arkui-mutablestyledstring-c.md) | Inherits from the [StyledString](arkts-arkui-styledstring-c.md) class. |
| [ParagraphStyle](arkts-arkui-paragraphstyle-c.md) | Describes the text paragraph style. |
| [StyledString](arkts-arkui-styledstring-c.md) | StyledString |
| [TextShadowStyle](arkts-arkui-textshadowstyle-c.md) | Describes the text shadow style. |
| [TextStyle](arkts-arkui-textstyle-c.md) | Describes the text style. |
| [UrlStyle](arkts-arkui-urlstyle-c.md) | Describes the hyperlink style. |
| [UserDataSpan](arkts-arkui-userdataspan-c.md) | Implements a **UserDataSpan** object for storing and obtaining user data. Only the base class is provided. You need to define the specific implementation. |

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [StyledString](arkts-arkui-styledstring-c-sys.md) | StyledString |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [CustomSpanDrawInfo](arkts-arkui-customspandrawinfo-i.md) | Defines the CustomSpanDrawInfo interface. |
| [CustomSpanMeasureInfo](arkts-arkui-customspanmeasureinfo-i.md) | Defines the CustomSpanMeasureInfo interface. |
| [CustomSpanMetrics](arkts-arkui-customspanmetrics-i.md) | Defines the CustomSpanMetrics interface. |
| [DecorationOptions](arkts-arkui-decorationoptions-i.md) | Provides additional configuration options for the text decoration line style. |
| [DecorationStyleInterface](arkts-arkui-decorationstyleinterface-i.md) | Describes the API object for text decoration line styles. |
| [GestureStyleInterface](arkts-arkui-gesturestyleinterface-i.md) | Defines the Gesture Events. |
| [ImageAttachmentInterface](arkts-arkui-imageattachmentinterface-i.md) | Defines the ImageAttachmentInterface. |
| [ImageAttachmentLayoutStyle](arkts-arkui-imageattachmentlayoutstyle-i.md) | Defines the ImageAttachment Layout Style. |
| [LeadingMarginSpanDrawInfo](arkts-arkui-leadingmarginspandrawinfo-i.md) | Provides the custom drawing information. |
| [ParagraphStyleInterface](arkts-arkui-paragraphstyleinterface-i.md) | ParagraphStyleInterface |
| [ResourceImageAttachmentOptions](arkts-arkui-resourceimageattachmentoptions-i.md) | Defines the settings for images of the ResourceStr type. |
| [SpanStyle](arkts-arkui-spanstyle-i.md) | Describes the span style. |
| [StyleOptions](arkts-arkui-styleoptions-i.md) | Describes the style options. |
| [TextStyleInterface](arkts-arkui-textstyleinterface-i.md) | TextStyleInterface |

### Types

| Name | Description |
| --- | --- |
| [AttachmentType](arkts-arkui-attachmenttype-t.md) | Defines the image attachment type, which is used to set images of PixelMap or [ResourceStr](arkts-arkui-resourcestr-t.md) type for styled strings. |
| [ColorFilterType](arkts-arkui-colorfiltertype-t.md) | Defines the type for image color filter settings. |
| [StyledStringValue](arkts-arkui-styledstringvalue-t.md) | Defines the style for a styled string. |

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [StyledStringMarshallCallback](arkts-arkui-styledstringmarshallcallback-t-sys.md) | Defines a callback for marshalling [StyledStringMarshallingValue](arkts-arkui-styledstringmarshallingvalue-t-sys.md). |
| [StyledStringMarshallingValue](arkts-arkui-styledstringmarshallingvalue-t-sys.md) | Defines a custom marshalling object for styled strings, which you need to define marshalling and unmarshalling methods. |
| [StyledStringUnmarshallCallback](arkts-arkui-styledstringunmarshallcallback-t-sys.md) | Defines a callback for unmarshalling an ArrayBuffer to obtain [StyledStringMarshallingValue](arkts-arkui-styledstringmarshallingvalue-t-sys.md). |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [StyledStringKey](arkts-arkui-styledstringkey-e.md) | Sets the style for a range styled string. |
