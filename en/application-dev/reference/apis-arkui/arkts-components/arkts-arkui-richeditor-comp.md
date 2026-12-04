# RichEditor

**RichEditor** is a component that supports interactive text editing and mixture of text and imagery.

> **NOTE:** 
> 
> - This component is supported since API version 10. Newly added content in later versions is marked with a superscript to indicate the version in which it was introduced.
> 
> - This component supports [WithTheme](arkts-arkui-withtheme-comp.md) since API version 26.0.0.

## Child Components

Not supported

## RichEditor

```TypeScript
RichEditor(value: RichEditorOptions)
```

Called when create RichEditor.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-RichEditorInterface-(value: RichEditorOptions): RichEditorAttribute--><!--Device-RichEditorInterface-(value: RichEditorOptions): RichEditorAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [RichEditorOptions](arkts-arkui-richeditor-comp-richeditoroptions-i.md) | Yes | Options for initializing the component. |

## RichEditor

```TypeScript
RichEditor(options: RichEditorStyledStringOptions)
```

Called when create RichEditor.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-RichEditorInterface-(options: RichEditorStyledStringOptions): RichEditorAttribute--><!--Device-RichEditorInterface-(options: RichEditorStyledStringOptions): RichEditorAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [RichEditorStyledStringOptions](arkts-arkui-richeditor-comp-richeditorstyledstringoptions-i.md) | Yes | Options for initializing the component. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RichEditorAttribute](arkts-arkui-richeditor-comp-attribute.md#richeditorattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md) | Represents the base class of the **RichEditor** component controller. |
| [RichEditorController](arkts-arkui-richeditor-comp-richeditorcontroller-c.md) | Implements the **RichEditor** component controller. Inherits from [RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md). |
| [RichEditorStyledStringController](arkts-arkui-richeditor-comp-richeditorstyledstringcontroller-c.md) | Represents the controller of the **RichEditor** component built with the styled string. Inherits from [RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md). |

### Interfaces

| Name | Description |
| --- | --- |
| [BuilderSpanInfo](arkts-arkui-richeditor-comp-builderspaninfo-i.md) | Defines the identity and position information of a BuilderSpan in **RichEditor**. |
| [CopyEvent](arkts-arkui-richeditor-comp-copyevent-i.md) | User copy event. |
| [CutEvent](arkts-arkui-richeditor-comp-cutevent-i.md) | Defines a custom cut event. |
| [KeyboardOptions](arkts-arkui-richeditor-comp-keyboardoptions-i.md) | Whether to support keyboard avoidance. |
| [LeadingMarginPlaceholder](arkts-arkui-richeditor-comp-leadingmarginplaceholder-i.md) | Describes the leading margin placeholder, which dictates the distance between the left edges of the paragraph and the component. |
| [PasteEvent](arkts-arkui-richeditor-comp-pasteevent-i.md) | Defines a user paste event. |
| [PlaceholderStyle](arkts-arkui-richeditor-comp-placeholderstyle-i.md) | Sets the style of the placeholder text. |
| [PreviewMenuOptions](arkts-arkui-richeditor-comp-previewmenuoptions-i.md) | Defines the options of the preview menu. |
| [RichEditorBuilderSpan](arkts-arkui-richeditor-comp-richeditorbuilderspan-i.md) | Defines the BuilderSpan object of **RichEditor**, providing identity recognition and lifecycle awareness capabilities. |
| [RichEditorBuilderSpanOptions](arkts-arkui-richeditor-comp-richeditorbuilderspanoptions-i.md) | Sets the offset position and style of the inserted builder. |
| [RichEditorChangeValue](arkts-arkui-richeditor-comp-richeditorchangevalue-i.md) | Defines image and text change information. |
| [RichEditorDeleteValue](arkts-arkui-richeditor-comp-richeditordeletevalue-i.md) | Defines information about the deletion operation and the content to be deleted. |
| [RichEditorGesture](arkts-arkui-richeditor-comp-richeditorgesture-i.md) | Defines a user gesture event. |
| [RichEditorImageSpan](arkts-arkui-richeditor-comp-richeditorimagespan-i.md) | Image span information. |
| [RichEditorImageSpanOptions](arkts-arkui-richeditor-comp-richeditorimagespanoptions-i.md) | Sets the offset and style of an image span. |
| [RichEditorImageSpanResult](arkts-arkui-richeditor-comp-richeditorimagespanresult-i.md) | Provides the image information returned by the backend. |
| [RichEditorImageSpanStyle](arkts-arkui-richeditor-comp-richeditorimagespanstyle-i.md) | Image style. |
| [RichEditorImageSpanStyleResult](arkts-arkui-richeditor-comp-richeditorimagespanstyleresult-i.md) | Provides the image span style information returned by the backend. |
| [RichEditorInsertValue](arkts-arkui-richeditor-comp-richeditorinsertvalue-i.md) | Defines information about the text to be inserted. |
| [RichEditorLayoutStyle](arkts-arkui-richeditor-comp-richeditorlayoutstyle-i.md) | Defines image layout information. |
| [RichEditorOptions](arkts-arkui-richeditor-comp-richeditoroptions-i.md) | Defines the options for initializing the **RichEditor** component. |
| [RichEditorParagraphResult](arkts-arkui-richeditor-comp-richeditorparagraphresult-i.md) | Describes the returned paragraph information. |
| [RichEditorParagraphStyle](arkts-arkui-richeditor-comp-richeditorparagraphstyle-i.md) | Defines the paragraph style. |
| [RichEditorParagraphStyleOptions](arkts-arkui-richeditor-comp-richeditorparagraphstyleoptions-i.md) | Defines the paragraph style options. |
| [RichEditorRange](arkts-arkui-richeditor-comp-richeditorrange-i.md) | Defines the range of the **RichEditor**. |
| [RichEditorSelection](arkts-arkui-richeditor-comp-richeditorselection-i.md) | Defines information about the selected content. |
| [RichEditorSpanPosition](arkts-arkui-richeditor-comp-richeditorspanposition-i.md) | Defines span position information. |
| [RichEditorSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorspanstyleoptions-i.md) | Defines the text span style options. |
| [RichEditorStyledStringOptions](arkts-arkui-richeditor-comp-richeditorstyledstringoptions-i.md) | Defines the options for initializing the **RichEditor** component. |
| [RichEditorSymbolSpanOptions](arkts-arkui-richeditor-comp-richeditorsymbolspanoptions-i.md) | Sets the offset and style of the **SymbolSpan** component. |
| [RichEditorSymbolSpanStyle](arkts-arkui-richeditor-comp-richeditorsymbolspanstyle-i.md) | Sets the symbol span style. |
| [RichEditorSymbolSpanStyleResult](arkts-arkui-richeditor-comp-richeditorsymbolspanstyleresult-i.md) | Provides the symbol span style information returned by the backend. |
| [RichEditorTextSpan](arkts-arkui-richeditor-comp-richeditortextspan-i.md) | Defines text span information. |
| [RichEditorTextSpanOptions](arkts-arkui-richeditor-comp-richeditortextspanoptions-i.md) | Defines the options for adding a text span. |
| [RichEditorTextSpanResult](arkts-arkui-richeditor-comp-richeditortextspanresult-i.md) | Defines text span information. |
| [RichEditorTextStyle](arkts-arkui-richeditor-comp-richeditortextstyle-i.md) | Provides text style information. |
| [RichEditorTextStyleResult](arkts-arkui-richeditor-comp-richeditortextstyleresult-i.md) | Provides the text span style information returned by the backend. |
| [RichEditorUpdateImageSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdateimagespanstyleoptions-i.md) | Defines the image span style options. |
| [RichEditorUpdateSymbolSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdatesymbolspanstyleoptions-i.md) | Defines the symbol span style options. |
| [RichEditorUpdateTextSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdatetextspanstyleoptions-i.md) | Defines the text span style options. |
| [RichEditorUrlStyle](arkts-arkui-richeditor-comp-richeditorurlstyle-i.md) | URL information. |
| [SelectionMenuOptions](arkts-arkui-richeditor-comp-selectionmenuoptions-i.md) | Sets menu options. |

### Types

| Name | Description |
| --- | --- |
| [MenuCallback](arkts-arkui-richeditor-comp-menucallback-t.md) | Represents the callback invoked when the custom context menu on selection is shown or hidden. |
| [MenuOnAppearCallback](arkts-arkui-richeditor-comp-menuonappearcallback-t.md) | Represents the callback invoked when the custom context menu on selection appears. |
| [OnHoverCallback](arkts-arkui-richeditor-comp-onhovercallback-t.md) | Defines the callback triggered on hover. |
| [PasteEventCallback](arkts-arkui-richeditor-comp-pasteeventcallback-t.md) | Represents the callback invoked when a paste operation is about to complete. |
| [RichEditorSpan](arkts-arkui-richeditor-comp-richeditorspan-t.md) | Provides the span information of the **RichEditor** component. |
| [SubmitCallback](arkts-arkui-richeditor-comp-submitcallback-t.md) | Represents the callback invoked when the Enter key on the soft keyboard is pressed. |

### Enums

| Name | Description |
| --- | --- |
| [RichEditorDeleteDirection](arkts-arkui-richeditor-comp-richeditordeletedirection-e.md) | Defines the deletion direction. |
| [RichEditorResponseType](arkts-arkui-richeditor-comp-richeditorresponsetype-e.md) | Enumerates the response types of the menu. |
| [RichEditorSpanType](arkts-arkui-richeditor-comp-richeditorspantype-e.md) | Enumerates span types. |
| [UndoStyle](arkts-arkui-richeditor-comp-undostyle-e.md) | Enumerates the options for whether to retain the original style upon undo operations. |
