# inputmethod_text_config_capi.h

## 概述

输入框配置信息的头文件，提供TextConfig实例的创建、销毁与属性读写方法。InputMethod_TextConfig承载编辑框的配置信息， 包括输入类型、回车键类型、光标信息、避让信息、选区范围、窗口ID、占位文本等，在[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调中使用，开发者需在回调内对config 参数设置各配置项。

**引用文件：** <inputmethod/inputmethod_text_config_capi.h>

**库：** libohinputmethod.so

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**相关模块：** [InputMethod](capi-ime-kit-inputmethod.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) | InputMethod_TextConfig | 文本输入框的文本输入行为配置结构体，用于输入框向输入法框架传递核心输入规则，输入法框架根据配置执行相应输入行为。通过配置 输入属性（如输入类型、文本格式等），能够满足不同场景下的输入需求，提升用户输入体验，适用于需要精细化控制输入行为的文本输入场景。 该结构体为不透明类型（opaque type），调用者不可直接访问其内部成员，仅可通过本模块提供的函数接口进行操作。 <br> <br>结构体用途: <br>InputMethod_TextConfig承载编辑框的配置信息，包括输入类型、回车键类型、预上屏支持、选区范围、光标信息、避让信息、窗口 ID、占位符文本、abilityName等。该配置信息在[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调中使用，开发者需在回调内对config 参数设置各配置项，输入法框架据此调整键盘布局和输入行为。 <br> <br>包含关系: <br>InputMethod_TextConfig内部包含以下子结构体信息： <br>- [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md)：光标信息，包括光标位置、高度等。可通过 [OH_TextConfig_GetCursorInfo](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo)获取，通过输出双指针返回 内嵌光标信息的可写借用视图，不分配新对象，也不转移所有权。 <br>- [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md)：避让信息，包括避让区域的位置和尺 寸。可通过[OH_TextConfig_GetTextAvoidInfo](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo)获 取，通过输出双指针返回内嵌避让信息的可写借用视图，不分配新对象，也不转移所有权。 <br> <br>相关函数：<br> <br>- 创建/销毁函数：<br><br>\| 函数 \| 描述 \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_Create](capi-inputmethod-text-config-capi-h.md#oh_textconfig_create) \| 创建一个新的 InputMethod_TextConfig实例。 \|<br>\| [OH_TextConfig_Destroy](capi-inputmethod-text-config-capi-h.md#oh_textconfig_destroy) \| 销毁一个 InputMethod_TextConfig实例。 \| <br> <br>- 设置函数（Set*）：<br><br>\| 函数 \| 描述 \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_SetInputType](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setinputtype) \| 设置文本 配置信息中的输入框类型。 \|<br>\| [OH_TextConfig_SetEnterKeyType](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setenterkeytype) \| 设 置文本配置信息中的回车键功能类型。 \|<br>\| [OH_TextConfig_SetPreviewTextSupport](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setpreviewtextsupport) \| 设置预上屏支持情况。 \|<br>\| [OH_TextConfig_SetSelection](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setselection) \| 设置选中 文本范围。 \|<br>\| [OH_TextConfig_SetWindowId](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setwindowid) \| 设置所属窗口 的窗口ID。 \|<br>\| [OH_TextConfig_SetPlaceholder](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setplaceholder) \| 设置 占位符文本信息。 \|<br>\| [OH_TextConfig_SetAbilityName](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setabilityname) \| 设置 abilityName信息。 \|<br>\| [OH_TextConfig_SetConsumeKeyEvents](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setconsumekeyevents) \| 将编辑框是否具有完整处理字母、字符、功能等按键的能力设 置到文本配置信息中。<br/>**起始版本：** 26.0.0 \| <br> <br>- 获取函数（Get*）：<br><br>\| 函数 \| 描述 \|<br>\| -- \| -- \|<br>\| [OH_TextConfig_GetInputType](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getinputtype) \| 获取输入 框类型。 \|<br>\| [OH_TextConfig_GetEnterKeyType](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getenterkeytype) \| 获 取回车键功能类型。 \|<br>\| [OH_TextConfig_IsPreviewTextSupported](capi-inputmethod-text-config-capi-h.md#oh_textconfig_ispreviewtextsupported) \| 获取是否支持预上屏。 \|<br>\| [OH_TextConfig_GetCursorInfo](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getcursorinfo) \| 获取光 标信息（通过输出双指针返回内嵌对象的可写借用视图，不分配新对象）。 \|<br>\| [OH_TextConfig_GetTextAvoidInfo](capi-inputmethod-text-config-capi-h.md#oh_textconfig_gettextavoidinfo) \| 获取避让信息（通过输出双指针返回内嵌对象的可写借用视图，不分配新对象）。 \|<br>\| [OH_TextConfig_GetSelection](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getselection) \| 获取选区 范围信息。 \|<br>\| [OH_TextConfig_GetWindowId](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getwindowid) \| 获取所属窗口 的窗口ID。 \|<br>\| [OH_TextConfig_GetPlaceholder](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getplaceholder) \| 获取 占位符文本信息。 \|<br>\| [OH_TextConfig_GetAbilityName](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getabilityname) \| 获取 abilityName信息。 \|<br>\| [OH_TextConfig_GetConsumeKeyEvents](capi-inputmethod-text-config-capi-h.md#oh_textconfig_getconsumekeyevents) \| 获取文本配置中编辑框是否具有完整处理字母、字符、功能等按键的能力。<br/>**起始版本：** 26.0.0 \| <br> <br>句柄与所有权：仅可使用本API创建的有效句柄或框架提供的借用句柄；仅可销毁独立创建的对象。 回调提供的对象和TextConfig的子对象视图均为借用对象。访问接口对未注册或已失效的句柄返回IME_ERR_PARAMCHECK， NULL参数仍按原有规则返回错误。 <br>保护边界：生命周期检查不保证对象成员的线程安全，也不能在地址复用后识别所有失效地址。 对象销毁后应将指针置空；不得在回调结束后保留回调对象。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [InputMethod_TextConfig \*OH_TextConfig_Create(void)](#oh_textconfig_create) | 创建一个新的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例。主要用于在[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调中对config参数进行设置操作。 <br> <br>使用场景：当开发者需要在GetTextConfigFunc回调外部预先创建TextConfig对象以准备配置信息时调用此函数。通常config参数由 回调框架提供，开发者直接在回调内设置即可，无需自行创建。 <br> <br>使用后效果：创建成功后返回一个新的TextConfig实例指针，后续可通过Set*接口设置配置属性。 <br> <br>生命周期管理：返回的对象必须通过[OH_TextConfig_Destroy](#oh_textconfig_destroy)销毁。Create与Destroy必须配对使 用，同一个实例只能被销毁一次，未销毁会导致内存泄漏。 <br> <br> > **说明：**<br><br> > <br> > 由[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调框架提供的config参数的内存由框架管理，回调返回后自动释放，不可调用Destroy销毁， 仅由OH_TextConfig_Create创建的对象需要自行销毁。 |
| [void OH_TextConfig_Destroy(InputMethod_TextConfig \*config)](#oh_textconfig_destroy) | 销毁一个[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例。销毁后config指针不可再使用，建议将指针设置为NULL避免误用。 <br> <br>使用场景：当应用不再需要TextConfig对象时调用此函数释放资源。 <br> <br>使用后效果：config对象将被释放，其内部资源被回收，此后不可再通过config指针调用任何函数。 <br> <br>生命周期管理：与[OH_TextConfig_Create](#oh_textconfig_create)配对使用。同一个实例只能被销毁一次，不可重复销毁。若 config为NULL，函数不做任何处理。 <br>仅可销毁独立创建的对象。框架回调提供的是借用对象，即使在回调执行期间也不可销毁。 对借用对象或未注册对象的销毁请求会被拒绝并记录日志。 |
| [InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig \*config, InputMethod_TextInputType inputType)](#oh_textconfig_setinputtype) | 设置文本配置信息中的输入框类型。输入法框架将根据此类型调整键盘布局。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的输入类型，或在创建TextConfig后预先设置输入类型。 <br> <br>使用后效果：设置成功后，输入法框架将据此切换对应的键盘布局（如文本键盘、数字键盘等）。 <br> <br>前置条件：config须为有效的InputMethod_TextConfig实例指针。 |
| [InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig \*config, InputMethod_EnterKeyType enterKeyType)](#oh_textconfig_setenterkeytype) | 设置文本配置信息中的回车键功能类型。输入法框架将据此调整回车键的显示标签和功能。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的回车键类型。 <br> <br>使用后效果：设置成功后，输入法键盘上的回车键将显示对应的标签（如"搜索"、"完成"等）并执行对应功能。 |
| [InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig \*config, bool supported)](#oh_textconfig_setpreviewtextsupport) | 将预上屏支持情况设置到文本配置信息中。预上屏是输入法的候选文本展示功能，设置supported为true后输入法将启用预上屏功能。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框是否支持预上屏功能。 <br> <br>使用后效果：设置为true后，输入法将启用预上屏功能，通过SetPreviewTextFunc回调向编辑框发送预上屏文本；设置为false后，输 入法不使用预上屏功能。 |
| [InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig \*config, int32_t start, int32_t end)](#oh_textconfig_setselection) | 设置文本配置信息中的选中文本范围。用于告知输入法当前编辑框的文本选区状态。 <br> <br>使用场景：在GetTextConfigFunc回调内设置当前编辑框的选区范围。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的选中状态。 |
| [InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig \*config, int32_t windowId)](#oh_textconfig_setwindowid) | 设置文本配置信息中所属窗口的窗口id。用于标识编辑框所属的应用窗口，输入法据此确定避让区域和候选词窗口定位。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框所属窗口的窗口ID。 <br> <br>使用后效果：设置成功后，输入法将据此确定候选词窗口的定位和避让策略。 |
| [InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig \*config, const char16_t \*placeholder, size_t length)](#oh_textconfig_setplaceholder) | 设置文本配置信息中的占位符文本信息。占位符文本是编辑框中当无用户输入时显示的提示文本，输入法据此感知编辑框的提示内容。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的占位符提示文本。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的占位提示内容，可用于上下文分析。 |
| [InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig \*config, const char16_t \*abilityName, size_t length)](#oh_textconfig_setabilityname) | 设置文本配置信息中的abilityName信息。abilityName用于标识编辑框所属的Ability，输入法据此感知编辑框的业务场景。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框所属Ability的名称。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的业务场景。 |
| [InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig \*config, bool consumeKeyEvents)](#oh_textconfig_setconsumekeyevents) | 将编辑框是否具有完整处理字母、字符、功能等按键的能力设置到文本配置信息中。当设置为true时，表示编辑框具备完整处理按键事件 的能力，输入法框架将跳过对这些按键的处理；当设置为false时，表示编辑框不具备此能力，按键事件将由输入法框架自行处理。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框是否具有按键事件处理能力。当编辑框已实现完整的按键处理逻辑（如自行处理字 母键、字符键、功能键等）时，应设置为true；否则应设置为false。 <br> <br>使用后效果：设置为true后，输入法框架将跳过对字母、字符、功能等按键的处理，由编辑框自行消费这些按键事件；设置为false 后，输入法框架将自行处理这些按键事件，编辑框不再消费。 <br> <br>前置条件：config须为有效的InputMethod_TextConfig实例指针。 |
| [InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig \*config, InputMethod_TextInputType \*inputType)](#oh_textconfig_getinputtype) | 获取文本配置信息中的输入框类型。 <br> <br>使用场景：当需要读取已设置的输入框类型时调用此函数。 |
| [InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig \*config, InputMethod_EnterKeyType \*enterKeyType)](#oh_textconfig_getenterkeytype) | 获取文本配置信息中的回车键功能类型。 <br> <br>使用场景：当需要读取已设置的回车键类型时调用此函数。 |
| [InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig \*config, bool \*supported)](#oh_textconfig_ispreviewtextsupported) | 获取文本配置中是否支持预上屏。 <br> <br>使用场景：当需要读取已设置的预上屏支持状态时调用此函数。 |
| [InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig \*config, InputMethod_CursorInfo \*\*cursorInfo)](#oh_textconfig_getcursorinfo) | 获取文本配置信息中光标信息的可写借用视图，不分配新对象，不转移所有权。 <br> <br>使用场景：当需要读取已设置的光标信息时调用此函数。 <br> <br>使用后效果：cursorInfo指向config内嵌的光标信息，通过该视图修改信息会同步更新config。 <br>生命周期：视图仅在config有效期间有效。若config由回调提供，视图仅在该回调执行期间有效。 |
| [InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig \*config, InputMethod_TextAvoidInfo \*\*avoidInfo)](#oh_textconfig_gettextavoidinfo) | 获取文本配置信息中避让信息的可写借用视图，不分配新对象，不转移所有权。 <br> <br> 使用场景：当需要读取已设置的避让信息时调用此函数。 <br> <br> 使用后效果：avoidInfo指向config内嵌的避让信息，通过该视图修改信息会同步更新config。 <br> <br> 内存管理：avoidInfo返回config内嵌的[InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md)的可写借用视图，不分配新对象， 不转移所有权。不可调用[OH_TextAvoidInfo_Destroy](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy)或free释放该视图。 <br> <br> 生命周期：视图仅在config有效期间有效。若config由回调提供，视图仅在该回调执行期间有效。 不可调用OH_TextAvoidInfo_Destroy或free释放该视图。 |
| [InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig \*config, int32_t \*start, int32_t \*end)](#oh_textconfig_getselection) | 获取文本配置信息中的选区范围信息。 <br> <br>使用场景：当需要读取已设置的选区范围时调用此函数。 |
| [InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig \*config, int32_t \*windowId)](#oh_textconfig_getwindowid) | 获取文本配置信息中所属窗口的窗口id。 <br> <br>使用场景：当需要读取已设置的窗口ID时调用此函数。 |
| [InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig \*config, char16_t \*placeholder, size_t \*length)](#oh_textconfig_getplaceholder) | 获取文本配置信息中的占位符文本信息。此接口采用两步调用策略：第一次调用时以NULL作为placeholder参数，length将返回实际占 位文本长度；根据返回的长度分配足够内存后第二次调用获取完整内容。 <br> <br>使用场景：当需要读取已设置的占位符文本时调用此函数。 <br> <br>使用后效果：调用成功后，placeholder中将包含完整的占位文本内容，length返回实际长度。 |
| [InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig \*config, char16_t \*abilityName, size_t \*length)](#oh_textconfig_getabilityname) | 获取文本配置信息中的abilityName信息。此接口采用两步调用策略：第一次调用时以NULL作为abilityName参数，length将返回实际 abilityName长度；根据返回的长度分配足够内存后第二次调用获取完整内容。 <br> <br>使用场景：当需要读取已设置的abilityName时调用此函数。 <br> <br>使用后效果：调用成功后，abilityName中将包含完整的abilityName内容，length返回实际长度。 |
| [InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig \*config, bool \*consumeKeyEvents)](#oh_textconfig_getconsumekeyevents) | 获取文本配置中编辑框是否具有完整处理字母、字符、功能等按键的能力。即读取通过 [OH_TextConfig_SetConsumeKeyEvents](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setconsumekeyevents)设置的按键事件消费能力配置。 <br> <br>使用场景：当需要读取已设置的按键事件处理能力配置时调用此函数，用于判断编辑框是否具备完整消费按键事件的能力。 <br> <br>使用后效果：调用成功后，consumeKeyEvents将返回编辑框的按键事件处理能力状态。true表示编辑框具备完整处理按键事件的能 力，输入法框架将跳过对字母、字符、功能等按键的处理；false表示编辑框不具备此能力，按键事件将由输入法框架处理。 |

## 函数说明

### OH_TextConfig_Create()

```c
InputMethod_TextConfig *OH_TextConfig_Create(void)
```

**描述：**

创建一个新的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例。主要用于在[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调中对config参数进行设置操作。 <br> <br>使用场景：当开发者需要在GetTextConfigFunc回调外部预先创建TextConfig对象以准备配置信息时调用此函数。通常config参数由 回调框架提供，开发者直接在回调内设置即可，无需自行创建。 <br> <br>使用后效果：创建成功后返回一个新的TextConfig实例指针，后续可通过Set*接口设置配置属性。 <br> <br>生命周期管理：返回的对象必须通过[OH_TextConfig_Destroy](#oh_textconfig_destroy)销毁。Create与Destroy必须配对使 用，同一个实例只能被销毁一次，未销毁会导致内存泄漏。 <br>

> **说明：**
>
> 由[OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc)回调框架提供的config参数的内存由框架管理，回调返回后自动释放，不可调用Destroy销毁， 仅由OH_TextConfig_Create创建的对象需要自行销毁。

<!--Device-InputMethod_TextConfig *OH_TextConfig_Create(void)--><!--Device-InputMethod_TextConfig *OH_TextConfig_Create(void)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_TextConfig \*](capi-inputmethod-inputmethod-textconfig.md) | 如果创建成功，返回一个指向新创建的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例的指针。如果创建失败，返回NULL，可能的失败原因有内存不足。返回的指针在使用完毕后必须通过[OH_TextConfig_Destroy](capi-inputmethod-text-config-capi-h.md#oh_textconfig_destroy)销毁，销毁后指针应设置为NULL避免误用。 |

### OH_TextConfig_Destroy()

```c
void OH_TextConfig_Destroy(InputMethod_TextConfig *config)
```

**描述：**

销毁一个[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例。销毁后config指针不可再使用，建议将指针设置为NULL避免误用。 <br> <br>使用场景：当应用不再需要TextConfig对象时调用此函数释放资源。 <br> <br>使用后效果：config对象将被释放，其内部资源被回收，此后不可再通过config指针调用任何函数。 <br> <br>生命周期管理：与[OH_TextConfig_Create](#oh_textconfig_create)配对使用。同一个实例只能被销毁一次，不可重复销毁。若 config为NULL，函数不做任何处理。 <br>仅可销毁独立创建的对象。框架回调提供的是借用对象，即使在回调执行期间也不可销毁。 对借用对象或未注册对象的销毁请求会被拒绝并记录日志。

<!--Device-void OH_TextConfig_Destroy(InputMethod_TextConfig *config)--><!--Device-void OH_TextConfig_Destroy(InputMethod_TextConfig *config)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，表示指向即将被销毁的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例的指针。若传入NULL，函数不做任何处理，不会导 致崩溃。销毁后该指针失效，建议设置为NULL。注意：由GetTextConfigFunc回调框架提供的config参数的内存由框架管理，回调返回后自动释 放，不可在回调内部或外部调用Destroy销毁。 |

### OH_TextConfig_SetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)
```

**描述：**

设置文本配置信息中的输入框类型。输入法框架将根据此类型调整键盘布局。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的输入类型，或在创建TextConfig后预先设置输入类型。 <br> <br>使用后效果：设置成功后，输入法框架将据此切换对应的键盘布局（如文本键盘、数字键盘等）。 <br> <br>前置条件：config须为有效的InputMethod_TextConfig实例指针。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例的指针。不可为NULL，若传入NULL将返回 IME_ERR_NULL_POINTER。 |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) inputType | 输入参数，输入框的输入类型。取值范围：[InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype)枚举值，如 IME_TEXT_INPUT_TYPE_TEXT、IME_TEXT_INPUT_TYPE_NUMBER、IME_TEXT_INPUT_TYPE_PHONE等。使用后效果：不同类型将触发输入法切换到 不同的键盘布局。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>IME_ERR_OK = 0：表示成功。</li> <li>IME_ERR_PARAMCHECK = 401：对象句柄未注册或已失效。</li> <li>IME_ERR_NULL_POINTER = 12802000：非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)
```

**描述：**

设置文本配置信息中的回车键功能类型。输入法框架将据此调整回车键的显示标签和功能。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的回车键类型。 <br> <br>使用后效果：设置成功后，输入法键盘上的回车键将显示对应的标签（如"搜索"、"完成"等）并执行对应功能。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL。 |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enterKeyType | 输入参数，回车键功能类型。取值范围：[InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype)枚举值。使用后效果：不同类型对应不 同的回车键行为和显示标签。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetPreviewTextSupport()

```c
InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)
```

**描述：**

将预上屏支持情况设置到文本配置信息中。预上屏是输入法的候选文本展示功能，设置supported为true后输入法将启用预上屏功能。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框是否支持预上屏功能。 <br> <br>使用后效果：设置为true后，输入法将启用预上屏功能，通过SetPreviewTextFunc回调向编辑框发送预上屏文本；设置为false后，输 入法不使用预上屏功能。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL。 |
| bool supported | 输入参数，表示输入框是否支持预上屏。取值范围：true或false。true表示支持预上屏，输入法将使用 SetPreviewTextFunc回调；false表示不支持预上屏。此参数为必需参数， 必须设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)
```

**描述：**

设置文本配置信息中的选中文本范围。用于告知输入法当前编辑框的文本选区状态。 <br> <br>使用场景：在GetTextConfigFunc回调内设置当前编辑框的选区范围。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的选中状态。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL。 |
| int32_t start | 输入参数，所选文本的起始位置（单位：字符偏移量，从0开始计数）。取值原则：start应大于等于0且小于等于end。 |
| int32_t end | 输入参数，所选文本的结束位置（单位：字符偏移量，从0开始计数）。取值原则：end应大于等于start且小于等于文本总长度。无 选中文本时start与end相等表示光标位置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)
```

**描述：**

设置文本配置信息中所属窗口的窗口id。用于标识编辑框所属的应用窗口，输入法据此确定避让区域和候选词窗口定位。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框所属窗口的窗口ID。 <br> <br>使用后效果：设置成功后，输入法将据此确定候选词窗口的定位和避让策略。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL。 |
| int32_t windowId | 输入参数，绑定输入法的应用所属窗口的窗口id。此参数为必需参数，必须设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)
```

**描述：**

设置文本配置信息中的占位符文本信息。占位符文本是编辑框中当无用户输入时显示的提示文本，输入法据此感知编辑框的提示内容。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框的占位符提示文本。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的占位提示内容，可用于上下文分析。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL，若传入NULL将返回IME_ERR_NULL_POINTER。 |
| const char16_t \*placeholder | 输入指针，指向UTF-16编码的双字节字符串。若传NULL指针，则会将占位文本信息设置为空字符串。函数仅读取该数据， 不会修改或释放。 |
| size_t length | 输入参数，placeholder指针指向的UTF-16字符个数（不包含结尾符）。取值范围：0到255。1. 如果长度为0，占位文本信息 会被设置为空字符串。2. UTF-16编码的最大长度为255个字符（ 不包含结尾符），超过255个字符会被截断。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)：<ul> <li>IME_ERR_OK = 0：表示成功。</li> <li>IME_ERR_PARAMCHECK = 401：对象句柄未注册或已失效。</li> <li>IME_ERR_NULL_POINTER = 12802000：非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)
```

**描述：**

设置文本配置信息中的abilityName信息。abilityName用于标识编辑框所属的Ability，输入法据此感知编辑框的业务场景。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框所属Ability的名称。 <br> <br>使用后效果：设置成功后，输入法将据此感知编辑框的业务场景。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的TextConfig实例的指针。不可为NULL。 |
| const char16_t \*abilityName | 输入指针，指向UTF-16编码的双字节字符串。若传NULL指针，则会将abilityName设置为空字符串。函数仅读取该数据。 |
| size_t length | 输入参数，abilityName指针指向的UTF-16字符个数（不包含结尾符）。取值范围：0到127。1. 如果长度为0，abilityName 会被设置为空字符串。2. UTF-16编码的最大长度为127个字符（不包含结尾符），超过127个字符会被截断。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)：<ul> <li>IME_ERR_OK = 0：表示成功。</li> <li>IME_ERR_PARAMCHECK = 401：对象句柄未注册或已失效。</li> <li>IME_ERR_NULL_POINTER = 12802000：非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_SetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)
```

**描述：**

将编辑框是否具有完整处理字母、字符、功能等按键的能力设置到文本配置信息中。当设置为true时，表示编辑框具备完整处理按键事件 的能力，输入法框架将跳过对这些按键的处理；当设置为false时，表示编辑框不具备此能力，按键事件将由输入法框架自行处理。 <br> <br>使用场景：在GetTextConfigFunc回调内设置编辑框是否具有按键事件处理能力。当编辑框已实现完整的按键处理逻辑（如自行处理字 母键、字符键、功能键等）时，应设置为true；否则应设置为false。 <br> <br>使用后效果：设置为true后，输入法框架将跳过对字母、字符、功能等按键的处理，由编辑框自行消费这些按键事件；设置为false 后，输入法框架将自行处理这些按键事件，编辑框不再消费。 <br> <br>前置条件：config须为有效的InputMethod_TextConfig实例指针。

<!--Device-InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)--><!--Device-InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被设置值的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例的指针。不可为NULL，若传入NULL将返回 IME_ERR_NULL_POINTER。 |
| bool consumeKeyEvents | 输入参数，表示编辑框是否具有完整处理字母、字符、功能等按键的能力。取值范围：true或false。true表示编 辑框具备完整处理按键事件的能力，输入法框架将跳过对字母、字符、功能等按键的处理，由编辑框自行消费；false表示编辑框不具备此能力， 按键事件将由输入法框架处理。此参数为必需参数，必须设置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)
```

**描述：**

获取文本配置信息中的输入框类型。 <br> <br>使用场景：当需要读取已设置的输入框类型时调用此函数。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) \*inputType | 输出指针，表示指向[InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype)变量的指针。由调用者分配内存，函数将把输入类型值写入此 地址。不可为NULL。取值范围：[InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype)枚举值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或inputType为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)
```

**描述：**

获取文本配置信息中的回车键功能类型。 <br> <br>使用场景：当需要读取已设置的回车键类型时调用此函数。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) \*enterKeyType | 输出指针，表示指向[InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype)变量的指针。由调用者分配内存。不可为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或enterKeyType为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_IsPreviewTextSupported()

```c
InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)
```

**描述：**

获取文本配置中是否支持预上屏。 <br> <br>使用场景：当需要读取已设置的预上屏支持状态时调用此函数。

<!--Device-InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)--><!--Device-InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| bool \*supported | 输出指针，用于返回是否支持预上屏。由调用者分配内存。不可为NULL。取值范围：true表示支持预上屏，false表示不支 持预上屏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或supported为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetCursorInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)
```

