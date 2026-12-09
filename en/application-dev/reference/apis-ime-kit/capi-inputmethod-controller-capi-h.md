# inputmethod_controller_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=c8fac2007e9aa828dff9f63e1e598877803f5991 translatedAt=2026-12-07T04:51:06.102Z pushedAt=2026-12-08T06:37:13.380Z nl=1 -->

## Overview

Provides methods for binding and unbinding the input method, serving as the core entry point for interaction between the application and the input method service.

Functions: **OH_InputMethodController_Attach** binds the application to the input method service and establishes a bidirectional interaction channel; **OH_InputMethodController_Detach** unbinds the application from the input method service, closes the interaction channel, and releases related resources.

Use cases: applicable to applications that use the NDK to develop self-drawn text boxes, where the input method service needs to be bound when the application starts or the text box gains focus, and unbound when the application exits or the text box loses focus.

Effect after use: after **OH_InputMethodController_Attach** succeeds, the application can interact with the input method through the returned **InputMethodProxy** (for example, showing or hiding the keyboard and notifying cursor updates). At the same time, the input method can send notifications such as text insertion and deletion to the application through the callbacks of **TextEditorProxy**. After **OH_InputMethodController_Detach**, the interaction channel is closed and **inputMethodProxy** is no longer valid.

**File to include**: <inputmethod/inputmethod_controller_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Function

