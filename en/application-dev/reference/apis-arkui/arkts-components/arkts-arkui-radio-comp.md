# Radio(Radio)

The **Radio** component allows users to select from a set of mutually exclusive options.

> **NOTE:** 
> 
> Since API version 12, the default indicator type for the **Radio** component changes from
> **RadioIndicatorType.DOT** to **RadioIndicatorType.TICK**.
> 
> By default, this component has a [margin](arkts-arkui-common-comp-commonmethod-c.md#margin) of { top: '14px', right: '14px', bottom: '14px', left: '14px' }.

## Child Components

Not supported

## Radio

```TypeScript
Radio(options: RadioOptions)
```

Creates a radio button.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-RadioInterface-(options: RadioOptions): RadioAttribute--><!--Device-RadioInterface-(options: RadioOptions): RadioAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [RadioOptions](arkts-arkui-radio-comp-radiooptions-i.md) | Yes | Parameters of the radio button. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RadioAttribute](arkts-arkui-radio-comp-attribute.md#radioattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [RadioConfiguration](arkts-arkui-radio-comp-radioconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [RadioOptions](arkts-arkui-radio-comp-radiooptions-i.md) | Radio button information. |
| [RadioStyle](arkts-arkui-radio-comp-radiostyle-i.md) | Radio button color. |

### Types

| Name | Description |
| --- | --- |
| [OnRadioChangeCallback](arkts-arkui-radio-comp-onradiochangecallback-t.md) | Callback of radio box selection status changes event. |

### Enums

| Name | Description |
| --- | --- |
| [RadioIndicatorType](arkts-arkui-radio-comp-radioindicatortype-e.md) | Radio button style. |
