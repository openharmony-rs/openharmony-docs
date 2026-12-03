# LoadingProgress

The **LoadingProgress** component is used to display a loading progress bar, providing visual feedback to users during data loading to improve user experience. This component supports features such as setting the foreground color and controlling the animation display state, and is suitable for scenarios where loading progress needs to be displayed in an application.

The loading progress animation stops when the component is invisible. The component's visibility is determined by the value of **ratios** in the [onVisibleAreaChange](arkts-arkui-common-comp-commonmethod-c.md#onvisibleareachange-1) handler. The component is considered visible when the visibility threshold **ratios** is greater than 0.

> **NOTE:** 
> 
> - This component supports [WithTheme](arkts-arkui-withtheme-comp.md) since API version 26.0.0.

## Child Components

Not supported

## LoadingProgress

```TypeScript
LoadingProgress()
```

Creates a loading progress component.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-LoadingProgressInterface-(): LoadingProgressAttribute--><!--Device-LoadingProgressInterface-(): LoadingProgressAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Classes

| Name | Description |
| --- | --- |
| [LoadingProgressAttribute](arkts-arkui-loadingprogress-comp-attribute.md#loadingprogressattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [LoadingProgressConfiguration](arkts-arkui-loadingprogress-comp-loadingprogressconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |

### Enums

| Name | Description |
| --- | --- |
| [LoadingProgressStyle](arkts-arkui-loadingprogress-comp-loadingprogressstyle-e.md) | Enumerates style types of **LoadingProgress**. This API is not recommended for use. |
