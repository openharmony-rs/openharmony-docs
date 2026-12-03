# Circle

The **Circle** component is used to draw a circle.

## Child Components

None

## Circle

```TypeScript
Circle(value?: CircleOptions)
```

Creates a circle. After the call, a **Circle** object is created, and its width and height can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CircleInterface-(value?: CircleOptions): CircleAttribute--><!--Device-CircleInterface-(value?: CircleOptions): CircleAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [CircleOptions](arkts-arkui-circle-comp-circleoptions-i.md) | No | Circle size. Pass this parameter when you need to customize the circle size. If it is not passed, width and height default to **0**. <br>The abnormal values **undefined** and **null** are treated as invalid values, and this setting does not take effect. |

## Circle

```TypeScript
new Circle(value?: CircleOptions)
```

Creates a circle. After the call, a **Circle** object is created, and its width and height can be set.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CircleInterface-new (value?: CircleOptions): CircleAttribute--><!--Device-CircleInterface-new (value?: CircleOptions): CircleAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [CircleOptions](arkts-arkui-circle-comp-circleoptions-i.md) | No | Circle size. Pass this parameter when you need to customize the circle size. If it is not passed, width and height default to **0**. <br>The abnormal values **undefined** and **null** are processed as invalid values, and this setting does not take effect. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CircleAttribute](arkts-arkui-circle-comp-attribute.md#circleattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal drawing attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [CircleOptions](arkts-arkui-circle-comp-circleoptions-i.md) | Describes the drawing attributes of the **Circle** component. |
