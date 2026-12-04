# Circle属性/事件

```TypeScript
declare class CircleAttribute extends CommonShapeMethod<CircleAttribute>
```

支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)以及[图形绘制通用属性](../../../reference/apis-arkui/arkui-ts/ts-drawing-components-common.md)。

**继承/实现关系：** CircleAttribute extends CommonShapeMethod&lt;CircleAttribute&gt;

**起始版本：** 7

<!--Device-unnamed-declare class CircleAttribute extends CommonShapeMethod<CircleAttribute>--><!--Device-unnamed-declare class CircleAttribute extends CommonShapeMethod<CircleAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## fill

```TypeScript
fill(value: ResourceColor | ColorMetrics)
```

设置填充区域的颜色，，相较于图形绘制通用属性中的[fill](../../../reference/apis-arkui/arkui-ts/ts-drawing-components-common.md#fill)接口，本接口新增支持使用ColorMetrics描述颜色<!--Del-->，可进行HDR提亮<!--DelEnd-->。支持[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)动态设置属性。不设置时，默认填充颜色为Color.Black。异常值undefined、null、NaN和Infinity按照默认值处理。与通用属性foregroundColor同时设置时，后设置的属性生效。

**起始版本：** 26.0.0

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本26.0.0开始，该接口支持在ArkTS卡片中使用。

<!--Device-CircleAttribute-fill(value: ResourceColor | ColorMetrics): CircleAttribute--><!--Device-CircleAttribute-fill(value: ResourceColor | ColorMetrics): CircleAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md) &#124; [ColorMetrics](../arkts-apis/arkts-arkui-graphics-colormetrics-c.md) | 是 | 填充区域颜色。<br>默认值：Color.Black <br>异常值undefined、null、NaN和Infinity按照默认值处理。 |

## stroke

```TypeScript
stroke(value: ResourceColor | ColorMetrics)
```

设置边框颜色，相较于图形绘制通用属性中的[stroke](../../../reference/apis-arkui/arkui-ts/ts-drawing-components-common.md#stroke)接口，本接口新增支持使用ColorMetrics描述颜色<!--Del-->，可进行HDR提亮<!--DelEnd-->。支持[attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier)动态设置属性。不设置时，默认边框颜色为Color.Transparent，即没有边框。异常值undefined和null按照默认值处理，NaN和Infinity按照Color.Black处理。

**起始版本：** 26.0.0

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本26.0.0开始，该接口支持在ArkTS卡片中使用。

<!--Device-CircleAttribute-stroke(value: ResourceColor | ColorMetrics): CircleAttribute--><!--Device-CircleAttribute-stroke(value: ResourceColor | ColorMetrics): CircleAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](../arkts-apis/arkts-arkui-resourcecolor-t.md) &#124; [ColorMetrics](../arkts-apis/arkts-arkui-graphics-colormetrics-c.md) | 是 | 边框颜色。<br>默认值：Color.Transparent <br>异常值undefined和null按照默认值处理，NaN和Infinity按照Color.Black处理。 |
