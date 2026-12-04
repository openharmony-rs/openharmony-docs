# IndicatorComponent

Defines IndicatorComponent.

## IndicatorComponent

```TypeScript
IndicatorComponent(controller?: IndicatorComponentController)
```

Called when a indicator is set.

**Since:** 15

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 15.

**Widget capability:** This API can be used in ArkTS widgets since API version 15.

<!--Device-IndicatorComponentInterface-(controller?: IndicatorComponentController): IndicatorComponentAttribute--><!--Device-IndicatorComponentInterface-(controller?: IndicatorComponentController): IndicatorComponentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| controller | [IndicatorComponentController](arkts-arkui-indicatorcomponent-comp-indicatorcomponentcontroller-c.md) | No | indicator component controller. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [IndicatorComponentAttribute](arkts-arkui-indicatorcomponent-comp-attribute.md#indicatorcomponentattribute) | Defines the IndicatorComponent attribute functions. |
| [IndicatorComponentController](arkts-arkui-indicatorcomponent-comp-indicatorcomponentcontroller-c.md) | Controller of the **Indicator** component. You can bind this object to the **Indicator** component to control page turning. By passing the same **IndicatorComponentController** instance to the constructor of the **IndicatorComponent** and the **indicator** attribute of the **Swiper** component, you can bind the **Indicator** and **Swiper** components for linkage. |
