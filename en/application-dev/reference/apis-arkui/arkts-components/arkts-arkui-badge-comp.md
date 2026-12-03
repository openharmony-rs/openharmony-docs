# Badge

A badge container component that can be attached to a single component for information reminders. It supports three badge formats: number, string, and dot. You can customize the badge style (text color, size, badge color, and size) and display position. It is suitable for scenarios where users need to be reminded of new or unread messages, such as unread message counts and new feature prompts, helping users quickly identify and focus on important information and improving user experience.

## Child Components

This component supports only one child component.

> **NOTE:** 
> 
> - Child component types: system components and custom components, supporting rendering control types ([if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md),[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), and [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md)).
> 
> - The width and height of a custom component are 0 by default. You need to set its width and height; otherwise, the badge component will not be displayed.
> 
> - When there are multiple child components, only the last child component is displayed on the UI, but the state updates of the remaining child components still trigger the re-layout and re-rendering of **Badge** and all its child components.
> 
> - It does not affect the layout of child components, that is, it does not actively avoid the content of child components.

## Badge

```TypeScript
Badge(value: BadgeParamWithNumber)
```

Creates a badge component based on a number.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-BadgeInterface-(value: BadgeParamWithNumber): BadgeAttribute--><!--Device-BadgeInterface-(value: BadgeParamWithNumber): BadgeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [BadgeParamWithNumber](arkts-arkui-badge-comp-badgeparamwithnumber-i.md) | Yes | Parameters of the number badge component, used to configure the **Badge** component created based on a number, including the message count, display position, and style. |

## Badge

```TypeScript
Badge(value: BadgeParamWithString)
```

Creates a badge component based on a string.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-BadgeInterface-(value: BadgeParamWithString): BadgeAttribute--><!--Device-BadgeInterface-(value: BadgeParamWithString): BadgeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [BadgeParamWithString](arkts-arkui-badge-comp-badgeparamwithstring-i.md) | Yes | Parameters of the string badge component. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [BadgeAttribute](arkts-arkui-badge-comp-attribute.md#badgeattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md) | Contains the basic parameters for creating a Badge component. |
| [BadgeParamWithNumber](arkts-arkui-badge-comp-badgeparamwithnumber-i.md) | BadgeParamWithNumber inherits from [BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md) and has all the attributes of BadgeParam. |
| [BadgeParamWithString](arkts-arkui-badge-comp-badgeparamwithstring-i.md) | BadgeParamWithString inherits from [BadgeParam](arkts-arkui-badge-comp-badgeparam-i.md) and has all the properties of BadgeParam. |
| [BadgeStyle](arkts-arkui-badge-comp-badgestyle-i.md) | Defines the style of a badge, including the text color, size, font weight, badge color, and badge size. |

### Enums

| Name | Description |
| --- | --- |
| [BadgePosition](arkts-arkui-badge-comp-badgeposition-e.md) | Enumerates the badge display positions. |
