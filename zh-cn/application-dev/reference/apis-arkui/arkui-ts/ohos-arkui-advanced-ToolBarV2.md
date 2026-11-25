# ToolBarV2
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @weixin_45530366-->
<!--Adviser: @Brilliantry_Rui-->

工具栏用于展示针对当前界面内容的操作选项，适用于需要为用户提供快速操作入口的场景。普通工具栏最多显示5个入口，超过则收纳入“更多”子项中，在最右侧显示。适用于需要对当前页面内容进行快捷操作的场景，可帮助用户快速访问常用功能，提升操作效率。<br />
该组件基于[状态管理（V2）](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)实现，相较于[状态管理（V1）](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，状态管理（V2）增强了对数据对象的深度观察与管理能力，不再局限于组件层级。借助状态管理（V2），开发者可以通过该组件更灵活地控制工具栏的数据和状态，实现更高效的用户界面刷新。<br>
从API版本26.1.0开始，当ToolBarV2设置[AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier)参数时，可使用高级工具栏功能，支持通过[AdvancedToolBarV2Item](#advancedtoolbarv2item)（继承自[ToolBarV2Item](#toolbarv2item)）配置高级工具栏子项。配置了高级子项的工具栏更为灵活，支持设置工具栏标题、溢出菜单、子项分组，并可根据工具栏可用空间自适应布局。高级工具栏支持水平（默认）和垂直两种布局方向，可通过[direction](#direction)接口设置。<br>

> **说明：**
>
> - 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 该组件仅可在Stage模型下使用。
>
> - 如果ToolBarV2设置[通用属性](ts-component-general-attributes.md)和[通用事件](ts-component-general-events.md)，编译工具链会额外生成节点__Common__，并将通用属性或通用事件挂载在__Common__上，而不是直接应用到ToolBarV2本身。这可能导致开发者设置的通用属性或通用事件不生效或不符合预期，因此，不建议ToolBarV2设置通用属性和通用事件。
>
> - 当系统切换深浅色模式时，普通工具栏背景色不会自动跟随切换。

## 导入模块

```ts
import { ToolBarV2 } from '@kit.ArkUI';
```

## 子组件

无


## ToolBarV2

ToolBarV2({toolBarList: ToolBarV2Item\[], activatedIndex?: number, dividerModifier?: DividerModifier, toolBarModifier?: ToolBarV2Modifier, advancedToolBarModifier?: AdvancedToolBarV2Modifier})

工具栏。

**装饰器类型：**@ComponentV2

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                   | 类型                                                               | 必填 | 装饰器类型               | 说明                                                           |
| -------------------- | ---------------------------------------------------------------- | -- |---------------------|--------------------------------------------------------------|
| toolBarList          | [ToolBarV2Item](#toolbarv2item)\[]                               | 是  | @Param<br/>@Require | 工具栏子项列表，最多显示5个子项，超过则收纳至"更多"子项中。<br />**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。|
| activatedIndex    | number                                                           | 否  | @Param              | 被激活的子项索引。<br />默认值：-1，即无工具栏子项为激活态。<br />取值范围：[-1,4]。<br />**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。|
| dividerModifier | [DividerModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否  | @Param              | 工具栏头部分割线属性，可设置分割线高度、颜色等。设置后在工具栏顶部显示指定样式的分割线。<br />默认不生效。<br />**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。|
| toolBarModifier | [ToolBarV2Modifier](#toolbarv2modifier)                          | 否  | @Param              | 工具栏属性，可设置工具栏高度、背景色、内边距（仅在工具栏子项数量小于5时生效）、是否显示按压态。设置后工具栏将按指定样式自定义外观。<br />默认不生效。<br />**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。|
| advancedToolBarModifier | [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 否 | @Param | 高级工具栏属性，将布局属性、样式配置和溢出菜单样式合并至单个modifier中，可设置工具栏主轴长度、交叉轴长度、布局方向。其中，主轴指沿布局方向的长度（水平布局时即宽度），交叉轴指垂直于布局方向的长度（水平布局时即高度）；溢出菜单指工具栏空间不足时收纳剩余子项的菜单；溢出菜单按钮由[AdvancedToolBarV2Item](#advancedtoolbarv2item)的isShowOverflowMenu为true的子项承载，菜单样式可通过[overflowMenuStyle](#overflowmenustyle)设置。设置后工具栏将按指定样式自定义外观，并可使用高级工具栏功能（如配置[AdvancedToolBarV2Item](#advancedtoolbarv2item)、溢出菜单、子项分组等）。<br />默认不生效。<br />**起始版本：** 26.1.0<br />**模型约束：** 此接口仅可在Stage模型下使用。<br />**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## ToolBarV2Item

定义工具栏子项。

**装饰器类型：**@ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                           | 类型                                              | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
| ---------------------------- | ----------------------------------------------- | -- | -- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| content                      | [ToolBarV2ItemText](#toolbarv2itemtext)         | 否  | 否 | 工具栏子项的文本。<br />**装饰器类型：** @Trace                                                                                                                                                                                                           |
| action                       | [ToolBarV2ItemAction](#toolbarv2itemaction)     | 否  | 是  | 工具栏子项点击事件。<br />默认无点击事件。<br />**装饰器类型：** @Trace                                                                                                                                                                                      |
| icon                         | [ToolBarV2ItemIconType](#toolbarv2itemicontype) | 否  | 是 | 工具栏子项的图标。<br />默认不显示图标。<br />**装饰器类型：** @Trace                                                                                                                                                                                        |
| state                        | [ToolBarV2ItemState](#toolbarv2itemstate)       | 否  | 是 | 工具栏子项的状态。<br />默认值：ToolBarV2ItemState.ENABLE。<br />**装饰器类型：** @Trace                                                                                                                                                                           |
| accessibilityText     | [ResourceStr](ts-types.md#resourcestr)          | 否  | 是 | 工具栏子项的无障碍文本属性。当组件不包含文本属性时，屏幕朗读选中此组件时不播报，使用者无法清楚地知道当前选中了什么组件。为了解决此场景，开发人员可为不包含文字信息的组件设置无障碍文本，当屏幕朗读选中此组件时播报无障碍文本的内容，帮助屏幕朗读的使用者清楚地知道自己选中了什么组件。<br />默认值为当前项content属性内容。<br />**装饰器类型：** @Trace                                           |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr)          | 否  | 是 |  工具栏子项的无障碍描述。此描述用于向用户详细解释当前组件，开发人员应为组件的这一属性提供较为详尽的文本说明，以协助用户理解即将执行的操作及其可能产生的后果。特别是当这些后果无法仅从组件的属性和无障碍文本中直接获知时。如果组件同时具备文本属性和无障碍说明属性，当组件被选中时，系统将首先播报组件的文本属性，随后播报无障碍说明属性的内容。<br />默认值：“单指双击即可执行”。<br />**装饰器类型：** @Trace                        |
| accessibilityLevel  | string                                          | 否  | 是 | 工具栏子项无障碍重要性。用于控制当前项是否可被无障碍辅助服务所识别。<br />支持的值为：<br />"auto"：当前值转换为"yes"。<br />"yes"：当前组件可被无障碍辅助服务所识别。<br />"no"：当前组件不可被无障碍辅助服务所识别。<br />"no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。<br />默认值："auto"<br />**装饰器类型：** @Trace |

### constructor

constructor(options: ToolBarV2ItemOptions)

ToolBarV2Item的构造函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名       | 类型                                            | 必填 | 说明       |
| :------ |:----------------------------------------------| :- | :------- |
| options | [ToolBarV2ItemOptions](#toolbarv2itemoptions) | 是  | 工具栏子项信息。 |

## ToolBarV2ItemOptions

用于构建ToolBarV2Item对象。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                       | 类型                                              | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
|:-------------------------| :---------------------------------------------- |:---|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| content                  | [ToolBarV2ItemText](#toolbarv2itemtext)         | 否  | 否  | 工具栏子项的文本。                                                                                                                                                                                                           |
| action                   | [ToolBarV2ItemAction](#toolbarv2itemaction)     | 否  | 是  | 工具栏子项点击事件。<br />默认无点击事件。                                                                                                                                                                                            |
| icon                     | [ToolBarV2ItemIconType](#toolbarv2itemicontype) | 否  | 是  | 工具栏子项的图标。<br />默认不显示图标。                                                                                                                                                                                             |
| state                    | [ToolBarV2ItemState](#toolbarv2itemstate)       | 否  | 是  | 工具栏子项的状态。<br />默认值：ToolBarV2ItemState.ENABLE。                                                                                                                                                                  |
| accessibilityText        | [ResourceStr](ts-types.md#resourcestr)          | 否  | 是  | 工具栏子项的无障碍文本属性。当组件不包含文本属性时，屏幕朗读选中此组件时不播报，使用者无法清楚地知道当前选中了什么组件。为了解决此场景，开发人员可为不包含文字信息的组件设置无障碍文本，当屏幕朗读选中此组件时播报无障碍文本的内容，帮助屏幕朗读的使用者清楚地知道自己选中了什么组件。<br />默认值为当前项content属性内容。                                          |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr)          | 否  | 是  | 工具栏子项的无障碍描述。此描述用于向用户详细解释当前组件，开发人员应为组件的这一属性提供较为详尽的文本说明，以协助用户理解即将执行的操作及其可能产生的后果。特别是当这些后果无法仅从组件的属性和无障碍文本中直接获知时。如果组件同时具备文本属性和无障碍说明属性，当组件被选中时，系统将首先播报组件的文本属性，随后播报无障碍说明属性的内容。<br />默认值：“单指双击即可执行”。                        |
| accessibilityLevel       | string                                          | 否  | 是  | 工具栏子项无障碍重要性。用于控制当前项是否可被无障碍辅助服务所识别。<br />支持的值为：<br />"auto"：当前值转换为"yes"。<br />"yes"：当前组件可被无障碍辅助服务所识别。<br />"no"：当前组件不可被无障碍辅助服务所识别。<br />"no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。<br />默认值："auto" |

## ToolBarV2ItemText

定义工具栏子项的文本。

**装饰器类型：**@ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                  | 类型                                                          | 只读 | 可选 | 说明                                                       |
|:--------------------|:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| text                | [ResourceStr](ts-types.md#resourcestr)                      | 否  | 否  | 工具栏子项的文本。<br/>**装饰器类型：** @Trace                                                |
| color               | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项的文本的颜色。<br/>默认值：$r('sys.color.font_primary')<br/>**装饰器类型：** @Trace       |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项在激活态下文本的颜色。<br />默认值：$r('sys.color.font_emphasize')<br/>**装饰器类型：** @Trace |

### constructor

constructor(options: ToolBarV2ItemTextOptions)

ToolBarV2ItemText的构造函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名       | 类型                                                    | 必填 | 说明         |
| :------ |:------------------------------------------------------| :- | :--------- |
| options | [ToolBarV2ItemTextOptions](#toolbarv2itemtextoptions) | 是  | 工具栏子项文本信息。 |

## ToolBarV2ItemTextOptions

用于构建ToolBarV2ItemText对象。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                  | 类型                                                          | 只读 | 可选 | 说明                                                       |
| :------------------ |:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| text                | [ResourceStr](ts-types.md#resourcestr)                      | 否  | 否  | 工具栏子项的文本。                                                |
| color          | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项的文本的颜色。<br/>默认值：$r('sys.color.font_primary')       |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项在激活态下文本的颜色。<br />默认值：$r('sys.color.font_emphasize') |

## ToolBarV2ItemAction

type ToolBarV2ItemAction = (index: number) => void

工具栏子项点击事件回调类型。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名   | 类型     | 必填 | 说明 |
|:------|:-------|:---|----|
| index | number | 是  | 触发点击事件的工具栏子项索引。 |

## ToolBarV2ItemImage

定义工具栏子项的普通图标。

**装饰器类型：**@ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                 | 类型                                                          | 只读 | 可选 | 说明                                                       |
|:-------------------|:------------------------------------------------------------|:---|:---| :---------------------------------------------------------|
| src                | [ResourceStr](ts-types.md#resourcestr)                      | 否  | 否 |  工具栏子项的图标。<br/>**装饰器类型：** @Trace                                                |
| color              | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是 |  工具栏子项的图标的颜色。<br/>默认值：$r('sys.color.icon_primary')<br/>**装饰器类型：** @Trace       |
| activatedColor     | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是 | 工具栏子项在激活态下图标的颜色。<br/>默认值：$r('sys.color.icon_emphasize')<br/>**装饰器类型：** @Trace |

### constructor

constructor(options: ToolBarV2ItemImageOptions)

ToolBarV2ItemImage的构造函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名       | 类型                                                    | 必填 | 说明         |
| :------ | :------------------------------------------------------ | :- | :--------- |
| options | [ToolBarV2ItemImageOptions](#toolbarv2itemimageoptions) | 是  | 工具栏子项图标信息。 |

## ToolBarV2ItemImageOptions

用于构建ToolBarV2ItemImage对象。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                  | 类型                                                          | 只读 | 可选 | 说明                                                       |
|:--------------------|:------------------------------------------------------------|:---|:---|:---------------------------------------------------------|
| src                 | [ResourceStr](ts-types.md#resourcestr)                      | 否  | 否  | 工具栏子项的图标。                                                |
| color               | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项的图标的颜色。<br/>默认值：$r('sys.color.icon_primary')       |
| activatedColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否  | 是  | 工具栏子项在激活态下图标的颜色。<br/>默认值：$r('sys.color.icon_emphasize') |

## ToolBarV2SymbolGlyph

ToolBarV2SymbolGlyph定义Symbol图标的属性。

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称        | 类型                                                                   | 只读 | 可选 | 说明                                                                                   |
| :-------- | :------------------------------------------------------------------- |:---|:---|  :----------------------------------------------------------------------------------- |
| normal    | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | 否  | 否  | 工具栏symbol图标普通态样式。<br/>**装饰器类型：** @Trace   |
| activated | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | 否  | 是  | 工具栏symbol图标激活态样式。<br />默认值：fontColor：\$r('sys.color.icon\_emphasize')，fontSize：24vp。<br/>**装饰器类型：** @Trace |

### constructor

constructor(options: ToolBarV2SymbolGlyphOptions)

ToolBarV2SymbolGlyph的构造函数。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名     | 类型                                                        | 必填 | 说明          |
| :------ | :---------------------------------------------------------- | :- | :---------- |
| options | [ToolBarV2SymbolGlyphOptions](#toolbarv2symbolglyphoptions) | 是  | Symbol图标信息。 |

## ToolBarV2SymbolGlyphOptions

ToolBarV2SymbolGlyphOptions定义Symbol图标的属性。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称        | 类型                                                                   | 只读 | 可选 | 说明                                                                                   |
| --------- | -------------------------------------------------------------------- | -- | -- | ------------------------------------------------------------------------------------ |
| normal    | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | 否 | 否  | 工具栏symbol图标普通态样式。   |
| activated | [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | 否 | 是  | 工具栏symbol图标激活态样式。<br />默认值：fontColor：\$r('sys.color.icon\_emphasize')，fontSize：24vp。 |

## ToolBarV2ItemIconType

type ToolBarV2ItemIconType = ToolBarV2ItemImage | ToolBarV2SymbolGlyph

工具栏子项图标内容的联合类型。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型                                            | 说明            |
|:----------------------------------------------| :------------ |
| [ToolBarV2ItemImage](#toolbarv2itemimage)     | 用于定义普通图标。     |
| [ToolBarV2SymbolGlyph](#toolbarv2symbolglyph) | 用于定义Symbol图标。 |

## ToolBarV2ItemState

工具栏子项状态枚举。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称       | 值 | 说明              |
| -------- | - | --------------- |
| ENABLE   | 1 | 工具栏子项为正常可点击状态。  |
| DISABLE  | 2 | 工具栏子项为不可点击状态。   |
| ACTIVATE | 3 | 工具栏子项为激活状态，可点击。 |

## ToolBarV2Modifier

ToolBarV2Modifier提供设置工具栏高度(height)、背景色(backgroundColor)、左右内边距（padding，仅在子项数量小于5个时生效）、是否显示按压态（stateEffect）的方法。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### backgroundColor

backgroundColor(backgroundColor: ColorMetrics): ToolBarV2Modifier

设置工具栏背景色的接口，调用该方法可自定义绘制。


**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名             | 类型                                                          | 必填 | 说明                                                                |
| --------------- |-------------------------------------------------------------| -- | ----------------------------------------------------------------- |
| backgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 是  | 工具栏背景色。<br />默认背景色为\$r('sys.color.ohos\_id\_color\_toolbar\_bg')。 |

**返回值：**

| 类型                                      | 说明                                      |
|-----------------------------------------|-----------------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | 设置背景色后的ToolBarV2Modifier对象，可用于链式调用其他方法进一步自定义工具栏样式。 |

### padding

padding(padding: LengthMetrics): ToolBarV2Modifier

设置工具栏左右内边距的接口，调用该方法可自定义绘制。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名     | 类型                                                            | 必填 | 说明                                                                  |
| ------- |---------------------------------------------------------------| -- | ------------------------------------------------------------------- |
| padding | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 是  | 工具栏左右内边距，仅在子项数量小于5个时生效，超过则设置值无效。<br />默认单位：vp。<br />当子项数量少于5个时，工具栏默认左右内边距为24vp；当子项数量达到或超过5个时，工具栏默认左右内边距为0vp。 |

**返回值：**

| 类型                                      | 说明                              |
|-----------------------------------------|---------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | 设置内边距后的ToolBarV2Modifier对象，可用于链式调用其他方法进一步自定义工具栏样式。 |
### height

height(height: LengthMetrics): ToolBarV2Modifier

设置工具栏高度的接口，调用该方法可自定义绘制，此高度不包含分割线高度。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名    | 类型                                                                 | 必填 | 说明                                |
| ------ | ------------------------------------------------------------------ | -- | --------------------------------- |
| height | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 是  | 工具栏高度。<br />默认单位：vp。<br />工具栏高度默认为56vp（不包含分割线）。 |

**返回值：**

| 类型                                      | 说明                             |
|-----------------------------------------|--------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | 设置高度后的ToolBarV2Modifier对象，可用于链式调用其他方法进一步自定义工具栏样式。 |

### stateEffect

stateEffect(stateEffect: boolean): ToolBarV2Modifier

设置是否显示按压态效果的接口。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 18开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名         | 类型      | 必填 | 说明                                                     |
| ----------- | ------- | -- |--------------------------------------------------------|
| stateEffect | boolean | 是  | 工具栏是否显示按压态效果。<br />true为显示按压态效果，false为移除按压态效果。默认为true。 |

**返回值：**

| 类型                                      | 说明                                  |
|-----------------------------------------|-------------------------------------|
| [ToolBarV2Modifier](#toolbarv2modifier) | 设置按压态效果后的ToolBarV2Modifier对象，可用于链式调用其他方法进一步自定义工具栏样式。 |

## ToolBarV2ItemPlacement

工具栏子项放置位置枚举。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称      | 值 | 说明                                                   |
| --------- | - | ------------------------------------------------------ |
| MAIN      | 0 | 中间区域（默认）。适用于主内容区域显示的主要工具栏操作。水平布局时对应中间区域，垂直布局时对应中间区域。 |
| LEADING   | 1 | 前导半区。适用于在主内容之前放置的主要操作。水平布局时对应左侧区域，垂直布局时对应顶部区域。           |
| TRAILING  | 2 | 尾随半区。适用于在主内容之后放置的次要或溢出操作。水平布局时对应右侧区域，垂直布局时对应底部区域。      |

**示例：**

请参考[AdvancedToolBarV2Item](#advancedtoolbarv2item)接口的示例。

## AdvancedToolBarV2Item

定义高级工具栏子项，继承自[ToolBarV2Item](#toolbarv2item)，在其基础上扩展了高级布局能力，支持自定义构造器、放置位置、显示优先级、激活背景色、子项尺寸、分割线、文本可见性、标题配置、溢出菜单按钮、子项分组等。

具有相同非空[groupID](#advancedtoolbarv2itemparams)的子项构成一个分组。分组级别的配置（放置位置）从数组中携带该groupID的第一个子项读取。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。


| 名称                     | 类型                                              | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| builder                  | [CustomBuilder](ts-types.md#custombuilder8)       | 否   | 是   | 工具栏子项的自定义内容构造器。设置后，文本和图标不生效。<br />默认值：undefined。<br />值为undefined时，不使用自定义构造器，文本和图标正常生效。<br />**装饰器类型：** @Trace                                                                                                          |
| placement                | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | 否   | 是   | 工具栏子项的放置位置。<br />默认值：ToolBarV2ItemPlacement.MAIN。<br />**装饰器类型：** @Trace                                                                                                                              |
| displayPriority          | number                                            | 否   | 是   | 工具栏子项在布局容器中的显示优先级。值越大优先级越高。工具栏空间不足时，显示优先级低的子项先被折叠至溢出菜单；值为0时该子项始终收纳至溢出菜单；值为负数或非有限值时按默认值处理。<br />取值范围：[0, +∞)。<br />默认值：1。<br />**装饰器类型：** @Trace                                                                                               |
| activatedBackgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 子项在激活态（[ACTIVATE](#toolbarv2itemstate)）下的背景色。当子项仅纯图标渲染时生效；当子项同时渲染图标与文本时该属性被忽略且不报错。未指定时默认透明，建议使用$r('sys.color.comp_background_emphasize')。<br />默认值：Color.Transparent。<br />**装饰器类型：** @Trace |
| id                       | string                                            | 否   | 是   | 工具栏子项的唯一标识。<br />默认值：undefined。<br />值为undefined时，不设置唯一标识。<br />**装饰器类型：** @Trace                                                                                                                                                                        |
| itemSize                 | [Size](../js-apis-arkui-graphics.md#size)          | 否   | 是   | 工具栏子项的尺寸（宽×高）。<br />水平方向：56vp（宽）× 48vp（高）；垂直方向：48vp（宽）× 56vp（高）。<br />默认值：主轴56vp × 交叉轴48vp。<br />**装饰器类型：** @Trace                                                              |
| isShowSeparator          | boolean                                           | 否   | 是   | 是否在该子项后显示分割线。true表示在该子项后显示分割线（工具栏最后一个子项后不显示）；false表示在该子项后不显示分割线。<br />默认值：false。<br />**装饰器类型：** @Trace                                                                                          |
| isShowText               | boolean                                           | 否   | 是   | 是否显示子项的文本内容。true表示显示子项的文本内容；false表示不显示content指定的文本，但content仍用于无障碍和溢出菜单识别。在纯图标显示的场景使用。<br />默认值：true。<br />**装饰器类型：** @Trace                                   |
| titleConfigs             | [ToolBarV2TitleConfigs](#toolbarv2titleconfigs) | 否   | 是   | 高级工具栏标题配置。设置后，该子项仅作为标题的配置载体，不再作为普通子项渲染，仅在水平布局时生效；作为标题载体时仍需传入必填字段content，但该内容不渲染为子项文本。建议仅在一个子项上设置titleConfigs（多个同时设置时仅一个标题生效）。<br />默认值：undefined。<br />值为undefined时，该子项不渲染为标题。<br />**装饰器类型：** @Trace |
| isShowOverflowMenu       | boolean                                           | 否   | 是   | 是否将该子项作为工具栏的溢出菜单按钮。true表示该子项作为溢出菜单按钮，当存在被折叠的子项时显示，点击后弹出溢出菜单；false表示不作为溢出菜单按钮。<br />该子项的icon为[ToolBarV2SymbolGlyph](#toolbarv2symbolglyph)时作为按钮图标，否则显示默认的更多图标。作为溢出菜单按钮时，该子项的action不生效。<br />建议仅在一个[ToolBarV2ItemPlacement](#toolbarv2itemplacement)为TRAILING的子项上设置。<br />默认值：false。<br />**装饰器类型：** @Trace |
| groupID                  | string                                            | 否   | 是   | 分组标识。具有相同非空groupID的子项将作为一个可视分组渲染。分组级别的配置从数组中携带该groupID的第一个子项读取。<br />默认值：undefined。<br />值为undefined时，该子项不参与分组。<br />**装饰器类型：** @Trace                                                              |
| groupStyle               | [ToolBarV2ItemGroupStyle](#toolbarv2itemgroupstyle) | 否   | 是   | 该子项所属分组的样式配置。相同groupID的第一个设置groupStyle的子项上的值生效，后续具有相同groupID的子项上的值将被忽略。<br />默认值：undefined。<br />值为undefined时，不设置分组样式配置。<br />**装饰器类型：** @Trace                                                                                  |

### constructor

constructor(params: AdvancedToolBarV2ItemParams)

AdvancedToolBarV2Item的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名   | 类型                                                            | 必填 | 说明         |
| :------- | :-------------------------------------------------------------- | :--- | :----------- |
| params  | [AdvancedToolBarV2ItemParams](#advancedtoolbarv2itemparams) | 是   | 工具栏子项信息。 |

**示例：**

该示例通过设置[AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier)启用高级工具栏功能，使用[AdvancedToolBarV2Item](#advancedtoolbarv2item)配置[ToolBarV2ItemPlacement](#toolbarv2itemplacement)放置位置（LEADING/MAIN/TRAILING）与groupID分组，展示子项在不同区域的放置效果及分组展示。

```ts
import {
  AdvancedToolBarV2Item, AdvancedToolBarV2Modifier, ToolBarV2ItemPlacement, ToolBarV2ItemText,
  ToolBarV2ItemImage, ToolBarV2, LengthMetrics
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: AdvancedToolBarV2Item[] = [];
  private advancedToolBarModifier: AdvancedToolBarV2Modifier =
    new AdvancedToolBarV2Modifier().mainAxisLength(LengthMetrics.vp(350));

  aboutToAppear() {
    // 分组一：具有相同groupID的子项构成一个可视分组
    // 中间区域（默认）：主内容区域显示的主要操作
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: '复制' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_copy') }),
        groupID: 'group1',
        action: () => {
        },
      })
    );
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: '粘贴' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_paste') }),
        groupID: 'group1',
        action: () => {
        },
      })
    );
    // 前导半区：放置在主内容之前的操作
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: '全选' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_select_all') }),
        placement: ToolBarV2ItemPlacement.LEADING,
        action: () => {
        },
      })
    );
    // 尾随半区：放置在主内容之后的操作
    this.toolbarList.push(
      new AdvancedToolBarV2Item({
        content: new ToolBarV2ItemText({ text: '分享' }),
        icon: new ToolBarV2ItemImage({ src: $r('sys.media.ohos_ic_public_share') }),
        placement: ToolBarV2ItemPlacement.TRAILING,
        action: () => {
        },
      })
    );
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            advancedToolBarModifier: this.advancedToolBarModifier,
            toolBarList: this.toolbarList,
          })
        }
      }
      .backgroundColor('#F0FAFF')
      .align(Alignment.Bottom)
      .width('100%')
      .height('50%')
      .padding({ bottom: 10 })
    }
  }
}
```

![zh-cn\_image\_toolbar\_example04](figures/image-toolbar-example04.png)

## AdvancedToolBarV2ItemParams

用于构建AdvancedToolBarV2Item对象，继承自[ToolBarV2ItemOptions](#toolbarv2itemoptions)，在其基础上扩展了高级字段。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                     | 类型                                              | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
| :----------------------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| builder                  | [CustomBuilder](ts-types.md#custombuilder8)       | 否   | 是   | 工具栏子项的自定义内容构造器。设置后，文本和图标不生效。<br />默认值：undefined。<br />值为undefined时，不使用自定义构造器，文本和图标正常生效。                                                                                                                                  |
| placement                | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | 否   | 是   | 工具栏子项的放置位置。<br />默认值：ToolBarV2ItemPlacement.MAIN。                                                                                                                                                     |
| displayPriority          | number                                            | 否   | 是   | 工具栏子项在布局容器中的显示优先级。值越大优先级越高。工具栏空间不足时，显示优先级低的子项先被折叠至溢出菜单；值为0时该子项始终收纳至溢出菜单；值为负数或非有限值时按默认值处理。<br />取值范围：[0, +∞)。<br />默认值：1。                                                                                                                       |
| activatedBackgroundColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 子项在激活态（[ACTIVATE](#toolbarv2itemstate)）下的背景色。当子项仅纯图标渲染时生效；当子项同时渲染图标与文本时该属性被忽略且不报错。未指定时默认透明，建议使用$r('sys.color.comp_background_emphasize')。<br />默认值：Color.Transparent。                                 |
| id                       | string                                            | 否   | 是   | 工具栏子项的唯一标识。<br />默认值：undefined。<br />值为undefined时，不设置唯一标识。                                                                                                                                                                       |
| itemSize                 | [Size](../js-apis-arkui-graphics.md#size)          | 否   | 是   | 工具栏子项的尺寸（宽×高）。<br />水平方向：56vp（宽）× 48vp（高）；垂直方向：48vp（宽）× 56vp（高）。<br />默认值：主轴56vp × 交叉轴48vp。                                                                                  |
| isShowSeparator          | boolean                                           | 否   | 是   | 是否在该子项后显示分割线。true表示在该子项后显示分割线（工具栏最后一个子项后不显示）；false表示在该子项后不显示分割线。<br />默认值：false。                                                                                                            |
| isShowText               | boolean                                           | 否   | 是   | 是否显示子项的文本内容。true表示显示子项的文本内容；false表示不显示content指定的文本，但content仍用于无障碍和溢出菜单识别。<br />默认值：true。                                                |
| titleConfigs             | [ToolBarV2TitleConfigs](#toolbarv2titleconfigs) | 否   | 是   | 高级工具栏标题配置。设置后，该子项仅作为标题的配置载体，不再作为普通子项渲染，仅在水平布局时生效；作为标题载体时仍需传入必填字段content，但该内容不渲染为子项文本。建议仅在一个子项上设置titleConfigs（多个同时设置时仅一个标题生效）。<br />默认值：undefined。<br />值为undefined时，该子项不渲染为标题。 |
| isShowOverflowMenu       | boolean                                           | 否   | 是   | 是否将该子项作为工具栏的溢出菜单按钮。true表示该子项作为溢出菜单按钮，当存在被折叠的子项时显示，点击后弹出溢出菜单；false表示不作为溢出菜单按钮。<br />该子项的icon为[ToolBarV2SymbolGlyph](#toolbarv2symbolglyph)时作为按钮图标，否则显示默认的更多图标。作为溢出菜单按钮时，该子项的action不生效。<br />建议仅在一个[ToolBarV2ItemPlacement](#toolbarv2itemplacement)为TRAILING的子项上设置。<br />默认值：false。 |
| groupID                  | string                                            | 否   | 是   | 分组标识。具有相同非空groupID的子项将作为一个可视分组渲染。分组级别的配置从数组中携带该groupID的第一个子项读取。<br />默认值：undefined。<br />值为undefined时，该子项不参与分组。                                                                                                                                   |
| groupStyle               | [ToolBarV2ItemGroupStyle](#toolbarv2itemgroupstyle) | 否   | 是   | 该子项所属分组的样式配置。相同groupID的第一个设置groupStyle的子项上的值生效，后续具有相同groupID的子项上的值将被忽略。<br />默认值：undefined。<br />值为undefined时，不设置分组样式配置。                                                                                  |

## ToolBarV2TitleConfigs

定义高级工具栏的标题配置。设置后，承载该配置的子项仅作为标题的配置载体，不再作为普通子项渲染。

工具栏空间不足时，优先压缩标题宽度，仍不足时按displayPriority从低到高折叠子项至溢出菜单。标题仅在水平布局（direction为[Axis](ts-appendix-enums.md#axis).Horizontal）时生效。未配置副标题时标题单行显示；配置副标题（subTitleContent）时，主标题在上、副标题在下分两行显示，副标题跟随标题的placement和visible。主标题与副标题均为单行显示，超出可用宽度时以省略号显示。

> **说明：**
>
> - 普通子项指在工具栏中按自身content、icon或builder渲染为按钮、可点击并参与折叠与溢出菜单收纳的子项。作为标题载体时，该子项不显示content文本和icon图标，不响应action点击事件，不参与折叠与溢出菜单收纳；state、builder、itemSize、isShowSeparator、isShowText、activatedBackgroundColor、displayPriority、isShowOverflowMenu及accessibilityText、accessibilityDescription、accessibilityLevel等子项级字段均不生效。
> - 标题区域由titleConfigs.placement决定，默认值为ToolBarV2ItemPlacement.LEADING；承载子项自身的placement不生效。
> - content为ToolBarV2ItemOptions的必填字段，作为标题载体时仍需传入，但传入内容不渲染为子项文本，标题文本由titleConfigs.content决定。
> - 标题与溢出菜单按钮默认不作为可收纳项，不会被折叠隐藏；极端空间不足时二者可能发生重叠，可通过减小titleConfigs.style.minLength或设置titleConfigs.visible为false隐藏标题来保障显示效果。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称      | 类型                                              | 只读 | 可选 | 说明                                                                                                                                                                        |
| :-------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| content   | [ResourceStr](ts-types.md#resourcestr)            | 否   | 否   | 工具栏标题的文本内容。<br />值为undefined、空字符串、纯空白字符串或资源解析失败时，不渲染标题。<br />**装饰器类型：** @Trace                                                                                                        |
| subTitleContent | [ResourceStr](ts-types.md#resourcestr) | 否   | 是   | 标题下方显示的副标题文本内容。<br />默认值：undefined。<br />值为undefined、空字符串、纯空白字符串或资源解析失败时，不显示副标题，标题回落为单行布局。<br />**装饰器类型：** @Trace |
| placement | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | 否   | 是   | 标题所在的区域。<br />默认值：ToolBarV2ItemPlacement.LEADING。<br />**装饰器类型：** @Trace |
| visible   | boolean                                           | 否   | 是   | 是否显示标题。true表示显示；false表示不显示，且不占用布局空间。<br />默认值：true。<br />**装饰器类型：** @Trace                                                                    |
| style     | [ToolBarV2TitleStyle](#toolbarv2titlestyle)       | 否   | 是   | 标题样式。<br />默认值：undefined。<br />值为undefined时，使用默认样式。<br />**装饰器类型：** @Trace                                                                              |
| subTitleStyle | [ToolBarV2TitleStyle](#toolbarv2titlestyle) | 否   | 是   | 副标题的样式。<br />默认值：undefined。<br />值为undefined时，使用副标题默认样式：fontSize默认14fp、fontColor默认$r('sys.color.font_secondary')、fontWeight默认FontWeight.Regular；minLength对副标题不生效。<br />**装饰器类型：** @Trace |

### constructor

constructor(options?: ToolBarV2TitleOptions)

ToolBarV2TitleConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名  | 类型                                            | 必填 | 说明               |
| :------ | :---------------------------------------------- | :--- | :----------------- |
| options | [ToolBarV2TitleOptions](#toolbarv2titleoptions) | 否   | 工具栏标题配置信息。 |

## ToolBarV2TitleOptions

用于构建ToolBarV2TitleConfigs对象。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称      | 类型                                              | 只读 | 可选 | 说明                                                                        |
| :-------- | :------------------------------------------------ | :--- | :--- | :-------------------------------------------------------------------------- |
| content   | [ResourceStr](ts-types.md#resourcestr)            | 否   | 是   | 工具栏标题的文本内容。<br />默认值：空字符串。<br />值为undefined、空字符串、纯空白字符串或资源解析失败时，不渲染标题。 |
| subTitleContent | [ResourceStr](ts-types.md#resourcestr) | 否   | 是   | 标题下方显示的副标题文本内容。<br />默认值：undefined。<br />值为undefined、空字符串、纯空白字符串或资源解析失败时，不显示副标题，标题回落为单行布局。 |
| placement | [ToolBarV2ItemPlacement](#toolbarv2itemplacement) | 否   | 是   | 标题所在的区域。<br />默认值：ToolBarV2ItemPlacement.LEADING。                |
| visible   | boolean                                           | 否   | 是   | 是否显示标题。true表示显示；false表示不显示，且不占用布局空间。<br />默认值：true。                                           |
| style     | [ToolBarV2TitleStyle](#toolbarv2titlestyle)       | 否   | 是   | 标题样式。<br />默认值：undefined。<br />值为undefined时，使用默认样式。                                          |
| subTitleStyle | [ToolBarV2TitleStyle](#toolbarv2titlestyle) | 否   | 是   | 副标题的样式。<br />默认值：undefined。<br />值为undefined时，使用副标题默认样式：fontSize默认14fp、fontColor默认$r('sys.color.font_secondary')、fontWeight默认FontWeight.Regular；minLength对副标题不生效。 |

## ToolBarV2TitleStyle

定义高级工具栏标题的样式。该样式类同时用于主标题（style）和副标题（subTitleStyle）。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称       | 类型                                                          | 只读 | 可选 | 说明                                                                                                                         |
| :--------- | :------------------------------------------------------------ | :--- | :--- | :--------------------------------------------------------------------------------------------------------------------------- |
| fontSize   | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 否   | 是   | 标题的字体大小。<br />默认单位：vp。<br />标题的字体大小默认值为20fp，副标题的字体大小默认值为14fp。<br />**装饰器类型：** @Trace                                                          |
| fontColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)   | 否   | 是   | 标题的字体颜色。<br />默认值：$r('sys.color.font_primary')。<br />**装饰器类型：** @Trace                                            |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight)                 | 否   | 是   | 标题的字体粗细。<br />标题的字体粗细默认值为FontWeight.Bold，副标题的字体粗细默认值为FontWeight.Regular。   <br />**装饰器类型：** @Trace                                                        |
| minLength  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 否   | 是   | 标题的最小宽度。<br />默认单位：vp。<br />工具栏空间不足时优先压缩标题宽度，最小压缩至该值。<br />默认值：48vp。<br />**装饰器类型：** @Trace        |

### constructor

constructor(options?: ToolBarV2TitleStyleOptions)

ToolBarV2TitleStyle的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名  | 类型                                                      | 必填 | 说明           |
| :------ | :-------------------------------------------------------- | :--- | :------------- |
| options | [ToolBarV2TitleStyleOptions](#toolbarv2titlestyleoptions) | 否   | 标题样式信息。 |

## ToolBarV2TitleStyleOptions

用于构建ToolBarV2TitleStyle对象。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称       | 类型                                                          | 只读 | 可选 | 说明                                                       |
| :--------- | :------------------------------------------------------------ | :--- | :--- | :--------------------------------------------------------- |
| fontSize   | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 否   | 是   | 标题的字体大小。<br />默认单位：vp。<br />标题的字体大小默认值为20fp，副标题的字体大小默认值为14fp。               |
| fontColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)   | 否   | 是   | 标题的字体颜色。<br />默认值：$r('sys.color.font_primary')。 |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight)                 | 否   | 是   | 标题的字体粗细。<br />标题的字体粗细默认值为FontWeight.Bold，副标题的字体粗细默认值为FontWeight.Regular。              |
| minLength  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 否   | 是   | 标题的最小宽度。<br />默认单位：vp。<br />工具栏空间不足时优先压缩标题宽度，最小压缩至该值。<br />默认值：48vp。               |

## ToolBarV2OverflowMenuStyle

定义高级工具栏溢出菜单的样式。溢出菜单用于收纳工具栏空间不足时被折叠的子项，菜单项按displayPriority从大到小排列。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                 | 类型                                                                                   | 只读 | 可选 | 说明                                                                                                                                         |
| :------------------- | :------------------------------------------------------------------------------------- | :--- | :--- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| font                 | [Font](ts-types.md#font)                                                               | 否   | 是   | 溢出菜单的字体样式。<br />默认值：{ weight: FontWeight.Medium }。                                                                            |
| fontColor            | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)                            | 否   | 是   | 溢出菜单的字体颜色。<br />默认值：$r('sys.color.font_primary')。                                                                              |
| radius               | [Dimension](ts-types.md#dimension10) \| [BorderRadiuses](ts-types.md#borderradiuses9) | 否   | 是   | 溢出菜单的圆角半径。<br />默认值：16vp。                                                                                                      |
| menuItemDivider      | [DividerStyleOptions](ts-types.md#dividerstyleoptions12)                               | 否   | 是   | 溢出菜单中菜单项之间的分割线样式。<br />默认值：{ strokeWidth: 0.5vp, startMargin: 0, endMargin: 0, color: $r('sys.color.comp_divider') }。     |
| menuItemGroupDivider | [DividerStyleOptions](ts-types.md#dividerstyleoptions12)                               | 否   | 是   | 溢出菜单中菜单项分组的分割线样式。设置该属性且存在带groupID的收纳项时，溢出菜单项按工具栏子项的groupID分组渲染（MenuItemGroup），该样式作用于每个分组的顶部和底部分割线；未设置或没有带groupID的收纳项时，菜单项平铺显示，不显示分组分割线。<br />默认值：不设置，不显示分组分割线。                                                                |

## ToolBarV2ResizeMode

工具栏区域的弹性伸缩模式，用于配置前导区域、主区域和尾随区域在空间变化时的伸缩策略。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| ---- | -- | ---- |
| NONE | 0 | 不启用弹性伸缩。 |
| ENABLED | 1 | 区域可伸缩的侧边全部使能弹性伸缩。 |
| START_PREFERRED | 2 | 两侧都允许弹性伸缩时，优先使用起始侧。 |
| END_PREFERRED | 3 | 两侧都允许弹性伸缩时，优先使用结束侧。 |

## ToolBarV2ResizeConfigsOptions

工具栏弹性伸缩配置构造参数，用于构造ToolBarV2ResizeConfigs实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| leading | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 前导区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。 |
| main | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 主区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。 |
| trailing | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 尾随区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。 |

## ToolBarV2ResizeConfigs

工具栏各区域的弹性伸缩配置，可分别设置前导区域、主区域和尾随区域的伸缩模式。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 属性

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| leading | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 前导区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。<br/>**装饰器类型：** @Trace |
| main | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 主区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。<br/>**装饰器类型：** @Trace |
| trailing | [ToolBarV2ResizeMode](#toolbarv2resizemode) | 否 | 是 | 尾随区域的伸缩配置。<br/>默认值：ToolBarV2ResizeMode.NONE。<br/>异常值按默认值处理。<br/>**装饰器类型：** @Trace |

### constructor

constructor(options?: ToolBarV2ResizeConfigsOptions)

构造ToolBarV2ResizeConfigs实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| options | [ToolBarV2ResizeConfigsOptions](#toolbarv2resizeconfigsoptions) | 否 | 工具栏弹性伸缩配置构造参数。默认值：undefined，即不传入时使用各属性默认值。 |

## AdvancedToolBarV2Modifier

ToolBarV2的高级修饰符。合并布局属性、样式配置、和溢出菜单样式到单个修饰符类中。使用可链接的setter方法，这些方法接受原始配置对象。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### mainAxisLength

mainAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier

设置工具栏沿布局方向长度的接口。

水平方向：控制宽度。垂直方向：控制高度。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型                                                            | 必填 | 说明                                 |
| ------ | --------------------------------------------------------------- | :--- | ------------------------------------ |
| value  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 是   | 沿布局方向的长度值。<br />默认单位：vp。 |

**返回值：**

| 类型                                                     | 说明                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回该modifier对象，可用于链式调用其他方法。 |

### crossAxisLength

crossAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier

设置工具栏垂直于布局方向宽度的接口。

水平方向：控制高度。垂直方向：控制宽度。未设置时交叉轴按内容自适应。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型                                                            | 必填 | 说明                           |
| ------ | --------------------------------------------------------------- | :--- | ------------------------------ |
| value  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | 是   | 垂直于布局方向的宽度值。<br />默认单位：vp。 |

**返回值：**

| 类型                                                     | 说明                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回该modifier对象，可用于链式调用其他方法。 |

### direction

direction(value: Axis): AdvancedToolBarV2Modifier

设置工具栏布局方向的接口。未通过该接口设置时，默认值为Axis.Horizontal。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型                               | 必填 | 说明                           |
| ------ | ---------------------------------- | :--- | ------------------------------ |
| value  | [Axis](ts-appendix-enums.md#axis) | 是   | 布局方向。水平布局（Axis.Horizontal）时子项按行排列，垂直布局（Axis.Vertical）时子项按列排列。 |

**返回值：**

| 类型                                                     | 说明                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回该modifier对象，可用于链式调用其他方法。 |

### overflowMenuStyle

overflowMenuStyle(menuStyle: ToolBarV2OverflowMenuStyle): AdvancedToolBarV2Modifier

设置工具栏溢出菜单的样式。未通过该接口设置时，溢出菜单使用系统默认样式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名    | 类型                                                      | 必填 | 说明             |
| :-------- | :-------------------------------------------------------- | :--- | :--------------- |
| menuStyle | [ToolBarV2OverflowMenuStyle](#toolbarv2overflowmenustyle) | 是   | 溢出菜单的样式。 |

**返回值：**

| 类型                                                     | 说明                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回该modifier对象，可用于链式调用其他方法。 |

**示例：**

请参考[AdvancedToolBarV2Item](#advancedtoolbarv2item)接口的示例。


### style

style(styleConfigs: ToolBarV2StyleConfigs): AdvancedToolBarV2Modifier

设置工具栏样式配置的接口。可控制背景、内边距、分组间距、边框、子项激活态/禁用态颜色等。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名       | 类型                                              | 必填 | 说明                 |
| :----------- | :------------------------------------------------ | :--- | :------------------- |
| styleConfigs | [ToolBarV2StyleConfigs](#toolbarv2styleconfigs)   | 是   | 样式配置对象。 |

**返回值：**

| 类型                                                     | 说明                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回该modifier对象，可用于链式调用其他方法。 |

### resizeConfigs

resizeConfigs(configs: ToolBarV2ResizeConfigs): AdvancedToolBarV2Modifier

设置工具栏各区域的弹性伸缩配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| ------ | ---- | ---- | ---- |
| configs | [ToolBarV2ResizeConfigs](#toolbarv2resizeconfigs) | 是 | 弹性伸缩配置对象。 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| [AdvancedToolBarV2Modifier](#advancedtoolbarv2modifier) | 返回用于链接的此修饰符。 |

**示例：**

请参考[AdvancedToolBarV2Item](#advancedtoolbarv2item)接口的示例。

## ToolBarV2PaddingOptions

工具栏沿主轴方向的内边距配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称           | 类型                                                            | 只读 | 可选 | 说明                                                                   |
| :------------- | :-------------------------------------------------------------- | :--- | :--- | :--------------------------------------------------------------------- |
| mainAxisStart  | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 主轴起始端的内边距。水平方向时为左侧内边距，垂直方向时为顶部内边距。  <br />默认单位：vp。 |
| mainAxisEnd    | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 主轴结束端的内边距。水平方向时为右侧内边距，垂直方向时为底部内边距。  <br />默认单位：vp。 |

## ToolBarV2ItemGroupStyleOptions

用于构建ToolBarV2ItemGroupStyle对象。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称             | 类型                                                            | 只读 | 可选 | 说明                                                                                                                       |
| :--------------- | :-------------------------------------------------------------- | :--- | :--- | :------------------------------------------------------------------------------------------------------------------------- |
| placement        | [ToolBarV2ItemPlacement](#toolbarv2itemplacement)              | 否   | 是   | 分组在工具栏中的放置位置。分组placement优先于分组内单个子项的placement。<br />默认值：ToolBarV2ItemPlacement.MAIN。          |
| space            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组内子项之间的间距。<br />默认单位：vp。<br />默认值：0vp。                                                                                   |
| backgroundColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 分组容器的背景色。<br />默认值：$r('sys.color.comp_background_primary')。                                                   |
| padding          | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | 否   | 是   | 分组容器的内边距。<br />默认值：undefined。<br />值为undefined时，默认为12vp。设置为负值时，默认为0vp。                                                                                 |
| borderRadius     | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组容器的圆角半径。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，默认为工具栏交叉轴长度的一半。                                                                               |
| borderWidth      | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组容器的边框宽度。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，不设置分组边框宽度。                                                                               |
| borderColor      | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 分组容器的边框颜色。<br />默认值：undefined。<br />值为undefined时，不设置分组边框颜色。                                                                               |
| stateEffect      | boolean                                                         | 否   | 是   | 是否显示分组内子项的按压态效果。true表示显示按压态效果；false表示不显示按压态效果。<br />默认值：true。                                                                        |

## ToolBarV2ItemGroupStyle

工具栏子项分组的样式配置。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**起始版本：** 26.1.0

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称             | 类型                                                            | 只读 | 可选 | 说明                                                                                                                       |
| :--------------- | :-------------------------------------------------------------- | :--- | :--- | :------------------------------------------------------------------------------------------------------------------------- |
| placement        | [ToolBarV2ItemPlacement](#toolbarv2itemplacement)              | 否   | 是   | 分组在工具栏中的放置位置。分组placement优先于分组内单个子项的placement。<br />默认值：ToolBarV2ItemPlacement.MAIN。<br />**装饰器类型：** @Trace |
| space            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组内子项之间的间距。<br />默认单位：vp。<br />默认值：0vp。<br />**装饰器类型：** @Trace                                                          |
| backgroundColor  | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 分组容器的背景色。<br />默认值：$r('sys.color.comp_background_primary')。<br />**装饰器类型：** @Trace                          |
| padding          | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | 否   | 是   | 分组容器的内边距。<br />默认值：undefined。<br />值为undefined时，默认为12vp。设置为负值时，默认为0vp。<br />**装饰器类型：** @Trace                                                        |
| borderRadius     | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组容器的圆角半径。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，默认为工具栏交叉轴长度的一半。<br />**装饰器类型：** @Trace                                                      |
| borderWidth      | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组容器的边框宽度。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，不设置分组边框宽度。<br />**装饰器类型：** @Trace                                                      |
| borderColor      | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 分组容器的边框颜色。<br />默认值：undefined。<br />值为undefined时，不设置分组边框颜色。<br />**装饰器类型：** @Trace                                                      |
| stateEffect      | boolean                                                         | 否   | 是   | 是否显示分组内子项的按压态效果。true表示显示按压态效果；false表示不显示按压态效果。<br />默认值：true。<br />**装饰器类型：** @Trace                                               |

### constructor

constructor(options?: ToolBarV2ItemGroupStyleOptions)

ToolBarV2ItemGroupStyle的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名   | 类型                                                            | 必填 | 说明               |
| :------- | :-------------------------------------------------------------- | :--- | :----------------- |
| options  | [ToolBarV2ItemGroupStyleOptions](#toolbarv2itemgroupstyleoptions) | 否   | 分组样式配置信息。         |

## ToolBarV2StyleOptions

用于构建ToolBarV2StyleConfigs对象。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                  | 类型                                                            | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
| :-------------------- | :-------------------------------------------------------------- | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| padding               | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | 否   | 是   | 工具栏内边距。各边可独立设置。<br />默认值：undefined。<br />值为undefined时，默认为4vp。设置为负值时，默认为0vp。                                                                                                                                                                 |
| backgroundColor       | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 工具栏背景色。<br />默认值：$r('sys.color.comp_background_primary')。                                                                                                                                                  |
| backgroundBlurStyle   | [BlurStyle](ts-universal-attributes-background.md#blurstyle9)   | 否   | 是   | 工具栏背景模糊样式。                                                                                                                                                                                                  |
| groupSpace            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组间距。表示分组之间、独立子项之间、分组与独立子项之间的间距。<br />默认单位：vp。<br />默认值：12vp，取值范围[8vp, 20vp]，超出范围时钳制到边界值。                                                                                                                                       |
| itemSize              | [Size](../js-apis-arkui-graphics.md#size)                       | 否   | 是   | 工具栏子项的尺寸。<br />水平方向：56vp（宽）× 48vp（高）；垂直方向：48vp（宽）× 56vp（高）。<br />默认值：主轴56vp × 交叉轴48vp。                                                                                       |
| fontSize              | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏子项文本的字体大小。<br />默认单位：vp。<br />默认值：$r('sys.float.ohos_id_text_size_caption')。                                                                                                                                    |
| borderWidth           | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏边框宽度。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，不设置工具栏边框宽度。                                                                                                                                                                              |
| borderColor           | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 工具栏边框颜色。<br />默认值：undefined。<br />值为undefined时，不设置工具栏边框颜色。                                                                                                                                                                              |
| borderRadius          | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏圆角半径。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，默认为工具栏交叉轴长度的一半。                                                                                                                                                                              |
| stateEffect           | boolean                                                         | 否   | 是   | 是否启用按压态效果。true表示启用按压态效果；false表示不启用按压态效果。<br />默认值：true。                                                                                                                                                                               |

## ToolBarV2StyleConfigs

工具栏样式配置。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

### 属性

**起始版本：** 26.1.0

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**模型约束：** 此接口仅可在Stage模型下使用。

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称                  | 类型                                                            | 只读 | 可选 | 说明                                                                                                                                                                                                                  |
| :-------------------- | :-------------------------------------------------------------- | :--- | :--- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| padding               | [ToolBarV2PaddingOptions](#toolbarv2paddingoptions)             | 否   | 是   | 工具栏内边距。各边可独立设置。<br />默认值：undefined。<br />值为undefined时，默认为4vp。设置为负值时，默认为0vp。<br />**装饰器类型：** @Trace                                                                                                                                        |
| backgroundColor       | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 工具栏背景色。<br />默认值：$r('sys.color.comp_background_primary')。<br />**装饰器类型：** @Trace                                                                                                                          |
| backgroundBlurStyle   | [BlurStyle](ts-universal-attributes-background.md#blurstyle9)   | 否   | 是   | 工具栏背景模糊样式。<br />默认值：undefined。<br />值为undefined时，不设置背景模糊样式。<br />**装饰器类型：** @Trace                                                                                                                                                  |
| groupSpace            | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 分组间距。表示分组之间、独立子项之间、分组与独立子项之间的间距。<br />默认单位：vp。<br />默认值：12vp，取值范围[8vp, 20vp]，超出范围时钳制到边界值。<br />**装饰器类型：** @Trace                                                                                                               |
| itemSize              | [Size](../js-apis-arkui-graphics.md#size)                       | 否   | 是   | 工具栏子项的尺寸。<br />水平方向：56vp（宽）× 48vp（高）；垂直方向：48vp（宽）× 56vp（高）。<br />默认值：主轴56vp × 交叉轴48vp。<br />**装饰器类型：** @Trace                                                                 |
| fontSize              | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏子项文本的字体大小。<br />默认单位：vp。<br />默认值：$r('sys.float.ohos_id_text_size_caption')。<br />**装饰器类型：** @Trace                                                                                                            |
| borderWidth           | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏边框宽度。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，不设置工具栏边框宽度。<br />**装饰器类型：** @Trace                                                                                                                                                      |
| borderColor           | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12)     | 否   | 是   | 工具栏边框颜色。<br />默认值：undefined。<br />值为undefined时，不设置工具栏边框颜色。<br />**装饰器类型：** @Trace                                                                                                                                                      |
| borderRadius          | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12)   | 否   | 是   | 工具栏圆角半径。<br />默认单位：vp。<br />默认值：undefined。<br />值为undefined时，默认为工具栏交叉轴长度的一半。<br />**装饰器类型：** @Trace                                                                                                                                                      |
| stateEffect           | boolean                                                         | 否   | 是   | 是否启用按压态效果。true表示启用按压态效果；false表示不启用按压态效果。<br />默认值：true。<br />**装饰器类型：** @Trace                                                                                                                                                       |

### constructor

constructor(options?: ToolBarV2StyleOptions)

ToolBarV2StyleConfigs的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名   | 类型                                                | 必填 | 说明               |
| :------- | :-------------------------------------------------- | :--- | :----------------- |
| options  | [ToolBarV2StyleOptions](#toolbarv2styleoptions)     | 否   | 工具栏样式配置信息。         |

## 示例

### 示例1（工具栏不同状态的默认效果）

该示例展示了工具栏子项state属性分别设置ENABLE、DISABLE、ACTIVATE状态的不同显示效果。

```ts
import { ToolBarV2ItemImage, ToolBarV2ItemState, ToolBarV2ItemText, ToolBarV2Item, ToolBarV2 } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = []

  aboutToAppear() {
    this.toolbarList.push(new ToolBarV2Item({
      content: new ToolBarV2ItemText(
        {
          text: '剪贴我是超超超超超超超超超长样式'
        }
      ),
      icon: new ToolBarV2ItemImage({
        src: $r('sys.media.ohos_ic_public_share')
      }),
      action: () => {
      },
    }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: '拷贝'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy')
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: '粘贴'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste')
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: '全选'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all')
        }),
        action: () => {
        },
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: '分享'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText(
          {
            text: '分享'
          }
        ),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            activatedIndex: 2,
            toolBarList: this.toolbarList,
          })
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![zh-cn\_image\_toolbar\_example01](figures/image-toolbar-example01.png)

### 示例2（设置工具栏自定义样式）

该示例通过设置属性ToolBarV2Modifier自定义工具栏高度、背景色、按压效果等样式。

```ts
import {
  SymbolGlyphModifier,
  DividerModifier,
  LengthMetrics,
  ColorMetrics,
  ToolBarV2Item,
  ToolBarV2Modifier,
  ToolBarV2ItemText,
  ToolBarV2ItemImage,
  ToolBarV2,
  ToolBarV2ItemState,
  ToolBarV2SymbolGlyph
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = [];
  private toolBarModifier: ToolBarV2Modifier =
    new ToolBarV2Modifier().height(LengthMetrics.vp(52))
      .backgroundColor(ColorMetrics.resourceColor(Color.Transparent))
      .stateEffect(false);
  @Local dividerModifier: DividerModifier = new DividerModifier().height(0);

  aboutToAppear() {
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Long long long long long long long long text',
          activatedColor: ColorMetrics.resourceColor($r('sys.color.font_primary'))
        }),
        icon: new ToolBarV2SymbolGlyph({
          normal: new SymbolGlyphModifier($r('sys.symbol.ohos_star')).fontColor([Color.Green]),
          activated: new SymbolGlyphModifier($r('sys.symbol.ohos_star')).fontColor([Color.Red]),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Copy',
          activatedColor: ColorMetrics.resourceColor('#ffec5d5d')
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy'),
          color: ColorMetrics.resourceColor('#ff18cb53'),
          activatedColor: ColorMetrics.resourceColor('#ffec5d5d'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE,
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'Paste',
          color: ColorMetrics.resourceColor('#ff18cb53')
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: 'All',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '分享',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '分享',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            toolBarModifier: this.toolBarModifier,
            dividerModifier: this.dividerModifier,
            activatedIndex: 0,
            toolBarList: this.toolbarList,
          })
            .height(52)
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![zh-cn\_image\_toolbar\_example02](figures/image-toolbar-example02.png)

### 示例3（设置工具栏自定义播报）

该示例通过设置工具栏子项属性accessibilityText、accessibilityDescription、accessibilityLevel自定义屏幕朗读播报文本。

```ts
import {
  DividerModifier,
  LengthMetrics,
  ColorMetrics,
  ToolBarV2Item,
  ToolBarV2Modifier,
  ToolBarV2ItemText,
  ToolBarV2ItemImage,
  ToolBarV2,
  ToolBarV2ItemState,
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  @Local toolbarList: ToolBarV2Item[] = [];
  private toolBarModifier: ToolBarV2Modifier =
    new ToolBarV2Modifier().height(LengthMetrics.vp(52))
      .backgroundColor(ColorMetrics.resourceColor(Color.Transparent))
      .stateEffect(false);
  @Local dividerModifier: DividerModifier = new DividerModifier().height(0);

  aboutToAppear() {
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '剪贴我是超超超超超超超超超长样式',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share')
        }),
        action: () => {
        },
        accessibilityText: '剪贴', // 该项屏幕朗读播报文本为‘剪贴’
        accessibilityDescription: '单指双击即可剪贴', // 该项屏幕朗读播报描述为'单指双击即可剪贴'
        accessibilityLevel: 'yes'  // 该项可被无障碍屏幕朗读聚焦
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '拷贝',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_copy'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.DISABLE,
        accessibilityLevel: 'no'  // 该项将无法被无障碍屏幕朗读聚焦
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '粘贴',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_paste'),
        }),
        action: () => {
        },
        state: ToolBarV2ItemState.ACTIVATE,
      })
    )
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '全选',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_select_all'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '分享',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      }))
    this.toolbarList.push(
      new ToolBarV2Item({
        content: new ToolBarV2ItemText({
          text: '分享',
        }),
        icon: new ToolBarV2ItemImage({
          src: $r('sys.media.ohos_ic_public_share'),
        }),
        action: () => {
        },
      })
    )
  }

  build() {
    Row() {
      Stack() {
        Column() {
          ToolBarV2({
            toolBarModifier: this.toolBarModifier,
            dividerModifier: this.dividerModifier,
            activatedIndex: 0,
            toolBarList: this.toolbarList,
          })
            .height(52)
        }
      }.align(Alignment.Bottom)
      .width('100%').height('100%')
    }
  }
}
```

![zh-cn\_image\_toolbar\_example01](figures/image-toolbar-example01.png)