| Name| Description|
| -- | -- |
| [InputMethod_ErrorCode OH_InputMethodController_Attach(InputMethod_TextEditorProxy *textEditorProxy, InputMethod_AttachOptions *options, InputMethod_InputMethodProxy **inputMethodProxy)](#oh_inputmethodcontroller_attach) | Binds the application to the input method service. It must be called after **TextEditorProxy** and **AttachOptions** are created. After the binding succeeds, **InputMethodProxy** is returned for subsequent interaction. It must be called in pair with **OH_InputMethodController_Detach**. |
| [InputMethod_ErrorCode OH_InputMethodController_AttachWithUIContext(ArkUI_ContextHandle context, InputMethod_TextEditorProxy *textEditorProxy, InputMethod_AttachOptions *options, InputMethod_InputMethodProxy **inputMethodProxy)](#oh_inputmethodcontroller_attachwithuicontext) | Binds the application to the input method service and carries UI context information at the same time. It applies to the scenario of associating the input method with a specific UI page (for example, specifying which page to bind to in a multi-window scenario). It must be called after **TextEditorProxy** and **AttachOptions** are created, and must be called in pair with **OH_InputMethodController_Detach**. |
| [InputMethod_ErrorCode OH_InputMethodController_Detach(InputMethod_InputMethodProxy *inputMethodProxy)](#oh_inputmethodcontroller_detach) | Unbinds the application from the input method service. It must be called after **OH_InputMethodController_Attach** or **AttachWithUIContext**. After unbinding, **inputMethodProxy** is no longer valid and cannot be used further. |
| [InputMethod_ErrorCode OH_InputMethod_InputMethodController_GetCurrentInputMethod(char **bundleName, uint32_t *bundleNameLength, char **abilityName, uint32_t *abilityNameLength)](#oh_inputmethod_inputmethodcontroller_getcurrentinputmethod) | Queries the input method information currently in use. |
| [InputMethod_ErrorCode OH_InputMethodController_InjectText(const char *text, uint32_t textLen)](#oh_inputmethodcontroller_injecttext) | Inserts text into the edit box that currently has focus, is bound to the input method application, and is in the editing state. |

## Function Description

### OH_InputMethodController_Attach()

```c
InputMethod_ErrorCode OH_InputMethodController_Attach(InputMethod_TextEditorProxy *textEditorProxy, InputMethod_AttachOptions *options, InputMethod_InputMethodProxy **inputMethodProxy)
```

**Description**

Binds the application to the input method service and establishes a bidirectional interaction channel between the application and the input method. After the binding succeeds, the application can actively send requests and notifications to the input method through the returned **InputMethodProxy**. At the same time, the input method can send notifications such as text insertion and deletion to the application through the callback functions registered in **TextEditorProxy**.

**Preconditions**
1. An **InputMethod_TextEditorProxy** instance must first be created through **OH_TextEditorProxy_Create**, and necessary callbacks (such as **InsertTextFunc**, **DeleteForwardFunc**, and **GetTextConfigFunc**) must be registered through the **OH_TextEditorProxy_SetXXXFunc** series of functions.
2. An **InputMethod_AttachOptions** instance must first be created through **OH_AttachOptions_Create** or **OH_AttachOptions_CreateWithRequestKeyboardReason**.
3. The callback functions registered in **TextEditorProxy** must be correctly implemented; otherwise, the input method interaction will be incomplete.

Paired call:
- After **OH_InputMethodController_Attach** is called, **OH_InputMethodController_Detach** must be called to unbind after use.
- Failure to call **OH_InputMethodController_Detach** will cause an input method resource leak.
- It is recommended to call **OH_InputMethodController_Detach** in a timely manner when the application exits or the text box no longer needs the input method.

Call sequence:
1. OH_TextEditorProxy_Create → Create a **TextEditorProxy**.
2. OH_TextEditorProxy_SetXXXFunc → Register callback functions.
3. OH_AttachOptions_Create → Create an **AttachOptions**.
4. OH_InputMethodController_Attach → Bind the input method (return an **InputMethodProxy**).
5. OH_InputMethodProxy_ShowKeyboard / NotifyCursorUpdate, etc. → Use input method functions.
6. OH_InputMethodController_Detach → unbind the input method
7. OH_TextEditorProxy_Destroy / OH_AttachOptions_Destroy → Destroy the created object.

Lifecycle management:
- textEditorProxy: managed by the caller. If **OH_InputMethodController_Attach** succeeds, **textEditorProxy** cannot be released before the next **OH_InputMethodController_Attach** or **OH_InputMethodController_Detach** completes; otherwise, invalid memory will be accessed when the input method callback is invoked.
- options: managed by the caller. After **OH_InputMethodController_Attach** completes, options can be destroyed immediately through **OH_AttachOptions_Destroy**, because the **OH_InputMethodController_Attach** process has already read the configuration information in options.
- inputMethodProxy: memory is allocated by the **OH_InputMethodController_Attach** function through the double pointer output parameter. The caller must maintain the validity of **inputMethodProxy** before **OH_InputMethodController_Detach**. After **OH_InputMethodController_Detach**, this pointer cannot be used further.

Thread safety: not thread-safe. It is recommended to call on the main thread.

**Since**: 12

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_TextEditorProxy](capi-inputmethod-inputmethod-texteditorproxy.md) *textEditorProxy | Input pointer to an **InputMethod_TextEditorProxy** instance. Meaning/function: serves as the channel carrier for the application to receive input method callback notifications. After binding, the input method interacts with the application through the callback functions registered in this object. Use case: before binding the input method, the application must first create a **TextEditorProxy** and register the necessary callback functions. Effect after use: if **OH_InputMethodController_Attach** succeeds, the input method sends notifications to the application through the callback functions in this object; if it fails, this object is unaffected and can continue to be used.<br>Preconditions: must be created through **OH_TextEditorProxy_Create** and register callbacks through the **SetXXXFunc** series of functions.<br>NULL pointer handling: cannot be NULL. Passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Lifecycle management: managed by the caller. If **Attach** succeeds, **textEditorProxy** cannot be released before the next **OH_InputMethodController_Attach** or **OH_InputMethodController_Detach** completes; otherwise, the input method callback will access released memory and cause undefined behavior.<br>Memory allocation responsibility: allocated by the caller through **OH_TextEditorProxy_Create** and released through **OH_TextEditorProxy_Destroy**. |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) *options | Input pointer to an **InputMethod_AttachOptions** instance. Meaning/function: specifies the behavior configuration when binding the input method, including whether to show the keyboard at binding time and the reason for requesting the keyboard. Use case: create and configure **AttachOptions** before binding to control the keyboard display behavior during binding. Effect after use: The **OH_InputMethodController_Attach** function reads the configuration parameters in options to determine the binding behavior.<br>Preconditions: must be created through **OH_AttachOptions_Create** or **OH_AttachOptions_CreateWithRequestKeyboardReason**.<br>NULL pointer handling: cannot be NULL. Passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Lifecycle management: after **OH_InputMethodController_Attach** completes, options can be destroyed immediately, because the binding process has already read the configuration information. It is recommended to call **OH_AttachOptions_Destroy** to release memory after **OH_InputMethodController_Attach** succeeds.<br>Memory allocation responsibility: allocated by the caller through the **Create** function and released through **OH_AttachOptions_Destroy**. |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) **inputMethodProxy | Output double pointer to **InputMethod_InputMethodProxy**. Meaning/function: used to receive the **InputMethodProxy** instance returned after **OH_InputMethodController_Attach** succeeds. This instance is the interaction channel through which the application actively sends requests and notifications to the input method. Use case: after **OH_InputMethodController_Attach** succeeds, the caller obtains **InputMethodProxy** through this pointer and passes this pointer when subsequently calling functions such as **ShowKeyboard**, **HideKeyboard**, and **NotifyCursorUpdate**. Effect after use: if **OH_InputMethodController_Attach** succeeds, *inputMethodProxy is assigned a valid **InputMethodProxy** pointer; if it fails, the value of *inputMethodProxy is indeterminate and should not be used.<br>Double pointer description: this parameter is a double pointer (pointer to pointer). The **OH_InputMethodController_Attach** function allocates memory for **InputMethodProxy** internally and outputs it to the caller through this double pointer. The caller must provide a valid pointer variable address, which cannot be **NULL**.<br>NULL pointer handling: **inputMethodProxy** itself cannot be **NULL**. Passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Memory management: The memory of **InputMethodProxy** is allocated internally by the **OH_InputMethodController_Attach** function, and its lifecycle is managed by the framework until **OH_InputMethodController_Detach** completes. The caller must not release this memory. After **OH_InputMethodController_Detach**, the memory pointed to by **inputMethodProxy** is released, and this pointer cannot be used further.<br>Related parameter constraints: this pointer is valid only when **OH_InputMethodController_Attach** returns **IME_ERR_OK**. After **OH_InputMethodController_Detach**, this pointer becomes invalid immediately and cannot be used further; otherwise, it will cause undefined behavior or a crash. |

**Returns**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. At this point, *inputMethodProxy is valid and can be used for subsequent interaction.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - indicates a parameter error. Check whether **textEditorProxy**, **options**, and **inputMethodProxy** are valid pointers. This error code is also returned when the options handle is not registered or has become invalid.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error. It may be that the input method service is not ready or the connection is abnormal. This error code is also returned when the native session task cannot enter the queue or the wait for execution times out, and the task will not be executed.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error. It may be a system input method management service exception.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. This error code is Returned when **textEditorProxy**, **options**, or **inputMethodProxy** is **NULL**.<br>Error handling recommendations: If a value other than **IME_ERR_OK** is returned, check parameter validity and retry; if **IME_ERR_IMCLIENT** or **IME_ERR_IMMS** is returned, try again later. For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodController_AttachWithUIContext()

```c
InputMethod_ErrorCode OH_InputMethodController_AttachWithUIContext(ArkUI_ContextHandle context, InputMethod_TextEditorProxy *textEditorProxy, InputMethod_AttachOptions *options, InputMethod_InputMethodProxy **inputMethodProxy)
```

**Description:**

Binds the application to the input method service while carrying UI context information. The difference from **OH_InputMethodController_Attach** is that this function additionally accepts an **ArkUI_ContextHandle** parameter, which is used to specify binding to a specific UI context in multi-window or multi-page scenarios, so that the input method service can precisely associate with the currently active page.

Preconditions:
1. A valid **ArkUI_ContextHandle** must first be obtained (obtained by creating a UI context through the ArkUI module).
2. An **InputMethod_TextEditorProxy** instance must first be created through **OH_TextEditorProxy_Create**, and necessary callbacks must be registered with the **OH_TextEditorProxy_SetXXXFunc** series of functions.
3. An **InputMethod_AttachOptions** instance must first be created through **OH_AttachOptions_Create** or **OH_AttachOptions_CreateWithRequestKeyboardReason**.

Paired call:
- After **OH_InputMethodController_AttachWithUIContext** is called, **OH_InputMethodController_Detach** must be called to unbind after use.
- Failure to call **OH_InputMethodController_Detach** will cause an input method resource leak.

Call sequence:
1. Obtain the **ArkUI_ContextHandle**.
2. OH_TextEditorProxy_Create → Create a **TextEditorProxy**.
3. OH_TextEditorProxy_SetXXXFunc → Register callback functions.
4. OH_AttachOptions_Create → Create a **AttachOptions**.
5. OH_InputMethodController_AttachWithUIContext → Bind the input method (with the UI context).
6. OH_InputMethodProxy_ShowKeyboard / NotifyCursorUpdate, etc. → Use input method functions.
7. OH_InputMethodController_Detach → Unbind the input method.
8. Destroy the created objects.

Lifecycle management:
- context: managed by the ArkUI module, and must remain valid during the binding.
- textEditorProxy: managed by the caller. If **OH_InputMethodController_AttachWithUIContext** succeeds, it must not be released before the next **OH_InputMethodController_AttachWithUIContext** or **OH_InputMethodController_Detach** completes.
- options: Can be destroyed immediately after **OH_InputMethodController_AttachWithUIContext** completes.
- inputMethodProxy: Allocated internally by the **AttachWithUIContext** function and released after **OH_InputMethodController_Detach**.

Use case: Applicable to multi-window or multi-page application scenarios where the input method needs to be bound to a specific UI page. When an application has multiple UI contexts (such as multi-window), using this function ensures that the input method is associated with the correct page, avoiding input method events being sent to the wrong window.

Thread safety: Not thread-safe. It is recommended to call this function on the main thread.

**Since**: 23

**Parameters**

| Name | Description |
| -- | -- |
| [ArkUI_ContextHandle](../apis-arkui/capi-arkui-nativemodule-arkui-context8h.md) context | Input pointer to the **ArkUI_Context** instance. Meaning/function: Specifies the UI context (page/window) to which the input method is bound, so that the input method service can be precisely associated with the currently active page. Use case: Used in multi-window or multi-page applications when the input method needs to be bound to a specific UI context. Effect after use: Input method events will be sent to the page associated with this context.<br>Preconditions: A valid **ArkUI_ContextHandle** must be obtained through the ArkUI module.<br>NULL pointer handling: Cannot be **NULL**. Passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Lifecycle management: **ArkUI_Context** must remain valid during the binding period. The corresponding UI context cannot be destroyed before **OH_InputMethodController_Detach**. |
| [InputMethod_TextEditorProxy](capi-inputmethod-inputmethod-texteditorproxy.md) *textEditorProxy | Input pointer to the **InputMethod_TextEditorProxy** instance. Meaning/function: Same as the **textEditorProxy** parameter in **OH_InputMethodController_Attach**, serving as the channel carrier for the application to receive input method callback notifications. The use case, preconditions, NULL pointer handling, and lifecycle management are the same as those of the **textEditorProxy** parameter in **OH_InputMethodController_Attach**. |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) *options | Input pointer to the **InputMethod_AttachOptions** instance. Meaning/function: Same as the options parameter in **OH_InputMethodController_Attach**, used to specify the behavior configuration during binding. The use case, preconditions, NULL pointer handling, and lifecycle management are the same as those of the **options** parameter in **OH_InputMethodController_Attach**. |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) **inputMethodProxy | Output double pointer to **InputMethod_InputMethodProxy**. The meaning/function, use case, double pointer description, NULL pointer handling, memory management, and related parameter constraints are the same as those of the **inputMethodProxy** parameter in **OH_InputMethodController_Attach**. |

