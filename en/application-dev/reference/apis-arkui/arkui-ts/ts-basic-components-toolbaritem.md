# ToolBarItem
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @hehongyang3-->
<!--Designer: @hehongyang3-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=4d06e6d604d64a9b64c2360f42cbd3fd13c9290b translatedAt=2026-12-01T09:34:14.615Z pushedAt=2026-12-04T02:08:12.237Z nl=1 -->

You can use the **ToolBarItem** component to add toolbar items to the title bar using the [toolbar](ts-universal-attributes-toolbar.md#toolbar) universal attribute.

>  **NOTE**
>
>  - This component is supported since API version 20. Updates will be marked with a superscript to indicate their earliest API version.
>
>  - The APIs of this module can be used only in the stage model.
>
>  - This component is typically used with the [toolbar](ts-universal-attributes-toolbar.md#toolbar) universal attribute.


## Child Components

This component can contain a single child component.

## APIs

### ToolBarItem

ToolBarItem(options?: ToolBarItemOptions)

Creates a toolbar item at the beginning of the corresponding column in the title bar by default. The column position is determined by the component's [toolbar](ts-universal-attributes-toolbar.md#toolbar) attribute configuration.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                             | Mandatory| Description                                                        |
| ------- | ------------------------------------------------- | ---- | ------------------------------------------------------------ |
| options | [ToolBarItemOptions](#toolbaritemoptions) | No   | Optional parameters for **ToolBarItem**. This object contains the **placement** parameter of the [ToolBarItemPlacement](#toolbaritemplacement) type.<br>Default value: **placement**: **ToolBarItemPlacement.TOP_BAR_LEADING** |

## Attributes

The [universal attributes](ts-component-general-attributes.md) are not supported.

## ToolBarItemOptions

Provides optional parameters for **ToolBarItem** configuration.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name     | Type                                                 | Read-Only| Optional| Description                                                        |
| --------- | -------------------------------------------- | --------- | ---- | ------------------------------------------------------------ |
| placement | [ToolBarItemPlacement](#toolbaritemplacement) | No | Yes | Placement position of the toolbar item.<br>Default value: **ToolBarItemPlacement.TOP_BAR_LEADING**<br>**ToolBarItemPlacement.TOP_BAR_LEADING**: places the item at the start of the top bar.<br>**ToolBarItemPlacement.TOP_BAR_TRAILING**: places the item at the end of the top bar.<br> |

## ToolBarItemPlacement

Enumerates the placement options for toolbar items in the title bar.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name            | Value  | Description                                      |
| ---------------- | ---- | ------------------------------------------ |
| TOP_BAR_LEADING  | 0    | Places the item at the start of the top bar.|
| TOP_BAR_TRAILING | 1    | Places the item at the end of the top bar.|

## Example

See [toolbar](ts-universal-attributes-toolbar.md#example).