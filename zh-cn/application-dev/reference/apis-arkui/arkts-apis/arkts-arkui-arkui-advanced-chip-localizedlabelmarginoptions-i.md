# LocalizedLabelMarginOptions

```TypeScript
export interface LocalizedLabelMarginOptions
```

LocalizedLabelMarginOptions用于定义本地化文本与左右侧图标之间间距。

**起始版本：** 12

<!--Device-unnamed-export interface LocalizedLabelMarginOptions--><!--Device-unnamed-export interface LocalizedLabelMarginOptions-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { Chip, ChipOptions, ChipSize, IconCommonOptions, LabelMarginOptions, LabelOptions, PrefixIconOptions, SuffixIconOptions, ChipSymbolGlyphOptions, AccessibilitySelectedType, AccessibilityOptions, CloseOptions, ChipSuffixSymbolGlyphOptions } from '@kit.ArkUI';
```

## end

```TypeScript
end?: LengthMetrics
```

文本与结束侧图标之间间距，不支持百分比。

默认值：

size为ChipSize.SMALL时，end默认值：

`LengthMetrics.resource($r('sys.float.chip_small_text_margin'))`

size为ChipSize.NORMAL时，end默认值：

`LengthMetrics.resource($r('sys.float.chip_normal_text_margin'))`

值为undefined时，按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-LocalizedLabelMarginOptions-end?: LengthMetrics--><!--Device-LocalizedLabelMarginOptions-end?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## start

```TypeScript
start?: LengthMetrics
```

文本与起始侧图标的间距，不支持百分比。

默认值：

size为ChipSize.SMALL时，start默认值：

`LengthMetrics.resource($r('sys.float.chip_small_text_margin'))`

size为ChipSize.NORMAL时，start默认值：

`LengthMetrics.resource($r('sys.float.chip_normal_text_margin'))`

值为undefined时，按默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-LocalizedLabelMarginOptions-start?: LengthMetrics--><!--Device-LocalizedLabelMarginOptions-start?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
