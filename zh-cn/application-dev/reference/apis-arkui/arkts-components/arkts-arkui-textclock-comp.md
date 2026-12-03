# TextClock

TextClock组件通过文本将当前系统时间显示在设备上，支持不同时区的时间显示和时间格式自定义，最高精度到秒级。适用于需要在应用界面上实时展示系统时间、支持多时区显示的场景，可帮助开发者快速实现时间文本展示功能，无需手动计算和更新时间。

组件不可见时，时间变动将停止。组件的可见状态基于[onVisibleAreaChange](arkts-arkui-common-comp-commonmethod-c.md#onvisibleareachange-1)处理，可见阈值ratios大于0即视为可见状态。

> **说明：** 
> 
> 该组件从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 子组件

无

## TextClock

```TypeScript
TextClock(options?: TextClockOptions)
```

创建文本时钟组件。

**起始版本：** 8

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本11开始，该接口支持在ArkTS卡片中使用。

<!--Device-TextClockInterface-(options?: TextClockOptions): TextClockAttribute--><!--Device-TextClockInterface-(options?: TextClockOptions): TextClockAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TextClockOptions](arkts-arkui-textclock-comp-textclockoptions-i.md) | 否 | 通过文本显示当前系统时间的组件参数。不传入时使用默认配置，各属性默认值详见TextClockOptions。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TextClockAttribute](arkts-arkui-textclock-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp.md)外，还支持以下属性： |
| [TextClockController](arkts-arkui-textclock-comp-textclockcontroller-c.md) | TextClock容器组件的控制器，可以将该控制器绑定到TextClock组件，通过它控制文本时钟的启动与停止。一个TextClock组件仅支持绑定一个控制器。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [TextClockConfiguration](arkts-arkui-textclock-comp-textclockconfiguration-i.md) | 开发者需要自定义class实现ContentModifier接口。 |
| [TextClockOptions](arkts-arkui-textclock-comp-textclockoptions-i.md) | 用于构建TextClock组件的选项。 |
