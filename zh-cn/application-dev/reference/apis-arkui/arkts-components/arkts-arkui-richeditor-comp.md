# RichEditor

支持图文混排和文本交互式编辑的组件。

> **说明：** 
> 
> - 该组件从API版本26.0.0开始支持[WithTheme](arkts-arkui-withtheme-comp.md)。

## 子组件

不包含子组件。

## RichEditor

```TypeScript
RichEditor(value: RichEditorOptions)
```

创建富文本组件时调用。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RichEditorInterface-(value: RichEditorOptions): RichEditorAttribute--><!--Device-RichEditorInterface-(value: RichEditorOptions): RichEditorAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [RichEditorOptions](arkts-arkui-richeditor-comp-richeditoroptions-i.md) | 是 | 富文本组件初始化选项。 |

## RichEditor

```TypeScript
RichEditor(options: RichEditorStyledStringOptions)
```

创建富文本组件时调用。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-RichEditorInterface-(options: RichEditorStyledStringOptions): RichEditorAttribute--><!--Device-RichEditorInterface-(options: RichEditorStyledStringOptions): RichEditorAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [RichEditorStyledStringOptions](arkts-arkui-richeditor-comp-richeditorstyledstringoptions-i.md) | 是 | 富文本组件初始化选项。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [RichEditorAttribute](arkts-arkui-richeditor-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md) | RichEditor组件控制器基类。 |
| [RichEditorController](arkts-arkui-richeditor-comp-richeditorcontroller-c.md) | RichEditor组件的控制器，继承自[RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md)。 |
| [RichEditorStyledStringController](arkts-arkui-richeditor-comp-richeditorstyledstringcontroller-c.md) | 使用属性字符串构建的RichEditor组件的控制器，继承自[RichEditorBaseController](arkts-arkui-richeditor-comp-richeditorbasecontroller-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [BuilderSpanInfo](arkts-arkui-richeditor-comp-builderspaninfo-i.md) | 定义**RichEditor**中BuilderSpan的身份与位置信息。 |
| [CopyEvent](arkts-arkui-richeditor-comp-copyevent-i.md) | 定义用户复制事件。 |
| [CutEvent](arkts-arkui-richeditor-comp-cutevent-i.md) | 定义用户剪切事件。 |
| [KeyboardOptions](arkts-arkui-richeditor-comp-keyboardoptions-i.md) | 设置自定义键盘是否支持避让功能。 |
| [LeadingMarginPlaceholder](arkts-arkui-richeditor-comp-leadingmarginplaceholder-i.md) | 前导边距占位符，用于表示文本段落左侧与组件边缘之间的距离。 |
| [PasteEvent](arkts-arkui-richeditor-comp-pasteevent-i.md) | 定义用户粘贴事件。 |
| [PlaceholderStyle](arkts-arkui-richeditor-comp-placeholderstyle-i.md) | 设置提示文本的字体样式。 |
| [PreviewMenuOptions](arkts-arkui-richeditor-comp-previewmenuoptions-i.md) | 预览菜单的选项。 |
| [RichEditorBuilderSpan](arkts-arkui-richeditor-comp-richeditorbuilderspan-i.md) | 定义**RichEditor**的BuilderSpan对象，提供身份识别与生命周期感知能力。 |
| [RichEditorBuilderSpanOptions](arkts-arkui-richeditor-comp-richeditorbuilderspanoptions-i.md) | 设置builder插入的偏移位置和样式。 |
| [RichEditorChangeValue](arkts-arkui-richeditor-comp-richeditorchangevalue-i.md) | 图文变化信息。 |
| [RichEditorDeleteValue](arkts-arkui-richeditor-comp-richeditordeletevalue-i.md) | 删除操作和被删除内容的信息。 |
| [RichEditorGesture](arkts-arkui-richeditor-comp-richeditorgesture-i.md) | 用户手势事件。 |
| [RichEditorImageSpan](arkts-arkui-richeditor-comp-richeditorimagespan-i.md) | 图片Span信息。 |
| [RichEditorImageSpanOptions](arkts-arkui-richeditor-comp-richeditorimagespanoptions-i.md) | 设置图片的偏移位置和图片样式信息。 |
| [RichEditorImageSpanResult](arkts-arkui-richeditor-comp-richeditorimagespanresult-i.md) | 后端返回的图片信息。 |
| [RichEditorImageSpanStyle](arkts-arkui-richeditor-comp-richeditorimagespanstyle-i.md) | 图片样式。 |
| [RichEditorImageSpanStyleResult](arkts-arkui-richeditor-comp-richeditorimagespanstyleresult-i.md) | 后端返回的图片样式信息。 |
| [RichEditorInsertValue](arkts-arkui-richeditor-comp-richeditorinsertvalue-i.md) | 插入文本的信息。 |
| [RichEditorLayoutStyle](arkts-arkui-richeditor-comp-richeditorlayoutstyle-i.md) | 图片布局信息。 |
| [RichEditorOptions](arkts-arkui-richeditor-comp-richeditoroptions-i.md) | RichEditor初始化参数。 |
| [RichEditorParagraphResult](arkts-arkui-richeditor-comp-richeditorparagraphresult-i.md) | 后端返回的段落信息。 |
| [RichEditorParagraphStyle](arkts-arkui-richeditor-comp-richeditorparagraphstyle-i.md) | 段落样式。 |
| [RichEditorParagraphStyleOptions](arkts-arkui-richeditor-comp-richeditorparagraphstyleoptions-i.md) | 段落样式选项。 |
| [RichEditorRange](arkts-arkui-richeditor-comp-richeditorrange-i.md) | 定义RichEditor的范围。 |
| [RichEditorSelection](arkts-arkui-richeditor-comp-richeditorselection-i.md) | 选中内容信息。 |
| [RichEditorSpanPosition](arkts-arkui-richeditor-comp-richeditorspanposition-i.md) | Span位置信息。 |
| [RichEditorSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorspanstyleoptions-i.md) | 文本样式选项。 |
| [RichEditorStyledStringOptions](arkts-arkui-richeditor-comp-richeditorstyledstringoptions-i.md) | RichEditor初始化参数。 |
| [RichEditorSymbolSpanOptions](arkts-arkui-richeditor-comp-richeditorsymbolspanoptions-i.md) | 设置SymbolSpan组件的偏移位置和样式。 |
| [RichEditorSymbolSpanStyle](arkts-arkui-richeditor-comp-richeditorsymbolspanstyle-i.md) | 组件SymbolSpan样式信息。 |
| [RichEditorSymbolSpanStyleResult](arkts-arkui-richeditor-comp-richeditorsymbolspanstyleresult-i.md) | 后端返回的SymbolSpan样式信息。 |
| [RichEditorTextSpan](arkts-arkui-richeditor-comp-richeditortextspan-i.md) | 文本Span信息。 |
| [RichEditorTextSpanOptions](arkts-arkui-richeditor-comp-richeditortextspanoptions-i.md) | 添加文本的偏移位置和文本样式信息。 |
| [RichEditorTextSpanResult](arkts-arkui-richeditor-comp-richeditortextspanresult-i.md) | 文本Span信息。 |
| [RichEditorTextStyle](arkts-arkui-richeditor-comp-richeditortextstyle-i.md) | 文本样式信息。 |
| [RichEditorTextStyleResult](arkts-arkui-richeditor-comp-richeditortextstyleresult-i.md) | 后端返回的文本样式信息。 |
| [RichEditorUpdateImageSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdateimagespanstyleoptions-i.md) | 图片的样式选项。 |
| [RichEditorUpdateSymbolSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdatesymbolspanstyleoptions-i.md) | SymbolSpan样式选项。 |
| [RichEditorUpdateTextSpanStyleOptions](arkts-arkui-richeditor-comp-richeditorupdatetextspanstyleoptions-i.md) | 文本样式选项。 |
| [RichEditorUrlStyle](arkts-arkui-richeditor-comp-richeditorurlstyle-i.md) | Url信息。 |
| [SelectionMenuOptions](arkts-arkui-richeditor-comp-selectionmenuoptions-i.md) | 菜单的选项。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [MenuCallback](arkts-arkui-richeditor-comp-menucallback-t.md) | 自定义选择菜单显示或隐藏时触发的回调事件。 |
| [MenuOnAppearCallback](arkts-arkui-richeditor-comp-menuonappearcallback-t.md) | 自定义选择菜单弹出时触发的回调事件。 |
| [OnHoverCallback](arkts-arkui-richeditor-comp-onhovercallback-t.md) | 鼠标悬浮触发回调。 |
| [PasteEventCallback](arkts-arkui-richeditor-comp-pasteeventcallback-t.md) | 粘贴完成前，触发回调。 |
| [RichEditorSpan](arkts-arkui-richeditor-comp-richeditorspan-t.md) | RichEditor span信息。 |
| [SubmitCallback](arkts-arkui-richeditor-comp-submitcallback-t.md) | 软键盘按下回车键时的回调事件。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [RichEditorDeleteDirection](arkts-arkui-richeditor-comp-richeditordeletedirection-e.md) | 删除方向。 |
| [RichEditorResponseType](arkts-arkui-richeditor-comp-richeditorresponsetype-e.md) | 菜单的响应类型。 |
| [RichEditorSpanType](arkts-arkui-richeditor-comp-richeditorspantype-e.md) | Span类型信息。 |
| [UndoStyle](arkts-arkui-richeditor-comp-undostyle-e.md) | 撤销还原是否保留原样式选项。 |
