# Badge

信息标记容器组件，可以附加在单个组件上用于信息提醒。支持数字、字符串和圆点三种标记形式，可自定义标记样式（文本颜色、大小、标记颜色和大小）和显示位置。适用于需要提示用户有新消息或未读消息的场景，例如未读消息计数、新功能提示等，帮助用户快速识别和关注重要信息，提升用户体验。

> **说明：** 
> 
> 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 子组件

支持单个子组件。

> **说明：** 
> 
> - 子组件类型：系统组件和自定义组件，支持渲染控制类型（[if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md)、[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md)和[LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md)）。
> 
> - 自定义组件宽高默认为0，需要给其设置宽高，否则标记组件将不显示。
> 
> - 当存在多个子组件时，只有最后一个子组件会在界面上显示，但其余子组件的状态更新仍会触发Badge及其包含的所有子组件重新布局渲染。
> 
> - 不影响子组件布局，即不会主动规避子组件内容。

## Badge

```TypeScript
Badge(value: BadgeParamWithNumber)
```

根据数字创建标记组件。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-BadgeInterface-(value: BadgeParamWithNumber): BadgeAttribute--><!--Device-BadgeInterface-(value: BadgeParamWithNumber): BadgeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BadgeParamWithNumber](arkts-arkui-badge-comp-badgeparamwithnumber-i.md) | 是 | 数字标记组件参数，用于配置根据数字创建的Badge组件，包含消息数、显示位置和样式等属性。 |

## Badge

```TypeScript
Badge(value: BadgeParamWithString)
```

根据字符串创建标记组件。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-BadgeInterface-(value: BadgeParamWithString): BadgeAttribute--><!--Device-BadgeInterface-(value: BadgeParamWithString): BadgeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BadgeParamWithString](arkts-arkui-badge-comp-badgeparamwithstring-i.md) | 是 | 字符串标记组件参数。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [BadgeAttribute](arkts-arkui-badge-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md) | 包含用于创建Badge组件的基础参数。 |
| [BadgeParamWithNumber](arkts-arkui-badge-comp-badgeparamwithnumber-i.md) | BadgeParamWithNumber继承自[BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md)，具有BadgeParam的全部属性。 |
| [BadgeParamWithString](arkts-arkui-badge-comp-badgeparamwithstring-i.md) | BadgeParamWithString继承自[BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md)，具有BadgeParam的全部属性。 |
| [BadgeStyle](arkts-arkui-badge-comp-badgestyle-i.md) | Badge的样式。包括文本颜色、大小、字重、标记颜色和标记大小。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [BadgePosition](arkts-arkui-badge-comp-badgeposition-e.md) | 标记显示位置。 |
