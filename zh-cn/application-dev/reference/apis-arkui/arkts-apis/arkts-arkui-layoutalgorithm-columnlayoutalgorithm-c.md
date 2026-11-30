# ColumnLayoutAlgorithm

```TypeScript
export class ColumnLayoutAlgorithm implements LayoutAlgorithm
```

垂直方向线性布局算法类，用于实现子组件的垂直线性排列。适用于需要垂直排列子组件的场景，如纵向列表、垂直堆叠的表单项、垂直菜单等。支持设置子组件间距、水平对齐方式、垂直对齐方式和排列方向，提供类似Column组件的布局能力。

> **说明：** 
> 
> ColumnLayoutAlgorithm类对象可以赋值给LayoutAlgorithm类型变量，作为[DynamicLayout](../arkts-components/arkts-arkui-dynamiclayout-comp-attribute.md)组件
> 的入参指定布局算法。

**继承/实现关系：** ColumnLayoutAlgorithm implements [LayoutAlgorithm](arkts-arkui-layoutalgorithm-i.md)

**起始版本：** 24

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export class ColumnLayoutAlgorithm implements LayoutAlgorithm--><!--Device-unnamed-export class ColumnLayoutAlgorithm implements LayoutAlgorithm-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## constructor

```TypeScript
constructor(option?: ColumnLayoutAlgorithmOptions)
```

垂直方向线性布局算法类的构造函数。

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-ColumnLayoutAlgorithm-constructor(option?: ColumnLayoutAlgorithmOptions)--><!--Device-ColumnLayoutAlgorithm-constructor(option?: ColumnLayoutAlgorithmOptions)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| option | [ColumnLayoutAlgorithmOptions](arkts-arkui-layoutalgorithm-columnlayoutalgorithmoptions-i.md) | 否 | 垂直方向线性布局算法的构造入参，设置布局算法的间距、主轴对齐方式、交叉轴对齐方式及主轴排列方向。 |

**示例**

请参考DynamicLayout组件[示例2（切换布局算法）](../arkts-components/arkts-arkui-dynamiclayout-comp.md#示例2切换布局算法)。

## alignItems

```TypeScript
public alignItems?: HorizontalAlign
```

所有子组件在水平方向上的对齐格式。

默认值：HorizontalAlign.Center

非法值：按默认值处理。

装饰器类型：@Trace

**类型：** [HorizontalAlign](arkts-arkui-horizontalalign-e.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-ColumnLayoutAlgorithm-public alignItems?: HorizontalAlign--><!--Device-ColumnLayoutAlgorithm-public alignItems?: HorizontalAlign-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## isReverse

```TypeScript
public isReverse?: boolean
```

子组件在水平方向上的排列是否反转。取值为true表示子组件在水平方向上反转排列，由于水平方向受通用属性[direction](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#direction)影响，如果[direction](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md#direction)属性生效，再做一次反转。取值为false表示子组件在水平方向上正序排列。

默认值：false

非法值：按默认值处理。

装饰器类型：@Trace

**类型：** boolean

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-ColumnLayoutAlgorithm-public isReverse?: boolean--><!--Device-ColumnLayoutAlgorithm-public isReverse?: boolean-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## justifyContent

```TypeScript
public justifyContent?: FlexAlign
```

所有子组件在垂直方向上的对齐格式。

默认值：FlexAlign.Start

非法值：按默认值处理。

装饰器类型：@Trace

**类型：** [FlexAlign](arkts-arkui-flexalign-e.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-ColumnLayoutAlgorithm-public justifyContent?: FlexAlign--><!--Device-ColumnLayoutAlgorithm-public justifyContent?: FlexAlign-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## space

```TypeScript
public space?: LengthMetrics
```

纵向布局元素垂直方向间距。

默认值：LengthMetrics.vp(0)

非法值：按默认值处理。

装饰器类型：@Trace

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 24

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本24开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本24开始，该接口支持在ArkTS卡片中使用。

<!--Device-ColumnLayoutAlgorithm-public space?: LengthMetrics--><!--Device-ColumnLayoutAlgorithm-public space?: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
