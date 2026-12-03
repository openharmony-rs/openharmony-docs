# Progress

The **Progress** component is a progress indicator that displays the progress of content loading or an operation. It supports multiple styles such as linear, ring, circular, and capsule, and allows customization of colors, gradient effects, and animations. It is suitable for scenarios that require displaying progress status, such as file download, data loading, and task processing. With rich style and animation configurations, progress visualization can be quickly implemented to improve user experience.

## Child Components

Not supported.

## Progress

```TypeScript
Progress(options: ProgressOptions<Type>)
```

Creates a progress indicator.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ProgressInterface-<Type extends keyof ProgressStyleMap>(options: ProgressOptions<Type>): ProgressAttribute<Type>--><!--Device-ProgressInterface-<Type extends keyof ProgressStyleMap>(options: ProgressOptions<Type>): ProgressAttribute<Type>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [ProgressOptions](arkts-arkui-progress-comp-progressoptions-i.md)&lt;[Type](../arkts-apis/arkts-arkui-arkui-statemanagement-type-d.md)&gt; | Yes | Options of the progress indicator, which vary by progress indicator type. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ProgressAttribute](arkts-arkui-progress-comp-attribute.md#progressattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [CapsuleStyleOptions](arkts-arkui-progress-comp-capsulestyleoptions-i.md) | Capsule style options. |
| [CommonProgressStyleOptions](arkts-arkui-progress-comp-commonprogressstyleoptions-i.md) | Provides common style configuration options for the progress indicator. |
| [EclipseStyleOptions](arkts-arkui-progress-comp-eclipsestyleoptions-i.md) | Options of the eclipse style. The eclipse style visualizes the progress in a way similar to the moon waxing from new to full. |
| [LinearStyleOptions](arkts-arkui-progress-comp-linearstyleoptions-i.md) | Linear style options. |
| [ProgressConfiguration](arkts-arkui-progress-comp-progressconfiguration-i.md) | Provides progress indicator configuration. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [ProgressOptions](arkts-arkui-progress-comp-progressoptions-i.md) | Defines progress bar options. |
| [ProgressStyleMap](arkts-arkui-progress-comp-progressstylemap-i.md) | Defines the mapping between progress indicators and styles. |
| [ProgressStyleOptions](arkts-arkui-progress-comp-progressstyleoptions-i.md) | Defines the progress bar style options. |
| [RingStyleOptions](arkts-arkui-progress-comp-ringstyleoptions-i.md) | Options of the ring style without scales. |
| [ScaleRingStyleOptions](arkts-arkui-progress-comp-scaleringstyleoptions-i.md) | Options of the ring style with scales. |
| [ScanEffectOptions](arkts-arkui-progress-comp-scaneffectoptions-i.md) | Defines the scan effect options. |

### Enums

| Name | Description |
| --- | --- |
| [ProgressStatus](arkts-arkui-progress-comp-progressstatus-e.md) | Current state of the progress indicator. |
| [ProgressStyle](arkts-arkui-progress-comp-progressstyle-e.md) | Enumerates progress indicator styles. |
| [ProgressType](arkts-arkui-progress-comp-progresstype-e.md) | Enumerates progress indicator types. |