**Returns**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. In this case, *inputMethodProxy is valid and can be used for subsequent interaction.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error. Check whether **context**, **textEditorProxy**, **options**, and **inputMethodProxy** are valid pointers. This error code is also returned when the options handle is not registered or has become invalid.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error. This error code is also returned when the native session task cannot enter the queue or the wait for execution times out, and the task will not be executed.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. This error code is returned when **context**, **textEditorProxy**, **options**, or **inputMethodProxy** is **NULL**.<br>Error handling recommendations: If a value other than **IME_ERR_OK** is returned, check parameter validity and retry. If **IME_ERR_IMCLIENT** or **IME_ERR_IMMS** is returned, try again later. For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodController_Detach()

```c
InputMethod_ErrorCode OH_InputMethodController_Detach(InputMethod_InputMethodProxy *inputMethodProxy)
```

**Description**

Unbinds the application from the input method service and closes the interaction channel. After **OH_InputMethodController_Detach**, **inputMethodProxy** is no longer valid and cannot be used further to call any functions through **inputMethodProxy** (such as **ShowKeyboard**, **HideKeyboard**, **NotifyCursorUpdate**, etc.), otherwise it will cause undefined behavior or a crash.

Preconditions:
- **OH_InputMethodController_Attach** or **OH_InputMethodController_AttachWithUIContext** must be called first to successfully bind the input method and obtain a valid **inputMethodProxy**.

