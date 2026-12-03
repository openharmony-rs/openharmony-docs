# Select

The **Select** component provides a drop-down menu that allows users to select among multiple options.

> **NOTE:** 

## Child Components

Not supported

## Select

```TypeScript
Select(options: Array<SelectOption>)
```

Creates the Select component.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-SelectInterface-(options: Array<SelectOption>): SelectAttribute--><!--Device-SelectInterface-(options: Array<SelectOption>): SelectAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | Array&lt;[SelectOption](arkts-arkui-select-comp-selectoption-i.md)&gt; | Yes | Options of the drop-down menu. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [SelectAttribute](arkts-arkui-select-comp-attribute.md#selectattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [MenuItemConfiguration](arkts-arkui-select-comp-menuitemconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. Inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [MenuOutlineOptions](arkts-arkui-select-comp-menuoutlineoptions-i.md) | Defines the outline of the drop-down menu. |
| [SelectOption](arkts-arkui-select-comp-selectoption-i.md) | Provides information about the drop-down menu options. |

### Types

| Name | Description |
| --- | --- |
| [OnSelectCallback](arkts-arkui-select-comp-onselectcallback-t.md) | Callback of selecting an item from the select event. |

### Enums

| Name | Description |
| --- | --- |
| [ArrowPosition](arkts-arkui-select-comp-arrowposition-e.md) | Enumerates arrow positions. |
| [AvoidanceMode](arkts-arkui-select-comp-avoidancemode-e.md) | Enumerates the drop-down menu avoidance modes. |
| [MenuAlignType](arkts-arkui-select-comp-menualigntype-e.md) | Enumerates drop-down menu alignment modes. |
