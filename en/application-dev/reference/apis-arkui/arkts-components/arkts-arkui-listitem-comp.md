# ListItem

**ListItem** is used to display a specific list item in a list. It supports capabilities such as swipe-out menus, selected states, mouse frame selection, and card styles. It must be used with the **List** component. It is applicable to scenarios where content needs to be displayed in a list and interactive operations (such as swipe-to- delete and selection marking) need to be performed on individual list items.

> **NOTE:** 
> 
> - The parent of this component can only be [List](arkts-arkui-list-comp.md) or [ListItemGroup](arkts-arkui-listitemgroup-comp.md).
> 
> - When this component is used with [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), its child components are created when it is created. When this component is used with [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md) or [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), or when the parent component is
> **List** or **ListItemGroup**, its child components are created when it is laid out.

## Child Components

This component can contain a single child component.

## ListItem

```TypeScript
ListItem(value?: ListItemOptions)
```

Creates a **ListItem** component.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 10.

<!--Device-ListItemInterface-(value?: ListItemOptions): ListItemAttribute--><!--Device-ListItemInterface-(value?: ListItemOptions): ListItemAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [ListItemOptions](arkts-arkui-listitem-comp-listitemoptions-i.md) | No | Provides optional parameters for the **ListItem**. This object contains the **style** parameter of the [ListItemStyle](arkts-arkui-listitem-comp-listitemstyle-e.md) enum type. Pass this parameter when the card style (**ListItemStyle.CARD**) needs to be set. If it is not passed, the default configuration (no style) is used.<br>Default value: **{ style: ListItemStyle.NONE }** |

## ListItem

```TypeScript
ListItem(value?: string)
```

Creates a **ListItem** component.

**Since:** 7

**Deprecated since:** 10

**Substitutes:** listItem/ListItemInterface

**Model restriction:** This API can be used in both the stage model and FA model.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-ListItemInterface-(value?: string): ListItemAttribute--><!--Device-ListItemInterface-(value?: string): ListItemAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | string | No | This parameter is deprecated and does not take effect in the current version. You are advised to use [ListItem<sup>10+</sup>](#listitem) instead. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ListItemAttribute](arkts-arkui-listitem-comp-attribute.md#listitemattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [ListItemSwipeActionManager](arkts-arkui-listitem-comp-listitemswipeactionmanager-c.md) | Implements the swipe action menu manager for list items. |

### Interfaces

| Name | Description |
| --- | --- |
| [ListItemOptions](arkts-arkui-listitem-comp-listitemoptions-i.md) | Defines **ListItem** component configuration options. |
| [SwipeActionItem](arkts-arkui-listitem-comp-swipeactionitem-i.md) | Used to configure the **start** or **end** swipe-out item in [SwipeActionOptions](arkts-arkui-listitem-comp-swipeactionoptions-i.md), including the action item displayed when swiping out, the distance threshold of the long-distance action area, and the callbacks for entering and exiting the long-distance action area, triggering the action when the finger is lifted, and state changes. |
| [SwipeActionOptions](arkts-arkui-listitem-comp-swipeactionoptions-i.md) | In the **@builder** functions corresponding to **start** and **end**, the top-level component must be a single component. If the top level is a rendering control statement such as **if**\/**else** or **ForEach**, ensure that it can generate only a single component. Otherwise, undefined behavior may occur. |

### Enums

| Name | Description |
| --- | --- |
| [ListItemStyle](arkts-arkui-listitem-comp-listitemstyle-e.md) | Enumerates the card styles of the **ListItem** component. |
| [ListItemSwipeActionDirection](arkts-arkui-listitem-comp-listitemswipeactiondirection-e.md) | Enumerates the swipe action menu display directions for **ListItem** components. |
| [SwipeActionState](arkts-arkui-listitem-comp-swipeactionstate-e.md) | Enumerates swipe states of list items. |
| [SwipeEdgeEffect](arkts-arkui-listitem-comp-swipeedgeeffect-e.md) | Enumerates the edge effects. |
| [EditMode](arkts-arkui-listitem-comp-editmode-e.md) | Enumerates the edit modes of list items. |
| [Sticky](arkts-arkui-listitem-comp-sticky-e.md) | Enumerates the sticky effects for list items. |
