# Gauge

A gauge component that displays data in a circular chart. It is suitable for scenarios such as displaying task completion progress, performance metrics, and data proportions. It supports various visual configurations, including custom colors, start and end angles, pointer styles, and shadow effects, to intuitively present data status and improve users' understanding of and interaction with data.

> **NOTE:** 
> 
> - This component supports [WithTheme](arkts-arkui-withtheme-comp.md) since API version 26.0.0.
> 
> - [startAngle](arkts-arkui-gauge-comp-attribute.md#startangle) and [endAngle](arkts-arkui-gauge-comp-attribute.md#endangle) only determine the arc path range and do not affect the component size. The smaller the angle difference, the smaller the proportion of the arc within the component, and the larger the blank space between the `min`/`max` markers and the arc.

## Child Components

This component can contain only one child component.

> **NOTE:** 
> 
> - Supported child component types: system components and custom components. Conditional rendering control [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md) is supported, while loop rendering controls [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md) and [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md) are not supported.
> 
> - It is recommended to use text components to build the current value text and auxiliary text.
> 
> - If the width and height of a child component are in percentage, the percentage is based on the width and height of the rectangle that inscribes the outer circle.

## Gauge

```TypeScript
Gauge(options: GaugeOptions)
```

Creates a gauge.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-GaugeInterface-(options: GaugeOptions): GaugeAttribute--><!--Device-GaugeInterface-(options: GaugeOptions): GaugeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [GaugeOptions](arkts-arkui-gauge-comp-gaugeoptions-i.md) | Yes | Settings of the gauge. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [GaugeAttribute](arkts-arkui-gauge-comp-attribute.md#gaugeattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [GaugeConfiguration](arkts-arkui-gauge-comp-gaugeconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [GaugeIndicatorOptions](arkts-arkui-gauge-comp-gaugeindicatoroptions-i.md) | Provides gauge indicator options. |
| [GaugeOptions](arkts-arkui-gauge-comp-gaugeoptions-i.md) | Provides gauge options. |
| [GaugeShadowOptions](arkts-arkui-gauge-comp-gaugeshadowoptions-i.md) | Inherits from [MultiShadowOptions](arkts-arkui-common-comp-multishadowoptions-i.md) and has all attributes of **MultiShadowOptions**. |