Call sequence:
- **OH_InputMethodController_Attach** or **OH_InputMethodController_AttachWithUIContext** must be called first to bind the input method.
- After **OH_InputMethodController_Detach** is called to complete the use of the input method, **inputMethodProxy** can no longer be used.
- After **OH_InputMethodController_Detach** is complete, **TextEditorProxy** can be safely destroyed (through **OH_TextEditorProxy_Destroy**).

Error handling:
- **IME_ERR_NULL_POINTER** is returned when **inputMethodProxy** is **NULL**; **IME_ERR_DETACHED** is returned when no input method client is currently bound; **IME_ERR_PARAMCHECK** is returned when **inputMethodProxy** does not match the current proxy. **IME_ERR_IMCLIENT** is returned for an internal client error.
- Repeatedly calling **OH_InputMethodController_Detach** with the same **inputMethodProxy** may cause undefined behavior and should be avoided.
- After **OH_InputMethodController_Detach** fails, **inputMethodProxy** should not continue to be used.

Lifecycle management:
- After **OH_InputMethodController_Detach**, the memory pointed to by **inputMethodProxy** is released by the framework, and the caller cannot use this pointer again.
- After **OH_InputMethodController_Detach** is called, the application can safely destroy **TextEditorProxy**, because the input method no longer accesses **TextEditorProxy** through callbacks.
- It is recommended to call **OH_TextEditorProxy_Destroy** and **OH_AttachOptions_Destroy** immediately after **OH_InputMethodController_Detach** succeeds to release all created objects.

