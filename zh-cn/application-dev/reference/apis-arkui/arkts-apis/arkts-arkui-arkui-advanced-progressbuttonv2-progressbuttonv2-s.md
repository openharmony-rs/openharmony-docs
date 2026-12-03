# ProgressButtonV2

```TypeScript
export declare struct ProgressButtonV2
```

创建ProgressButtonV2组件。

**起始版本：** 18

**装饰器类型：** @ComponentV2

<!--Device-unnamed-export declare struct ProgressButtonV2--><!--Device-unnamed-export declare struct ProgressButtonV2-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ProgressButtonV2, ProgressButtonV2Color, ProgressButtonV2ColorOptions } from '@kit.ArkUI';
```

## colorOptions

```TypeScript
colorOptions?: ProgressButtonV2Color
```

下载按钮颜色选项。

**类型：** [ProgressButtonV2Color](arkts-arkui-arkui-advanced-progressbuttonv2-progressbuttonv2color-c.md)

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-colorOptions?: ProgressButtonV2Color--><!--Device-ProgressButtonV2-colorOptions?: ProgressButtonV2Color-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## content

```TypeScript
readonly content: ResourceStr
```

下载按钮的文本。

**类型：** [ResourceStr](arkts-arkui-resourcestr-t.md)

**起始版本：** 18

**装饰器类型：** @Require

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-readonly content: ResourceStr--><!--Device-ProgressButtonV2-readonly content: ResourceStr-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isEnabled

```TypeScript
readonly isEnabled: boolean
```

下载按钮是否可以点击。<br> true：可以点击。<br> false：不可点击。

**类型：** boolean

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-readonly isEnabled: boolean--><!--Device-ProgressButtonV2-readonly isEnabled: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onClicked

```TypeScript
readonly onClicked: ClickCallback
```

下载按钮的点击回调。

**类型：** [ClickCallback](arkts-arkui-clickcallback-t.md)

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-readonly onClicked: ClickCallback--><!--Device-ProgressButtonV2-readonly onClicked: ClickCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## progress

```TypeScript
readonly progress: number
```

下载按钮的当前进度值。<br>取值范围：[0,100]。设置小于0的数值时置为0，设置大于100的数值置为100。<br>默认值：0

**类型：** number

**起始版本：** 18

**装饰器类型：** @Require

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-readonly progress: number--><!--Device-ProgressButtonV2-readonly progress: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## progressButtonRadius

```TypeScript
progressButtonRadius?: LengthMetrics
```

下载按钮的圆角（不支持百分比设置）。<br>取值范围：[0, height/2]<br>默认值：height/2<br>设置非法数值时，按照默认值处理。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-progressButtonRadius?: LengthMetrics--><!--Device-ProgressButtonV2-progressButtonRadius?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## progressButtonWidth

```TypeScript
progressButtonWidth?: LengthMetrics
```

下载按钮的宽度。<br>默认值：44vp

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本18开始，该接口支持在原子化服务中使用。

<!--Device-ProgressButtonV2-progressButtonWidth?: LengthMetrics--><!--Device-ProgressButtonV2-progressButtonWidth?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
