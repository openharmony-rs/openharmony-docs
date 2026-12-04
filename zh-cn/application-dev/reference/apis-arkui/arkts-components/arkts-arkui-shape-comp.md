# Shape

绘制组件的父组件，描述所有绘制组件均支持的通用属性。

Shape组件通过定义视口、填充、边框等属性，支持矢量图形的绘制和组合。Shape作为容器组件，可包含Rect、Circle、Path等绘制子组件，实现类似SVG（Scalable Vector Graphics，可缩放矢量图形）的矢量图形绘制能力。

Shape组件的两种使用方式：

1、绘制组件使用Shape作为父组件，实现类似SVG的矢量图形的组合绘制。

2、绘制组件单独使用，用于在页面上绘制指定的图形。

> **说明：** 
> 
> 该组件从API version 20开始支持使用AttributeUpdater类的
> [updateConstructorParams](../../../reference/apis-arkui/js-apis-arkui-AttributeUpdater.md#属性)接口更新构造参数。

## 子组件

包含[Rect](arkts-arkui-rect-comp.md)、[Path](arkts-arkui-path-comp.md)、Circle、[Ellipse](arkts-arkui-ellipse-comp.md)、[Polyline](arkts-arkui-polyline-comp.md)、[Polygon](arkts-arkui-polygon-comp.md)、Image、[Text](arkts-arkui-text-comp.md)、Column、Row和Shape子组件。

## Shape

```TypeScript
Shape(value: PixelMap)
```

用于绘制Shape组件的构造函数。

从API version 9开始，该接口支持在ArkTS卡片中使用，卡片中不支持使用PixelMap对象。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-ShapeInterface-(value: PixelMap): ShapeAttribute--><!--Device-ShapeInterface-(value: PixelMap): ShapeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | 是 | 绘制目标，可将图形绘制在指定的PixelMap对象中，若未设置，则默认在当前绘制目标中进行绘制。<br>异常值undefined和null按照无效值处理，本次设置不生效。 |

## Shape

```TypeScript
Shape()
```

用于绘制Shape组件的无参构造函数。调用后创建一个Shape对象，使用默认视口和属性。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-ShapeInterface-(): ShapeAttribute--><!--Device-ShapeInterface-(): ShapeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## Shape

```TypeScript
new Shape(value?: PixelMap)
```

用于绘制Shape组件的构造函数。调用后创建一个Shape对象，可设置视口、填充、边框等属性。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-ShapeInterface-new (value?: PixelMap): ShapeAttribute--><!--Device-ShapeInterface-new (value?: PixelMap): ShapeAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | 否 | 绘制目标，可将图形绘制在指定的PixelMap对象中，若未设置，则默认在当前绘制目标中进行绘制。<br>异常值undefined和null按照无效值处理，本次设置不生效。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [ShapeAttribute](arkts-arkui-shape-comp-attribute.md) | 支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)以及[图形绘制通用属性](../../../reference/apis-arkui/arkui-ts/ts-drawing-components-common.md)。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ViewportRect](arkts-arkui-shape-comp-viewportrect-i.md) | 用于描述Viewport的绘制属性。 |
