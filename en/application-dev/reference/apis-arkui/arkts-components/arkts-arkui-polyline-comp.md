# Polyline

The **Polyline** component is used to draw a polyline.

> **NOTE:** 
> 
> This component supports updating constructor parameters through the
> [updateConstructorParams](../../../reference/apis-arkui/js-apis-arkui-AttributeUpdater.md#properties) API of the
> AttributeUpdater class since API version 20.

## Child Components

None

## Polyline

```TypeScript
Polyline(options?: PolylineOptions)
```

Creates a polyline.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-PolylineInterface-(options?: PolylineOptions): PolylineAttribute--><!--Device-PolylineInterface-(options?: PolylineOptions): PolylineAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [PolylineOptions](arkts-arkui-polyline-comp-polylineoptions-i.md) | No | Drawing area of the **Polyline**, used to set the width and height of the **Polyline** component. Pass this parameter when the drawing area size of the **Polyline** needs to be specified. If it is not passed, the default width and height (both 0) are used. <br>The abnormal values **undefined** and **null** are processed as invalid values, and this setting does not take effect. |

## Polyline

```TypeScript
new Polyline(options?: PolylineOptions)
```

Creates a polyline.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-PolylineInterface-new (options?: PolylineOptions): PolylineAttribute--><!--Device-PolylineInterface-new (options?: PolylineOptions): PolylineAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [PolylineOptions](arkts-arkui-polyline-comp-polylineoptions-i.md) | No | Drawing area of the polyline, used to set the width and height of the **Polyline** component. Pass this parameter when the drawing area size of the polyline needs to be specified. If it is not passed, the default width and height (both 0) are used. <br>The abnormal values **undefined** and **null** are processed as invalid values, and this setting does not take effect. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [PolylineAttribute](arkts-arkui-polyline-comp-attribute.md#polylineattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal drawing attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [PolylineOptions](arkts-arkui-polyline-comp-polylineoptions-i.md) | Describes the options of the polyline. |
