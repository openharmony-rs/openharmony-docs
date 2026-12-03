# Checkbox

Provides the **Checkbox** component for selection among multiple options.

> **NOTE:** 
> 
> Since API version 11, the default style of the **Checkbox** component is changed from rounded square to circle.
> 
> By default, this component has a [margin](arkts-arkui-common-comp-commonmethod-c.md#margin) of { top: '14px', right: '14px', bottom: '14px', left: '14px' }.

## Child Components

Not supported

## Checkbox

```TypeScript
Checkbox(options?: CheckboxOptions)
```

Provides **Checkbox** component for selection among multiple options.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CheckboxInterface-(options?: CheckboxOptions): CheckboxAttribute--><!--Device-CheckboxInterface-(options?: CheckboxOptions): CheckboxAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [CheckboxOptions](arkts-arkui-checkbox-comp-checkboxoptions-i.md) | No | Checkbox parameters. If this parameter is not passed, the check box uses the default configuration. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CheckboxAttribute](arkts-arkui-checkbox-comp-attribute.md#checkboxattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [CheckBoxConfiguration](arkts-arkui-checkbox-comp-checkboxconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. It inherits from [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md). |
| [CheckboxOptions](arkts-arkui-checkbox-comp-checkboxoptions-i.md) | Provides information about the check box. |

### Types

| Name | Description |
| --- | --- |
| [OnCheckboxChangeCallback](arkts-arkui-checkbox-comp-oncheckboxchangecallback-t.md) | Invoked when the selected state of the check box changes. |
