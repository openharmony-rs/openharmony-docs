# ScrollBar properties/events

```TypeScript
declare class ScrollBarAttribute extends CommonMethod<ScrollBarAttribute>
```

In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported.

**Inheritance/Implementation:** ScrollBarAttribute extends CommonMethod&lt;ScrollBarAttribute&gt;

**Since:** 8

<!--Device-unnamed-declare class ScrollBarAttribute extends CommonMethod<ScrollBarAttribute>--><!--Device-unnamed-declare class ScrollBarAttribute extends CommonMethod<ScrollBarAttribute>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## enableNestedScroll

```TypeScript
enableNestedScroll(enabled: Optional<boolean>)
```

Sets whether the scrollbar supports nested scrolling. It is used in scenarios such as multi-layer scroll containers and nested lists where the inner scrollable component needs to be dragged through the scrollbar and linked with the parent scrolling. It takes effect only when the ScrollBar is bound to a scrollable component through a Scroller.

> **NOTE:** 
> 
> When nested scrolling is enabled for the scrollbar, the scroll offset is first sent to the bound inner scrollable
> component, which then passes it to the outer parent scrollable component in sequence based on the set nested
> scrolling priority.
> 
> Nested scrolling is not supported when the layout mode of the WaterFlow component is the sliding window mode
> ([WaterFlowLayoutMode.SLIDING_WINDOW](arkts-arkui-waterflow-comp-waterflowlayoutmode-e.md)).
> 
> When the nested scrolling mode is set to
> [PARALLEL](../arkts-apis/arkts-arkui-nestedscrollmode-e.md), the parent and child components scroll simultaneously. In this case, you need
> to set the scrolling order of the parent and child components in
> [onScrollFrameBegin](arkts-arkui-scroll-comp-attribute.md#onscrollframebegin) based on the
> required logic.

**Since:** 14

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 14.

<!--Device-ScrollBarAttribute-enableNestedScroll(enabled: Optional<boolean>): ScrollBarAttribute--><!--Device-ScrollBarAttribute-enableNestedScroll(enabled: Optional<boolean>): ScrollBarAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| enabled | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;boolean&gt; | Yes | Whether to perform nested scrolling. Set this parameter to **true** to pass scroll events between multiple layers of scroll containers; set it to **false** when nested scrolling is not required.<br>Default value: **false** |

## scrollBarColor

```TypeScript
scrollBarColor(color: Optional<ColorMetrics>)
```

Sets the color of the scrollbar. This parameter takes effect only when the scrollbar does not contain child components.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-ScrollBarAttribute-scrollBarColor(color: Optional<ColorMetrics>): ScrollBarAttribute--><!--Device-ScrollBarAttribute-scrollBarColor(color: Optional<ColorMetrics>): ScrollBarAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| color | [Optional](arkts-arkui-common-comp-optional-t.md)&lt;[ColorMetrics](../arkts-apis/arkts-arkui-graphics-colormetrics-c.md)&gt; | Yes | Color of the scrollbar. This parameter takes effect only when the scrollbar does not contain any child component.<br>Default value: ColorMetrics.numeric(0x66182431) |
