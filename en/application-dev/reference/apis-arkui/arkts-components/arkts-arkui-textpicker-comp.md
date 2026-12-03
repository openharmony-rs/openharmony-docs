# TextPicker

A component that allows users to select text, images, or hybrid content through scrolling. Users can create a single- column data picker, a multi-column non-linked data picker, and a multi-column linkage data picker as needed. It is applicable to needs where users select data from preset options, such as date selection, region selection, and configuration item settings. The component supports features such as cyclic scrolling, custom text styles, divider style, fade effect, selection item height adjustment, haptic feedback, and crown sensitivity setting, providing a smooth scrolling interaction experience and flexible data display.

> **NOTE:** 
> 
> - This component is supported since API version 8. New APIs added in later versions are marked with a superscript to indicate their
> 
> - It is not recommended for developers to modify attribute data during animation.
> 
> - The maximum display rows differ between landscape and portrait modes. In portrait mode, the default is 5 rows. In landscape mode, it depends on the system configuration, and the default is 3 rows when not configured. You can view the specific configuration value through the following parameter: $r('sys.float.ohos_id_picker_show_count_landscape ').
> 
> - The multi-column non-linked data picker and the multi-column linkage data picker are collectively referred to as the multi-column data picker in the following sections.

## Child Components

This is a basic component, and it is not recommended to include child components.

## TextPicker

```TypeScript
TextPicker(options?: TextPickerOptions)
```

Creates a text picker based on the specified data list.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TextPickerInterface-(options?: TextPickerOptions): TextPickerAttribute--><!--Device-TextPickerInterface-(options?: TextPickerOptions): TextPickerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [TextPickerOptions](arkts-arkui-textpicker-comp-textpickeroptions-i.md) | No | Parameters for configuring the text picker. Pass this parameter when you need to customize the data source, selected item, column width, and other configurations of the picker. If this parameter is not set, the component cannot be displayed. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TextPickerAttribute](arkts-arkui-textpicker-comp-attribute.md#textpickerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [TextPickerDialog](arkts-arkui-textpicker-comp-textpickerdialog-c.md) | Creates a text picker based on the specified selection range and displays it in a dialog box. This component is applicable to scenarios where users need to select text from preset options, such as setting pages, entering data in AbilityForm, and filtering data. |

### Interfaces

| Name | Description |
| --- | --- |
| [DividerOptions](arkts-arkui-textpicker-comp-divideroptions-i.md) | Define the divider configuration options. |
| [PickerBackgroundStyle](arkts-arkui-textpicker-comp-pickerbackgroundstyle-i.md) | Defines the background style configuration for selected picker items. |
| [TextCascadePickerRangeContent](arkts-arkui-textpicker-comp-textcascadepickerrangecontent-i.md) | Defines the content for multi-column picker options. |
| [TextPickerDialogOptions](arkts-arkui-textpicker-comp-textpickerdialogoptions-i.md) | Inherits from [TextPickerOptions](arkts-arkui-textpicker-comp-textpickeroptions-i.md). |
| [TextPickerDialogOptionsExt](arkts-arkui-textpicker-comp-textpickerdialogoptionsext-i.md) | Inherits from [TextPickerOptions](arkts-arkui-textpicker-comp-textpickeroptions-i.md). |
| [TextPickerOptions](arkts-arkui-textpicker-comp-textpickeroptions-i.md) | Defines the configuration options of the text picker. |
| [TextPickerRangeContent](arkts-arkui-textpicker-comp-textpickerrangecontent-i.md) | Defines the content for single-column picker options. |
| [TextPickerResult](arkts-arkui-textpicker-comp-textpickerresult-i.md) | Represents the selection result of a **TextPicker** component. |
| [TextPickerTextStyle](arkts-arkui-textpicker-comp-textpickertextstyle-i.md) | Defines the text style options for the text picker. Inherits from [PickerTextStyle](arkts-arkui-common-comp-pickertextstyle-i.md). |

### Types

| Name | Description |
| --- | --- |
| [OnTextPickerChangeCallback](arkts-arkui-textpicker-comp-ontextpickerchangecallback-t.md) | Defines the **onChange** event callback signature. |
| [TextPickerEnterSelectedAreaCallback](arkts-arkui-textpicker-comp-textpickerenterselectedareacallback-t.md) | Defines the **onEnterSelectedArea** event callback signature. |
| [TextPickerScrollStopCallback](arkts-arkui-textpicker-comp-textpickerscrollstopcallback-t.md) | Defines the **onScrollStop** event callback signature. |
