# TextArea

多行文本输入框组件，当输入的文本内容超过组件宽度时会自动换行显示，适用于评论输入、反馈表单、内容编辑等需要多行文本输入的场景。

高度未设置时，组件无默认高度，自适应内容高度。宽度未设置时，默认撑满最大宽度。

> **说明：** 
> 
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 如需设置触摸文本组件外部时是否清除文本选中和手柄，可使用[setTextSelectionClearPolicy](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#settextselectionclearpolicy)接口。

## 子组件

无

## TextArea

```TypeScript
TextArea(value?: TextAreaOptions)
```

定义TextArea组件构造函数。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TextAreaInterface-(value?: TextAreaOptions): TextAreaAttribute--><!--Device-TextAreaInterface-(value?: TextAreaOptions): TextAreaAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextAreaOptions](arkts-arkui-textarea-comp-textareaoptions-i.md) | 否 | TextArea组件参数。默认值：详见TextAreaOptions。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TextAreaAttribute](arkts-arkui-textarea-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)，还支持以下属性： |
| [TextAreaController](arkts-arkui-textarea-comp-textareacontroller-c.md) | TextArea组件的控制器继承自[TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md)，涉及的接口有[getTextContentRect](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentrect)、[getTextContentLineCount](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentlinecount)、[getCaretOffset](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getcaretoffset)、[addText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#addtext)、[deleteText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletetext)、[getSelection](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getselection)、[clearPreviewText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#clearpreviewtext)、[setStyledPlaceholder](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#setstyledplaceholder)、[deleteBackward](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletebackward)、[scrollToVisible](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#scrolltovisible)<!--Del-->以及系统接口[getText](arkts-arkui-common-comp-textcontentcontrollerbase-c-sys.md#gettext)<!--DelEnd-->。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [TextAreaOptions](arkts-arkui-textarea-comp-textareaoptions-i.md) | TextArea初始化参数。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [TextAreaSubmitCallback](arkts-arkui-textarea-comp-textareasubmitcallback-t.md) | 软键盘按下回车键时的回调事件。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [TextAreaType](arkts-arkui-textarea-comp-textareatype-e.md) | 多行文本输入框类型。 |
