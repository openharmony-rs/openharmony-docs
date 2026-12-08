# picker.h

## 概述

为NativeNode API提供Picker节点类型定义，支持日期选择器、文本选择器等多种类型的选择器组件， 适用于需要在原生层实现滚动选择功能的场景， 提供了丰富的样式配置和数据联动能力，帮助开发者灵活构建各类选择交互。

**引用文件：** <arkui/node_attributes/picker.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ARKUI_TextPickerRangeContent](capi-arkui-nativemodule-arkui-textpickerrangecontent.md) | ARKUI_TextPickerRangeContent | 定义单列滑动数据选择器支持的图片资源结构体。该结构体用于在TextPicker组件中同时显示图片和文本内容，适用于需要在单列滑动选择器中展示图标和文本组合的场景。支持自定义图标路径和文本内容， 每项可设置独立的图标和文本或仅设置其中之一，帮助开发者实现灵活的图文选择器配置。 |
| [ARKUI_TextPickerCascadeRangeContent](capi-arkui-nativemodule-arkui-textpickercascaderangecontent.md) | ARKUI_TextPickerCascadeRangeContent | 定义多列联动滑动数据选择器的结构体，用于描述多列联动选择器的层级数据结构。该结构体通过children成员形成树状结构，支持多级联动选择，适用于需要展示省市区、年月日等分级数据的场景，可简化多级联动选择器的开发。 |
| [ArkUI_PickerIndicatorBackground](capi-arkui-nativemodule-arkui-pickerindicatorbackground.md) | ArkUI_PickerIndicatorBackground | 选择器指示器背景的样式参数。用于设置选择器指示器背景样式的参数结构体；指示器背景样式以背景色和圆角高亮显示选择器的选中项，包括选中项背景颜色和圆角半径。<br>使用场景： |
| [ArkUI_PickerIndicatorDivider](capi-arkui-nativemodule-arkui-pickerindicatordivider.md) | ArkUI_PickerIndicatorDivider | 用于定义分割线样式指示器的样式参数，支持自定义分割线的线宽、颜色以及与容器侧边的距离，适用于需要美化Picker控件分割线外观的场景。开发者可通过配置该结构体实现个性化分割线效果，提升UI界面的美观度和用户体验。 |
| [ArkUI_PickerIndicatorStyle](capi-arkui-nativemodule-arkui-pickerindicatorstyle.md) | ArkUI_PickerIndicatorStyle | 选中项指示器的样式。包含指示器的颜色、大小等属性配置，用于增强Picker组件的选中项视觉效果，提升用户交互体验。 |
| [ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md) | ArkUI_TextPickerRangeContentArray | 定义文本选择器的选项内容数组。该结构体用于配置文本选择器的选项列表，通过索引设置每个选项的图标和文本内容，适用于日期选择、时间选择、列表选择等需要展示多个选项供用户滚动选择的场景。 |
| [ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md) | ArkUI_TextCascadePickerRangeContentArray | 定义多列联动文本选择器的选项内容数组。该结构体用于配置多列联动选择器的层级数据，通过索引设置各列选项的文本及子级数据，适用于省市区联动、产品分类选择等需要多列数据联动的场景。 |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md) | ArkUI_PickerComponentTextStyle | 定义选择器组件的文本样式。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_DatePickerMode](#arkui_datepickermode) | ArkUI_DatePickerMode | 定义日期选择器列显示模式的枚举值。 |
| [ArkUI_TextPickerRangeType](#arkui_textpickerrangetype) | ArkUI_TextPickerRangeType | 定义滑动选择文本选择器输入类型。 |
| [ArkUI_CalendarAlignment](#arkui_calendaralignment) | ArkUI_CalendarAlignment | 日历选择器与入口组件对齐方式。 |
| [ArkUI_PickerIndicatorType](#arkui_pickerindicatortype) | ArkUI_PickerIndicatorType | 选择器的选中指示器类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_TextPickerRangeContentArray\* OH_ArkUI_TextPickerRangeContentArray_Create(int32_t length)](#oh_arkui_textpickerrangecontentarray_create) | 创建[ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md)数组的对象，用于构建单列滑动数据选择器的数据列表，常见于日期选择、时间选择、列表选择等场景。 创建后必须在使用完毕后调用OH_ArkUI_TextPickerRangeContentArray_Destroy释放资源，否则会导致内存泄漏。 |
| [void OH_ArkUI_TextPickerRangeContentArray_SetIconAtIndex(ArkUI_TextPickerRangeContentArray\* handle, char\* icon, int32_t index)](#oh_arkui_textpickerrangecontentarray_seticonatindex) | 设置ArkUI_TextPickerRangeContentArray数组指定位置的icon数据，用于在单列文本选择器中设置带图标的选项，常见于图文混排列表、带图标提示的选项列表等场景。 |
| [void OH_ArkUI_TextPickerRangeContentArray_SetTextAtIndex(ArkUI_TextPickerRangeContentArray\* handle, char\* text, int32_t index)](#oh_arkui_textpickerrangecontentarray_settextatindex) | 设置ArkUI_TextPickerRangeContentArray数组指定位置的text数据，用于在数据选择器中设置文本内容，是构建选择器选项的必备步骤。常见于日期选择器设置日期文本、城市选择器设置城市名称、 产品分类选择器设置分类名称等场景。 |
| [void OH_ArkUI_TextPickerRangeContentArray_Destroy(ArkUI_TextPickerRangeContentArray\* handle)](#oh_arkui_textpickerrangecontentarray_destroy) | 销毁ArkUI_TextPickerRangeContentArray数组对象。此方法必须与OH_ArkUI_TextPickerRangeContentArray_Create配对使用，用于释放创建的数组对象资源。 |
| [ArkUI_TextCascadePickerRangeContentArray\* OH_ArkUI_TextCascadePickerRangeContentArray_Create(int32_t length)](#oh_arkui_textcascadepickerrangecontentarray_create) | 创建[ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)数组对象，用于构建多列联动数据选择器，常见于年月日联动选择、省市区三级联动选择等场景。 创建后必须在使用完毕后调用OH_ArkUI_TextCascadePickerRangeContentArray_Destroy释放资源，否则会导致内存泄漏。 |
| [void OH_ArkUI_TextCascadePickerRangeContentArray_SetTextAtIndex(ArkUI_TextCascadePickerRangeContentArray\* handle, char\* text, int32_t index)](#oh_arkui_textcascadepickerrangecontentarray_settextatindex) | 设置ArkUI_TextCascadePickerRangeContentArray数组指定位置的text数据，用于设置多列联动选择器的文本内容。常见于省市区三级联动选择器设置省份名称、年月日联动选择器设置年份、 品牌车型联动选择器设置品牌名称等场景。 |
| [void OH_ArkUI_TextCascadePickerRangeContentArray_SetChildAtIndex(ArkUI_TextCascadePickerRangeContentArray\* handle, ArkUI_TextCascadePickerRangeContentArray\* child, int32_t index)](#oh_arkui_textcascadepickerrangecontentarray_setchildatindex) | 设置ArkUI_TextCascadePickerRangeContentArray数组指定位置的child数据，用于设置多列联动选择器的子级数据，实现联动效果。常见于省市区三级联动选择器设置省份对应的市级数据、 年月日联动选择器设置月份对应的日期数据、品牌车型联动选择器设置品牌对应的车型列表等场景。 |
| [void OH_ArkUI_TextCascadePickerRangeContentArray_Destroy(ArkUI_TextCascadePickerRangeContentArray\* handle)](#oh_arkui_textcascadepickerrangecontentarray_destroy) | 销毁ArkUI_TextCascadePickerRangeContentArray数组对象。此方法必须与OH_ArkUI_TextCascadePickerRangeContentArray_Create配对使用， 用于释放创建的数组对象资源。 |
| [ArkUI_PickerIndicatorStyle\* OH_ArkUI_PickerIndicatorStyle_Create(ArkUI_PickerIndicatorType type)](#oh_arkui_pickerindicatorstyle_create) | 创建选中项指示器的样式实例，用于高亮显示用户当前选中的选项，提升用户交互体验。创建后必须在使用完毕后调用OH_ArkUI_PickerIndicatorStyle_Dispose释放资源，否则会导致内存泄漏。 |
| [void OH_ArkUI_PickerIndicatorStyle_Dispose(ArkUI_PickerIndicatorStyle\* style)](#oh_arkui_pickerindicatorstyle_dispose) | 销毁选中项指示器的样式实例。此方法必须与OH_ArkUI_PickerIndicatorStyle_Create配对使用，用于释放创建的样式实例资源。 |
| [ArkUI_PickerComponentTextStyle\* OH_ArkUI_PickerComponentTextStyle_Create(void)](#oh_arkui_pickercomponenttextstyle_create) | 创建选择器组件的文本样式实例。使用完毕后，请调用[OH_ArkUI_PickerComponentTextStyle_Dispose](capi-picker-h.md#oh_arkui_pickercomponenttextstyle_dispose)销毁实例。 |
| [void OH_ArkUI_PickerComponentTextStyle_Dispose(ArkUI_PickerComponentTextStyle\* style)](#oh_arkui_pickercomponenttextstyle_dispose) | 销毁选择器组件的文本样式实例。与[OH_ArkUI_PickerComponentTextStyle_Create](capi-picker-h.md#oh_arkui_pickercomponenttextstyle_create)成对使用，否则会导致内存泄漏。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetColor(ArkUI_PickerComponentTextStyle\* style, uint32_t color)](#oh_arkui_pickercomponenttextstyle_setcolor) | 设置选择器组件文本样式的字体颜色。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontSize(ArkUI_PickerComponentTextStyle\* style, float fontSize)](#oh_arkui_pickercomponenttextstyle_setfontsize) | 设置选择器组件文本样式的字号。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontWeight(ArkUI_PickerComponentTextStyle\* style, ArkUI_FontWeight fontWeight)](#oh_arkui_pickercomponenttextstyle_setfontweight) | 设置选择器组件文本样式的字体粗细。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMinFontSize(ArkUI_PickerComponentTextStyle\* style, float minFontSize)](#oh_arkui_pickercomponenttextstyle_setminfontsize) | 设置选择器组件文本样式的最小字号。与**maxFontSize**配合使用以启用字号缩放。当**minFontSize**与 **maxFontSize**同时设置时，**fontSize**不生效。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMaxFontSize(ArkUI_PickerComponentTextStyle\* style, float maxFontSize)](#oh_arkui_pickercomponenttextstyle_setmaxfontsize) | 设置选择器组件文本样式的最大字号。与**minFontSize**配合使用以启用字号缩放。当**minFontSize**与 **maxFontSize**同时设置时，**fontSize**不生效。 |
| [ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetOverflow(ArkUI_PickerComponentTextStyle\* style, ArkUI_TextOverflow overflow)](#oh_arkui_pickercomponenttextstyle_setoverflow) | 设置选择器组件文本样式的文本溢出处理方式。设置为<b>ARKUI_TEXT_OVERFLOW_MARQUEE</b>时不生效。 |

## 枚举类型说明

### ArkUI_DatePickerMode

```c
enum ArkUI_DatePickerMode
```

**描述：**

定义日期选择器列显示模式的枚举值。

<!--Device-enum ArkUI_DatePickerMode--><!--Device-enum ArkUI_DatePickerMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_DATEPICKER_MODE_DATE = 0 | 默认值。日期列显示年、月、日三列，适用于需要完整日期信息的场景，如出生日期选择、预约日期选择等。<br>**起始版本：** 18<br><!--Device-ARKUI_DATEPICKER_MODE_DATE = 0--><!--Device-ARKUI_DATEPICKER_MODE_DATE = 0-End--> |
| ARKUI_DATEPICKER_YEAR_AND_MONTH = 1 | 日期列显示年、月二列，适用于只需年月信息的场景，如信用卡有效期选择、合同期限选择等。<br>**起始版本：** 18<br><!--Device-ARKUI_DATEPICKER_YEAR_AND_MONTH = 1--><!--Device-ARKUI_DATEPICKER_YEAR_AND_MONTH = 1-End--> |
| ARKUI_DATEPICKER_MONTH_AND_DAY = 2 | 日期列显示月、日二列，适用于只需月日信息的场景，如生日选择（不关注年份）、纪念日选择等。<br>**起始版本：** 18<br><!--Device-ARKUI_DATEPICKER_MONTH_AND_DAY = 2--><!--Device-ARKUI_DATEPICKER_MONTH_AND_DAY = 2-End--> |

### ArkUI_TextPickerRangeType

```c
enum ArkUI_TextPickerRangeType
```

**描述：**

定义滑动选择文本选择器输入类型。

<!--Device-enum ArkUI_TextPickerRangeType--><!--Device-enum ArkUI_TextPickerRangeType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_TEXTPICKER_RANGETYPE_SINGLE = 0 | 单列数据选择器，适用于单列数据选择场景，如性别选择、学历选择等。<br>**起始版本：** 12<br><!--Device-ARKUI_TEXTPICKER_RANGETYPE_SINGLE = 0--><!--Device-ARKUI_TEXTPICKER_RANGETYPE_SINGLE = 0-End--> |
| ARKUI_TEXTPICKER_RANGETYPE_MULTI = 1 | 多列数据选择器，适用于多列独立数据选择场景，如时间选择（时、分、秒）、日期选择（年、月、日）等。<br>**起始版本：** 12<br><!--Device-ARKUI_TEXTPICKER_RANGETYPE_MULTI = 1--><!--Device-ARKUI_TEXTPICKER_RANGETYPE_MULTI = 1-End--> |
| ARKUI_TEXTPICKER_RANGETYPE_RANGE_CONTENT = 2 | 支持图片资源的单列数据选择器，适用于带图标的单列数据选择场景，如城市选择（带国旗图标）、产品分类选择等。<br>**起始版本：** 12<br><!--Device-ARKUI_TEXTPICKER_RANGETYPE_RANGE_CONTENT = 2--><!--Device-ARKUI_TEXTPICKER_RANGETYPE_RANGE_CONTENT = 2-End--> |
| ARKUI_TEXTPICKER_RANGETYPE_CASCADE_RANGE_CONTENT = 3 | 支持联动的多列数据选择器，适用于多列联动数据选择场景，如省市区三级联动选择、年月日联动选择等。<br>**起始版本：** 12<br><!--Device-ARKUI_TEXTPICKER_RANGETYPE_CASCADE_RANGE_CONTENT = 3--><!--Device-ARKUI_TEXTPICKER_RANGETYPE_CASCADE_RANGE_CONTENT = 3-End--> |

### ArkUI_CalendarAlignment

```c
enum ArkUI_CalendarAlignment
```

**描述：**

日历选择器与入口组件对齐方式。

<!--Device-enum ArkUI_CalendarAlignment--><!--Device-enum ArkUI_CalendarAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_CALENDAR_ALIGNMENT_START = 0 | 设置选择器与入口组件的对齐方式为左对齐。<br>**起始版本：** 12<br><!--Device-ARKUI_CALENDAR_ALIGNMENT_START = 0--><!--Device-ARKUI_CALENDAR_ALIGNMENT_START = 0-End--> |
| ARKUI_CALENDAR_ALIGNMENT_CENTER = 1 | 设置选择器与入口组件的对齐方式为居中对齐。<br>**起始版本：** 12<br><!--Device-ARKUI_CALENDAR_ALIGNMENT_CENTER = 1--><!--Device-ARKUI_CALENDAR_ALIGNMENT_CENTER = 1-End--> |
| ARKUI_CALENDAR_ALIGNMENT_END = 2 | 设置选择器与入口组件的对齐方式为右对齐。<br>**起始版本：** 12<br><!--Device-ARKUI_CALENDAR_ALIGNMENT_END = 2--><!--Device-ARKUI_CALENDAR_ALIGNMENT_END = 2-End--> |

### ArkUI_PickerIndicatorType

```c
enum ArkUI_PickerIndicatorType
```

**描述：**

选择器的选中指示器类型。

<!--Device-enum ArkUI_PickerIndicatorType--><!--Device-enum ArkUI_PickerIndicatorType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_PICKER_INDICATOR_BACKGROUND = 0 | 背景样式，适用于需要突出选中项的场景，如深色主题选择器、需要强调选中项的表单选择等。<br>**起始版本：** 23<br><!--Device-ARKUI_PICKER_INDICATOR_BACKGROUND = 0--><!--Device-ARKUI_PICKER_INDICATOR_BACKGROUND = 0-End--> |
| ARKUI_PICKER_INDICATOR_DIVIDER = 1 | 分割线样式，适用于需要简洁风格的场景，如轻量级选择器、分割线风格UI设计等。<br>**起始版本：** 23<br><!--Device-ARKUI_PICKER_INDICATOR_DIVIDER = 1--><!--Device-ARKUI_PICKER_INDICATOR_DIVIDER = 1-End--> |


## 函数说明

### OH_ArkUI_TextPickerRangeContentArray_Create()

```c
ArkUI_TextPickerRangeContentArray* OH_ArkUI_TextPickerRangeContentArray_Create(int32_t length)
```

**描述：**

创建[ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md)数组的对象，用于构建单列滑动数据选择器的数据列表，常见于日期选择、时间选择、列表选择等场景。 创建后必须在使用完毕后调用OH_ArkUI_TextPickerRangeContentArray_Destroy释放资源，否则会导致内存泄漏。

<!--Device-ArkUI_TextPickerRangeContentArray* OH_ArkUI_TextPickerRangeContentArray_Create(int32_t length)--><!--Device-ArkUI_TextPickerRangeContentArray* OH_ArkUI_TextPickerRangeContentArray_Create(int32_t length)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**资源释放：** [OH_ArkUI_TextPickerRangeContentArray_Destroy](#oh_arkui_textpickerrangecontentarray_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t length | 指定ArkUI_TextPickerRangeContentArray数组的长度。取值必须大于0；传入非正整数或创建失败时返回空指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_TextPickerRangeContentArray\*](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md) | 返回指向ArkUI_TextPickerRangeContentArray数组对象的指针（数组长度由length参数指定）。如果返回空指针，表示创建失败。 |

### OH_ArkUI_TextPickerRangeContentArray_SetIconAtIndex()

```c
void OH_ArkUI_TextPickerRangeContentArray_SetIconAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* icon, int32_t index)
```

**描述：**

设置ArkUI_TextPickerRangeContentArray数组指定位置的icon数据，用于在单列文本选择器中设置带图标的选项，常见于图文混排列表、带图标提示的选项列表等场景。

<!--Device-void OH_ArkUI_TextPickerRangeContentArray_SetIconAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* icon, int32_t index)--><!--Device-void OH_ArkUI_TextPickerRangeContentArray_SetIconAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* icon, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md)\* handle | 指向ArkUI_TextPickerRangeContentArray数组的指针，需先通过OH_ArkUI_TextPickerRangeContentArray_Create创建。 |
| char\* icon | 图标路径，支持相对路径或绝对路径。相对路径相对于应用资源目录。路径必须指向有效的图标资源文件。 |
| int32_t index | 数组索引，取值范围为[0, 数组长度-1]，从0开始。超出范围时不生效。 |

### OH_ArkUI_TextPickerRangeContentArray_SetTextAtIndex()

```c
void OH_ArkUI_TextPickerRangeContentArray_SetTextAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* text, int32_t index)
```

**描述：**

设置ArkUI_TextPickerRangeContentArray数组指定位置的text数据，用于在数据选择器中设置文本内容，是构建选择器选项的必备步骤。常见于日期选择器设置日期文本、城市选择器设置城市名称、 产品分类选择器设置分类名称等场景。

<!--Device-void OH_ArkUI_TextPickerRangeContentArray_SetTextAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* text, int32_t index)--><!--Device-void OH_ArkUI_TextPickerRangeContentArray_SetTextAtIndex(ArkUI_TextPickerRangeContentArray* handle, char* text, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md)\* handle | 指向ArkUI_TextPickerRangeContentArray数组的指针，需先通过OH_ArkUI_TextPickerRangeContentArray_Create创建。 |
| char\* text | 文本内容。 |
| int32_t index | 数组索引，取值范围为[0, 数组长度-1]，从0开始。超出范围时不生效。 |

### OH_ArkUI_TextPickerRangeContentArray_Destroy()

```c
void OH_ArkUI_TextPickerRangeContentArray_Destroy(ArkUI_TextPickerRangeContentArray* handle)
```

**描述：**

销毁ArkUI_TextPickerRangeContentArray数组对象。此方法必须与OH_ArkUI_TextPickerRangeContentArray_Create配对使用，用于释放创建的数组对象资源。

<!--Device-void OH_ArkUI_TextPickerRangeContentArray_Destroy(ArkUI_TextPickerRangeContentArray* handle)--><!--Device-void OH_ArkUI_TextPickerRangeContentArray_Destroy(ArkUI_TextPickerRangeContentArray* handle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextPickerRangeContentArray](capi-arkui-nativemodule-arkui-textpickerrangecontentarray.md)\* handle | 指向ArkUI_TextPickerRangeContentArray数组的指针。 |

### OH_ArkUI_TextCascadePickerRangeContentArray_Create()

```c
ArkUI_TextCascadePickerRangeContentArray* OH_ArkUI_TextCascadePickerRangeContentArray_Create(int32_t length)
```

**描述：**

创建[ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)数组对象，用于构建多列联动数据选择器，常见于年月日联动选择、省市区三级联动选择等场景。 创建后必须在使用完毕后调用OH_ArkUI_TextCascadePickerRangeContentArray_Destroy释放资源，否则会导致内存泄漏。

<!--Device-ArkUI_TextCascadePickerRangeContentArray* OH_ArkUI_TextCascadePickerRangeContentArray_Create(int32_t length)--><!--Device-ArkUI_TextCascadePickerRangeContentArray* OH_ArkUI_TextCascadePickerRangeContentArray_Create(int32_t length)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**资源释放：** [OH_ArkUI_TextCascadePickerRangeContentArray_Destroy](#oh_arkui_textcascadepickerrangecontentarray_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t length | 指定ArkUI_TextCascadePickerRangeContentArray数组的长度。取值必须大于0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_TextCascadePickerRangeContentArray\*](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md) | 返回指向ArkUI_TextCascadePickerRangeContentArray数组对象的指针（数组长度由length参数指定）。如果返回空指针，表示创建失败。 |

### OH_ArkUI_TextCascadePickerRangeContentArray_SetTextAtIndex()

```c
void OH_ArkUI_TextCascadePickerRangeContentArray_SetTextAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, char* text, int32_t index)
```

**描述：**

设置ArkUI_TextCascadePickerRangeContentArray数组指定位置的text数据，用于设置多列联动选择器的文本内容。常见于省市区三级联动选择器设置省份名称、年月日联动选择器设置年份、 品牌车型联动选择器设置品牌名称等场景。

<!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_SetTextAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, char* text, int32_t index)--><!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_SetTextAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, char* text, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)\* handle | 指向ArkUI_TextCascadePickerRangeContentArray数组的指针， 需先通过OH_ArkUI_TextCascadePickerRangeContentArray_Create创建。 |
| char\* text | 文本内容。 |
| int32_t index | 数组索引，取值范围为[0, 数组长度-1]，从0开始。超出范围时不生效。 |

### OH_ArkUI_TextCascadePickerRangeContentArray_SetChildAtIndex()

```c
void OH_ArkUI_TextCascadePickerRangeContentArray_SetChildAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, ArkUI_TextCascadePickerRangeContentArray* child, int32_t index)
```

**描述：**

设置ArkUI_TextCascadePickerRangeContentArray数组指定位置的child数据，用于设置多列联动选择器的子级数据，实现联动效果。常见于省市区三级联动选择器设置省份对应的市级数据、 年月日联动选择器设置月份对应的日期数据、品牌车型联动选择器设置品牌对应的车型列表等场景。

<!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_SetChildAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, ArkUI_TextCascadePickerRangeContentArray* child, int32_t index)--><!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_SetChildAtIndex(ArkUI_TextCascadePickerRangeContentArray* handle, ArkUI_TextCascadePickerRangeContentArray* child, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)\* handle | 指向ArkUI_TextCascadePickerRangeContentArray数组的指针， 需先通过OH_ArkUI_TextCascadePickerRangeContentArray_Create创建。 |
| [ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)\* child | 指向级联选择器指定位置子级数据列表的指针，需先通过OH_ArkUI_TextCascadePickerRangeContentArray_Create创建。 |
| int32_t index | 数组索引，取值范围为[0, 数组长度-1]，从0开始。超出范围时不生效。 |

### OH_ArkUI_TextCascadePickerRangeContentArray_Destroy()

```c
void OH_ArkUI_TextCascadePickerRangeContentArray_Destroy(ArkUI_TextCascadePickerRangeContentArray* handle)
```

**描述：**

销毁ArkUI_TextCascadePickerRangeContentArray数组对象。此方法必须与OH_ArkUI_TextCascadePickerRangeContentArray_Create配对使用， 用于释放创建的数组对象资源。

<!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_Destroy(ArkUI_TextCascadePickerRangeContentArray* handle)--><!--Device-void OH_ArkUI_TextCascadePickerRangeContentArray_Destroy(ArkUI_TextCascadePickerRangeContentArray* handle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_TextCascadePickerRangeContentArray](capi-arkui-nativemodule-arkui-textcascadepickerrangecontentarray.md)\* handle | 指向ArkUI_TextCascadePickerRangeContentArray数组的指针。 |

### OH_ArkUI_PickerIndicatorStyle_Create()

```c
ArkUI_PickerIndicatorStyle* OH_ArkUI_PickerIndicatorStyle_Create(ArkUI_PickerIndicatorType type)
```

**描述：**

创建选中项指示器的样式实例，用于高亮显示用户当前选中的选项，提升用户交互体验。创建后必须在使用完毕后调用OH_ArkUI_PickerIndicatorStyle_Dispose释放资源，否则会导致内存泄漏。

<!--Device-ArkUI_PickerIndicatorStyle* OH_ArkUI_PickerIndicatorStyle_Create(ArkUI_PickerIndicatorType type)--><!--Device-ArkUI_PickerIndicatorStyle* OH_ArkUI_PickerIndicatorStyle_Create(ArkUI_PickerIndicatorType type)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerIndicatorType](capi-picker-h.md#arkui_pickerindicatortype) type | 选择器选中项指示器类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_PickerIndicatorStyle\*](capi-arkui-nativemodule-arkui-pickerindicatorstyle.md) | ArkUI_PickerIndicatorStyle实例的指针。如果返回空指针，表示创建失败，失败原因可能是地址空间已满或类型不支持。 |

### OH_ArkUI_PickerIndicatorStyle_Dispose()

```c
void OH_ArkUI_PickerIndicatorStyle_Dispose(ArkUI_PickerIndicatorStyle* style)
```

**描述：**

销毁选中项指示器的样式实例。此方法必须与OH_ArkUI_PickerIndicatorStyle_Create配对使用，用于释放创建的样式实例资源。

<!--Device-void OH_ArkUI_PickerIndicatorStyle_Dispose(ArkUI_PickerIndicatorStyle* style)--><!--Device-void OH_ArkUI_PickerIndicatorStyle_Dispose(ArkUI_PickerIndicatorStyle* style)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerIndicatorStyle](capi-arkui-nativemodule-arkui-pickerindicatorstyle.md)\* style | 要销毁的[ArkUI_PickerIndicatorStyle](capi-arkui-nativemodule-arkui-pickerindicatorstyle.md)实例。 |

### OH_ArkUI_PickerComponentTextStyle_Create()

```c
ArkUI_PickerComponentTextStyle* OH_ArkUI_PickerComponentTextStyle_Create(void)
```

**描述：**

创建选择器组件的文本样式实例。使用完毕后，请调用[OH_ArkUI_PickerComponentTextStyle_Dispose](capi-picker-h.md#oh_arkui_pickercomponenttextstyle_dispose)销毁实例。

<!--Device-ArkUI_PickerComponentTextStyle* OH_ArkUI_PickerComponentTextStyle_Create(void)--><!--Device-ArkUI_PickerComponentTextStyle* OH_ArkUI_PickerComponentTextStyle_Create(void)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**资源释放：** [OH_ArkUI_PickerComponentTextStyle_Dispose](#oh_arkui_pickercomponenttextstyle_dispose)

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle\*](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md) | 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针。如果返回空指针，表示创建失败。 |

### OH_ArkUI_PickerComponentTextStyle_Dispose()

```c
void OH_ArkUI_PickerComponentTextStyle_Dispose(ArkUI_PickerComponentTextStyle* style)
```

**描述：**

销毁选择器组件的文本样式实例。与[OH_ArkUI_PickerComponentTextStyle_Create](capi-picker-h.md#oh_arkui_pickercomponenttextstyle_create)成对使用，否则会导致内存泄漏。

<!--Device-void OH_ArkUI_PickerComponentTextStyle_Dispose(ArkUI_PickerComponentTextStyle* style)--><!--Device-void OH_ArkUI_PickerComponentTextStyle_Dispose(ArkUI_PickerComponentTextStyle* style)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向要销毁的[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针。如果传入空指针，则不执行任何操作。 |

### OH_ArkUI_PickerComponentTextStyle_SetColor()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetColor(ArkUI_PickerComponentTextStyle* style, uint32_t color)
```

**描述：**

设置选择器组件文本样式的字体颜色。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetColor(ArkUI_PickerComponentTextStyle* style, uint32_t color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetColor(ArkUI_PickerComponentTextStyle* style, uint32_t color)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| uint32_t color | [in] 字体颜色，采用0xARGB格式，例如<b>0xFF182431</b>。默认值：sys.color.font_primary。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |

### OH_ArkUI_PickerComponentTextStyle_SetFontSize()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontSize(ArkUI_PickerComponentTextStyle* style, float fontSize)
```

**描述：**

设置选择器组件文本样式的字号。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontSize(ArkUI_PickerComponentTextStyle* style, float fontSize)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontSize(ArkUI_PickerComponentTextStyle* style, float fontSize)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| float fontSize | [in] 字号，单位为fp。默认值：20.0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |

### OH_ArkUI_PickerComponentTextStyle_SetFontWeight()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontWeight(ArkUI_PickerComponentTextStyle* style, ArkUI_FontWeight fontWeight)
```

**描述：**

设置选择器组件文本样式的字体粗细。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontWeight(ArkUI_PickerComponentTextStyle* style, ArkUI_FontWeight fontWeight)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetFontWeight(ArkUI_PickerComponentTextStyle* style, ArkUI_FontWeight fontWeight)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| [ArkUI_FontWeight](capi-text-h.md#arkui_fontweight) fontWeight | [in] 字体粗细。取值为[ArkUI_FontWeight](capi-text-h.md#arkui_fontweight)的枚举值。默认值：ArkUI_FontWeight.Normal。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |

### OH_ArkUI_PickerComponentTextStyle_SetMinFontSize()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMinFontSize(ArkUI_PickerComponentTextStyle* style, float minFontSize)
```

**描述：**

设置选择器组件文本样式的最小字号。与**maxFontSize**配合使用以启用字号缩放。当**minFontSize**与 **maxFontSize**同时设置时，**fontSize**不生效。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMinFontSize(ArkUI_PickerComponentTextStyle* style, float minFontSize)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMinFontSize(ArkUI_PickerComponentTextStyle* style, float minFontSize)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| float minFontSize | [in] 最小字号，单位为fp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |

### OH_ArkUI_PickerComponentTextStyle_SetMaxFontSize()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMaxFontSize(ArkUI_PickerComponentTextStyle* style, float maxFontSize)
```

**描述：**

设置选择器组件文本样式的最大字号。与**minFontSize**配合使用以启用字号缩放。当**minFontSize**与 **maxFontSize**同时设置时，**fontSize**不生效。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMaxFontSize(ArkUI_PickerComponentTextStyle* style, float maxFontSize)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetMaxFontSize(ArkUI_PickerComponentTextStyle* style, float maxFontSize)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| float maxFontSize | [in] 最大字号，单位为fp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |

### OH_ArkUI_PickerComponentTextStyle_SetOverflow()

```c
ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetOverflow(ArkUI_PickerComponentTextStyle* style, ArkUI_TextOverflow overflow)
```

**描述：**

设置选择器组件文本样式的文本溢出处理方式。设置为<b>ARKUI_TEXT_OVERFLOW_MARQUEE</b>时不生效。

<!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetOverflow(ArkUI_PickerComponentTextStyle* style, ArkUI_TextOverflow overflow)--><!--Device-ArkUI_ErrorCode OH_ArkUI_PickerComponentTextStyle_SetOverflow(ArkUI_PickerComponentTextStyle* style, ArkUI_TextOverflow overflow)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)\* style | [in] 指向[ArkUI_PickerComponentTextStyle](capi-arkui-nativemodule-arkui-pickercomponenttextstyle.md)实例的指针， 通过{@OH_ArkUI_PickerComponentTextStyle_Create}获取。如果传入空指针，则不执行任何操作。 |
| [ArkUI_TextOverflow](capi-text-common-h.md#arkui_textoverflow) overflow | [in] 文本溢出处理方式。取值为[ArkUI_TextOverflow](capi-text-common-h.md#arkui_textoverflow)的枚举值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_ErrorCode | 返回结果。<ul> <li>返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)表示操作成功。</li> <li>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)表示**style**参数为空指针。</li> </ul> |


