# inputmethod_attach_options_capi.h

## 概述

输入法绑定选项的头文件，提供AttachOptions实例的创建、销毁与属性读写方法。AttachOptions用于配置绑定输入法时的行为参数， 如是否显示键盘（showKeyboard）和请求键盘的原因（requestKeyboardReason），是调用Attach时的必要参数。Create/Destroy必须配对。 <br> <br>功能：创建和管理InputMethod_AttachOptions实例，支持配置绑定时是否显示键盘（showKeyboard）以及触发输入法拉起的场景原 因（requestKeyboardReason）。AttachOptions是调用OH_InputMethodController_Attach时的必要参数，用于控制绑定输入法服务时的初 始行为。 <br> <br>使用场景：在应用绑定输入法服务前，创建AttachOptions配置绑定行为： <br>- showKeyboard=true时，绑定时自动拉起键盘，适用于输入框获得焦点后需要立即输入的场景。 <br>- showKeyboard=false时，绑定时不拉起键盘，适用于需要先建立交互通道但暂不输入的场景（如搜索框先绑定输入法，等用户点击 后再拉起键盘）。 <br>- requestKeyboardReason用于标识触发输入法拉起的原因（如鼠标点击、触摸事件等），帮助系统识别输入场景以提供更好的用户体 验。 <br> <br>使用后效果：创建AttachOptions后，将其传入Attach函数，Attach函数将读取其中的配置来决定绑定行为。Attach完成后， AttachOptions可销毁，因为配置信息已被读取。

**引用文件：** <inputmethod/inputmethod_attach_options_capi.h>

