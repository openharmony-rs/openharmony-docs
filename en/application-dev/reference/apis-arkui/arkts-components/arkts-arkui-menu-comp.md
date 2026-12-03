# Menu

The **Menu** component is a vertical list of items presented to the user. It supports menu items, submenus, icons, and separators, which can be used to display operation options and feature entries.

> **NOTE:** 
> 
> - This component is supported since API version 9. Newly added APIs will be marked with a superscript to indicate their
> 
> - The **Menu** component must be used together with the [bindMenu](arkts-arkui-common-comp-commonmethod-c.md#bindmenu-1) or [bindContextMenu](arkts-arkui-common-comp-commonmethod-c.md#bindcontextmenu-1)method. It does not work when used alone.

## Child Components

This component contains the [MenuItem](arkts-arkui-menuitem-comp.md) and [MenuItemGroup](arkts-arkui-menuitemgroup-comp.md) child components.

## Menu

```TypeScript
Menu()
```

Creates a fixed container for a menu. This API does not have any parameters.

> **NOTE:** 
> 
> - Rules for calculating the width of menus and menu items:
> 
> - During the layout, the width of each menu item is expected to be the same. If a child component has its width set, [constraintSize](arkts-arkui-common-comp-commonmethod-c.md#constraintsize) prevails.
> 
> - If no width is set for the **Menu** component, it applies a default two-column width to the **MenuItem** and
> **MenuItemGroup** child components. If a menu item's content area exceeds the two-column width, the **Menu**
> component automatically expands the menu item's content area.
> 
> - When an explicit width is set for the **Menu** component, its child components **MenuItem** and
> **MenuItemGroup** adopt a fixed width (equal to the **Menu** component's configured width minus the padding).
> 
> - The minimum width is 64 vp.
> 
> - Common attributes that are not supported by **Menu** include the following: attributes [Outline Styling](arkts-arkui-common-comp-commonmethod-c.md) and the [shadow](arkts-arkui-common-comp-commonmethod-c.md#shadow-1) attribute.

**Since:** 9

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-MenuInterface-(): MenuAttribute--><!--Device-MenuInterface-(): MenuAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Classes

| Name | Description |
| --- | --- |
| [MenuAttribute](arkts-arkui-menu-comp-attribute.md#menuattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Enums

| Name | Description |
| --- | --- |
| [SubMenuExpandingMode](arkts-arkui-menu-comp-submenuexpandingmode-e.md) | Enumerates the submenu expanding modes. |
