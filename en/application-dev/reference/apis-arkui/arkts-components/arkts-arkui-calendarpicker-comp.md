# CalendarPicker

The **CalendarPicker** component provides a drop-down calendar window for users to quickly select a date. It is applicable to scenarios where users need to select a specific date, such as reservation, schedule arrangements, and date filtering, and provides an intuitive calendar view to improve user experience in date input.

> **NOTE:** 
> 
> - This component is supported since API version 10. Newly added APIs will be marked with a superscript to indicate their
> 
> - This component supports [WithTheme](arkts-arkui-withtheme-comp.md) since API version 26.0.0.

## Child Components

Not supported

## CalendarPicker

```TypeScript
CalendarPicker(options?: CalendarOptions)
```

Creates a calendar picker.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-CalendarPickerInterface-(options?: CalendarOptions): CalendarPickerAttribute--><!--Device-CalendarPickerInterface-(options?: CalendarOptions): CalendarPickerAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [CalendarOptions](arkts-arkui-calendarpicker-comp-calendaroptions-i.md) | No | Parameters of the calendar picker. If this parameter is not set, the default configuration is used. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CalendarPickerAttribute](arkts-arkui-calendarpicker-comp-attribute.md#calendarpickerattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [CalendarPickerDialog](arkts-arkui-calendarpicker-comp-calendarpickerdialog-c.md) | Tapping a date opens a calendar picker dialog, where you can select a date. It is suitable for scenarios requiring date selection within an app, such as schedule management, booking systems, and form filling. |

### Interfaces

| Name | Description |
| --- | --- |
| [CalendarDialogOptions](arkts-arkui-calendarpicker-comp-calendardialogoptions-i.md) | Defines the configuration options of the calendar picker dialog box. |
| [CalendarOptions](arkts-arkui-calendarpicker-comp-calendaroptions-i.md) | Describes the parameters of the calendar picker. |

### Enums

| Name | Description |
| --- | --- |
| [CalendarAlign](arkts-arkui-calendarpicker-comp-calendaralign-e.md) | Enumerates alignment types. |
| [CalendarFirstDayOfWeek](arkts-arkui-calendarpicker-comp-calendarfirstdayofweek-e.md) | Enumerates the first day of the week for the calendar picker. |
