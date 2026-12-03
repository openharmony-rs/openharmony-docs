# TimePicker

**TimePicker** is a component for selecting a time by sliding. It supports 12/24-hour formats, multiple time formats (hour/minute/second), loop scrolling, style customization, and time range restrictions. It is suitable for scenarios where users need to select a time, such as schedule arrangement, time reservation, and task management. It improves user experience, reduces input errors, and can be quickly integrated into applications.

> **NOTE:** 
> 
> - This component is supported since API version 8. New APIs added in later versions are marked with a superscript to indicate their
> 
> - It is not recommended to modify attribute data of this component during animation.
> 
> - The maximum number of displayed rows differs between landscape and portrait modes. In portrait mode, the default is 5 rows. In landscape mode, it depends on the system configuration, and the default is 3 rows when not configured. You can use the following parameter to view the specific configuration value: $r('sys.float.ohos_id_picker_show_count_landscape').

## Child Components

This is a basic component, and it is not recommended to include child components.

## TimePicker

```TypeScript
TimePicker(options?: TimePickerOptions)
```

Creates a sliding picker, which uses a 24-hour time range by default. It is suitable for scenarios where a time needs to be selected, such as schedule arrangement, alarm setting, and time recording.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TimePickerInterface-(options?: TimePickerOptions): TimePickerAttribute--><!--Device-TimePickerInterface-(options?: TimePickerOptions): TimePickerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [TimePickerOptions](arkts-arkui-timepicker-comp-timepickeroptions-i.md) | No | Parameters for configuring the TimePicker component. Pass this parameter when you need to customize the initial selected time, time format, time range, and other configurations. If this parameter is not passed, the default configuration is used (the initial selected time is the current system time, the time format is hour and minute by default, and the time range is 00:00-23:59 by default, with the default end time being 23:59:59). |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TimePickerAttribute](arkts-arkui-timepicker-comp-attribute.md#timepickerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |
| [TimePickerDialog](arkts-arkui-timepicker-comp-timepickerdialog-c.md) | * A time picker dialog box is a dialog box that allows users to select a time from the 24-hour range through scrolling. This component is applicable to scenarios where users need to select a time, such as setting an alarm clock, scheduling, or booking a time. This component provides intuitive time selection interaction, supports switching between the 12-hour format and 24-hour format, and allows you to customize the style and layout, helping your app quickly implement the time selection function and improving user experience. |

### Interfaces

| Name | Description |
| --- | --- |
| [TimePickerDialogOptions](arkts-arkui-timepicker-comp-timepickerdialogoptions-i.md) | Defines the configuration options of the time picker dialog box. |
| [TimePickerOptions](arkts-arkui-timepicker-comp-timepickeroptions-i.md) | Describes the parameters of the time picker. |
| [TimePickerResult](arkts-arkui-timepicker-comp-timepickerresult-i.md) | Returns the selected time result, where hour ranges from 0 to 23, regardless of the display format. |

### Types

| Name | Description |
| --- | --- |
| [DateTimeOptions](arkts-arkui-timepicker-comp-datetimeoptions-t.md) | Defines the options for a **DateTimeOptions** object. |
| [OnTimePickerChangeCallback](arkts-arkui-timepicker-comp-ontimepickerchangecallback-t.md) | Triggered when a time is selected. |

### Enums

| Name | Description |
| --- | --- |
| [TimePickerFormat](arkts-arkui-timepicker-comp-timepickerformat-e.md) | Enumerates time display formats of the time picker. |
