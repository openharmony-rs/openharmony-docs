# AdvancedToolBarV2Modifier

```TypeScript
export declare class AdvancedToolBarV2Modifier
```

ToolBarV2的高级修饰符。合并布局属性、样式配置、和溢出菜单样式到单个修饰符类中。

使用可链接的setter方法，这些方法接受原始配置对象。

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export declare class AdvancedToolBarV2Modifier--><!--Device-unnamed-export declare class AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarV2ItemState, ToolBarV2SymbolGlyph, ToolBarV2SymbolGlyphOptions, ToolBarV2ItemText, ToolBarV2ItemTextOptions, ToolBarV2ItemIconType, ToolBarV2ItemImage, ToolBarV2ItemImageOptions, ToolBarV2, ToolBarV2Item, ToolBarV2ItemOptions, AdvancedToolBarV2ItemParams, ToolBarV2ResizeConfigsOptions, ToolBarV2ResizeConfigs, ToolBarV2ResizeMode, ToolBarV2Modifier, ToolBarV2ItemAction, AdvancedToolBarV2Item, AdvancedToolBarV2ItemOptions, AdvancedToolBarV2Modifier, BarBackgroundVisibility, ToolBarV2ItemGroupStyle, ToolBarV2ItemGroupStyleOptions, ToolBarV2ItemPlacement, ToolBarV2OverflowMenuStyle, ToolBarV2PaddingOptions, ToolBarV2StyleConfigs, ToolBarV2StyleOptions, ToolBarV2TitleConfigs, ToolBarV2TitleOptions, ToolBarV2TitleStyle, ToolBarV2TitleStyleOptions, ToolBarV2MaterialStyle } from '@kit.ArkUI';
```

## crossAxisLength

```TypeScript
crossAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier
```

设置工具栏垂直于布局方向的宽度。

水平：控制高度。垂直：控制宽度。默认值：undefined。值为undefined或未设置时，值为56vp。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-crossAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-crossAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md) | 是 | 垂直于布局方向的宽度值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回用于链接的此修饰符。 |

## direction

```TypeScript
direction(value: Axis): AdvancedToolBarV2Modifier
```

设置工具栏的布局方向。

默认值：undefined。值为undefined或未设置时，水平排列。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-direction(value: Axis): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-direction(value: Axis): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Axis](arkts-arkui-axis-e.md) | 是 | 方向值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回用于链接的此修饰符。 |

## mainAxisLength

```TypeScript
mainAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier
```

设置工具栏沿布局方向的长度。

水平：控制宽度。垂直：控制高度。默认值：undefined。值为undefined或不设置时，默认占满。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-mainAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-mainAxisLength(value: LengthMetrics): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md) | 是 | 沿布局方向的长度值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回用于链接的此修饰符。 |

## overflowMenuStyle

```TypeScript
overflowMenuStyle(menuStyle: ToolBarV2OverflowMenuStyle): AdvancedToolBarV2Modifier
```

设置溢出菜单弹出窗口的样式配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-overflowMenuStyle(menuStyle: ToolBarV2OverflowMenuStyle): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-overflowMenuStyle(menuStyle: ToolBarV2OverflowMenuStyle): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| menuStyle | [ToolBarV2OverflowMenuStyle](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2overflowmenustyle-i.md) | 是 | 溢出菜单样式配置对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回用于链接的此修饰符。 |

## resizeConfigs

```TypeScript
resizeConfigs(configs: ToolBarV2ResizeConfigs): AdvancedToolBarV2Modifier
```

设置工具栏各区域的弹性伸缩配置。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-resizeConfigs(configs: ToolBarV2ResizeConfigs): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-resizeConfigs(configs: ToolBarV2ResizeConfigs): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| configs | [ToolBarV2ResizeConfigs](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2resizeconfigs-c.md) | 是 | 弹性伸缩配置对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回此高级修改器。 |

## style

```TypeScript
style(styleConfigs: ToolBarV2StyleConfigs): AdvancedToolBarV2Modifier
```

设置工具栏样式配置。

控制背景、填充、groupSpace、边框和项目活动/禁用的颜色。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-AdvancedToolBarV2Modifier-style(styleConfigs: ToolBarV2StyleConfigs): AdvancedToolBarV2Modifier--><!--Device-AdvancedToolBarV2Modifier-style(styleConfigs: ToolBarV2StyleConfigs): AdvancedToolBarV2Modifier-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| styleConfigs | [ToolBarV2StyleConfigs](arkts-arkui-arkui-advanced-toolbarv2-toolbarv2styleconfigs-c.md) | 是 | 样式配置对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AdvancedToolBarV2Modifier](arkts-arkui-arkui-advanced-toolbarv2-advancedtoolbarv2modifier-c.md) | 返回用于链接的此修饰符。 |
