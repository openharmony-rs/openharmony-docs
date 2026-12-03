# @ohos.arkui.advanced.ArcButton(Defines the arc button component)

弧形按钮组件提供强调、常规、自定义等样式按钮，推荐用于圆形屏幕的设备。

> **说明：**
 >
 > - 该组件支持在Phone、PC/2in1、Tablet、TV、Wearable设备上使用。API version 22及以前版本，在Phone、PC/2in1、Tablet、TV上使用会编译告警，但可以正常运行。

## 子组件

无

## 属性

不支持[通用属性](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)

## 事件

通用事件支持[点击事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)和[触摸事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)。

## 导入模块

```TypeScript
import { ArcButton, ArcButtonOptions, ArcButtonProgressConfig, ArcButtonPosition, ArcButtonStyleMode, ArcButtonStatus } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ArcButtonOptions](arkts-arkui-arkui-advanced-arcbutton-arcbuttonoptions-c.md) | 定义ArcButton的默认样式或自定义样式参数。 |
| [ArcButtonProgressConfig](arkts-arkui-arkui-advanced-arcbutton-arcbuttonprogressconfig-c.md) | ArcButton内进度条的参数配置。 |

### 结构体

| 名称 | 说明 |
| --- | --- |
| [ArcButton](arkts-arkui-arkui-advanced-arcbutton-arcbutton-s.md) | 创建ArcButton实例，入参是弧形按钮配置选项。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [CommonArcButtonOptions](arkts-arkui-arkui-advanced-arcbutton-commonarcbuttonoptions-i.md) | ArcButton的默认样式或自定义样式参数。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [ArcButtonPosition](arkts-arkui-arkui-advanced-arcbutton-arcbuttonposition-e.md) | 定义ArcButton可设置的弧形按钮的类型。 |
| [ArcButtonStatus](arkts-arkui-arkui-advanced-arcbutton-arcbuttonstatus-e.md) | 定义ArcButton可设置的弧形按钮状态。 |
| [ArcButtonStyleMode](arkts-arkui-arkui-advanced-arcbutton-arcbuttonstylemode-e.md) | 定义ArcButton可设置弧形按钮样式模式。 |
