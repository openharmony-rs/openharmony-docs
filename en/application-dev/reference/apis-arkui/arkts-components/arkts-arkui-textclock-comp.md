# TextClock

The TextClock component displays the current system time on the device in text form. It supports time display in different time zones and custom time formats, with a precision of up to seconds. It is suitable for scenarios where the system time needs to be displayed in real time on the application UI and multiple time zones need to be supported. It helps developers quickly implement time text display without manually calculating and updating the time.

When the component is invisible, the time change stops. The visible status of a component is processed based on [onVisibleAreaChange](arkts-arkui-common-comp-commonmethod-c.md#onvisibleareachange-1). If the visible threshold **ratios** is greater than 0, the component is visible.

> **NOTE:** 
> 
> This component is supported since API version 8. Newly added APIs will be marked with a superscript to indicate
> their

## Child Components

Not supported

## TextClock

```TypeScript
TextClock(options?: TextClockOptions)
```

Create TextClock component.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 11.

<!--Device-TextClockInterface-(options?: TextClockOptions): TextClockAttribute--><!--Device-TextClockInterface-(options?: TextClockOptions): TextClockAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [TextClockOptions](arkts-arkui-textclock-comp-textclockoptions-i.md) | No | Component parameter for displaying the current system time as text. If not passed, the default configuration is used. For the default value of each attribute, see TextClockOptions. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TextClockAttribute](arkts-arkui-textclock-comp-attribute.md#textclockattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported: |
| [TextClockController](arkts-arkui-textclock-comp-textclockcontroller-c.md) | Implements the controller of the **TextClock** component. You can bind the controller to the component to control its start and stop. A **TextClock** component can be bound to only one controller. |

### Interfaces

| Name | Description |
| --- | --- |
| [TextClockConfiguration](arkts-arkui-textclock-comp-textclockconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. |
| [TextClockOptions](arkts-arkui-textclock-comp-textclockoptions-i.md) | Options used to build the **TextClock** component. |
