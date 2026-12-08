# ui_event_injection.h

## 概述

声明供应用内智能体和UI自动化使用的接口，用于向指定UI节点注入控制命令。

**引用文件：** <arkui/ui_event_injection.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](#oh_arkui_nativemodule_uieventinjection_resultcode) | OH_ArkUI_NativeModule_UIEventInjection_ResultCode | 枚举UI事件注入的结果码。<br> 所有注入接口共用此枚举，包括宽松交互注入（非精确）和面向指定组件的精确注入。 非零结果码表示执行失败，其具体值表示失败原因。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void \*userData)](#oh_arkui_nativemodule_uieventinjectioncallback) | OH_ArkUI_NativeModule_UIEventInjectionCallback | 注入完成回调。<br> 用于通知命令的派发结果和组件对命令的即时处理结果，不等待组件延迟效果或渲染完成。 每个已受理请求在注入函数返回后，在原UI线程恰好回调一次。不同UI线程上的回调不保证全局串行执行。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper \*command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void \*userData)](#oh_arkui_nativemodule_uieventinjectrelaxedinteraction) | - | 异步向UI注入宽松的交互命令。<br> 该命令表达了一个高层次的交互意图(点击、content_switch、scroll、backpress、 或关键)，而不针对特定的组件；系统根据 模式。<br> 该命令由使用创建的{@链接OH_ArkUI_NativeModule_UIJsonWrapper}对象携带 {@链接OH_ArkUI_NativeModule_UIJsonWrapper_Create}。命令负载的顶层结构是：<br> { "schemaVersion": 1, "cmd": { "type": "<命令类型>","mode":"<执行模式>","action_info":{...}}}<br> 命令特定的参数如下；除非标记为必需，否则action_info字段 可选： -单击：模式（可选，默认为“auto”）;action_info.坐标与x1和y1（都是必需的）。 - content_switch: mode必须为“target”；action_info.count必须为正整数(可选， default 1); action_info.direct（"前向"\|"后向"，可选，默认"前向"）； 带有x和y的action_info.codices.pos（必需）。 - scroll：模式（可选，默认为“auto”）;action_info.direct(“向前”\|“向后”\|“向左”<br>\| "right" \| "up" \| "down"，可选，默认"forward";action_info.mote，非负 物理像素值（可选，默认为窗口高度的三分之一）;action_info.坐标 其中x1和y1是必需的，x2和y2是可选的。 - backpress：无参数。 - key: action_info.code，密钥的虚拟密钥代码，必须是有效的密钥代码 （必填项）。<br> 所有位置坐标都是相对于窗口的，以物理像素（px）为单位。如果需要 字段缺失或值超出其有效范围， 返回RKUI_ERROR_CODE_PARAM_INVALID。<br> 这个函数是线程安全的，可以从任何线程调用，不会阻塞调用者，并且是 而不是async-signal-safe。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper \*command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void \*userData)](#oh_arkui_nativemodule_uieventinjectcompositecommand) | - | 向目标UI节点异步注入控制命令。<br> 本接口不提供取消操作或固定的完成超时，完成依赖UI线程的任务处理。 调用方等待超时不会取消已受理请求。 实例销毁不会取消已受理请求的完成回调。 |

## 枚举类型说明

### OH_ArkUI_NativeModule_UIEventInjection_ResultCode

```c
enum OH_ArkUI_NativeModule_UIEventInjection_ResultCode
```

**描述：**

枚举UI事件注入的结果码。<br> 所有注入接口共用此枚举，包括宽松交互注入（非精确）和面向指定组件的精确注入。 非零结果码表示执行失败，其具体值表示失败原因。

<!--Device-enum OH_ArkUI_NativeModule_UIEventInjection_ResultCode--><!--Device-enum OH_ArkUI_NativeModule_UIEventInjection_ResultCode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_SUCCESS = 0 | 注入的命令执行成功。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_SUCCESS = 0--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_SUCCESS = 0-End--> |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_TARGET_NOT_FOUND = 1 | 未找到能够响应注入命令的组件或目标。<br> 例如，点击坐标未命中任何组件，或无法定位执行模式所需的目标。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_TARGET_NOT_FOUND = 1--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_TARGET_NOT_FOUND = 1-End--> |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_COMMAND_NOT_SUPPORTED = 2 | 当前UI上下文无法执行该命令。<br> 命令结构有效，但当前UI状态不支持该命令的类型或执行模式。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_COMMAND_NOT_SUPPORTED = 2--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_COMMAND_NOT_SUPPORTED = 2-End--> |
| OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_INTERRUPTED_BY_USER = 3 | 注入的命令被用户操作中断。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_INTERRUPTED_BY_USER = 3--><!--Device-OH_ARKUI_NATIVE_MODULE_UI_EVENT_INJECTION_RESULT_INTERRUPTED_BY_USER = 3-End--> |


## 函数说明

### OH_ArkUI_NativeModule_UIEventInjectionCallback()

```c
typedef void (*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void *userData)
```

**描述：**

注入完成回调。<br> 用于通知命令的派发结果和组件对命令的即时处理结果，不等待组件延迟效果或渲染完成。 每个已受理请求在注入函数返回后，在原UI线程恰好回调一次。不同UI线程上的回调不保证全局串行执行。

<!--Device-typedef void (*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void *userData)--><!--Device-typedef void (*OH_ArkUI_NativeModule_UIEventInjectionCallback)(OH_ArkUI_NativeModule_UIEventInjection_ResultCode result, void *userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode) result | [in] 注入执行的结果码。详情参见 [OH_ArkUI_NativeModule_UIEventInjection_ResultCode](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjection_resultcode)。 |
| void \*userData | [in] 注入时传入的自定义用户数据指针。如果注入时传入NULL，则此处为NULL。 框架仅保存指针值以供此回调使用，不访问该指针指向的数据，也不复制、释放该数据或接管其所有权。 请求受理后，调用方必须保持非NULL数据有效，直到回调返回。 |

### OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)
```

**描述：**

异步向UI注入宽松的交互命令。<br> 该命令表达了一个高层次的交互意图(点击、content_switch、scroll、backpress、 或关键)，而不针对特定的组件；系统根据 模式。<br> 该命令由使用创建的{@链接OH_ArkUI_NativeModule_UIJsonWrapper}对象携带 {@链接OH_ArkUI_NativeModule_UIJsonWrapper_Create}。命令负载的顶层结构是：<br> { "schemaVersion": 1, "cmd": { "type": "<命令类型>","mode":"<执行模式>","action_info":{...}}}<br> 命令特定的参数如下；除非标记为必需，否则action_info字段 可选： -单击：模式（可选，默认为“auto”）;action_info.坐标与x1和y1（都是必需的）。

- content_switch: mode必须为“target”；action_info.count必须为正整数(可选， default 1); action_info.direct（"前向"|"后向"，可选，默认"前向"）； 带有x和y的action_info.codices.pos（必需）。
- scroll：模式（可选，默认为“auto”）;action_info.direct(“向前”|“向后”|“向左”
| "right" | "up" |

"down"，可选，默认"forward";action_info.mote，非负 物理像素值（可选，默认为窗口高度的三分之一）;action_info.坐标 其中x1和y1是必需的，x2和y2是可选的。

- backpress：无参数。
- key: action_info.code，密钥的虚拟密钥代码，必须是有效的密钥代码 （必填项）。<br> 所有位置坐标都是相对于窗口的，以物理像素（px）为单位。如果需要 字段缺失或值超出其有效范围， 返回RKUI_ERROR_CODE_PARAM_INVALID。<br> 这个函数是线程安全的，可以从任何线程调用，不会阻塞调用者，并且是 而不是async-signal-safe。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectRelaxedInteraction(ArkUI_ContextHandle uiContext, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | 【in】指向UI实例的指针。不能为空。 |
| [const OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*command | 【in】配置的JSON命令。它不能为空，并且必须对 呼叫的持续时间。被调用方不保留。 |
| [OH_ArkUI_NativeModule_UIEventInjectionCallback](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback) callback | 【in】可选回调，当注入的命令执行完成时调用一次。 可以为空。 |
| void \*userData | 【in】传递给回调的自定义用户数据。可以为空。框架做了 而不是取得它的所有权；调用者必须保持它有效，直到回调完成。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>RKUI_ERROR_CODE_NO_ERROR如果命令排队成功。</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)如果参数无效或缺少必填字段。</li>如果UI上下文无效，则<li>RKUI_ERROR_CODE_UI_CONTEXT_INVALID。</li> </ul> |

### OH_ArkUI_NativeModule_UIEventInjectCompositeCommand()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)
```

**描述：**

向目标UI节点异步注入控制命令。<br> 本接口不提供取消操作或固定的完成超时，完成依赖UI线程的任务处理。 调用方等待超时不会取消已受理请求。 实例销毁不会取消已受理请求的完成回调。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(ArkUI_ContextHandle uiContext, uint32_t uniqueId, const OH_ArkUI_NativeModule_UIJsonWrapper *command, OH_ArkUI_NativeModule_UIEventInjectionCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) uiContext | [in] UI实例指针，不能为NULL。调用方必须在该实例的UI线程上调用； 检测到线程违规时，将触发致命错误并终止进程。uniqueId必须能够解析为此实例内的节点。 uiContext需在本函数调用期间保持有效。 |
| uint32_t uniqueId | [in] 目标节点的唯一Id。框架在uiContext实例中将此Id解析为对应的节点。 |
| [const OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md) \*command | [in] 命令数据，不能为NULL，由[OH_ArkUI_NativeModule_UIJsonWrapperCreate](capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)创建的 [OH_ArkUI_NativeModule_UIJsonWrapper](capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md)对象承载。命令内容的顶层结构为： {"schemaVersion": 1, "cmd": {"type": "<命令类型>", "action_info": { ... }}} 支持的命令类型、action_info 字段约束及示例，请参见接口开发指南。 函数返回前会在内部复制JSON数据；调用方拥有的command可在本函数返回后销毁。 |
| [OH_ArkUI_NativeModule_UIEventInjectionCallback](capi-ui-event-injection-h.md#oh_arkui_nativemodule_uieventinjectioncallback) callback | [in] 完成回调，不能为NULL；请求受理后，须保持可调用直至回调返回， 即使调用方等待超时也不能提前释放回调资源。 |
| void \*userData | [in] 传递给回调的自定义用户数据指针，可以为NULL。 用户数据由调用方管理。请求受理后，非NULL数据须保持有效直至回调返回，即使调用方等待超时也不能提前释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回0表示请求已受理，执行结果通过callback报告；返回非零值表示请求被拒绝，不执行命令，也不触发回调。<ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 请求已受理。</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) command或callback为NULL、命令数据无效，或命令提交失败。</li> <li>[ARKUI_ERROR_CODE_NODE_NOT_FOUND](capi-error-code-h.md#arkui_errorcode) uniqueId无法解析为uiContext实例内的节点。</li> <li>[ARKUI_ERROR_CODE_UI_CONTEXT_INVALID](capi-error-code-h.md#arkui_errorcode) uiContext为NULL，或对应的UI实例正在销毁或已失效。</li> <li>[ARKUI_ERROR_CODE_COMMAND_UNFINISHED](capi-error-code-h.md#arkui_errorcode) 当前进程中，前一命令对后续请求的限制尚未解除。命令受理后，同一进程内的其他有效请求均返回此错误码。框架在调用完成回调前解除此限制。可在回调中再次提交命令，仍需满足参数和UI线程要求。被拒绝的请求可在限制解除后重试，能否受理仍取决于进程内的其他请求。</li> </ul> |


