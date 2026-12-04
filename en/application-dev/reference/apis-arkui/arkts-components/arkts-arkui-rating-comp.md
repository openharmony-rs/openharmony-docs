# Rating

The **Rating** component is used to select a rating within a given range, which is typically suitable for application scenarios such as product reviews and content rating.

> **NOTE:** 
> 
> - If the parent node of the **Rating** component has fixed dimensions, you must also specify the width and height for the **Rating** component, or set its parent node's [clip](arkts-arkui-common-comp-commonmethod-c.md#clip-2)attribute to **true**.
> 
> - **Keyboard navigation**: **Tab** moves focus to or from the component; **Left/Right arrow** decreases or increases the rating; **Home/End** sets the rating to the minimum or maximum value; **Space/Enter** confirms the rating.

## Child Components

Not supported

## Rating

```TypeScript
Rating(options?: RatingOptions)
```

Creates the Rating component.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-RatingInterface-(options?: RatingOptions): RatingAttribute--><!--Device-RatingInterface-(options?: RatingOptions): RatingAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [RatingOptions](arkts-arkui-rating-comp-ratingoptions-i.md) | No | Rating bar options. <br> The default values of the parameters in **RatingOptions** apply if this parameter is not set. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RatingAttribute](arkts-arkui-rating-comp-attribute.md#ratingattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [RatingConfiguration](arkts-arkui-rating-comp-ratingconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [RatingOptions](arkts-arkui-rating-comp-ratingoptions-i.md) | Provides configuration options for the **Rating** component. |
| [StarStyleOptions](arkts-arkui-rating-comp-starstyleoptions-i.md) | Provides style settings for the selected, unselected, and partially selected stars in the **Rating** component. |

### Types

| Name | Description |
| --- | --- |
| [OnRatingChangeCallback](arkts-arkui-rating-comp-onratingchangecallback-t.md) | Called when the rating value changes. |
