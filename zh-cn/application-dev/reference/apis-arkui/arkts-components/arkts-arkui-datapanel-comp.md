# DataPanel

数据面板组件，用于将多个数据占比情况使用占比图进行展示，支持环形和线性两种展示类型，可自定义颜色、阴影、底板等视觉效果，适用于存储容量、任务进度、资源占比等数据可视化场景，帮助用户直观了解数据分布情况。

> **说明：** 
> 
> - 该组件从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> - 该组件从API版本26.0.0开始支持[WithTheme](arkts-arkui-withtheme-comp.md)。

## 子组件

无

## DataPanel

```TypeScript
DataPanel(options: DataPanelOptions)
```

创建数据面板组件。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-DataPanelInterface-(options: DataPanelOptions): DataPanelAttribute--><!--Device-DataPanelInterface-(options: DataPanelOptions): DataPanelAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [DataPanelOptions](arkts-arkui-datapanel-comp-datapaneloptions-i.md) | 是 | 数据面板配置选项，用于设置数据面板的数据值列表、最大值和数据面板类型。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [DataPanelAttribute](arkts-arkui-datapanel-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [LinearGradient](arkts-arkui-datapanel-comp-lineargradient-c.md) | 线性渐变颜色类。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ColorStop](arkts-arkui-datapanel-comp-colorstop-i.md) | 颜色断点类型，用于描述渐变色颜色断点。 |
| [DataPanelConfiguration](arkts-arkui-datapanel-comp-datapanelconfiguration-i.md) | 开发者需要自定义class实现ContentModifier接口。继承自[CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md)。 |
| [DataPanelOptions](arkts-arkui-datapanel-comp-datapaneloptions-i.md) | 数据面板选项。 |
| [DataPanelShadowOptions](arkts-arkui-datapanel-comp-datapanelshadowoptions-i.md) | DataPanelShadowOptions继承自[MultiShadowOptions](arkts-arkui-common-comp-multishadowoptions-i.md)，具有MultiShadowOptions的全部属性。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DataPanelType](arkts-arkui-datapanel-comp-datapaneltype-e.md) | 数据面板的类型。 |
