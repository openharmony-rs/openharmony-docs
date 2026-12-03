# WaterFlow

The **WaterFlow** component is a waterfall flow container that consists of cells formed by rows and columns and arranges items of different sizes from top to bottom according to the preset rules. It supports multi-column layout, group mixing layout, lazy loading, auto calculation of the number of columns, and edge fading, and is suitable for scenarios such as image galleries, product displays, and content feeds that need to display content of different sizes.

> **NOTE:** 
> 
> The **WaterFlow** component supports displaying the waterfall flow layout, but does not support the editing mode or
> child element dragging.
> 
> The component has built-in gestures for functions such as scroll-following. To add custom gesture operations, refer
> to [Gesture Blocking Enhancement](arkts-arkui-common-comp-commonmethod-c.md).
> 
> For more development instructions on **WaterFlow**, see
> [Creating a Waterfall Flow (WaterFlow)](../../../ui/arkts-layout-development-create-waterflow.md). For NDK
> development, see [Implementing a Waterfall Flow Layout](../../../ui/ndk-waterflow.md). For C APIs, see
> [ArkUI_NodeAttributeType (Scrollable Container Component Attribute)](../../../reference/apis-arkui/capi-native-node-h-nodeattributetype-scrollablecontainer.md)
> and
> [ArkUI_WaterFlowSectionOption](../../../reference/apis-arkui/capi-arkui-nativemodule-arkui-waterflowsectionoption.md).

## Child Components

Only the [FlowItem](arkts-arkui-flowitem-comp-attribute.md#flowitemattribute) child component and custom components are supported. When a custom component is used in **WaterFlow**, you are advised to use **FlowItem** as the top-level component of the custom component. You are not advised to set attributes and event methods for the custom component.

Child components can be dynamically generated using rendering control types [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md), [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), and [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md). **LazyForEach** or **Repeat** is recommended to optimize performance.

> **NOTE:** 
> 
> When the **visibility** attribute of a **WaterFlow** child component is set to **None**, the child component is not
> displayed, but the **columnsGap**, **rowsGap**, and **margin** around it still take effect.
> 
> When a large number of child components are involved, it is recommended to use methods such as lazy loading, data
> caching, component reuse, fixed width and height, and layout optimization to improve performance and reduce memory
> usage. For best practices, see
> [Optimizing Frame Loss for Waterfall Loading](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-waterflow-performance-optimization).
> 
> In vertical layout, **WaterFlow** calculates the accumulated height of the placed child components in each column
> and places a new child component in the column with the smallest accumulated height to keep the overall layout
> compact.
> 
> When the main axis size of a **FlowItem** changes after it is displayed, **WaterFlow** clears the affected layout
> information and recalculates the layout positions of the related **FlowItem** components from the changed position
> or the start position of the current window according to the current [layoutMode](arkts-arkui-waterflow-comp-waterflowlayoutmode-e.md).
> Because the waterfall flow places the **FlowItem** components that rejoin the layout into the column or row with
> the smallest current accumulated main axis size, the columns or rows and offsets of these **FlowItem** components
> may change, which appears as position jumping. To reduce position jumping, it is recommended to keep the main axis
> size of **FlowItem** stable. For asynchronous content such as images, it is recommended to preset a fixed width and
> height or a placeholder size. When using group mixing layout, you can also provide a stable main axis size through
> the [GetItemMainSizeByIndex](arkts-arkui-waterflow-comp-getitemmainsizebyindex-t.md) callback.
> 
> When [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md) or
> [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md) is used to dynamically generate
> **FlowItem** components, if the data that affects the main axis size of **FlowItem** changes, the framework should
> be notified that the data has changed: in the **LazyForEach** scenario, call the corresponding method of
> [DataChangeListener](arkts-arkui-lazyforeach-comp-datachangelistener-i.md) (such as [onDataChange](arkts-arkui-lazyforeach-comp-datachangelistener-i.md#ondatachange),
> [onDataReloaded](arkts-arkui-lazyforeach-comp-datachangelistener-i.md#ondatareloaded), or
> [onDatasetChange](arkts-arkui-lazyforeach-comp-datachangelistener-i.md#ondatasetchange)); in the **Repeat** scenario, modify the state array
> according to the data update rules of
> [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md). Otherwise, old nodes or old caches
> may be reused, causing the displayed content and layout results to be inconsistent with the data.
> 
> If multiple columns have the same height, the leftmost column is used first. In RTL mode, the rightmost column is
> used first.
> 
> Since API version 21, the maximum width and height of a single **WaterFlow** child component is 16777216 px. In API
> version 20 and earlier, the maximum width and height of a single **WaterFlow** child component is 1000000 px. A
> child component exceeding this size may cause scrolling or display exceptions.

## WaterFlow

```TypeScript
WaterFlow(options?: WaterFlowOptions)
```

Creates a **WaterFlow** component.

**Since:** 9

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-WaterFlowInterface-(options?: WaterFlowOptions): WaterFlowAttribute--><!--Device-WaterFlowInterface-(options?: WaterFlowOptions): WaterFlowAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [WaterFlowOptions](arkts-arkui-waterflow-comp-waterflowoptions-i.md) | No | Parameters of the **WaterFlow** component, used to set the scroll controller, footer component, groups, and layout mode. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [SectionOptions](arkts-arkui-waterflow-comp-sectionoptions-c.md) | Describes the configuration of the water flow item section. |
| [WaterFlowAttribute](arkts-arkui-waterflow-comp-attribute.md#waterflowattribute) | In addition to [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal attributes of scrollable components](../../../reference/apis-arkui/arkui-ts/ts-container-scrollable-common.md#attributes), the following attributes are supported: |
| [WaterFlowSections](arkts-arkui-waterflow-comp-waterflowsections-c.md) | Describes the water flow item sections. |

### Interfaces

| Name | Description |
| --- | --- |
| [UIWaterFlowEvent](arkts-arkui-waterflow-comp-uiwaterflowevent-i.md) | Represents the return value of the getEvent('WaterFlow') method in **frameNode**, which can be used to set scroll events for a **WaterFlow** node. |
| [WaterFlowOptions](arkts-arkui-waterflow-comp-waterflowoptions-i.md) | Provides parameters of the **WaterFlow** component. |

### Types

| Name | Description |
| --- | --- |
| [GetItemMainSizeByIndex](arkts-arkui-waterflow-comp-getitemmainsizebyindex-t.md) | Obtains the main axis size of a specified water flow item based on its index. |
| [OnWaterFlowScrollIndexCallback](arkts-arkui-waterflow-comp-onwaterflowscrollindexcallback-t.md) | Represents a callback for item changes in the visible area of the **WaterFlow** component. |
| [PlaceholderProvider](arkts-arkui-waterflow-comp-placeholderprovider-t.md) | Provides the placeholder description for an item of a scrollable component. |

### Enums

| Name | Description |
| --- | --- |
| [WaterFlowLayoutMode](arkts-arkui-waterflow-comp-waterflowlayoutmode-e.md) | Enumerates the layout modes of the **WaterFlow** component. |
