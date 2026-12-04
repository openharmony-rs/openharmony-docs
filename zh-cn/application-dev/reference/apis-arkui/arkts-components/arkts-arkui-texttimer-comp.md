# TextTimer

TextTimer是通过文本显示计时信息并控制其计时器状态的组件，支持正向计时与倒计时两种模式，可自定义显示格式，适用于秒表、活动倒计时等需要展示时间流逝的场景。常用于倒计时场景，如考试倒计时、限时活动、运动计时等。

组件不可见（非锁屏状态和应用后台状态）时，UI时间变动将停止（即该组件此时不会绘制），[onTimer](arkts-arkui-texttimer-comp-attribute.md#ontimer)仍然会正常触发。

> **说明：** 
> 
> 该组件从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 子组件

无

## TextTimer

```TypeScript
TextTimer(options?: TextTimerOptions)
```

创建文本计时器组件。

**起始版本：** 8

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本10开始，该接口支持在ArkTS卡片中使用。

<!--Device-TextTimerInterface-(options?: TextTimerOptions): TextTimerAttribute--><!--Device-TextTimerInterface-(options?: TextTimerOptions): TextTimerAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md) | 否 | 通过文本显示计时信息并控制其计时器状态的组件参数。当需要自定义计时器配置（如设置倒计时开关、计时时间、初始时间、控制器等）时传入此参数；不传入时使用TextTimerOptions的默认配置。<br>默认值继承[TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md) 。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TextTimerAttribute](arkts-arkui-texttimer-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp.md)外，还支持以下属性： |
| [TextTimerController](arkts-arkui-texttimer-comp-texttimercontroller-c.md) | TextTimer组件的控制器，用于控制文本计时器。一个TextTimer组件仅支持绑定一个控制器，组件创建完成后相关指令才能被调用。一个TextTimerController只能控制最后一个绑定此TextTimerController的TextTimer组件。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [TextTimerConfiguration](arkts-arkui-texttimer-comp-texttimerconfiguration-i.md) | ContentModifier接口使用的TextTimer配置。 |
| [TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md) | 用于构建TextTimer组件的选项。 |
