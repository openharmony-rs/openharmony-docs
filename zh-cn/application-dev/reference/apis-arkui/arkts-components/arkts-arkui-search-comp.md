# Search

搜索框组件，支持搜索图标、清除按钮、搜索按钮、placeholder提示文本、自定义键盘等功能配置，适用于浏览器的搜索内容输入框、应用内搜索等场景。

> **说明：** 
> 
> - 该组件从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 该组件仅支持单文本样式，若需实现富文本样式，建议使用[RichEditor](arkts-arkui-richeditor-comp.md)组件。
> 
> - 如需设置触摸文本组件外部时是否清除文本选中和手柄，可使用[setTextSelectionClearPolicy](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#settextselectionclearpolicy)接口。

## 子组件

无

## Search

```TypeScript
Search(options?: SearchOptions)
```

定义搜索组件构造函数。

**起始版本：** 8

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-SearchInterface-(options?: SearchOptions): SearchAttribute--><!--Device-SearchInterface-(options?: SearchOptions): SearchAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SearchOptions](arkts-arkui-search-comp-searchoptions-i.md) | 否 | 搜索框组件初始化选项。当需要设置搜索框的初始值、提示文本、图标或控制器时传入此参数，不传入时使用默认配置。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [SearchAttribute](arkts-arkui-search-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [SearchController](arkts-arkui-search-comp-searchcontroller-c.md) | Search组件的控制器继承自[TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md)，涉及的接口有[getTextContentRect](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentrect)、[getTextContentLineCount](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#gettextcontentlinecount)、[getCaretOffset](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getcaretoffset)、[addText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#addtext)、[deleteText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletetext)、[getSelection](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#getselection)、[clearPreviewText](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#clearpreviewtext)、[setStyledPlaceholder](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#setstyledplaceholder)、[deleteBackward](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#deletebackward)、[scrollToVisible](arkts-arkui-common-comp-textcontentcontrollerbase-c.md#scrolltovisible)<!--Del-->以及系统接口[getText](arkts-arkui-common-comp-textcontentcontrollerbase-c-sys.md#gettext)<!--DelEnd-->。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [CancelButtonOptions](arkts-arkui-search-comp-cancelbuttonoptions-i.md) | 定义清除按钮选项。 |
| [CancelButtonSymbolOptions](arkts-arkui-search-comp-cancelbuttonsymboloptions-i.md) | 定义清除按钮Symbol图标选项。 |
| [IconOptions](arkts-arkui-search-comp-iconoptions-i.md) | 定义图标选项。 |
| [SearchButtonOptions](arkts-arkui-search-comp-searchbuttonoptions-i.md) | 定义搜索按钮选项。 |
| [SearchOptions](arkts-arkui-search-comp-searchoptions-i.md) | Search初始化参数。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [SearchSubmitCallback](arkts-arkui-search-comp-searchsubmitcallback-t.md) | 点击搜索图标、搜索按钮或者按下软键盘搜索按钮时的回调事件。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [CancelButtonStyle](arkts-arkui-search-comp-cancelbuttonstyle-e.md) | 清除按钮样式枚举。 |
| [SearchType](arkts-arkui-search-comp-searchtype-e.md) | 搜索输入框类型。 |