**库：** libohinputmethod.so

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**相关模块：** [InputMethod](capi-ime-kit-inputmethod.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) | InputMethod_AttachOptions | 输入法绑定选项，用于在绑定输入法时携带相关配置。这是一个不透明类型（opaque type），调用者不可直接访问其成员变量，只能通 过本头文件提供的函数操作。 <br> <br>用途：作为OH_InputMethodController_Attach和OH_InputMethodController_AttachWithUIContext的必要参数，用于配置绑定 输入法时的行为选项，包括： <br>- 是否在绑定时自动显示键盘（showKeyboard）：控制绑定完成后键盘是否立即弹出。 <br>- 请求键盘的原因（requestKeyboardReason）：标识触发输入法拉起的场景原因（如触摸点击、鼠标点击或应用主动调用），帮助系 统优化输入体验。 <br> <br>使用场景： <br>- showKeyboard=true：适用于输入框获得焦点后需要立即输入的场景（如文本编辑框），绑定后键盘自动弹出。 <br>- showKeyboard=false：适用于先建立交互通道但暂不需要键盘的场景（如搜索框），绑定后键盘不弹出，后续通过ShowKeyboard主 动拉起。 <br>- requestKeyboardReason：适用于需要向系统说明触发输入法的场景原因，帮助系统选择合适的输入策略。 <br> <br>与其他结构体的关系： <br>- InputMethod_AttachOptions是OH_InputMethodController_Attach和OH_InputMethodController_AttachWithUIContext的 必要参数之一。Attach函数同时需要InputMethod_TextEditorProxy和InputMethod_AttachOptions两个参数。 <br>- InputMethod_AttachOptions中的requestKeyboardReason使用InputMethod_RequestKeyboardReason枚举类型，该枚举定义在 [inputmethod_types_capi.h](capi-inputmethod-types-capi-h.md)中。 <br>- OH_InputMethodProxy_ShowTextInput函数也接受InputMethod_AttachOptions作为参数，用于在已绑定的状态下重新请求显示 键盘并指定请求原因。 <br> <br>句柄与所有权：仅可使用本API创建的有效句柄或框架提供的借用句柄；仅可销毁独立创建的对象。 回调提供的对象和TextConfig的子对象视图均为借用对象。访问接口对未注册或已失效的句柄返回IME_ERR_PARAMCHECK， NULL参数仍按原有规则返回错误。 <br>保护边界：生命周期检查不保证对象成员的线程安全，也不能在地址复用后识别所有失效地址。 对象销毁后应将指针置空；不得在回调结束后保留回调对象。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [InputMethod_AttachOptions \*OH_AttachOptions_Create(bool showKeyboard)](#oh_attachoptions_create) | 创建一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，适用于仅需控制键盘显示状态的简单场景。 如需同时指定触发输入法拉起的场景原因，建议使用[OH_AttachOptions_CreateWithRequestKeyboardReason](#oh_attachoptions_createwithrequestkeyboardreason)。 <br> <br>配对调用：必须与[OH_AttachOptions_Destroy](#oh_attachoptions_destroy)配对调用，OH_AttachOptions_Create创建的对象 必须通过OH_AttachOptions_Destroy销毁，否则会导致内存泄漏。 <br> <br>生命周期管理： <br>- 创建后可多次读取（IsShowKeyboard）。 <br>- 将options传入Attach函数后，Attach函数将读取配置信息。Attach完成后options可立即销毁，因为配置已被读取。 <br>- 不可将已销毁的options再次使用。 |
| [InputMethod_AttachOptions \*OH_AttachOptions_CreateWithRequestKeyboardReason(bool showKeyboard, InputMethod_RequestKeyboardReason requestKeyboardReason)](#oh_attachoptions_createwithrequestkeyboardreason) | 创建一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，同时指定键盘显示状态和请求键盘的原因。 requestKeyboardReason参数用于标识触发输入法拉起的场景原因，帮助系统识别输入场景以提供更好的用户体验。 <br> <br>配对调用：必须与[OH_AttachOptions_Destroy](#oh_attachoptions_destroy)配对调用，Create创建的对象必须通过 OH_AttachOptions_Destroy销毁。 <br> <br>生命周期管理：与OH_AttachOptions_Create一致。创建后可多次读取，Attach完成后可立即销毁。 |
| [void OH_AttachOptions_Destroy(InputMethod_AttachOptions \*options)](#oh_attachoptions_destroy) | 销毁一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，释放由OH_AttachOptions_Create函数分配的内存资源。 该方法与OH_AttachOptions_Create和OH_AttachOptions_CreateWithRequestKeyboardReason配对使用。 <br> <br>配对调用：必须与OH_AttachOptions_Create或OH_AttachOptions_CreateWithRequestKeyboardReason配对调用。每个 OH_AttachOptions_Create创建的实例必须且只能调用一次OH_AttachOptions_Destroy。 <br> <br>生命周期管理： <br>- OH_AttachOptions_Destroy后，options指针不再有效，不可继续使用。 <br>- 不可对同一个options指针调用两次OH_AttachOptions_Destroy，否则会导致重复释放（double-free）。 <br>- 建议在Attach成功后立即调用OH_AttachOptions_Destroy，因为Attach已读取完配置信息。 |
| [InputMethod_ErrorCode OH_AttachOptions_IsShowKeyboard(InputMethod_AttachOptions \*options, bool \*showKeyboard)](#oh_attachoptions_isshowkeyboard) | 从[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)中获取是否显示键盘的值。 <br> <br>前置条件：options必须是通过OH_AttachOptions_Create函数创建的有效实例，showKeyboard必须指向有效的bool变量。 |
| [InputMethod_ErrorCode OH_AttachOptions_GetRequestKeyboardReason(InputMethod_AttachOptions \*options, int \*requestKeyboardReason)](#oh_attachoptions_getrequestkeyboardreason) | 从[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)中获取请求键盘输入的原因。 <br> <br>前置条件：options必须是通过OH_AttachOptions_CreateWithRequestKeyboardReason创建的实例 （通过OH_AttachOptions_Create创建的实例的requestKeyboardReason默认值为IME_REQUEST_REASON_NONE）。 requestKeyboardReason必须指向有效的InputMethod_RequestKeyboardReason变量。 |

## 函数说明

### OH_AttachOptions_Create()

```c
InputMethod_AttachOptions *OH_AttachOptions_Create(bool showKeyboard)
```

**描述：**

创建一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，适用于仅需控制键盘显示状态的简单场景。 如需同时指定触发输入法拉起的场景原因，建议使用[OH_AttachOptions_CreateWithRequestKeyboardReason](#oh_attachoptions_createwithrequestkeyboardreason)。 <br> <br>配对调用：必须与[OH_AttachOptions_Destroy](#oh_attachoptions_destroy)配对调用，OH_AttachOptions_Create创建的对象 必须通过OH_AttachOptions_Destroy销毁，否则会导致内存泄漏。 <br> <br>生命周期管理：<br>

- 创建后可多次读取（IsShowKeyboard）。<br>
- 将options传入Attach函数后，Attach函数将读取配置信息。Attach完成后options可立即销毁，因为配置已被读取。<br>
- 不可将已销毁的options再次使用。

<!--Device-InputMethod_AttachOptions *OH_AttachOptions_Create(bool showKeyboard)--><!--Device-InputMethod_AttachOptions *OH_AttachOptions_Create(bool showKeyboard)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool showKeyboard | 输入参数，表示绑定时是否显示键盘。 <br>**含义/功能：** 控制Attach绑定输入法时是否自动拉起键盘面板。 <br>**使用场景：** true适用于输入框获得焦点后需要立即输入的场景（如文本编辑框）；false适用于先建立交互通道但暂不需要键盘的 场景（如搜索框，等用户主动点击后再拉起键盘）。 <br>**使用后效果：** showKeyboard=true时，绑定成功后键盘将自动弹出；showKeyboard=false时，绑定成功后键盘不弹出， 需后续通过OH_InputMethodProxy_ShowKeyboard主动拉起。 <br>**取值范围：** true或false。 <br>**默认值：** 无默认值，调用者必须显式指定。 <br>**取值原则：** 根据业务场景决定。需要立即输入的场景设为true；需要延迟拉起键盘的场景设为false，后续通过ShowKeyboard主 动拉起。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_AttachOptions \*](capi-inputmethod-inputmethod-attachoptions.md) | 返回指针类型。<br>**创建成功：** 返回一个指向新创建的InputMethod_AttachOptions实例的指针，该指针有效且可用于后续操作。<br>**创建失败：** 返回NULL，可能的失败原因包括应用地址空间满（内存不足）。<br>**NULL判断：** 调用者必须在使用返回值前检查是否为NULL，若为NULL则不可使用该指针，应排查内存状况或稍后重试。<br>**内存管理：** 返回的指针由Create函数内部分配内存，调用者需通过OH_AttachOptions_Destroy释放，不可使用free()或其他方式释放。 |

### OH_AttachOptions_CreateWithRequestKeyboardReason()

```c
InputMethod_AttachOptions *OH_AttachOptions_CreateWithRequestKeyboardReason(bool showKeyboard, InputMethod_RequestKeyboardReason requestKeyboardReason)
```

**描述：**

创建一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，同时指定键盘显示状态和请求键盘的原因。 requestKeyboardReason参数用于标识触发输入法拉起的场景原因，帮助系统识别输入场景以提供更好的用户体验。 <br> <br>配对调用：必须与[OH_AttachOptions_Destroy](#oh_attachoptions_destroy)配对调用，Create创建的对象必须通过 OH_AttachOptions_Destroy销毁。 <br> <br>生命周期管理：与OH_AttachOptions_Create一致。创建后可多次读取，Attach完成后可立即销毁。

<!--Device-InputMethod_AttachOptions *OH_AttachOptions_CreateWithRequestKeyboardReason(bool showKeyboard, InputMethod_RequestKeyboardReason requestKeyboardReason)--><!--Device-InputMethod_AttachOptions *OH_AttachOptions_CreateWithRequestKeyboardReason(bool showKeyboard, InputMethod_RequestKeyboardReason requestKeyboardReason)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool showKeyboard | 输入参数，表示绑定时是否显示键盘。含义/功能、使用场景、使用后效果、取值范围、取值原则与 OH_AttachOptions_Create中的showKeyboard参数一致。 |
| [InputMethod_RequestKeyboardReason](capi-inputmethod-types-capi-h.md#inputmethod_requestkeyboardreason) requestKeyboardReason | 输入参数，表示请求键盘输入的原因。 <br>**含义/功能：** 标识触发输入法拉起的场景原因，用于帮助系统识别输入场景并优化用户体验。 <br>**使用场景：** 当应用需要告知系统为何拉起键盘时使用，例如区分用户通过鼠标点击、触摸事件还是应用主动调用API触发输入法。 <br>**使用后效果：** 系统可根据此原因调整输入法行为（如选择合适的键盘布局或输入模式）。 <br>**取值范围：** [InputMethod_RequestKeyboardReason](capi-inputmethod-types-capi-h.md#inputmethod_requestkeyboardreason)枚举值，包括： <br>- IME_REQUEST_REASON_NONE (0)：无特定原因。 <br>- IME_REQUEST_REASON_MOUSE (1)：通过鼠标点击触发。 <br>- IME_REQUEST_REASON_TOUCH (2)：通过触摸事件触发。 <br>- IME_REQUEST_REASON_OTHER (20)：其他原因（应用主动调用API等）。 <br>**取值原则：** 根据实际触发场景选择对应的枚举值。用户通过触摸输入框触发时使用IME_REQUEST_REASON_TOUCH；通过鼠标点击 触发时使用IME_REQUEST_REASON_MOUSE； 应用内部逻辑主动触发时使用IME_REQUEST_REASON_OTHER。 <br>**规格限制：** 仅支持上述枚举值，传入其他值可能导致未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_AttachOptions \*](capi-inputmethod-inputmethod-attachoptions.md) | 返回指针类型。<br>**创建成功：** 返回一个指向新创建的InputMethod_AttachOptions实例的指针。<br>**创建失败：** 返回NULL，可能的失败原因有应用地址空间满（内存不足）。<br>**NULL判断：** 调用者必须在使用返回值前检查是否为NULL，若为NULL则不可使用该指针。<br>**内存管理：** 返回的指针由Create函数内部分配内存，调用者需通过OH_AttachOptions_Destroy释放，不可使用free()或其他方式释放。 |

### OH_AttachOptions_Destroy()

```c
void OH_AttachOptions_Destroy(InputMethod_AttachOptions *options)
```

**描述：**

销毁一个[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)实例，释放由OH_AttachOptions_Create函数分配的内存资源。 该方法与OH_AttachOptions_Create和OH_AttachOptions_CreateWithRequestKeyboardReason配对使用。 <br> <br>配对调用：必须与OH_AttachOptions_Create或OH_AttachOptions_CreateWithRequestKeyboardReason配对调用。每个 OH_AttachOptions_Create创建的实例必须且只能调用一次OH_AttachOptions_Destroy。 <br> <br>生命周期管理：<br>

- OH_AttachOptions_Destroy后，options指针不再有效，不可继续使用。<br>
- 不可对同一个options指针调用两次OH_AttachOptions_Destroy，否则会导致重复释放（double-free）。<br>
- 建议在Attach成功后立即调用OH_AttachOptions_Destroy，因为Attach已读取完配置信息。

<!--Device-void OH_AttachOptions_Destroy(InputMethod_AttachOptions *options)--><!--Device-void OH_AttachOptions_Destroy(InputMethod_AttachOptions *options)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) \*options | 输入指针，表示即将被销毁的InputMethod_AttachOptions实例。 <br>**含义/功能：** 指定要销毁的AttachOptions实例，OH_AttachOptions_Destroy将释放该实例占用的内存资源。 <br>**使用场景：** 在AttachOptions不再需要时调用，典型时机为Attach绑定完成后。 <br>**使用后效果：** options指向的内存被释放，该指针不再有效。 <br>**NULL指针处理：** 若options为NULL，OH_AttachOptions_Destroy函数不做任何操作（安全处理），不会导致崩溃。但建议调用 者避免传入NULL， 因为这意味着OH_AttachOptions_Create失败未被正确处理。 <br>**内存释放责任：** 由调用者负责在适当时机调用OH_AttachOptions_Destroy释放内存。 |

### OH_AttachOptions_IsShowKeyboard()

```c
InputMethod_ErrorCode OH_AttachOptions_IsShowKeyboard(InputMethod_AttachOptions *options, bool *showKeyboard)
```

**描述：**

从[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)中获取是否显示键盘的值。 <br> <br>前置条件：options必须是通过OH_AttachOptions_Create函数创建的有效实例，showKeyboard必须指向有效的bool变量。

<!--Device-InputMethod_ErrorCode OH_AttachOptions_IsShowKeyboard(InputMethod_AttachOptions *options, bool *showKeyboard)--><!--Device-InputMethod_ErrorCode OH_AttachOptions_IsShowKeyboard(InputMethod_AttachOptions *options, bool *showKeyboard)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) \*options | 输入指针，表示被读取值的InputMethod_AttachOptions实例。 <br>**含义/功能：** 指定要从哪个AttachOptions实例中读取showKeyboard属性。 <br>**NULL指针处理：** 不可为NULL，传入NULL将返回IME_ERR_NULL_POINTER。 <br>**前提条件：** 必须通过OH_AttachOptions_Create函数创建的有效实例。 |
| bool \*showKeyboard | 输出指针，表示从InputMethod_AttachOptions中获取的是否显示键盘的值。 <br>**含义/功能：** 用于接收showKeyboard属性的值。true表示绑定完成时需要显示键盘；false表示绑定完成时不需要显示键盘。 <br>**使用场景：** 需要查询AttachOptions的键盘显示配置时使用，如Attach前确认配置、调试时验证配置等。 <br>**NULL指针处理：** 不可为NULL，传入NULL将返回IME_ERR_NULL_POINTER。调用者需确保showKeyboard指向有效的bool变量。 <br>**内存分配责任：** 由调用者分配bool变量的内存，IsShowKeyboard仅写入值，不分配内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。*showKeyboard已被赋值为正确的布尔值。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针。表示options或showKeyboard为空指针，调用前需确保这两个参数已正确初始化且不为NULL。</li> <li>**错误处理建议：** 若返回IME_ERR_NULL_POINTER，检查options和showKeyboard是否为有效指针；若返回IME_ERR_OK，*showKeyboard即为正确的配置值。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |

### OH_AttachOptions_GetRequestKeyboardReason()

```c
InputMethod_ErrorCode OH_AttachOptions_GetRequestKeyboardReason(InputMethod_AttachOptions *options, int *requestKeyboardReason)
```

**描述：**

从[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)中获取请求键盘输入的原因。 <br> <br>前置条件：options必须是通过OH_AttachOptions_CreateWithRequestKeyboardReason创建的实例 （通过OH_AttachOptions_Create创建的实例的requestKeyboardReason默认值为IME_REQUEST_REASON_NONE）。 requestKeyboardReason必须指向有效的InputMethod_RequestKeyboardReason变量。

<!--Device-InputMethod_ErrorCode OH_AttachOptions_GetRequestKeyboardReason(InputMethod_AttachOptions *options, int *requestKeyboardReason)--><!--Device-InputMethod_ErrorCode OH_AttachOptions_GetRequestKeyboardReason(InputMethod_AttachOptions *options, int *requestKeyboardReason)-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) \*options | 输入指针，表示被读取值的InputMethod_AttachOptions实例。 <br>**含义/功能：** 指定要从哪个AttachOptions实例中读取requestKeyboardReason属性。 <br>**NULL指针处理：** 不可为NULL，传入NULL将返回IME_ERR_NULL_POINTER。 <br>**前提条件：** 必须通过OH_AttachOptions_Create函数创建的有效实例。若实例通过OH_AttachOptions_Create （而非CreateWithRequestKeyboardReason）创建，读取的requestKeyboardReason默认值为IME_REQUEST_REASON_NONE。 |
| int \*requestKeyboardReason | 输出指针，表示请求键盘输入的原因。 <br>**含义/功能：** 输出参数，用于获取触发输入法拉起的场景原因枚举值。 <br>**使用场景：** 需要查询AttachOptions的请求键盘原因配置时使用。 <br>**取值范围：** 输出值为[InputMethod_RequestKeyboardReason](capi-inputmethod-types-capi-h.md#inputmethod_requestkeyboardreason)枚举：IME_REQUEST_REASON_NONE(0)、 IME_REQUEST_REASON_MOUSE(1)、IME_REQUEST_REASON_TOUCH(2)、IME_REQUEST_REASON_OTHER(20)。 <br>**NULL指针处理：** 不可为NULL，传入NULL将返回IME_ERR_NULL_POINTER。调用者需确保requestKeyboardReason指向有效的变 量。 <br>**内存分配责任：** 由调用者分配变量的内存，GetRequestKeyboardReason仅写入值，不分配内存。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | 返回一个特定的错误码。<ul> <li>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 表示成功。*requestKeyboardReason已被赋值为正确的枚举值。</li> <li>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 对象句柄未注册或已失效。</li> <li>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - 非预期的空指针。表示options或requestKeyboardReason为空指针，调用前需确保这两个参数已正确初始化且不为NULL。</li> <li>**错误处理建议：** 若返回IME_ERR_NULL_POINTER，检查options和requestKeyboardReason是否为有效指针；若返回IME_ERR_OK，*requestKeyboardReason即为正确的配置值。</li> <li>具体错误码可以参考[InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode)。</li> </ul> |


