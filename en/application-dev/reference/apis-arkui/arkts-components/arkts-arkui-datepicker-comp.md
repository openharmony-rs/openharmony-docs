# DatePicker

**DatePicker** is a component for selecting a date through scrolling interaction. It supports switching between the Gregorian and lunar calendars, and allows you to configure the date range, selection mode, and text style. It is used in application scenarios where users need to select a date, providing a unified date selection interaction experience, improving user experience, and reducing development workload.

> **NOTE:** 
> 
> - Avoid changing component attributes during animation processes.
> 
> - The maximum number of rows that can be displayed varies by screen orientation: In portrait mode, the default number of rows is 5. In landscape mode, the number of rows depends on the system configuration. If no system configuration is set, the default is 3 rows. To check the specific system configuration value for landscape mode,use **$r('sys.float.ohos_id_picker_show_count_landscape')**.

## Child Components

This is a basic component and is not recommended to contain child components.

## DatePicker

```TypeScript
DatePicker(options?: DatePickerOptions)
```

Creates a date picker based on the specified date range. Use cases include application features that require users to select a date, such as birthday selection, meeting booking, and itinerary arrangement.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-DatePickerInterface-(options?: DatePickerOptions): DatePickerAttribute--><!--Device-DatePickerInterface-(options?: DatePickerOptions): DatePickerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [DatePickerOptions](arkts-arkui-datepicker-comp-datepickeroptions-i.md) | No | Parameters for configuring the date picker component. If this parameter is not passed, the default configuration is used (**start** defaults to **Date('1970-01-01')**, **end** defaults to **Date('2100-12-31')**, and **selected** defaults to the current system date). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [DatePickerAttribute](arkts-arkui-datepicker-comp-attribute.md#datepickerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [DatePickerDialog](arkts-arkui-datepicker-comp-datepickerdialog-c.md) | Creates a date picker based on the specified date range and displays it in a dialog box. This component is suitable for scenarios where users need to quickly select a date, such as schedule arrangement, activity arrangement, and birthday setting. Using this component simplifies the development process, provides a unified date selection user experience, and supports multiple customization options to meet different requirements. |

### Interfaces

| Name | Description |
| --- | --- |
| [DatePickerDialogOptions](arkts-arkui-datepicker-comp-datepickerdialogoptions-i.md) | Defines the configuration options of the date picker dialog box. |
| [DatePickerOptions](arkts-arkui-datepicker-comp-datepickeroptions-i.md) | Describes the parameters of the date picker. |
| [DatePickerResult](arkts-arkui-datepicker-comp-datepickerresult-i.md) | Defines the time format returned by the date picker. |
| [LunarSwitchStyle](arkts-arkui-datepicker-comp-lunarswitchstyle-i.md) | Defines the style of the lunar calendar switch in the **DatePickerDialog** component. |

### Enums

| Name | Description |
| --- | --- |
| [DatePickerMode](arkts-arkui-datepicker-comp-datepickermode-e.md) | Enumerates date display modes. |
