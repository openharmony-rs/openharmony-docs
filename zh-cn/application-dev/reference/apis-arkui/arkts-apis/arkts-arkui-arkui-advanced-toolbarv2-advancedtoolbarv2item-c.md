# AdvancedToolBarV2Item

```TypeScript
export declare class AdvancedToolBarV2Item extends ToolBarV2Item
```

定义高级工具栏项。

扩展[ToolBarV2Item](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2item-c.md)以高级布局功能，例如自定义生成器、标题配置、位置、显示优先级、激活的背景色、项目大小、分隔符、文本可见性、溢出菜单和项目分组。

> **说明：** 
> 具有相同非空groupID的项组成一个组，组级
> 配置（位置、间距、容器样式）从
> 数组中包含groupID的第一项。

**继承/实现关系：** AdvancedToolBarV2Item extends [ToolBarV2Item](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2item-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export declare class AdvancedToolBarV2Item extends ToolBarV2Item--><!--Device-unnamed-export declare class AdvancedToolBarV2Item extends ToolBarV2Item-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarV2ItemState, ToolBarV2SymbolGlyph, ToolBarV2SymbolGlyphOptions, ToolBarV2ItemText, ToolBarV2ItemTextOptions, ToolBarV2ItemIconType, ToolBarV2ItemImage, ToolBarV2ItemImageOptions, ToolBarV2, ToolBarV2Item, ToolBarV2ItemOptions, AdvancedToolBarV2ItemParams, ToolBarV2ResizeConfigsOptions, ToolBarV2ResizeConfigs, ToolBarV2ResizeMode, ToolBarV2Modifier, ToolBarV2ItemAction, AdvancedToolBarV2Item, AdvancedToolBarV2ItemOptions, AdvancedToolBarV2Modifier, BarBackgroundVisibility, ToolBarV2ItemGroupStyle, ToolBarV2ItemGroupStyleOptions, ToolBarV2ItemPlacement, ToolBarV2OverflowMenuStyle, ToolBarV2PaddingOptions, ToolBarV2StyleConfigs, ToolBarV2StyleOptions, ToolBarV2TitleConfigs, ToolBarV2TitleOptions, ToolBarV2TitleStyle, ToolBarV2TitleStyleOptions, ToolBarV2MaterialStyle } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(params: AdvancedToolBarV2ItemParams)
```

用于创建AdvancedToolBarV2Item对象的构造函数。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-constructor(params: AdvancedToolBarV2ItemParams)--><!--Device-AdvancedToolBarV2Item-constructor(params: AdvancedToolBarV2ItemParams)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [AdvancedToolBarV2ItemParams](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2itemparams-i.md) | 是 | 构造参数信息。 |

## activatedBackgroundColor

```TypeScript
activatedBackgroundColor?: ColorMetrics
```

处于ACTIVATE状态的项目背景色（激活的背景色）。仅适用于仅有图标的项目，图标+文本项目不能设置背景颜色。默认值：undefined。未设置时无颜色。建议使用$r（'sys.color.comp_background_emphasize'）（鸿蒙蓝色）。

**类型：** [ColorMetrics](arkts-arkui-graphics-colormetrics-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-activatedBackgroundColor?: ColorMetrics--><!--Device-AdvancedToolBarV2Item-activatedBackgroundColor?: ColorMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## builder

```TypeScript
builder?: CustomBuilder
```

工具栏项的自定义内容生成器。默认值：undefined。设置时，内容和图标将被忽略。

**类型：** [CustomBuilder](../arkts-components/arkts-arkui-common-comp-custombuilder-t.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-builder?: CustomBuilder--><!--Device-AdvancedToolBarV2Item-builder?: CustomBuilder-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## displayPriority

```TypeScript
displayPriority?: number
```

布局容器中工具栏项的显示优先级。值越高，显示优先级越高。默认值：1。取值范围：[0, 10]。

**类型：** number

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-displayPriority?: number--><!--Device-AdvancedToolBarV2Item-displayPriority?: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## groupID

```TypeScript
groupID?: string
```

组标识。相同非空groupID的项作为一个视觉群体。同一groupID的第一个项决定组的位置。默认值：undefined。

**类型：** string

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-groupID?: string--><!--Device-AdvancedToolBarV2Item-groupID?: string-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## groupStyle

```TypeScript
groupStyle?: ToolBarV2ItemGroupStyle
```

此项目所属组的样式配置。相同groupID下第一个设置了groupStyle的样式配置生效；具有相同groupID的后续项上的值将被忽略。默认值：undefined。

**类型：** [ToolBarV2ItemGroupStyle](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2itemgroupstyle-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-groupStyle?: ToolBarV2ItemGroupStyle--><!--Device-AdvancedToolBarV2Item-groupStyle?: ToolBarV2ItemGroupStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## id

```TypeScript
id?: string
```

工具栏项的唯一标识符。

**类型：** string

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-id?: string--><!--Device-AdvancedToolBarV2Item-id?: string-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isShowOverflowMenu

```TypeScript
isShowOverflowMenu?: boolean
```

此项中是否显示为工具栏的溢出菜单。默认值：undefined。不设置时默认为false。

**类型：** boolean

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-isShowOverflowMenu?: boolean--><!--Device-AdvancedToolBarV2Item-isShowOverflowMenu?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isShowSeparator

```TypeScript
isShowSeparator?: boolean
```

是否在该项后显示分隔符。如果为true，则在该项之后呈现分隔符（而不是在工具栏中的最后一项之后）。默认值：undefined。不设置时，默认为false，不显示分隔符。

**类型：** boolean

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-isShowSeparator?: boolean--><!--Device-AdvancedToolBarV2Item-isShowSeparator?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isShowText

```TypeScript
isShowText?: boolean
```

是否显示工具栏项的文本内容。当设置为false时，由content指定的文本不会在工具栏中呈现。针对项中仅需图标显示的场景使用。默认值：undefined。

**类型：** boolean

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-isShowText?: boolean--><!--Device-AdvancedToolBarV2Item-isShowText?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## itemSize

```TypeScript
itemSize?: Size
```

工具栏项的项大小（宽×高）。

**类型：** Size

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-itemSize?: Size--><!--Device-AdvancedToolBarV2Item-itemSize?: Size-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## placement

```TypeScript
placement?: ToolBarV2ItemPlacement
```

工具栏项的放置位置。默认值：ToolBarV2ItemPlacement.MAIN。

**类型：** [ToolBarV2ItemPlacement](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2itemplacement-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-placement?: ToolBarV2ItemPlacement--><!--Device-AdvancedToolBarV2Item-placement?: ToolBarV2ItemPlacement-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## titleConfigs

```TypeScript
titleConfigs?: ToolBarV2TitleConfigs
```

定义高级工具栏V2标题设置。如果不提供，则不显示标题。

**类型：** [ToolBarV2TitleConfigs](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2titleconfigs-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Item-titleConfigs?: ToolBarV2TitleConfigs--><!--Device-AdvancedToolBarV2Item-titleConfigs?: ToolBarV2TitleConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
