# ToolBarV2ResizeConfigs

```TypeScript
export declare class ToolBarV2ResizeConfigs
```

工具栏各区域的弹性伸缩配置。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export declare class ToolBarV2ResizeConfigs--><!--Device-unnamed-export declare class ToolBarV2ResizeConfigs-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarV2ItemState, ToolBarV2SymbolGlyph, ToolBarV2SymbolGlyphOptions, ToolBarV2ItemText, ToolBarV2ItemTextOptions, ToolBarV2ItemIconType, ToolBarV2ItemImage, ToolBarV2ItemImageOptions, ToolBarV2, ToolBarV2Item, ToolBarV2ItemOptions, AdvancedToolBarV2ItemParams, ToolBarV2ResizeConfigsOptions, ToolBarV2ResizeConfigs, ToolBarV2ResizeMode, ToolBarV2Modifier, ToolBarV2ItemAction, AdvancedToolBarV2Item, AdvancedToolBarV2ItemOptions, AdvancedToolBarV2Modifier, BarBackgroundVisibility, ToolBarV2ItemGroupStyle, ToolBarV2ItemGroupStyleOptions, ToolBarV2ItemPlacement, ToolBarV2OverflowMenuStyle, ToolBarV2PaddingOptions, ToolBarV2StyleConfigs, ToolBarV2StyleOptions, ToolBarV2TitleConfigs, ToolBarV2TitleOptions, ToolBarV2TitleStyle, ToolBarV2TitleStyleOptions, ToolBarV2MaterialStyle } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(options?: ToolBarV2ResizeOptions)
```

构造ToolBarV2ResizeConfigs实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarV2ResizeConfigs-constructor(options?: ToolBarV2ResizeOptions)--><!--Device-ToolBarV2ResizeConfigs-constructor(options?: ToolBarV2ResizeOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ToolBarV2ResizeOptions](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2resizeoptions-i.md) | 否 | 构造参数。 |

## leading

```TypeScript
leading?: ToolBarV2ResizeMode
```

前导区域的伸缩配置。默认值：ToolBarV2ResizeMode.NONE。

**类型：** [ToolBarV2ResizeMode](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2resizemode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarV2ResizeConfigs-leading?: ToolBarV2ResizeMode--><!--Device-ToolBarV2ResizeConfigs-leading?: ToolBarV2ResizeMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## main

```TypeScript
main?: ToolBarV2ResizeMode
```

主区域的伸缩配置。默认值：ToolBarV2ResizeMode.NONE。

**类型：** [ToolBarV2ResizeMode](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2resizemode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarV2ResizeConfigs-main?: ToolBarV2ResizeMode--><!--Device-ToolBarV2ResizeConfigs-main?: ToolBarV2ResizeMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## trailing

```TypeScript
trailing?: ToolBarV2ResizeMode
```

尾随区域的伸缩配置。默认值：ToolBarV2ResizeMode.NONE。

**类型：** [ToolBarV2ResizeMode](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2resizemode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarV2ResizeConfigs-trailing?: ToolBarV2ResizeMode--><!--Device-ToolBarV2ResizeConfigs-trailing?: ToolBarV2ResizeMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
