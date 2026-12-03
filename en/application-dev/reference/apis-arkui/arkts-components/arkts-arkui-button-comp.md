# Button

The **Button** component can be used to create different types of buttons.

> **NOTE:** 

## Child Components

This component can contain only one child component.

## Button

```TypeScript
Button()
```

Button object

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ButtonInterface-(): ButtonAttribute--><!--Device-ButtonInterface-(): ButtonAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Button

```TypeScript
Button(options: ButtonOptions)
```

Creates a button that can contain a single child component.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ButtonInterface-(options: ButtonOptions): ButtonAttribute--><!--Device-ButtonInterface-(options: ButtonOptions): ButtonAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | Yes | Button settings. |

## Button

```TypeScript
Button(label: ResourceStr, options?: ButtonOptions)
```

Creates a button based on text content. In this case, the component cannot contain child components.

By default, the text content is displayed in a one line.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ButtonInterface-(label: ResourceStr, options?: ButtonOptions): ButtonAttribute--><!--Device-ButtonInterface-(label: ResourceStr, options?: ButtonOptions): ButtonAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| label | [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md) | Yes | Button text.<br>Note: If the text is longer than the width of the button, it is truncated. |
| options | [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | No | Button settings. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ButtonAttribute](arkts-arkui-button-comp-attribute.md#buttonattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ButtonConfiguration](arkts-arkui-button-comp-buttonconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [ButtonOptions](arkts-arkui-button-comp-buttonoptions-i.md) | Describes the button style. |
| [LabelStyle](arkts-arkui-button-comp-labelstyle-i.md) | Label text and font style of the button. |

### Types

| Name | Description |
| --- | --- |
| [ButtonTriggerClickCallback](arkts-arkui-button-comp-buttontriggerclickcallback-t.md) | Defines the callback type used in ButtonConfiguration. |

### Enums

| Name | Description |
| --- | --- |
| [ButtonRole](arkts-arkui-button-comp-buttonrole-e.md) | Role of the button. |
| [ButtonStyleMode](arkts-arkui-button-comp-buttonstylemode-e.md) | Enumerates the button importance levels. |
| [ButtonType](arkts-arkui-button-comp-buttontype-e.md) | Enumerates the button types. |
| [ControlSize](arkts-arkui-button-comp-controlsize-e.md) | Button size. |
