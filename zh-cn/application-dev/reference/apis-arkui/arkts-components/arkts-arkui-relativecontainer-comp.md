# RelativeContainer

相对布局组件，用于复杂场景中元素对齐的布局。通过设置子组件的对齐规则，实现子组件相对于容器或其他子组件的对齐，适用于需要灵活布局、减少嵌套层级的复杂界面。

子组件可以通过设置[alignRules](arkts-arkui-common-comp-commonmethod-c.md#alignrules-1)来设置自身在相对容器中的对齐规则。

> **说明：** 
> 
> * 在RelativeContainer组件中，不设置[width](arkts-arkui-common-comp-commonmethod-c.md#width-1)、[height](arkts-arkui-common-comp-commonmethod-c.md#height-1)时，对应属性布局表现与设置为100%相同。
> 
> * 从API version 11开始，在RelativeContainer组件中，[width](arkts-arkui-common-comp-commonmethod-c.md#width-1)、[height](arkts-arkui-common-comp-commonmethod-c.md#height-1)设置"auto"表示自适应子组件。当width设置"auto"时，如果水平方向上子组件以容器作为锚点，则"auto"不生效（即视为不设置width），垂直方向上同理。
> 
> * 从API version 20开始，在RelativeContainer组件中，[width](arkts-arkui-common-comp-commonmethod-c.md#width-2)、[height](arkts-arkui-common-comp-commonmethod-c.md#height-2)设置LayoutPolicy.wrapContent表示自适应子组件且被祖先节点尺寸约束，设置LayoutPolicy.fixAtIdealSize表示自适应子组件且不被祖先节点尺寸约束。当width设置wrapContent或fixAtIdealSize时，如果水平方向上子组件直接或间接以容器作为锚点，则容器在该方向上的尺寸不自适应该组件，垂直方向上同理。
> 
> * RelativeContainer中子组件的[margin](arkts-arkui-common-comp-commonmethod-c.md#margin)不同于通用属性margin，指子组件到该方向上锚点的距离。例如，当alignRules设置了left锚点时，margin.left表示子组件到left锚点的距离。若alignRules未设置某个边界方向的锚点（如未设置left或right锚点），则该方向的margin不生效。

## 子组件

支持多个子组件。

## RelativeContainer

```TypeScript
RelativeContainer()
```

相对布局组件，用于复杂场景中元素对齐的布局。

**起始版本：** 9

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-RelativeContainerInterface-(): RelativeContainerAttribute--><!--Device-RelativeContainerInterface-(): RelativeContainerAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [RelativeContainerAttribute](arkts-arkui-relativecontainer-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [BarrierStyle](arkts-arkui-relativecontainer-comp-barrierstyle-i.md) | barrier参数，用于定义一条barrier的id、方向和生成时所依赖的组件，子组件可通过barrier的id引用屏障作为锚点进行对齐定位。 |
| [GuideLinePosition](arkts-arkui-relativecontainer-comp-guidelineposition-i.md) | guideLine位置参数，用于定义guideLine的位置。 |
| [GuideLineStyle](arkts-arkui-relativecontainer-comp-guidelinestyle-i.md) | guideLine参数，用于定义一条guideLine的id、方向和位置，辅助子组件在RelativeContainer中进行定位和对齐。 |
| [LocalizedBarrierStyle](arkts-arkui-relativecontainer-comp-localizedbarrierstyle-i.md) | barrier参数，用于定义一条支持镜像模式的barrier的id、方向和生成时所依赖的组件，子组件可通过barrier的id引用屏障作为锚点进行对齐定位。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [BarrierDirection](arkts-arkui-relativecontainer-comp-barrierdirection-e.md) | 定义屏障线的方向。 |
| [LocalizedBarrierDirection](arkts-arkui-relativecontainer-comp-localizedbarrierdirection-e.md) | 定义支持镜像模式的屏障线的方向。 |
