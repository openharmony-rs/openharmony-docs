# Ellipse

The **Ellipse** component is used to draw an ellipse. It draws an ellipse shape by setting the width and height attributes, rendering the ellipse outline and fill area within a given rectangular region.

## Child Components

None

## Ellipse

```TypeScript
Ellipse(options?: EllipseOptions)
```

Constructor used to draw an ellipse. After being called, it creates an **Ellipse** object, for which the width and height attributes can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-EllipseInterface-(options?: EllipseOptions): EllipseAttribute--><!--Device-EllipseInterface-(options?: EllipseOptions): EllipseAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [EllipseOptions](arkts-arkui-ellipse-comp-ellipseoptions-i.md) | No | Ellipse drawing configuration options, including the width and height settings. If not passed, the default size (both width and height are 0) is used. <br>The abnormal values **undefined** and **null** are handled as invalid values, and the setting does not take effect. |

## Ellipse

```TypeScript
new Ellipse(options?: EllipseOptions)
```

Constructor used to draw an ellipse. After being called, it creates an **Ellipse** object, for which the width and height attributes can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-EllipseInterface-new (options?: EllipseOptions): EllipseAttribute--><!--Device-EllipseInterface-new (options?: EllipseOptions): EllipseAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [EllipseOptions](arkts-arkui-ellipse-comp-ellipseoptions-i.md) | No | Ellipse drawing configuration options, including the width and height settings. If not passed, the default size (both width and height are 0) is used. <br>The abnormal values **undefined** and **null** are handled as invalid values, and this setting does not take effect. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [EllipseAttribute](arkts-arkui-ellipse-comp-attribute.md#ellipseattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal attributes for drawing components](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [EllipseOptions](arkts-arkui-ellipse-comp-ellipseoptions-i.md) | Describes the options of the ellipse. |
