# Toggle

The **Toggle** component provides a clickable element of the checkbox, button, or switch type.

> **NOTE:** 

## Child Components

This component can contain child components only when **ToggleType** is set to **Button**.

## Toggle

```TypeScript
Toggle(options: ToggleOptions)
```

Creates the Toggle component.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ToggleInterface-(options: ToggleOptions): ToggleAttribute--><!--Device-ToggleInterface-(options: ToggleOptions): ToggleAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [ToggleOptions](arkts-arkui-toggle-comp-toggleoptions-i.md) | Yes | Options of the toggle. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ToggleAttribute](arkts-arkui-toggle-comp-attribute.md#toggleattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [SwitchStyle](arkts-arkui-toggle-comp-switchstyle-i.md) | Sets the style for the component of the **Switch** type. |
| [ToggleConfiguration](arkts-arkui-toggle-comp-toggleconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. This API inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [ToggleOptions](arkts-arkui-toggle-comp-toggleoptions-i.md) | Options of the toggle. |

### Enums

| Name | Description |
| --- | --- |
| [ToggleType](arkts-arkui-toggle-comp-toggletype-e.md) | Enumerates toggle types. |