**描述：**

获取文本配置信息中光标信息的可写借用视图，不分配新对象，不转移所有权。 <br> <br>使用场景：当需要读取已设置的光标信息时调用此函数。 <br> <br>使用后效果：cursorInfo指向config内嵌的光标信息，通过该视图修改信息会同步更新config。 <br>生命周期：视图仅在config有效期间有效。若config由回调提供，视图仅在该回调执行期间有效。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) \*\*cursorInfo | [out] 输出双指针，不可为NULL。返回config内嵌的[InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md)的可写借用视图。 不可调用[OH_CursorInfo_Destroy](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy)或free释放该视图，也不可在config失效后继续访问。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或cursorInfo为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetTextAvoidInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)
```

**描述：**

获取文本配置信息中避让信息的可写借用视图，不分配新对象，不转移所有权。 <br> <br> 使用场景：当需要读取已设置的避让信息时调用此函数。 <br> <br> 使用后效果：avoidInfo指向config内嵌的避让信息，通过该视图修改信息会同步更新config。 <br> <br> 内存管理：avoidInfo返回config内嵌的[InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md)的可写借用视图，不分配新对象， 不转移所有权。不可调用[OH_TextAvoidInfo_Destroy](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy)或free释放该视图。 <br> <br> 生命周期：视图仅在config有效期间有效。若config由回调提供，视图仅在该回调执行期间有效。 不可调用OH_TextAvoidInfo_Destroy或free释放该视图。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | [in] 输入指针，表示文本配置信息。不可为NULL。 |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) \*\*avoidInfo | [out] 输出双指针，不可为NULL。返回config内嵌的[InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md)的可写借用视图。 不可调用[OH_TextAvoidInfo_Destroy](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy)或free释放该视图，也不可在config失效后继续访问。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或avoidInfo为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)
```

