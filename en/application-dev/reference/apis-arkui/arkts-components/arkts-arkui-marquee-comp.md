# Marquee

The **Marquee** component is used to scroll and display a single line of text. It supports custom scrolling speed, direction, and loop count. Text scrolling is activated only when the content width is greater than or equal to the component's width; otherwise, no scrolling occurs. It is suitable for scenarios where long text needs to be displayed in limited space, such as scrolling news headlines, notifications and announcements, and advertisement carousels. It effectively saves interface space and attracts user attention.

> **NOTE:** 
> 
> To ensure that scrolling frame rates are not affected, it is recommended that the number of **Marquee** components
> in a scrolling component does not exceed 4, or use [TextOverflow.MARQUEE](../arkts-apis/arkts-arkui-textoverflow-e.md) of the
> [Text](arkts-arkui-text-comp.md) component instead.
> 
> For scenarios where the **Marquee** component requires dynamic frame rates, use the
> [MarqueeDynamicSyncScene](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md) API.
> 
> When the text width is smaller than the **Marquee** component's width, use the [property animation](arkts-arkui-common-comp-commonmethod-c.md)
> to implement scrolling.

## Child Components

Not supported

## Marquee

```TypeScript
Marquee(options: MarqueeOptions)
```

Creates a marquee.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-MarqueeInterface-(options: MarqueeOptions): MarqueeAttribute--><!--Device-MarqueeInterface-(options: MarqueeOptions): MarqueeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [MarqueeOptions](arkts-arkui-marquee-comp-marqueeoptions-i.md) | Yes | Parameters of the marquee. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [MarqueeAttribute](arkts-arkui-marquee-comp-attribute.md#marqueeattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [MarqueeOptions](arkts-arkui-marquee-comp-marqueeoptions-i.md) | Describes the initialization options of the **Marquee** component. |
