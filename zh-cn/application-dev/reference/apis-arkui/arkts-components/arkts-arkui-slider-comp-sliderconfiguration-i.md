# SliderConfiguration

```TypeScript
declare interface SliderConfiguration extends CommonConfiguration<SliderConfiguration>
```

开发者需要自定义class实现ContentModifier接口。继承自[CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md)。

**继承/实现关系：** SliderConfiguration extends CommonConfiguration&lt;SliderConfiguration&gt;

**起始版本：** 12

<!--Device-unnamed-declare interface SliderConfiguration extends CommonConfiguration<SliderConfiguration>--><!--Device-unnamed-declare interface SliderConfiguration extends CommonConfiguration<SliderConfiguration>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## max

```TypeScript
max: number
```

最大值。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-SliderConfiguration-max: number--><!--Device-SliderConfiguration-max: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## min

```TypeScript
min: number
```

最小值。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-SliderConfiguration-min: number--><!--Device-SliderConfiguration-min: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## step

```TypeScript
step: number
```

Slider滑动步长，表示滑动条每次滑动的数值增量。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-SliderConfiguration-step: number--><!--Device-SliderConfiguration-step: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## triggerChange

```TypeScript
triggerChange: SliderTriggerChangeCallback
```

触发Slider变化。

**类型：** [SliderTriggerChangeCallback](arkts-arkui-slider-comp-slidertriggerchangecallback-t.md)

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-SliderConfiguration-triggerChange: SliderTriggerChangeCallback--><!--Device-SliderConfiguration-triggerChange: SliderTriggerChangeCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## value

```TypeScript
value: number
```

当前进度值。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-SliderConfiguration-value: number--><!--Device-SliderConfiguration-value: number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