**描述：**

获取文本配置信息中的选区范围信息。 <br> <br>使用场景：当需要读取已设置的选区范围时调用此函数。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| int32_t \*start | 输出指针，所选文本的起始位置（单位：字符偏移量）。由调用者分配内存。不可为NULL。 |
| int32_t \*end | 输出指针，所选文本的结束位置（单位：字符偏移量）。由调用者分配内存。不可为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config、start或end为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)
```

**描述：**

获取文本配置信息中所属窗口的窗口id。 <br> <br>使用场景：当需要读取已设置的窗口ID时调用此函数。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| int32_t \*windowId | 输出指针，绑定输入法的应用所属窗口的窗口id。由调用者分配内存。不可为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或windowId为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)
```

**描述：**

获取文本配置信息中的占位符文本信息。此接口采用两步调用策略：第一次调用时以NULL作为placeholder参数，length将返回实际占 位文本长度；根据返回的长度分配足够内存后第二次调用获取完整内容。 <br> <br>使用场景：当需要读取已设置的占位符文本时调用此函数。 <br> <br>使用后效果：调用成功后，placeholder中将包含完整的占位文本内容，length返回实际长度。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| char16_t \*placeholder | 输出指针，用于存放占位文本信息，该指针内存由调用者分配和维护。采用两步调用策略：第一次可传NULL获取实际长 度；第二次传已分配的足够内存获取完整内容。最大支持255个UTF-16字符（不含结尾符），分配时建议预留length+1个元素空间以包含结尾 符。 |
| size_t \*length | 输入/输出指针，占位文本信息长度（单位：UTF-16字符个数，不包含结尾符）。作为入参时，表示placeholder指向的内存可 用长度（最大支持255个字符）；作为出参时，表示实际的占位文本长度。 不可为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)：<ul> <li>IME_ERR_OK = 0：表示成功。</li> <li>IME_ERR_PARAMCHECK = 401：参数检查失败，可能是placeholder为NULL或length不足，此时length会被设置为实际长度；也可能是对象句柄未注册或已失效。</li> <li>IME_ERR_NULL_POINTER = 12802000：非预期的空指针，config或length为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)
```

**描述：**

获取文本配置信息中的abilityName信息。此接口采用两步调用策略：第一次调用时以NULL作为abilityName参数，length将返回实际 abilityName长度；根据返回的长度分配足够内存后第二次调用获取完整内容。 <br> <br>使用场景：当需要读取已设置的abilityName时调用此函数。 <br> <br>使用后效果：调用成功后，abilityName中将包含完整的abilityName内容，length返回实际长度。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的TextConfig实例的指针。不可为NULL。 |
| char16_t \*abilityName | 输出指针，用于存放abilityName，该指针内存由调用者分配和维护。采用两步调用策略：第一次可传NULL获取实际长 度；第二次传已分配的足够内存获取完整内容。最大支持127个UTF-16字符（ 不含结尾符），分配时建议预留length+1个元素空间。 |
| size_t \*length | 输入/输出指针，abilityName长度（单位：UTF-16字符个数，不包含结尾符）。作为入参时，表示abilityName指向的内存可 用长度（最大支持127个字符）；作为出参时， 表示实际的abilityName长度。不可为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)：<ul> <li>IME_ERR_OK = 0：表示成功。</li> <li>IME_ERR_PARAMCHECK = 401：参数检查失败，或对象句柄未注册或已失效。</li> <li>IME_ERR_NULL_POINTER = 12802000：非预期的空指针。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_TextConfig_GetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)
```

