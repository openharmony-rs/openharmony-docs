# inputmethod_inputmethod_proxy_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=9135bccd214b4403f559b570823f4d9466d04fc2 translatedAt=2026-12-07T04:52:45.610Z pushedAt=2026-12-08T06:37:13.383Z nl=1 -->

## Overview

Provides methods for using the input method, which can send requests and notifications to the input method application. It is suitable for application development scenarios that need to control functions such as displaying and hiding the input method and notifying configuration changes.

**File to include**: <inputmethod/inputmethod_inputmethod_proxy_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) | InputMethod_InputMethodProxy | Input method proxy object. This object can be used to call the methods of the input method. |

### Function

| Name| Description|
| -- | -- |
| [InputMethod_ErrorCode OH_InputMethodProxy_ShowKeyboard(InputMethod_InputMethodProxy *inputMethodProxy)](#oh_inputmethodproxy_showkeyboard) | Displays the keyboard.|
| [InputMethod_ErrorCode OH_InputMethodProxy_ShowTextInput(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_AttachOptions *options)](#oh_inputmethodproxy_showtextinput) | Displays the text box.|
| [InputMethod_ErrorCode OH_InputMethodProxy_HideKeyboard(InputMethod_InputMethodProxy *inputMethodProxy)](#oh_inputmethodproxy_hidekeyboard) | Hides the keyboard.|
| [InputMethod_ErrorCode OH_InputMethodProxy_NotifySelectionChange(InputMethod_InputMethodProxy *inputMethodProxy, char16_t text[], size_t length, int start, int end)](#oh_inputmethodproxy_notifyselectionchange) | Notifies of text box selection changes. |
| [InputMethod_ErrorCode OH_InputMethodProxy_NotifyConfigurationChange(InputMethod_InputMethodProxy *inputMethodProxy,InputMethod_EnterKeyType enterKey, InputMethod_TextInputType textType)](#oh_inputmethodproxy_notifyconfigurationchange) | Notifies the change of the text box configuration.|
| [InputMethod_ErrorCode OH_InputMethodProxy_NotifyCursorUpdate(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_CursorInfo *cursorInfo)](#oh_inputmethodproxy_notifycursorupdate) | Notifies the change of the cursor position.|
| [InputMethod_ErrorCode OH_InputMethodProxy_SendPrivateCommand(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_PrivateCommand *privateCommand[], size_t size)](#oh_inputmethodproxy_sendprivatecommand) | Sends a private data command.|
| [InputMethod_ErrorCode OH_InputMethod_InputMethodProxy_RequestSystemInputCapability(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_InputCapabilityType type)](#oh_inputmethod_inputmethodproxy_requestsysteminputcapability) | Requests system input capability. |

## Function Description

### OH_InputMethodProxy_ShowKeyboard()

```c
InputMethod_ErrorCode OH_InputMethodProxy_ShowKeyboard(InputMethod_InputMethodProxy *inputMethodProxy)
```

**Description**

Shows the keyboard. After this function is called, the system will request the input method application to pop up the soft keyboard UI for text input.

Usage scenario: call this function when the application needs to actively bring up the keyboard so that the user can perform text input, for example, the keyboard scenario where the keyboard needs to be displayed after the edit box gains focus.

Effect after use: after a successful call, the input method application will pop up the soft keyboard UI; after a call failure, the corresponding error code is returned, and it needs to be handled according to the error code.

Prerequisites: You must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and it is currently in the attached state.

Lifecycle management: **inputMethodProxy** is created and output by [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) and must not be manually destroyed. After [OH_InputMethodController_Detach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_detach) is called to detach, **inputMethodProxy** becomes invalid, and calling this function again will return the **IME_ERR_DETACHED** error code.

Call sequence: OH_InputMethodController_Attach → OH_InputMethodProxy_ShowKeyboard → OH_InputMethodProxy_HideKeyboard → OH_InputMethodController_Detach

Thread-safe: This function is not thread-safe. It is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment. If multi-threaded access is required, add a lock for protection.

**Since**: 12

**Parameters**

| Name                                               | Description|
|----------------------------------------------------| -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. The **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code will be returned. The pointer becomes invalid after **Detach** and must not be used to call any **InputMethodProxy** related functions. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The keyboard has requested to show.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - **inputMethodProxy** does not match the current proxy.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error; may be an internal exception of the client.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error; the input method management service may be unavailable.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unbound input method; indicates that **Detach** has been called, and **Attach** needs to be called again before use.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input box is in non-editing state; the binding relationship may still be valid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; the passed-in **inputMethodProxy** is NULL.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_ShowTextInput()

```c
InputMethod_ErrorCode OH_InputMethodProxy_ShowTextInput(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_AttachOptions *options)
```

**Description**

Displays the text input box. Unlike **ShowKeyboard**, this API can specify the reason for requesting keyboard input through **AttachOptions**, and the system determines whether to pop up the keyboard according to the reason.

Usage scenario: Call this function when the application needs to request to show the text input UI in specific scenarios (such as actively switching the input box, restoring input, and so on). It is especially suitable for scenarios that need to carry **RequestKeyboardReason**.

**Effect after use**: After a successful call, the system will determine whether to pop up the keyboard and activate text input based on the RequestKeyboardReason in options. After a call failure, it returns the corresponding error code.

**Prerequisites**: You must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and the instance is currently in the attached state. The **options** parameter must first be created through [OH_AttachOptions_Create](capi-inputmethod-attach-options-capi-h.md#oh_attachoptions_create).

**Lifecycle management**: **inputMethodProxy** is created and output by [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) and must not be manually destroyed. It becomes invalid after **Detach**. The lifecycle of options is managed by the caller, and [OH_AttachOptions_Destroy](capi-inputmethod-attach-options-capi-h.md#oh_attachoptions_destroy) must be called after use to destroy it.

**Thread-safe**: This function is not thread-safe. It is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 15

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code is returned. The pointer becomes invalid after Detach. |
| [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) *options | Input pointer to the [InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md) instance, which is used to obtain the configuration options. This pointer must not be **NULL**. If a **NULL** pointer is passed in, the **IME_ERR_NULL_POINTER** error code is returned. In this API, only the [InputMethod_RequestKeyboardReason](capi-inputmethod-types-capi-h.md#inputmethod_requestkeyboardreason) attribute needs attention, which indicates the reason for requesting keyboard input. The **ShowKeyboard** attribute in **AttachOptions** is always true in this API and requires no additional attention. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - **inputMethodProxy** does not match the current proxy, or the options handle is not registered or has become invalid.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Detached input method; **Detach** has been performed and Attach needs to be performed again.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **inputMethodProxy** or **options** is NULL.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_HideKeyboard()

```c
InputMethod_ErrorCode OH_InputMethodProxy_HideKeyboard(InputMethod_InputMethodProxy *inputMethodProxy)
```

**Description**

Hides the keyboard. After this function is called, the system will request the input method application to close the soft keyboard UI.

**Usage scenario**: Call this function when the application needs to actively collapse the keyboard, for example, the scenario where the edit box loses focus or the keyboard needs to be hidden after the user completes input.

**Effect after use**: After a successful call, the input method application will collapse the soft keyboard UI. After a call failure, it returns the corresponding error code.

**Prerequisites**: You must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and the instance is currently in the attached state.

**Lifecycle management**: **inputMethodProxy** is created and output by [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) and must not be manually destroyed. It becomes invalid after **Detach**, and calling this function again will return **IME_ERR_DETACHED**.

Thread safety: This function is not thread-safe. It is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. The **inputMethodProxy** is obtained by the caller through [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If **NULL** is passed in, the pointer will be returned with the **IME_ERR_NULL_POINTER** error code. After **Detach**, the pointer becomes invalid. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The keyboard has requested to hide.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - **inputMethodProxy** does not match the current proxy.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input method is detached, and it needs to be re-attached after **Detach**.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input box is in non-editing state; the binding relationship may still be valid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_NotifySelectionChange()

```c
InputMethod_ErrorCode OH_InputMethodProxy_NotifySelectionChange(InputMethod_InputMethodProxy *inputMethodProxy, char16_t text[], size_t length, int start, int end)
```

**Description**

Notifies of text box selection changes. When the text content, cursor position, or selected text in the input box changes, this API notifies the input method application of the change information, enabling the input method to perceive the text state of the edit box.

Usage scenario: this function is called when the text content in the edit box is modified, the cursor position moves, or the user's selected text changes, ensuring that the input method application stays synchronized with the text state of the edit box.

Effect after use: after a successful call, the input method application will receive the selection change information and update its internal state (such as candidate words and associations) based on this; after a call failure, the corresponding error code is returned.

Prerequisites: you must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and the instance must be in the attached state.

Lifecycle management: **inputMethodProxy** is created as output by [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) and must not be manually destroyed. It becomes invalid after **Detach**.

Memory management: The **text** parameter is an input pointer. Memory is allocated by the caller, and the function only reads the data internally and does not modify or release it. The caller is responsible for the lifecycle management of the text array memory.

Thread safety: This function is not thread-safe. It is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. The **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code will be returned. After **Detach**, the pointer becomes invalid. |
| char16_t text[] | Input pointer to the entire input text, encoded in UTF-16. Memory is allocated by the caller, and this function only reads the data. This pointer must not be **NULL**. The maximum length limit is 8K (8192 char16_t characters, corresponding to 16384 bytes). Exceeding this limit will return **IME_ERR_PARAMCHECK**. |
| size_t length | [in] Number of characters in the text parameter (unit: number of char16_t characters). Value range: greater than 0 and does not exceed 8192. Exceeding 8192 will return the **IME_ERR_PARAMCHECK** error code. |
| int start | [in] Starting position of the selected text (unit: char16_t character offset, counted from 0). Value range: greater than or equal to 0 and less than or equal to end. Value principle: start should be less than or equal to end, and does not exceed the actual length of text. |
| int end | [in] End position of the selected text (unit: char16_t character offset, counted from 0). Value range: greater than or equal to **start** and less than or equal to the actual length of **text**. Value principle: when no text is selected, **start** and **end** are equal, which indicates the cursor position. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error, which may be that length exceeds the 8K limit, the start/end range is invalid, etc. Check whether the parameter value is within the valid range.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Detached input method. After **Detach**, **Attach** needs to be performed again.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input box is in non-editing state; the binding relationship may still be valid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **inputMethodProxy** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_NotifyConfigurationChange()

```c
InputMethod_ErrorCode OH_InputMethodProxy_NotifyConfigurationChange(InputMethod_InputMethodProxy *inputMethodProxy,InputMethod_EnterKeyType enterKey, InputMethod_TextInputType textType)
```

**Description**

Notifies of input box configuration changes. When the enter key type or input type of the edit box changes, this API notifies the input method application of the new configuration information, enabling the input method to adjust the keyboard layout and input behavior.

Usage scenario: this function is called when the input type of the edit box changes (for example, switching from text mode to number mode) or the enter key type changes (for example, switching from "complete" to "search").

Effect after use: after a successful call, the input method application will adjust the keyboard layout and enter key display according to the new configuration; after a call failure, it returns the corresponding error code.

Prerequisites: you must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and it is currently in the attached state.

Lifecycle management: **inputMethodProxy** is created as output by [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) and must not be manually destroyed. It becomes invalid after **Detach**.

Thread safety: This function is not thread-safe, and it is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. The **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code will be returned. After **Detach**, the pointer becomes invalid. |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enterKey | [in] Enter key type. Value range: [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enum values, such as **IME_ENTER_KEY_UNSPECIFIED**, **IME_ENTER_KEY_GO**, and **IME_ENTER_KEY_SEARCH**. Effect after use: The input method will adjust the display label and function of the enter key based on this. |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) textType | [in] Input box type. Value range: [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) enum values, such as **IME_TEXT_INPUT_TYPE_UNSPECIFIED**, **IME_TEXT_INPUT_TYPE_TEXT**, and **IME_TEXT_INPUT_TYPE_NUMBER**. Effect after use: The input method will switch the keyboard layout (such as the number keyboard, text keyboard, etc.) based on this. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error. The **enterKey** or **textType** value may be invalid. Check whether the enum value is within the valid range.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unbound input method. After **Detach**, **Attach** needs to be performed again.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input box is in non-editing state; the binding relationship may still be valid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_NotifyCursorUpdate()

```c
InputMethod_ErrorCode OH_InputMethodProxy_NotifyCursorUpdate(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_CursorInfo *cursorInfo)
```

**Description**

Notifies of cursor position changes. When the cursor position in the edit box changes, this API notifies the input method application of the new cursor information, which enables the input method to adjust the display position of the candidate word window according to the cursor position.

Usage scenario: call this function when the cursor position moves in the edit box, for example, when the user taps a different position in the edit box or the code actively moves the cursor.

Effect after use: after a successful call, the input method application will receive the new cursor information and adjust the positioning of the candidate word window based on this; after a call failure, it returns the corresponding error code.

Prerequisites: You must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance. cursorInfo must first be created through [OH_CursorInfo_Create](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_create) and have related attributes set.

Lifecycle management: **inputMethodProxy** is created as output by **Attach** and must not be manually destroyed. It becomes invalid after **Detach**. The lifecycle of **cursorInfo** is managed by the caller, and [OH_CursorInfo_Destroy](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) must be called to destroy it after use.

Thread safety: This function is not thread-safe, and it is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 12

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code is returned. The pointer becomes invalid after **Detach**. |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) *cursorInfo | Input pointer to the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance, indicating the cursor information. This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code is returned. **cursorInfo** is created by the caller through [OH_CursorInfo_Create](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_create). This function only reads its internal data and does not modify or release it. After use, the caller must call [OH_CursorInfo_Destroy](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) to release **cursorInfo**. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful..<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error. The internal data of **cursorInfo** may be invalid, or the handle is not registered or has become invalid.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unbound input method. **Detach** has been performed and **Attach** needs to be performed again.<br>[OH_INPUTMETHOD_ERR_EDITABLE](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input box is in non-editing state; the binding relationship may still be valid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **inputMethodProxy** or **cursorInfo** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethodProxy_SendPrivateCommand()

```c
InputMethod_ErrorCode OH_InputMethodProxy_SendPrivateCommand(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_PrivateCommand *privateCommand[], size_t size)
```

**Description**

Sends a private data command. The application sends custom private command data to the input method application through this API to implement the private communication protocol between the application and the input method.

Usage scenario: Call this function when the application needs to pass custom private data (such as business-specific instructions and configuration parameters) to the input method application. It applies to scenarios where a private communication protocol exists between the application and the input method.

Effect after use: After a successful call, the input method application will receive the private command data through the [OH_TextEditorProxy_ReceivePrivateCommandFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_receiveprivatecommandfunc) callback; after a call failure, the corresponding error code is returned.

Prerequisites: [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) must first be called to obtain the **inputMethodProxy** instance, and the instance is currently in the attached state.

Lifecycle management: **inputMethodProxy** is created and output by **Attach**, must not be manually destroyed, and becomes invalid after **Detach**. The lifecycle of each element in the **privateCommand** array is managed by the caller, and [OH_PrivateCommand_Destroy](capi-inputmethod-private-command-capi-h.md#oh_privatecommand_destroy) must be called after use to destroy each element one by one.

Performance recommendation: The **privateCommand** array contains at most 5 command objects (the maximum size is 5), and exceeding this limit will return **IME_ERR_PARAMCHECK**. The maximum size of a single command object is 32KB, and exceeding this limit may cause data transmission failure.

Thread safety: This function is not thread-safe, and it is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since**: 12

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code is returned. The pointer becomes invalid after Detach. |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *privateCommand[] | Input pointer to the array of private commands. Each element is a pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance. It is created and allocated by the caller, and this function only reads the data. This pointer must not be NULL. The maximum size of a single command object is 32KB (the total size of key and value), and exceeding this may cause transmission failure. The maximum length of the array is 5 (that is, the maximum value of the size parameter is 5). |
| size_t size | [in] Number of elements in the private command array. Value range: greater than 0 and does not exceed 5. Exceeding 5 will return the **IME_ERR_PARAMCHECK** error code. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The private command has been sent.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error. The size may exceed 5, **privateCommand** may be NULL, a single command may exceed 32 KB, or the handle of an object in the array is not registered or has become invalid. Check the parameter value.<br>[IME_ERR_IMCLIENT](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method client error.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method service error.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input method is detached. It has been detached and needs to be re-attached.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **inputMethodProxy** or **privateCommand** is NULL.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_InputMethod_InputMethodProxy_RequestSystemInputCapability()

```c
InputMethod_ErrorCode OH_InputMethod_InputMethodProxy_RequestSystemInputCapability(InputMethod_InputMethodProxy *inputMethodProxy, InputMethod_InputCapabilityType type)
```

**Description**

Requests system input capability. After this function is called, the system will based on the requested capability type switch input to the corresponding input mode.

Usage scenario: When the application needs to request the input method to switch to translation mode, call this function and pass in **type** as [IME_INPUT_CAPABILITY_TYPE_TRANSLATION](capi-inputmethod-types-capi-h.md).

Effect after use: When **type** is **TRANSLATION** and the current input method is the system-configured default input method, the input method will switch to translation mode. After a call failure, it returns the corresponding error code.

Prerequisites: You must first call [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach) to obtain the **inputMethodProxy** instance, and the instance is currently in the attached state.

Constraints: When **type** is **TRANSLATION**, the current input method must be the system-configured default input method; otherwise, the **OH_INPUTMETHOD_ERR_NOT_DEFAULT_IME** error code is returned.

Thread safety: This function is not thread-safe, and it is not recommended to operate on the same **inputMethodProxy** object concurrently in a multi-threaded environment.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) *inputMethodProxy | Input pointer to the [InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md) instance. The **inputMethodProxy** is obtained by calling [OH_InputMethodController_Attach](capi-inputmethod-controller-capi-h.md#oh_inputmethodcontroller_attach). This pointer must not be **NULL**. If a NULL pointer is passed in, the **IME_ERR_NULL_POINTER** error code will be returned. After **Detach**, the pointer becomes invalid. |
| [InputMethod_InputCapabilityType](capi-inputmethod-types-capi-h.md) type | [in] Input capability type. Value range: [IME_INPUT_CAPABILITY_TYPE_TRANSLATION](capi-inputmethod-types-capi-h.md) (0) indicates a request for the translation input capability. If any other value is passed in, the **IME_ERR_PARAMCHECK** error code will be returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Parameter error; the type value is invalid.<br>[IME_ERR_IMMS](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Input method management service exception.<br>[OH_INPUTMETHOD_ERR_NOT_DEFAULT_IME](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The current input method application is not the system-configured default input method.<br>[OH_INPUTMETHOD_ERR_INPUT_TYPE_NOT_SUPPORTED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input type is not supported.<br>[IME_ERR_DETACHED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The input method client is disconnected.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **inputMethodProxy** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |
