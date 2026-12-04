# DatePicker

DatePicker是滑动选择日期的组件，支持公历和农历切换，可配置日期范围、选择模式和文本样式。用于需要用户选择日期的应用场景，提供统一的日期选择交互体验，能够提升用户体验，减少开发工作量。

> **说明：** 
> 
> - 该组件不建议开发者在动效过程中修改属性数据。
> 
> - 最大显示行数在横、竖屏模式下存在差异。竖屏时默认为5行，横屏时依赖系统配置，未配置时默认显示为3行。可通过$r('sys.float.ohos_id_picker_show_count_landscape')查看横屏时的具体配置值。

> 

## 子组件

该组件为基础组件，不建议包含子组件。

## DatePicker

```TypeScript
DatePicker(options?: DatePickerOptions)
```

根据指定日期范围创建日期选择器。使用场景包括：生日选择、会议预订、行程安排等需要用户选择日期的应用功能。

**起始版本：** 8

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-DatePickerInterface-(options?: DatePickerOptions): DatePickerAttribute--><!--Device-DatePickerInterface-(options?: DatePickerOptions): DatePickerAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [DatePickerOptions](arkts-arkui-datepicker-comp-datepickeroptions-i.md) | 否 | 配置日期选择器组件的参数。不传该参数时使用默认配置（start默认为Date('1970-01-01')，end默认为Date('2100-12-31')，selected默认为当前系统日期）。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [DatePickerAttribute](arkts-arkui-datepicker-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [DatePickerDialog](arkts-arkui-datepicker-comp-datepickerdialog-c.md) | 根据指定的日期范围创建日期滑动选择器并展示在弹窗上。该组件适用于需要用户快速选择日期的应用场景，如日程安排、活动安排、生日设置等。使用该组件可以简化开发流程，提供统一的日期选择用户体验，并支持多种自定义选项以满足不同需求。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [DatePickerDialogOptions](arkts-arkui-datepicker-comp-datepickerdialogoptions-i.md) | 日期选择器弹窗选项。 |
| [DatePickerOptions](arkts-arkui-datepicker-comp-datepickeroptions-i.md) | 日期选择器组件的参数说明。 |
| [DatePickerResult](arkts-arkui-datepicker-comp-datepickerresult-i.md) | 日期选择器返回的时间格式。 |
| [LunarSwitchStyle](arkts-arkui-datepicker-comp-lunarswitchstyle-i.md) | 定义了DatePickerDialog组件中农历切换开关的样式。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [DatePickerMode](arkts-arkui-datepicker-comp-datepickermode-e.md) | 设置日期展示模式。 |
