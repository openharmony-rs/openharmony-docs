# Shape

The **Shape** component is the parent component of the drawing components. The attributes described in this topic are universal attributes supported by all the drawing components.
1. Drawing components use **Shape** as their parent to implement the effect similar to SVG.
2. Drawing components can be used independently to draw specified shapes.

> **NOTE:** 
> 
> This component supports dynamic constructor parameter updates using the
> [updateConstructorParams](../../../reference/apis-arkui/js-apis-arkui-AttributeUpdater.md#properties) API of the
> [AttributeUpdater](../../../reference/apis-arkui/js-apis-arkui-AttributeUpdater.md) class since API version 20.

## Child Components

The following child components are supported: [Rect](arkts-arkui-rect-comp.md), [Path](arkts-arkui-path-comp.md), Circle, [Ellipse](arkts-arkui-ellipse-comp.md), [Polyline](arkts-arkui-polyline-comp.md), [Polygon](arkts-arkui-polygon-comp.md), Image, [Text](arkts-arkui-text-comp.md), Column, Row, and **Shape**.

## Shape

```TypeScript
Shape(value: PixelMap)
```

Draws the **Shape** component. After being called, it creates a **Shape** object, on which attributes such as the viewport, fill, and stroke can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-ShapeInterface-(value: PixelMap): ShapeAttribute--><!--Device-ShapeInterface-(value: PixelMap): ShapeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | Yes | Drawing target. The shape can be drawn into the specified **PixelMap** object. <br>Note: This parameter is mandatory. A valid **PixelMap** object must be passed in. The parameter does not take effect when **undefined** or **null** is passed in. |

## Shape

```TypeScript
Shape()
```

Draws the **Shape** component. This function has no parameter. After being called, it creates a **Shape** object with the default viewport and attributes.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ShapeInterface-(): ShapeAttribute--><!--Device-ShapeInterface-(): ShapeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Shape

```TypeScript
new Shape(value?: PixelMap)
```

Draws the **Shape** component. After being called, it creates a **Shape** object, on which attributes such as the viewport, fill, and stroke can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-ShapeInterface-new (value?: PixelMap): ShapeAttribute--><!--Device-ShapeInterface-new (value?: PixelMap): ShapeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | No | Drawing target. You can draw a shape in the specified **PixelMap** object. If this parameter is not set, the shape is drawn in the current drawing target by default. <br>The abnormal values **undefined** and **null** are treated as invalid values, and this setting does not take effect. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ShapeAttribute](arkts-arkui-shape-comp-attribute.md#shapeattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal drawing attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ViewportRect](arkts-arkui-shape-comp-viewportrect-i.md) | Describes the options of the viewport. |
