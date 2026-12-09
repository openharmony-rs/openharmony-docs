# MenuItemGroup
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @H-xinwei-->
<!--Designer: @zhanghaibo0-->
<!--Tester: @lxl007-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=d0611b26974cd3320fc5c6f33fb63f1a56638307 translatedAt=2026-11-28T07:45:01.135Z pushedAt=2026-11-30T08:35:28.307Z nl=1 -->

The **MenuItemGroup** component represents a group of menu items. It supports setting the header and footer information of a group, and is used to organize and manage the classification structure of menu items. It is applicable to scenarios where multiple menu items need to be organized by category in a menu. By grouping, it clearly presents the hierarchical structure of the menu, improving the readability of the menu and the user experience.

> **NOTE**
>
> - This component is supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This component supports [WithTheme](./ts-container-with-theme.md) since API version 26.0.0.

## Child Components

This component contains the [MenuItem](ts-basic-components-menuitem.md) child component.

## APIs

MenuItemGroup(value?: MenuItemGroupOptions)

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                                 | Mandatory| Description                                       |
| ------ | ----------------------------------------------------- | ---- | ------------------------------------------- |
| value  | [MenuItemGroupOptions](#menuitemgroupoptions) | No   | Header and footer of the menu item group.<br/> If this parameter is not set, the header and footer information is not displayed. |

## MenuItemGroupOptions

Describes the header and footer information of the menu item group.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name  | Type                                                        | Read-Only| Optional| Description                         |
| ------ | ------------------------------------------------------------ | ---- | ---- | ----------------------------- |
| header | [ResourceStr](ts-types.md#resourcestr)&nbsp;\|&nbsp;[CustomBuilder](ts-types.md#custombuilder8) | No | Yes | Header information of the menu item group, which is displayed at the top of all menu items in the group. <br/> If not set, no header is displayed. |
| footer | [ResourceStr](ts-types.md#resourcestr)&nbsp;\|&nbsp;[CustomBuilder](ts-types.md#custombuilder8) | No | Yes | Footer information of the menu item group, which is displayed at the bottom of all menu items in the group. <br/> If not set, no footer is displayed. |

## Sample

For details, see [Example in Menu](ts-basic-components-menu.md#example).
