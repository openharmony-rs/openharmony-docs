# Scroll

A scrollable container component. When the layout size of a child component exceeds the size of its parent component, the content can be scrolled. It supports setting the scroll direction, scroll bar, edge effect, nested scroll, and free scroll zoom, and is suitable for scenarios where the content exceeds the display area or complex scroll interactions are required.

## Scroll

```TypeScript
Scroll(scroller?: Scroller)
```

Creates a **Scroll** component.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-ScrollInterface-(scroller?: Scroller): ScrollAttribute--><!--Device-ScrollInterface-(scroller?: Scroller): ScrollAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| scroller | [Scroller](arkts-arkui-scroll-comp-scroller-c.md) | No | Controller of the scrollable component. It is used to bind to the scrollable component and control scrolling through the controller APIs. When not passed, the Scroll component cannot be controlled through the controller APIs.<br>**NOTE:** <br>It is not allowed to bind the same scroll control object to other scrollable components, such as [ArcList](arkts-arkui-arclist-comp.md), [List](arkts-arkui-list-comp.md), [Grid](arkts-arkui-grid-comp.md), [Scroll](arkts-arkui-scroll-comp.md), and [WaterFlow](arkts-arkui-waterflow-comp.md). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ScrollAttribute](arkts-arkui-scroll-comp-attribute.md#scrollattribute) | In addition to [universal attributes](arkts-arkui-common-comp.md) and [scrollable component common attributes](arkts-arkui-common-comp-scrollablecommonmethod-c.md), the following attributes are also supported. |
| [Scroller](arkts-arkui-scroll-comp-scroller-c.md) | Defines a controller for scrollable container components. It can be bound to a container component to control its scrolling behavior. A single **Scroller** instance cannot control multiple container components simultaneously. Currently, it can be bound to the following components: **ArcList**, **ArcScrollBar**, **List**, **Scroll**, **ScrollBar**, **Grid**, and **WaterFlow**. |

### Interfaces

| Name | Description |
| --- | --- |
| [OffsetOptions](arkts-arkui-scroll-comp-offsetoptions-i.md) | Provides parameters for setting the initial scrolling offset. |
| [OffsetResult](arkts-arkui-scroll-comp-offsetresult-i.md) | Represents the offset values resulting from a scroll operation. |
| [OnScrollFrameBeginHandlerResult](arkts-arkui-scroll-comp-onscrollframebeginhandlerresult-i.md) | Represents the actual scroll offset relative to the previous frame returned by [OnScrollFrameBeginCallback](arkts-arkui-scroll-comp-onscrollframebegincallback-t.md). |
| [ScrollAnimationOptions](arkts-arkui-scroll-comp-scrollanimationoptions-i.md) | Provides parameters for customizing scroll animations. |
| [ScrollEdgeOptions](arkts-arkui-scroll-comp-scrolledgeoptions-i.md) | Provides parameters for scrolling to the edge of a scrollable container. |
| [ScrollOptions](arkts-arkui-scroll-comp-scrolloptions-i.md) | Provides parameters for scrolling to a specific position in a scrollable container. |
| [ScrollPageOptions](arkts-arkui-scroll-comp-scrollpageoptions-i.md) | Provides parameters for page scrolling behavior. |
| [ScrollSnapOptions](arkts-arkui-scroll-comp-scrollsnapoptions-i.md) | Defines a scroll snapping mode object. |
| [ScrollToIndexOptions](arkts-arkui-scroll-comp-scrolltoindexoptions-i.md) | Provides parameters for scrolling to a specific index. |
| [UIScrollEvent](arkts-arkui-scroll-comp-uiscrollevent-i.md) | Represents the return value of the [getEvent('Scroll')](../arkts-apis/arkts-arkui-typenode-getevent-f.md#getevent-1) method in **frameNode**, which can be used to set scroll events for a **Scroll** node. |

### Types

| Name | Description |
| --- | --- |
| [OnScrollEdgeCallback](arkts-arkui-scroll-comp-onscrolledgecallback-t.md) | Represents the callback triggered when scrolling reaches an edge. |
| [OnScrollFrameBeginCallback](arkts-arkui-scroll-comp-onscrollframebegincallback-t.md) | Represents the callback triggered before each frame scrolling starts. |
| [ScrollOnDidZoomCallback](arkts-arkui-scroll-comp-scrollondidzoomcallback-t.md) | Defines the callback triggered when the scroll scaling of each frame is complete. |
| [ScrollOnScrollCallback](arkts-arkui-scroll-comp-scrollonscrollcallback-t.md) | Represents the callback triggered when the **Scroll** component scrolls. |
| [ScrollOnWillScrollCallback](arkts-arkui-scroll-comp-scrollonwillscrollcallback-t.md) | Callback triggered before scrolling. |

### Enums

| Name | Description |
| --- | --- |
| [FastScrollMode](arkts-arkui-scroll-comp-fastscrollmode-e.md) | Enumerates the fast scroll modes for scrolling to a specified index, used with the `fastScroll` field of `ScrollToIndexOptions`. |
| [ScrollAlign](arkts-arkui-scroll-comp-scrollalign-e.md) | Enumerates alignment modes. |
| [ScrollDirection](arkts-arkui-scroll-comp-scrolldirection-e.md) | Enumerates the scrolling directions. |
