# TextArea

The **TextArea** component is a multi-line text input box. When the entered text exceeds the component width, it automatically wraps to the next line. It is suitable for scenarios that require multi-line text input, such as comment input, feedback forms, and content editing.

When the height is not set, the component has no default height and adapts its height to the content. When the width is not set, the component fills the maximum width by default.

> **NOTE:** 
> 
> - This component is supported since API version 7. Newly added APIs in later versions are marked with a superscript to indicate their earliest version.
> 
> - To set whether to clear the text selection and handles when touching outside the text component, use the [setTextSelectionClearPolicy](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#settextselectionclearpolicy) API.

## Child Components

None

## TextArea

```TypeScript
TextArea(value?: TextAreaOptions)
```

Defines the constructor of TextArea.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TextAreaInterface-(value?: TextAreaOptions): TextAreaAttribute--><!--Device-TextAreaInterface-(value?: TextAreaOptions): TextAreaAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [TextAreaOptions](arkts-arkui-textarea-comp-textareaoptions-i.md) | No | Parameters of the TextArea component. Default value: see TextAreaOptions. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TextAreaAttribute](arkts-arkui-textarea-comp-attribute.md#textareaattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported: |
| [TextAreaController](arkts-arkui-textarea-comp-textareacontroller-c.md) | The controller of the TextArea component inherits from [TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md). The involved APIs include [getTextContentRect](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentrect), [getTextContentLineCount](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentlinecount), [getCaretOffset](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getcaretoffset), [addText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#addtext), [deleteText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletetext), [getSelection](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getselection), [clearPreviewText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#clearpreviewtext), [setStyledPlaceholder](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#setstyledplaceholder), [deleteBackward](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletebackward), [scrollToVisible](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#scrolltovisible)<!--Del-->, and the system API [getText](arkts-arkui-common-comp-textcontentcontrollerbase-c-sys.md#gettext)<!--DelEnd-->. |

### Interfaces

| Name | Description |
| --- | --- |
| [TextAreaOptions](arkts-arkui-textarea-comp-textareaoptions-i.md) | Initialization parameters of TextArea. |

### Types

| Name | Description |
| --- | --- |
| [TextAreaSubmitCallback](arkts-arkui-textarea-comp-textareasubmitcallback-t.md) | Called when the Enter key on the soft keyboard is pressed. |

### Enums

| Name | Description |
| --- | --- |
| [TextAreaType](arkts-arkui-textarea-comp-textareatype-e.md) | Type of the multi-line text input box. |
