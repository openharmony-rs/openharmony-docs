# GridItem

The **GridItem** component provides a single item in a grid.

> **NOTE:** 
> 
> * This component can be used only as a child of [Grid](arkts-arkui-grid-comp.md).
> 
> * When this component is used with [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), its child components are created when it is created. When this component is used with [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md) or [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), or when the parent component is
> **Grid**, its child components are created when it is laid out.
> 
> * If a **Grid** component contains a large number of **GridItem** components, using [columnStart](arkts-arkui-griditem-comp-attribute.md#columnstart)/[columnEnd](arkts-arkui-griditem-comp-attribute.md#columnend) or [rowStart](arkts-arkui-griditem-comp-attribute.md#rowstart)/[rowEnd](arkts-arkui-griditem-comp-attribute.md#rowend) to set the size of
> **GridItem** components can lead to performance issues, especially when **scrollToIndex** is used to scroll to a
> specific index. This is because **Grid** will traverse all **GridItem** nodes sequentially to find the specified
> index, which can be time-consuming. To address this issue, it is recommended that you use
> [GridLayoutOptions](arkts-arkui-grid-comp-gridlayoutoptions-i.md) for layout, which significantly improves the efficiency of finding the
> position of **GridItem** components. For best practices, see
> [Optimizing Frame Loss for Grid Component Loading](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-improve_grid_performance).

## Child Components

This component can contain a single child component.

## GridItem

```TypeScript
GridItem(value?: GridItemOptions)
```

Creates a **GridItem** component.

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-GridItemInterface-(value?: GridItemOptions): GridItemAttribute--><!--Device-GridItemInterface-(value?: GridItemOptions): GridItemAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [GridItemOptions](arkts-arkui-griditem-comp-griditemoptions-i.md) | No | Optional parameters for **GridItem**. This object contains the **style** parameter of the [GridItemStyle](arkts-arkui-griditem-comp-griditemstyle-e.md) enum type. When not passed, the default style is used, that is, **GridItemStyle.NONE**.<br> |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [GridItemAttribute](arkts-arkui-griditem-comp-attribute.md#griditemattribute) | Rules for setting **rowStart**, **rowEnd**, **columnStart**, and **columnEnd**: The valid value range of **rowStart** and **rowEnd** is 0 to the total number of rows minus 1. The valid value range of **columnStart** and **columnEnd** is 0 to the total number of columns minus 1. If **rowStart**, **rowEnd**, **columnStart**, or **columnEnd** is set, **GridItem** components occupy the specified number of rows (**rowEnd** - **rowStart** + 1) or columns (**columnEnd** - **columnStart** + 1). **GridItem** components with properly configured **rowStart** or **rowEnd** or **columnStart** or **columnEnd** attributes can only be laid out according to the specified grid coordinates when the parent **Grid** has both **columnsTemplate** and **rowsTemplate** defined. In the **Grid** component with both **columnsTemplate** and **rowsTemplate** set, **GridItem** components that have **rowStart** or **rowEnd** or **columnStart** or **columnEnd** set are laid out in a row-by-row then column-by-column manner. In the **Grid** component with only **columnsTemplate** set, **GridItem** components that have **columnStart** or **columnEnd** set are laid out in the specified columns. If there are already grid items in those columns, the grid items will be laid out in another row. In the **Grid** component with only **rowsTemplate** set, **GridItem** components that have **rowStart** or **rowEnd** set are laid out on the specified rows. If there are already grid items in those rows, the grid items will be laid out in another column. In the **Grid** component with neither **columnsTemplate** nor **rowsTemplate** set, the row and column number attributes have no effect for **GridItem** components. The following table describes the rules for handling abnormal values for **GridItem** row and column numbers. |

### Interfaces

| Name | Description |
| --- | --- |
| [GridItemOptions](arkts-arkui-griditem-comp-griditemoptions-i.md) | Defines the **GridItem** style object, used to configure the style options of **GridItem**. |

### Enums

| Name | Description |
| --- | --- |
| [GridItemStyle](arkts-arkui-griditem-comp-griditemstyle-e.md) | Enumerates the **GridItem** styles, used to define the interaction state styles of **GridItem**. |
