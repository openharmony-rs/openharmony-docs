# rich_editor.h

## 概述

定义文本编辑器相关的结构体、枚举和函数。文本编辑器提供富文本编辑能力，支持自定义文本选择菜单、属性字符串控制器、段落样式和文本样式设置，以及触感反馈控制等功能，适用于需要在应用中实现富文本编辑和自定义交互菜单的场景。

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ArkUI_TextEditorSelectionMenuOptions](capi-arkui-nativemodule-oh-arkui-texteditorselectionmenuoptions.md) | OH_ArkUI_TextEditorSelectionMenuOptions | 定义文本编辑器的文本选择菜单选项，用于自定义文本编辑器中文本选择菜单内容，支持开发者根据业务需求添加、替换或移除菜单项， 适用于需要定制化文本选择菜单的场景，例如添加"翻译"、"搜索"、"分享"等自定义操作项，或替换默认的菜单选项。 |
| [OH_ArkUI_TextEditorPlaceholderOptions](capi-arkui-nativemodule-oh-arkui-texteditorplaceholderoptions.md) | OH_ArkUI_TextEditorPlaceholderOptions | 定义文本编辑器无输入时的提示文本选项。当文本编辑器内容为空时，将根据此选项显示占位提示文本；用户输入内容后，占位提示文本自动隐藏，适用于需要为用户提供输入引导的场景。 |
| [OH_ArkUI_TextEditorStyledStringController](capi-arkui-nativemodule-oh-arkui-texteditorstyledstringcontroller.md) | OH_ArkUI_TextEditorStyledStringController | 定义文本编辑器的属性字符串控制器，支持属性字符串的设置与获取、输入样式设置、光标控制等操作，可用于调整光标位置、设置选区、获取预览文本、向后删除等。 |
| [OH_ArkUI_TextEditorParagraphStyle](capi-arkui-nativemodule-oh-arkui-texteditorparagraphstyle.md) | OH_ArkUI_TextEditorParagraphStyle | 定义文本编辑器的段落样式，用于描述文本编辑器中段落的格式属性，调用相关接口可对段落样式进行设置和获取。适用于需要设置段落对齐、缩进、行间距等样式属性的场景。 |
| [OH_ArkUI_TextEditorTextStyle](capi-arkui-nativemodule-oh-arkui-texteditortextstyle.md) | OH_ArkUI_TextEditorTextStyle | 定义文本编辑器的文本样式，支持设置字体、颜色、大小等文本属性，适用于文本编辑器内容样式控制的场景，可帮助开发者灵活定制编辑器中文本的显示效果。例如在富文本编辑器中设置不同段落或文本的字体、颜色、大小等样式。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ArkUI_HapticFeedbackMode](#oh_arkui_hapticfeedbackmode) | OH_ArkUI_HapticFeedbackMode | 触感反馈模式枚举，用于控制文本编辑器在用户交互（如长按、拖拽等操作）时的触感反馈行为。 |
| [OH_ArkUI_TextEditorSpanType](#oh_arkui_texteditorspantype) | OH_ArkUI_TextEditorSpanType | 自定义文本选择菜单span类型枚举，用于标识文本编辑器中文本选择菜单的span类型。不同span类型对应不同的内容结构，影响自定义菜单的显示和交互行为。 例如，当用户选中纯文本内容时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_TEXT类型，选中包含图文等混合内容时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_MIXED类型， 需要自定义菜单项布局时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_BUILDER类型。 |
| [OH_ArkUI_TextEditorResponseType](#oh_arkui_texteditorresponsetype) | OH_ArkUI_TextEditorResponseType | 自定义文本选择菜单响应类型枚举，用于标识触发菜单弹出的交互方式。不同响应类型对应不同的用户操作（如右键点击、长按、鼠标选中），可根据响应类型定制不同的菜单内容。 |
| [OH_ArkUI_TextMenuType](#oh_arkui_textmenutype) | OH_ArkUI_TextMenuType | 文本菜单类型枚举，用于区分文本编辑器中不同类型的弹出菜单，包括文本选择菜单和预览菜单。 不同菜单类型分别对应不同的交互场景和菜单展示方式。例如，文本选择菜单在用户选中文字时弹出，用于复制、删除等文本操作； 预览菜单在用户长按图片时弹出，用于触发图片内容拖拽预览以及复制、删除等操作。 |
| [OH_ArkUI_TextEditorType](#oh_arkui_texteditortype) | OH_ArkUI_TextEditorType | 文本编辑器输入类型枚举，用于指定文本编辑器的输入模式。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorPlaceholderOptions\* OH_ArkUI_TextEditorPlaceholderOptions_Create()](#oh_arkui_texteditorplaceholderoptions_create) | 创建一个无输入时的提示文本的选项对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorPlaceholderOptions_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorplaceholderoptions_destroy)销毁。 |
| [void OH_ArkUI_TextEditorPlaceholderOptions_Destroy(OH_ArkUI_TextEditorPlaceholderOptions\* options)](#oh_arkui_texteditorplaceholderoptions_destroy) | 销毁无输入时的提示文本的选项对象。 |
| [OH_ArkUI_TextEditorStyledStringController\* OH_ArkUI_TextEditorStyledStringController_Create()](#oh_arkui_texteditorstyledstringcontroller_create) | 创建一个属性字符串控制器对象，用于在需要通过属性字符串管理富文本内容（如混合排版文本与图片、动态设置段落或字符样式等场景）时控制文本编辑器的属性字符串。当该对象不再使用时，请调用 [OH_ArkUI_TextEditorStyledStringController_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorstyledstringcontroller_destroy)销毁。 |
| [void OH_ArkUI_TextEditorStyledStringController_Destroy(OH_ArkUI_TextEditorStyledStringController\* controller)](#oh_arkui_texteditorstyledstringcontroller_destroy) | 销毁属性字符串控制器。 |
| [OH_ArkUI_TextEditorParagraphStyle\* OH_ArkUI_TextEditorParagraphStyle_Create()](#oh_arkui_texteditorparagraphstyle_create) | 创建一个段落样式对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorParagraphStyle_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorparagraphstyle_destroy)销毁。 |
| [void OH_ArkUI_TextEditorParagraphStyle_Destroy(OH_ArkUI_TextEditorParagraphStyle\* style)](#oh_arkui_texteditorparagraphstyle_destroy) | 销毁段落样式对象。 |
| [OH_ArkUI_TextEditorTextStyle\* OH_ArkUI_TextEditorTextStyle_Create()](#oh_arkui_texteditortextstyle_create) | 创建一个文本样式对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorTextStyle_Destroy](capi-rich-editor-h.md#oh_arkui_texteditortextstyle_destroy)销毁。 |
| [void OH_ArkUI_TextEditorTextStyle_Destroy(OH_ArkUI_TextEditorTextStyle\* style)](#oh_arkui_texteditortextstyle_destroy) | 销毁文本样式对象。 |
| [OH_ArkUI_TextEditorSelectionMenuOptions\* OH_ArkUI_TextEditorSelectionMenuOptions_Create()](#oh_arkui_texteditorselectionmenuoptions_create) | 创建一个文本编辑器文本选择菜单选项对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorSelectionMenuOptions_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorselectionmenuoptions_destroy)销毁。 |
| [void OH_ArkUI_TextEditorSelectionMenuOptions_Destroy(OH_ArkUI_TextEditorSelectionMenuOptions\* options)](#oh_arkui_texteditorselectionmenuoptions_destroy) | 销毁文本编辑器文本选择菜单选项对象。 |

## 枚举类型说明

### OH_ArkUI_HapticFeedbackMode

```c
enum OH_ArkUI_HapticFeedbackMode
```

**描述：**

触感反馈模式枚举，用于控制文本编辑器在用户交互（如长按、拖拽等操作）时的触感反馈行为。

<!--Device-enum OH_ArkUI_HapticFeedbackMode--><!--Device-enum OH_ArkUI_HapticFeedbackMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_HAPTIC_FEEDBACK_MODE_DISABLED = 0 | 无振动效果。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_DISABLED = 0--><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_DISABLED = 0-End--> |
| OH_ARKUI_HAPTIC_FEEDBACK_MODE_ENABLED = 1 | 有振动效果。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_ENABLED = 1--><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_ENABLED = 1-End--> |
| OH_ARKUI_HAPTIC_FEEDBACK_MODE_AUTO = 2 | 跟随系统的振动效果。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_AUTO = 2--><!--Device-OH_ARKUI_HAPTIC_FEEDBACK_MODE_AUTO = 2-End--> |

### OH_ArkUI_TextEditorSpanType

```c
enum OH_ArkUI_TextEditorSpanType
```

**描述：**

自定义文本选择菜单span类型枚举，用于标识文本编辑器中文本选择菜单的span类型。不同span类型对应不同的内容结构，影响自定义菜单的显示和交互行为。 例如，当用户选中纯文本内容时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_TEXT类型，选中包含图文等混合内容时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_MIXED类型， 需要自定义菜单项布局时使用OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_BUILDER类型。

<!--Device-enum OH_ArkUI_TextEditorSpanType--><!--Device-enum OH_ArkUI_TextEditorSpanType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_TEXT = 0 | 文本span。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_TEXT = 0--><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_TEXT = 0-End--> |
| OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_IMAGE = 1 | 图片span。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_IMAGE = 1--><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_IMAGE = 1-End--> |
| OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_MIXED = 2 | 混合span。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_MIXED = 2--><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_MIXED = 2-End--> |
| OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_BUILDER = 3 | 自定义布局span。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_BUILDER = 3--><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_BUILDER = 3-End--> |
| OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_DEFAULT = 4 | 默认span。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_DEFAULT = 4--><!--Device-OH_ARKUI_TEXT_EDITOR_SPAN_TYPE_DEFAULT = 4-End--> |

### OH_ArkUI_TextEditorResponseType

```c
enum OH_ArkUI_TextEditorResponseType
```

**描述：**

自定义文本选择菜单响应类型枚举，用于标识触发菜单弹出的交互方式。不同响应类型对应不同的用户操作（如右键点击、长按、鼠标选中），可根据响应类型定制不同的菜单内容。

<!--Device-enum OH_ArkUI_TextEditorResponseType--><!--Device-enum OH_ArkUI_TextEditorResponseType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_RIGHT_CLICK = 0 | 通过鼠标右键触发菜单弹出。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_RIGHT_CLICK = 0--><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_RIGHT_CLICK = 0-End--> |
| OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_LONG_PRESS = 1 | 通过长按触发菜单弹出。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_LONG_PRESS = 1--><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_LONG_PRESS = 1-End--> |
| OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_SELECT = 2 | 通过鼠标选中触发菜单弹出。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_SELECT = 2--><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_SELECT = 2-End--> |
| OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_DEFAULT = 3 | 默认响应类型。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_DEFAULT = 3--><!--Device-OH_ARKUI_TEXT_EDITOR_RESPONSE_TYPE_DEFAULT = 3-End--> |

### OH_ArkUI_TextMenuType

```c
enum OH_ArkUI_TextMenuType
```

**描述：**

文本菜单类型枚举，用于区分文本编辑器中不同类型的弹出菜单，包括文本选择菜单和预览菜单。 不同菜单类型分别对应不同的交互场景和菜单展示方式。例如，文本选择菜单在用户选中文字时弹出，用于复制、删除等文本操作； 预览菜单在用户长按图片时弹出，用于触发图片内容拖拽预览以及复制、删除等操作。

<!--Device-enum OH_ArkUI_TextMenuType--><!--Device-enum OH_ArkUI_TextMenuType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_TEXT_EDITOR_SELECTION_MENU = 0 | 文本选择菜单。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_SELECTION_MENU = 0--><!--Device-OH_ARKUI_TEXT_EDITOR_SELECTION_MENU = 0-End--> |
| OH_ARKUI_TEXT_EDITOR_PREVIEW_MENU = 1 | 预览菜单。<br>**起始版本：** 24<br><!--Device-OH_ARKUI_TEXT_EDITOR_PREVIEW_MENU = 1--><!--Device-OH_ARKUI_TEXT_EDITOR_PREVIEW_MENU = 1-End--> |

### OH_ArkUI_TextEditorType

```c
enum OH_ArkUI_TextEditorType
```

**描述：**

文本编辑器输入类型枚举，用于指定文本编辑器的输入模式。

<!--Device-enum OH_ArkUI_TextEditorType--><!--Device-enum OH_ArkUI_TextEditorType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_TEXT_EDITOR_TYPE_NORMAL = 0 | 普通输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NORMAL = 0--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NORMAL = 0-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER = 2 | 数字输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER = 2--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER = 2-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_PHONE_NUMBER = 3 | 电话号码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_PHONE_NUMBER = 3--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_PHONE_NUMBER = 3-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_EMAIL = 5 | 邮箱地址输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_EMAIL = 5--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_EMAIL = 5-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_PASSWORD = 7 | 密码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_PASSWORD = 7--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_PASSWORD = 7-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_PASSWORD = 8 | 数字密码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_PASSWORD = 8--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_PASSWORD = 8-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_SCREEN_LOCK_PASSWORD = 9 | 锁屏密码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_SCREEN_LOCK_PASSWORD = 9--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_SCREEN_LOCK_PASSWORD = 9-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_USER_NAME = 10 | 用户名输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_USER_NAME = 10--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_USER_NAME = 10-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_NEW_PASSWORD = 11 | 新密码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NEW_PASSWORD = 11--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NEW_PASSWORD = 11-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_DECIMAL = 12 | 带小数点的数字输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_DECIMAL = 12--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_NUMBER_DECIMAL = 12-End--> |
| OH_ARKUI_TEXT_EDITOR_TYPE_ONE_TIME_CODE = 14 | 一次性验证码输入模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_ONE_TIME_CODE = 14--><!--Device-OH_ARKUI_TEXT_EDITOR_TYPE_ONE_TIME_CODE = 14-End--> |


## 函数说明

### OH_ArkUI_TextEditorPlaceholderOptions_Create()

```c
OH_ArkUI_TextEditorPlaceholderOptions* OH_ArkUI_TextEditorPlaceholderOptions_Create()
```

**描述：**

创建一个无输入时的提示文本的选项对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorPlaceholderOptions_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorplaceholderoptions_destroy)销毁。

<!--Device-OH_ArkUI_TextEditorPlaceholderOptions* OH_ArkUI_TextEditorPlaceholderOptions_Create()--><!--Device-OH_ArkUI_TextEditorPlaceholderOptions* OH_ArkUI_TextEditorPlaceholderOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextEditorPlaceholderOptions\*](capi-arkui-nativemodule-oh-arkui-texteditorplaceholderoptions.md) | 指向[OH_ArkUI_TextEditorPlaceholderOptions](capi-arkui-nativemodule-oh-arkui-texteditorplaceholderoptions.md)对象的指针。 |

### OH_ArkUI_TextEditorPlaceholderOptions_Destroy()

```c
void OH_ArkUI_TextEditorPlaceholderOptions_Destroy(OH_ArkUI_TextEditorPlaceholderOptions* options)
```

**描述：**

销毁无输入时的提示文本的选项对象。

<!--Device-void OH_ArkUI_TextEditorPlaceholderOptions_Destroy(OH_ArkUI_TextEditorPlaceholderOptions* options)--><!--Device-void OH_ArkUI_TextEditorPlaceholderOptions_Destroy(OH_ArkUI_TextEditorPlaceholderOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorPlaceholderOptions](capi-arkui-nativemodule-oh-arkui-texteditorplaceholderoptions.md)\* options | 指向[OH_ArkUI_TextEditorPlaceholderOptions](capi-arkui-nativemodule-oh-arkui-texteditorplaceholderoptions.md)对象的指针。 |

### OH_ArkUI_TextEditorStyledStringController_Create()

```c
OH_ArkUI_TextEditorStyledStringController* OH_ArkUI_TextEditorStyledStringController_Create()
```

**描述：**

创建一个属性字符串控制器对象，用于在需要通过属性字符串管理富文本内容（如混合排版文本与图片、动态设置段落或字符样式等场景）时控制文本编辑器的属性字符串。当该对象不再使用时，请调用 [OH_ArkUI_TextEditorStyledStringController_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorstyledstringcontroller_destroy)销毁。

<!--Device-OH_ArkUI_TextEditorStyledStringController* OH_ArkUI_TextEditorStyledStringController_Create()--><!--Device-OH_ArkUI_TextEditorStyledStringController* OH_ArkUI_TextEditorStyledStringController_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextEditorStyledStringController\*](capi-arkui-nativemodule-oh-arkui-texteditorstyledstringcontroller.md) | 指向[OH_ArkUI_TextEditorStyledStringController](capi-arkui-nativemodule-oh-arkui-texteditorstyledstringcontroller.md)对象的指针。 |

### OH_ArkUI_TextEditorStyledStringController_Destroy()

```c
void OH_ArkUI_TextEditorStyledStringController_Destroy(OH_ArkUI_TextEditorStyledStringController* controller)
```

**描述：**

销毁属性字符串控制器。

<!--Device-void OH_ArkUI_TextEditorStyledStringController_Destroy(OH_ArkUI_TextEditorStyledStringController* controller)--><!--Device-void OH_ArkUI_TextEditorStyledStringController_Destroy(OH_ArkUI_TextEditorStyledStringController* controller)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorStyledStringController](capi-arkui-nativemodule-oh-arkui-texteditorstyledstringcontroller.md)\* controller | 指向[OH_ArkUI_TextEditorStyledStringController](capi-arkui-nativemodule-oh-arkui-texteditorstyledstringcontroller.md)对象的指针。 |

### OH_ArkUI_TextEditorParagraphStyle_Create()

```c
OH_ArkUI_TextEditorParagraphStyle* OH_ArkUI_TextEditorParagraphStyle_Create()
```

**描述：**

创建一个段落样式对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorParagraphStyle_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorparagraphstyle_destroy)销毁。

<!--Device-OH_ArkUI_TextEditorParagraphStyle* OH_ArkUI_TextEditorParagraphStyle_Create()--><!--Device-OH_ArkUI_TextEditorParagraphStyle* OH_ArkUI_TextEditorParagraphStyle_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextEditorParagraphStyle\*](capi-arkui-nativemodule-oh-arkui-texteditorparagraphstyle.md) | 指向[OH_ArkUI_TextEditorParagraphStyle](capi-arkui-nativemodule-oh-arkui-texteditorparagraphstyle.md)对象的指针。 |

### OH_ArkUI_TextEditorParagraphStyle_Destroy()

```c
void OH_ArkUI_TextEditorParagraphStyle_Destroy(OH_ArkUI_TextEditorParagraphStyle* style)
```

**描述：**

销毁段落样式对象。

<!--Device-void OH_ArkUI_TextEditorParagraphStyle_Destroy(OH_ArkUI_TextEditorParagraphStyle* style)--><!--Device-void OH_ArkUI_TextEditorParagraphStyle_Destroy(OH_ArkUI_TextEditorParagraphStyle* style)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorParagraphStyle](capi-arkui-nativemodule-oh-arkui-texteditorparagraphstyle.md)\* style | 指向[OH_ArkUI_TextEditorParagraphStyle](capi-arkui-nativemodule-oh-arkui-texteditorparagraphstyle.md)对象的指针。 |

### OH_ArkUI_TextEditorTextStyle_Create()

```c
OH_ArkUI_TextEditorTextStyle* OH_ArkUI_TextEditorTextStyle_Create()
```

**描述：**

创建一个文本样式对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorTextStyle_Destroy](capi-rich-editor-h.md#oh_arkui_texteditortextstyle_destroy)销毁。

<!--Device-OH_ArkUI_TextEditorTextStyle* OH_ArkUI_TextEditorTextStyle_Create()--><!--Device-OH_ArkUI_TextEditorTextStyle* OH_ArkUI_TextEditorTextStyle_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextEditorTextStyle\*](capi-arkui-nativemodule-oh-arkui-texteditortextstyle.md) | 指向[OH_ArkUI_TextEditorTextStyle](capi-arkui-nativemodule-oh-arkui-texteditortextstyle.md)对象的指针。 |

### OH_ArkUI_TextEditorTextStyle_Destroy()

```c
void OH_ArkUI_TextEditorTextStyle_Destroy(OH_ArkUI_TextEditorTextStyle* style)
```

**描述：**

销毁文本样式对象。

<!--Device-void OH_ArkUI_TextEditorTextStyle_Destroy(OH_ArkUI_TextEditorTextStyle* style)--><!--Device-void OH_ArkUI_TextEditorTextStyle_Destroy(OH_ArkUI_TextEditorTextStyle* style)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorTextStyle](capi-arkui-nativemodule-oh-arkui-texteditortextstyle.md)\* style | 指向[OH_ArkUI_TextEditorTextStyle](capi-arkui-nativemodule-oh-arkui-texteditortextstyle.md)对象的指针。 |

### OH_ArkUI_TextEditorSelectionMenuOptions_Create()

```c
OH_ArkUI_TextEditorSelectionMenuOptions* OH_ArkUI_TextEditorSelectionMenuOptions_Create()
```

**描述：**

创建一个文本编辑器文本选择菜单选项对象。当该对象不再使用时，请调用[OH_ArkUI_TextEditorSelectionMenuOptions_Destroy](capi-rich-editor-h.md#oh_arkui_texteditorselectionmenuoptions_destroy)销毁。

<!--Device-OH_ArkUI_TextEditorSelectionMenuOptions* OH_ArkUI_TextEditorSelectionMenuOptions_Create()--><!--Device-OH_ArkUI_TextEditorSelectionMenuOptions* OH_ArkUI_TextEditorSelectionMenuOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_TextEditorSelectionMenuOptions\*](capi-arkui-nativemodule-oh-arkui-texteditorselectionmenuoptions.md) | 指向[OH_ArkUI_TextEditorSelectionMenuOptions](capi-arkui-nativemodule-oh-arkui-texteditorselectionmenuoptions.md)对象的指针。 |

### OH_ArkUI_TextEditorSelectionMenuOptions_Destroy()

```c
void OH_ArkUI_TextEditorSelectionMenuOptions_Destroy(OH_ArkUI_TextEditorSelectionMenuOptions* options)
```

**描述：**

销毁文本编辑器文本选择菜单选项对象。

<!--Device-void OH_ArkUI_TextEditorSelectionMenuOptions_Destroy(OH_ArkUI_TextEditorSelectionMenuOptions* options)--><!--Device-void OH_ArkUI_TextEditorSelectionMenuOptions_Destroy(OH_ArkUI_TextEditorSelectionMenuOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_TextEditorSelectionMenuOptions](capi-arkui-nativemodule-oh-arkui-texteditorselectionmenuoptions.md)\* options | 指向[OH_ArkUI_TextEditorSelectionMenuOptions](capi-arkui-nativemodule-oh-arkui-texteditorselectionmenuoptions.md)对象的指针。 |


