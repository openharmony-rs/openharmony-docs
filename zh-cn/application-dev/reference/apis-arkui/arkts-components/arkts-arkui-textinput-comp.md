# TextInput

单行文本输入框组件，用于接收用户的单行文本输入。支持多种输入类型（如文本、密码、邮箱、数字等）、自定义样式（字体、颜色、下划线、装饰线等）、输入过滤、密码输入模式、自动填充等功能，适用于登录注册、搜索、表单填写等多种场景。能够解决文本输入验证、格式化、安全输入等常见需求，简化开发流程、提升用户体验并增强数据安全性。

> **说明：** 
> 
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 该组件仅支持单文本样式，若需实现富文本样式，建议使用[RichEditor](arkts-arkui-richeditor-comp.md)组件。
> 
> - 如需设置触摸文本组件外部时是否清除文本选中和手柄，可使用[setTextSelectionClearPolicy](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#settextselectionclearpolicy)接口。

## 子组件

无

## TextInput

```TypeScript
TextInput(value?: TextInputOptions)
```

定义单行文本输入组件构造函数。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TextInputInterface-(value?: TextInputOptions): TextInputAttribute--><!--Device-TextInputInterface-(value?: TextInputOptions): TextInputAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextInputOptions](arkts-arkui-textinput-comp-textinputoptions-i.md) | 否 | TextInput组件参数。默认值undefined。不设置该参数时，输入框初始化为空。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TextInputAttribute](arkts-arkui-textinput-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)，还支持以下属性： |
| [TextInputController](arkts-arkui-textinput-comp-textinputcontroller-c.md) | TextInput组件的控制器继承自[TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md)，涉及的接口有[getTextContentRect](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentrect)、[getTextContentLineCount](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentlinecount)、[getCaretOffset](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getcaretoffset)、[addText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#addtext)、[deleteText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletetext)、[getSelection](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getselection)、[clearPreviewText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#clearpreviewtext)、[setStyledPlaceholder](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#setstyledplaceholder)、[deleteBackward](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletebackward)、[scrollToVisible](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#scrolltovisible)<!--Del-->以及系统接口[getText](arkts-arkui-common-comp-textcontentcontrollerbase-c-sys.md#gettext)<!--DelEnd-->。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [PasswordIcon](arkts-arkui-textinput-comp-passwordicon-i.md) | PasswordIcon对象。 |
| [SubmitEvent](arkts-arkui-textinput-comp-submitevent-i.md) | 定义用户提交事件。 |
| [TextInputOptions](arkts-arkui-textinput-comp-textinputoptions-i.md) | TextInput初始化参数。 |
| [UnderlineColor](arkts-arkui-textinput-comp-underlinecolor-i.md) | 定义下划线颜色宽度属性。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnContentScrollCallback](arkts-arkui-textinput-comp-oncontentscrollcallback-t.md) | 文本内容滚动回调。 |
| [OnPasteCallback](arkts-arkui-textinput-comp-onpastecallback-t.md) | 粘贴回调。 |
| [OnSubmitCallback](arkts-arkui-textinput-comp-onsubmitcallback-t.md) | 提交回调。 |
| [OnTextSelectionChangeCallback](arkts-arkui-textinput-comp-ontextselectionchangecallback-t.md) | 文本选择变化回调或光标位置变化回调。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [ContentType](arkts-arkui-textinput-comp-contenttype-e.md) | 自动填充类型。 |
| [EnterKeyType](arkts-arkui-textinput-comp-enterkeytype-e.md) | 输入法回车键类型。 |
| [InputType](arkts-arkui-textinput-comp-inputtype-e.md) | 单行文本输入框类型。 |
| [TextInputStyle](arkts-arkui-textinput-comp-textinputstyle-e.md) | 文本输入样式。 |
