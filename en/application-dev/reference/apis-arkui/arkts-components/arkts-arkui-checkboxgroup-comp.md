# CheckboxGroup

The **CheckboxGroup** component is used control the select-all or deselect-all state of check boxes. It is suitable for scenarios where the selection states of multiple **Checkbox** components need to be managed in batches, such as batch selection of list items and select-all in forms, simplifying user operations and improving the interaction experience.

> **NOTE:** 

## Child Components

Not supported

## CheckboxGroup

```TypeScript
CheckboxGroup(options?: CheckboxGroupOptions)
```

Creates a check box group for controlling the select-all or deselect-all state of check boxes within the group. Check boxes and check box groups with the same **group** value belong to the same group.

When this API is used with components that come with the caching mechanism, such as the [List](arkts-arkui-list-comp.md) component, those check boxes that have not been created yet need to be manually selected or unselected. For details, see [Example 4](../../../reference/apis-arkui/arkui-ts/ts-basic-components-checkboxgroup.md#example-4-implementing-the-select-all-functionality).

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CheckboxGroupInterface-(options?: CheckboxGroupOptions): CheckboxGroupAttribute--><!--Device-CheckboxGroupInterface-(options?: CheckboxGroupOptions): CheckboxGroupAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [CheckboxGroupOptions](arkts-arkui-checkboxgroup-comp-checkboxgroupoptions-i.md) | No | Check box group parameters. <br>The default values of the parameters in **CheckboxGroupOptions** apply if this parameter is not set. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CheckboxGroupAttribute](arkts-arkui-checkboxgroup-comp-attribute.md#checkboxgroupattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [CheckBoxGroupConfiguration](arkts-arkui-checkboxgroup-comp-checkboxgroupconfiguration-i.md) | You must customize this class to implement the ContentModifier interface. For details, see [contentModifier](arkts-arkui-checkboxgroup-comp-attribute.md#contentmodifier). |
| [CheckboxGroupOptions](arkts-arkui-checkboxgroup-comp-checkboxgroupoptions-i.md) | Information about the check box group. |
| [CheckboxGroupResult](arkts-arkui-checkboxgroup-comp-checkboxgroupresult-i.md) | Name and status of a check box group. |

### Types

| Name | Description |
| --- | --- |
| [OnCheckboxGroupChangeCallback](arkts-arkui-checkboxgroup-comp-oncheckboxgroupchangecallback-t.md) | Defines the callback invoked when the selection status of the checkbox group changes. |

### Enums

| Name | Description |
| --- | --- |
| [SelectStatus](arkts-arkui-checkboxgroup-comp-selectstatus-e.md) | Enumerates the selected states of check boxes in the check box group. |