**描述：**

获取文本配置中编辑框是否具有完整处理字母、字符、功能等按键的能力。即读取通过 [OH_TextConfig_SetConsumeKeyEvents](capi-inputmethod-text-config-capi-h.md#oh_textconfig_setconsumekeyevents)设置的按键事件消费能力配置。 <br> <br>使用场景：当需要读取已设置的按键事件处理能力配置时调用此函数，用于判断编辑框是否具备完整消费按键事件的能力。 <br> <br>使用后效果：调用成功后，consumeKeyEvents将返回编辑框的按键事件处理能力状态。true表示编辑框具备完整处理按键事件的能 力，输入法框架将跳过对字母、字符、功能等按键的处理；false表示编辑框不具备此能力，按键事件将由输入法框架处理。

<!--Device-InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)--><!--Device-InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) \*config | 输入指针，指向即将被获取值的[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)实例的指针。不可为NULL，若传入NULL将返回 IME_ERR_NULL_POINTER。 |
| bool \*consumeKeyEvents | 输出指针，用于返回编辑框是否具有完整处理字母、字符、功能等按键的能力。由调用者分配内存。不可为NULL。 取值范围：true表示编辑框具备完整处理按键事件的能力，输入法框架将跳过对字母、 字符、功能等按键的处理；false表示编辑框不具备此能力，按键事件将由输入法框架处理。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针，config或consumeKeyEvents为NULL。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |


