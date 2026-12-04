# Refresh

Refresh是提供下拉刷新交互的容器组件，适用于列表数据刷新、页面内容更新等需要用户触发数据更新的场景。它支持自定义刷新区域显示内容和文本、设置下拉偏移量和跟手系数、控制最大下拉距离等，可灵活适配不同应用的下拉刷新需求，提供一致且流畅的刷新体验。

> **说明：** 
> 
> - 该组件从API version 12开始支持与垂直滚动的[Swiper](arkts-arkui-swiper-comp.md)和[Web](../../apis-arkweb/arkts-components/arkts-arkweb-web-comp.md)的联动。当[Swiper](arkts-arkui-swiper-comp.md)设置[loop](arkts-arkui-swiper-comp-attribute.md#loop)属性为true时，Refresh无法和[Swiper](arkts-arkui-swiper-comp.md)产生联动。
> 
> - Refresh和内容大小小于组件自身的[List](arkts-arkui-list-comp.md)组件嵌套使用并且中间还有其他组件时，手势可能会被中间组件响应，导致Refresh未产生下拉刷新效果。此时可以将[alwaysEnabled](arkts-arkui-common-comp-edgeeffectoptions-i.md)参数设为true，[List](arkts-arkui-list-comp.md)会响应手势并通过嵌套滚动带动Refresh组件产生下拉刷新效果。具体可以参考示例9（不满一屏场景实现下拉刷新）。
> 
> - 组件内部已绑定手势实现跟手滚动等功能，需要增加自定义手势操作时请参考[手势拦截增强](arkts-arkui-common-comp-commonmethod-c.md)进行处理。
> 
> - 组件无法通过鼠标按下拖动操作进行下拉刷新。

## 子组件

支持单个子组件。

从API version 11开始，Refresh子组件会跟随手势下拉而下移。

## Refresh

```TypeScript
Refresh(value: RefreshOptions)
```

创建Refresh容器。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-RefreshInterface-(value: RefreshOptions): RefreshAttribute--><!--Device-RefreshInterface-(value: RefreshOptions): RefreshAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [RefreshOptions](arkts-arkui-refresh-comp-refreshoptions-i.md) | 是 | 刷新组件参数。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [RefreshAttribute](arkts-arkui-refresh-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |

### 接口

| 名称 | 说明 |
| --- | --- |
| [RefreshOptions](arkts-arkui-refresh-comp-refreshoptions-i.md) | 用于设置Refresh组件参数。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [RefreshStatus](arkts-arkui-refresh-comp-refreshstatus-e.md) | RefreshStatus刷新状态枚举。 |
