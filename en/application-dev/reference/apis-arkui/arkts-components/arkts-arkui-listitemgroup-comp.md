# ListItemGroup

This component is used to display list item groups. It supports custom group header and footer areas, card style, dividers, lazy loading, and preloading. It is suitable for scenarios where list items need to be logically grouped for display. By default, it spans the entire width of the [List](arkts-arkui-list-comp.md) component and must be used with the **List** component.

Lazy loading of **ListItemGroup** loads the child components in the visible area as required. Compared with full loading, lazy loading can improve the app startup speed and reduce the memory usage. When **ListItemGroup** is used together with [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), and [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md), the lazy loading capabilities differ as follows:

- When **ListItemGroup** is used together with **ForEach**, all child nodes are created at a time. The nodes within  
the screen range are laid out and rendered when needed. When a user swipes, the nodes that are out of the screen range are not removed from the tree, and the nodes that enter the screen range are laid out and rendered.  
- When **ListItemGroup** is used together with **LazyForEach**, all nodes within the screen range are created, laid  
out, and rendered at a time. When a user swipes, the nodes that are out of the screen range are removed from the tree, and the nodes that enter the screen range are created, laid out, and rendered.  
- When the **ListItemGroup** component is used together with **Repeat** with [virtualScroll](arkts-arkui-repeat-comp-attribute.md#virtualscroll), the lazy loading behavior is the same as that of **LazyForEach**. When the **ListItemGroup** component is used together with **Repeat** without **virtualScroll**, the lazy loading behavior is the same as that of **ForEach**.

Preloading in **ListItemGroup** refers to loading not only the child components within the display area but also some child components outside the display area in advance during idle time slots. Preloading can reduce frame drops during scrolling and improve smoothness. Preloading takes effect only when combined with lazy loading. When the **ListItemGroup** component is used together with [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), and [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md), the preloading capabilities differ:

- When the **ListItemGroup** component is used together with **ForEach** and [cachedCount](arkts-arkui-list-comp-attribute.md#cachedcount) is set, in addition to laying out child components within the display area, child components outside the display area within the range specified by the **cachedCount** attribute of the **List** component are pre-laid out during idle time slots.  
- When the **ListItemGroup** component is used together with **LazyForEach** and [cachedCount](arkts-arkui-list-comp-attribute.md#cachedcount) is set, in addition to creating and laying out child components within the display area, child components outside the display area within the range specified by the **cachedCount** attribute of the **List** component are pre-created and pre-laid out during idle time slots.  
- When the **ListItemGroup** component is used together with **Repeat** with [virtualScroll](arkts-arkui-repeat-comp-attribute.md#virtualscroll), the preloading behavior is the same as that of **LazyForEach**. When the **ListItemGroup** component is used together with **Repeat** without **virtualScroll**, the preloading behavior is the same as that of **ForEach**.

> **NOTE:** 
> 
> - The parent component of this component can only be [List](arkts-arkui-list-comp.md).
> 
> - The **ListItemGroup** component does not support the [universal attribute aspectRatio](arkts-arkui-common-comp-commonmethod-c.md#aspectratio).
> 
> - When the [listDirection](arkts-arkui-list-comp-attribute.md#listdirection) attribute of the parent **List** component is
> **Axis.Vertical**, setting the [universal attribute height](arkts-arkui-common-comp-commonmethod-c.md#height-1) does not take
> effect. The height of the **ListItemGroup** is the sum of the header height, footer height, and the total height of
> all **ListItem** components after layout.
> 
> - When the **listDirection** attribute of the parent **List** component is **Axis.Horizontal**, setting the [universal attribute width](arkts-arkui-common-comp-commonmethod-c.md#width-1) does not take effect. The width of the
> **ListItemGroup** is the sum of the header width, footer width, and the total width of all **ListItem** components
> after layout.
> 
> - Setting the layout direction through the **direction** attribute of the **ListItemGroup** does not take effect.The layout direction of the **ListItemGroup** component follows that of the parent **List** component.

## Child Components

Contains the [ListItem](arkts-arkui-listitem-comp.md) child component. Child components can be dynamically generated using rendering control types [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md), [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), and [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md). **LazyForEach** or **Repeat** is recommended to optimize performance.

## ListItemGroup

```TypeScript
ListItemGroup(options?: ListItemGroupOptions)
```

Creates a **ListItemGroup** component. The parent component of this component can only be **List**.

**Since:** 9

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-ListItemGroupInterface-(options?: ListItemGroupOptions): ListItemGroupAttribute--><!--Device-ListItemGroupInterface-(options?: ListItemGroupOptions): ListItemGroupAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [ListItemGroupOptions](arkts-arkui-listitemgroup-comp-listitemgroupoptions-i.md) | No | Parameters of the **ListItemGroup** component, used to configure the header, footer, spacing, and style. If not passed, the default configuration is used (no header or footer, spacing of 0, and no card style). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ListItemGroupAttribute](arkts-arkui-listitemgroup-comp-attribute.md#listitemgroupattribute) | In addition to the universal attributes, the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [ListItemGroupOptions](arkts-arkui-listitemgroup-comp-listitemgroupoptions-i.md) | Describes the **ListItemGroup** component parameter. |

### Enums

| Name | Description |
| --- | --- |
| [ListItemGroupHeaderFooterStyle](arkts-arkui-listitemgroup-comp-listitemgroupheaderfooterstyle-e.md) | Enumerates the header and footer styles of **ListItemGroup**. |
| [ListItemGroupStyle](arkts-arkui-listitemgroup-comp-listitemgroupstyle-e.md) | Enumerates the card styles of the **ListItemGroup** component. |
