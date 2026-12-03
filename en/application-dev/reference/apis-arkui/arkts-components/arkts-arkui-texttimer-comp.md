# TextTimer

**TextTimer** is a component that displays timing information in text format and controls the timer state. It supports both count-up and countdown modes and allows custom display formats. It is suitable for scenarios that need to show the passage of time, such as stopwatches and event countdowns. It is commonly used in countdown scenarios, such as exam countdowns, limited-time activities, and sports timing.

When the component is invisible (not in the locked-screen state or the application background state), the UI time change stops (that is, the component is not drawn at this time), but [onTimer](arkts-arkui-texttimer-comp-attribute.md#ontimer) is still triggered normally.

> **NOTE:** 
> 
> This component is supported since API version 8. Newly added APIs will be marked with a superscript to indicate
> their

## Child Components

Not supported

## TextTimer

```TypeScript
TextTimer(options?: TextTimerOptions)
```

Create TextTimer component.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 10.

<!--Device-TextTimerInterface-(options?: TextTimerOptions): TextTimerAttribute--><!--Device-TextTimerInterface-(options?: TextTimerOptions): TextTimerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md) | No | Component parameter that displays timing information through text and controls the timer state. Pass this parameter when you need to customize the timer configuration (for example, set the countdown switch, timing duration, initial time, controller, and so on); if it is not passed, the default configuration of TextTimerOptions is used. <br>The default value inherits from [TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TextTimerAttribute](arkts-arkui-texttimer-comp-attribute.md#texttimerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |
| [TextTimerController](arkts-arkui-texttimer-comp-texttimercontroller-c.md) | Defines the controller for controlling the **TextTimer** component. A **TextTimer** component can only be bound to one controller, and the relevant commands can only be called after the component has been created. A **TextTimerController** can control only the last **TextTimer** component bound to it. |

### Interfaces

| Name | Description |
| --- | --- |
| [TextTimerConfiguration](arkts-arkui-texttimer-comp-texttimerconfiguration-i.md) | Defines the **TextTimer** configuration used by the **ContentModifier** API. |
| [TextTimerOptions](arkts-arkui-texttimer-comp-texttimeroptions-i.md) | Sets the options used to build the **TextTimer** component. |