Thread safety: This function is not thread-safe. It is recommended to call it on the main thread.

**Since**: 12

**Parameters**

| Name                                               | Description|
|----------------------------------------------------| -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the **InputMethod_InputMethodProxy** instance. Meaning/function: specifies the input method proxy instance to unbind. **OH_InputMethodController_Detach** closes the interaction channel corresponding to this proxy and releases related resources. Use case: Called when the application no longer needs input method interaction, such as application exit or when the text box loses focus. Effect after use: after **OH_InputMethodController_Detach** succeeds, **inputMethodProxy** immediately becomes invalid and cannot be used further; the input method no longer sends callback notifications to the application.<br>Preconditions: this pointer must be returned successfully by **OH_InputMethodController_Attach** or **OH_InputMethodController_AttachWithUIContext**.<br>NULL pointer handling: cannot be **NULL**; passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Lifecycle management: this pointer is allocated by **OH_InputMethodController_Attach**/**AttachWithUIContext**, released by the framework after **OH_InputMethodController_Detach** succeeds, and the caller must not release it or continue to use it after **OH_InputMethodController_Detach**.<br>Note: After **Detach**, this pointer immediately becomes invalid; passing this pointer to any InputMethodProxy-related function will cause undefined behavior. **OH_InputMethodController_Detach** cannot be called repeatedly for the same **inputMethodProxy**. |

**Returns:**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The unbinding is complete, and **inputMethodProxy** is no longer valid.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - **inputMethodProxy** does not match the current proxy.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - No input method client is currently bound.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error. The client connection may be abnormal or disconnected. This error code is also returned when the native session task cannot enter the queue or the wait for execution times out, and the task will not be executed.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error. This may be a server-side exception.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. This error code is returned when **inputMethodProxy** is **NULL**.<br>Error handling recommendations: If **IME_ERR_OK** is returned, the unbinding succeeds, and all created objects can be safely destroyed subsequently. If **IME_ERR_IMCLIENT** is returned, it is recommended to record logs and destroy the related objects only after confirming that the unbinding is complete. If **IME_ERR_NULL_POINTER** is returned, check whether the passed-in pointer is **NULL**. For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethod_InputMethodController_GetCurrentInputMethod()

```c
InputMethod_ErrorCode OH_InputMethod_InputMethodController_GetCurrentInputMethod(char **bundleName, uint32_t *bundleNameLength, char **abilityName, uint32_t *abilityNameLength)
```

**Description**

Queries the information about the input method currently in use. After this function is called, the system returns the **bundleName** and **abilityName** of the current input method.

Use case: Call this function when the application needs to obtain the identity information of the current input method (for example, to determine whether the current input method is the default input method configured by the system). It applies to the scenario of determining the identity of the current input method before requesting the translation input capability.

Effect after use: after the call succeeds, *bundleName points to the **bundleName** string allocated by the system, *abilityName points to the **abilityName** string allocated by the system, and **bundleNameLength** and **abilityNameLength** are updated to the actual string lengths. The caller must release *bundleName and *abilityName through **free()** after use to avoid memory leaks.

Preconditions: There is no need to bind the input method; this function can be called directly.

Constraints: **bundleName**, **bundleNameLength**, **abilityName**, and **abilityNameLength** cannot be **NULL**.

Thread safety: This function is not thread-safe, and it is not recommended to call it concurrently in a multi-threaded environment.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| char **bundleName | [out] Double pointer to the obtained **bundleName** string. The memory is allocated by the system, and the caller must release it through **free()** after use to avoid memory leaks. It cannot be **NULL**. |
| uint32_t *bundleNameLength | [out] Pointer to the length of the obtained **bundleName** string. It cannot be **NULL**. |
| char **abilityName | [out] Double pointer to the obtained **abilityName** string. The memory is allocated by the system, and the caller must release it through **free()** after use to avoid memory leaks. It cannot be **NULL**. |
| uint32_t *abilityNameLength | [out] Pointer to the length of the obtained **abilityName** string. It cannot be **NULL**. |

**Returns:**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. *bundleName and *abilityName are filled with the current input method information.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method management service exception.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, where **bundleName**, **bundleNameLength**, **abilityName**, or **abilityNameLength** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodController_InjectText()

```c
InputMethod_ErrorCode OH_InputMethodController_InjectText(const char *text, uint32_t textLen)
```

**Description**

Inserts text into the edit box that currently gains focus, is bound to the input method application, and is in the editing state. A successful call only indicates that the request has been sent to the target, and does not mean that the edit is complete.

Use case: A common application on a PC calls this function when it needs to insert text into the text edit box of the application that currently gains focus, for example, in scenarios such as cross-application text filling and assisted input.

Preconditions: An edit box that gains focus, is bound to the input method application, and is in the editing state must exist. Specifying a target that does not gain focus is not supported.

**Constraints**
- Only stage model applications on PCs are supported. Calling this function on other devices returns **OH_INPUTMETHOD_ERR_DEVICE_NOT_SUPPORTED**.
- Empty text is allowed. Before an empty text request is sent, the permission and target state are still checked.
- Inserting text into a password box is supported, but this API does not provide the capability to read the target content (including the password).

Calling method: This API is a synchronous API and blocks the calling thread. Exercise caution when calling it on the main thread.

**Since:** 26.1.0

**Required permissions:** ohos.permission.CONTROL_DEVICE or ohos.permission.OPERATE_TEXT_ACROSS_APPLICATION

**Parameters**

| Name | Description |
| -- | -- |
| const char *text | [in] Pointer to a NULL-terminated UTF-8 encoded text string. The pointer cannot be **NULL**, and at least **textLen** bytes must be readable. The buffer is managed by the caller and must remain valid until the function returns, after which it can be released. |
| uint32_t textLen |  [in] Number of bytes of the text to insert, ranging from 0 to 512, excluding the trailing terminator. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The request is sent successfully, but the completion of editing is not confirmed.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error. The text is a null pointer or **textLen** is invalid.<br>[OH_INPUTMETHOD_ERR_PERMISSION_DENIED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Permission verification failed. This error is returned when the permission required for injecting text is missing. Apply for the corresponding permission and try again.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error. This may be because there is no valid target that has gained focus and is bound, or the target has become invalid.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input method client cannot be edited. This may be because the target client is not editable.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error. This may be a server-side exception.<br>[OH_INPUTMETHOD_ERR_DEVICE_NOT_SUPPORTED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The device does not support the operation.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |
