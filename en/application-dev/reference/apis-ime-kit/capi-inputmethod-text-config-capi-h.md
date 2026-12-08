# inputmethod_text_config_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=9135bccd214b4403f559b570823f4d9466d04fc2 translatedAt=2026-12-07T05:01:51.087Z pushedAt=2026-12-08T06:37:13.390Z nl=1 -->

## Overview

Provides methods for creating, destroying, and reading/writing the input box configuration information object. **InputMethod_TextConfig** carries the configuration information of the edit box and is used in the **GetTextConfigFunc** callback. The developer must set each configuration item on the **config** parameter in the callback.

**File to include**: <inputmethod/inputmethod_text_config_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) | InputMethod_TextConfig | Text box configuration.|

### Function

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig *OH_TextConfig_Create(void)](#oh_textconfig_create) | Creates a new **InputMethod_TextConfig** instance. |
| [void OH_TextConfig_Destroy(InputMethod_TextConfig *config)](#oh_textconfig_destroy) | Destroys an **InputMethod_TextConfig** instance. |
| [InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)](#oh_textconfig_setinputtype) | Sets the text box type.|
| [InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)](#oh_textconfig_setenterkeytype) | Sets the Enter key type.|
| [InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)](#oh_textconfig_setpreviewtextsupport) | Sets the text preview feature.|
| [InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)](#oh_textconfig_setselection) | Sets the selected text area.|
| [InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)](#oh_textconfig_setwindowid) | Sets the window ID.|
| [InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder,size_t length)](#oh_textconfig_setplaceholder) | Sets the placeholder text.|
| [InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName,size_t length)](#oh_textconfig_setabilityname) | Sets the ability name.|
| [InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)](#oh_textconfig_setconsumekeyevents) | Sets whether the edit box has the capability to fully handle keys such as letters, characters, and function keys to the text configuration information. |
| [InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)](#oh_textconfig_getinputtype) | Obtains the text box type.|
| [InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)](#oh_textconfig_getenterkeytype) | Obtains the Enter key type.|
| [InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)](#oh_textconfig_ispreviewtextsupported) | Obtains whether the text preview feature is supported.|
| [InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)](#oh_textconfig_getcursorinfo) | Obtains the cursor information.|
| [InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)](#oh_textconfig_gettextavoidinfo) | Obtains the avoidance information.|
| [InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)](#oh_textconfig_getselection) | Obtains the selected text area.|
| [InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)](#oh_textconfig_getwindowid) | Obtains the window ID.|
| [InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder,size_t *length)](#oh_textconfig_getplaceholder) | Obtains the placeholder text.|
| [InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName,size_t *length)](#oh_textconfig_getabilityname) | Obtains the ability name.|
| [InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)](#oh_textconfig_getconsumekeyevents) | Obtains whether the text configuration has the capability to fully handle keys such as letters, characters, and function keys. |

## Function Description

### OH_TextConfig_Create()

```c
InputMethod_TextConfig *OH_TextConfig_Create(void)
```

**Description**

Creates a new [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. It is mainly used to set the **config** parameter in the [OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc) callback.

Use case: Call this function when the developer needs to create a **TextConfig** object in advance outside the **GetTextConfigFunc** callback to prepare configuration information. Usually, the config parameter is provided by the callback framework, and the developer can set it directly in the callback without creating it by itself.

Effect after use: After success, returns a new **TextConfig** instance pointer, through which configuration properties can be set subsequently through the Set* APIs.

Lifecycle management: The returned object must be destroyed through [OH_TextConfig_Destroy()](#oh_textconfig_destroy). **Create** and **Destroy** must be used in pairs. The same instance can be destroyed only once. Failure to destroy it will cause a memory leak.
> **NOTE**
>
> The memory of the **config** parameter provided by the callback framework of [OH_TextEditorProxy_GetTextConfigFunc](capi-inputmethod-text-editor-proxy-capi-h.md#oh_texteditorproxy_gettextconfigfunc) is managed by the framework and is automatically released after the callback returns. It cannot be destroyed by calling **Destroy**. Only the object created by **OH_TextConfig_Create** needs to be destroyed by itself.

**Since**: 12

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) * | If created successfully, returns a pointer to the newly created [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. If creation fails, returns **NULL**. A possible cause of failure is insufficient memory. The returned pointer must be destroyed through [OH_TextConfig_Destroy()](#oh_textconfig_destroy) after use, and the pointer should be set to **NULL** after destruction to avoid misuse. |

### OH_TextConfig_Destroy()

```c
void OH_TextConfig_Destroy(InputMethod_TextConfig *config)
```

**Description**

Destroys an [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. After destruction, the **config** pointer cannot be used again. It is recommended to set the pointer to **NULL** to avoid misuse.

Use case: Call this function to release resources when the application no longer needs the **TextConfig** object.

Effect after use: The **config** object will be released, and its internal resources will be reclaimed. After that, no function can be called through the **config** pointer.

Lifecycle management: used in pairs with [OH_TextConfig_Create()](#oh_textconfig_create). The same instance can be destroyed only once and cannot be destroyed repeatedly. If **config** is **NULL**, the function does nothing.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance that will be destroyed. If **NULL** is passed in, the function does nothing and does not cause a crash. After destruction, this pointer becomes invalid; it is recommended to set it to **NULL**. Note: The memory of the config parameter provided by the **GetTextConfigFunc** callback framework is managed by the framework, cannot be destroyed by calling **Destroy** outside the callback, and is automatically released after the callback returns. |

### OH_TextConfig_SetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_SetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType inputType)
```

**Description**

Sets the input box type in the text configuration information. The input method framework will adjust the keyboard layout accordingly.

Use case: Set the input type of the edit box in the **GetTextConfigFunc** callback, or set the input type in advance after creating a **TextConfig**.

Effect after use: After the setting is successful, the input method framework will switch to the corresponding keyboard layout (such as a text keyboard, a numeric keyboard, and so on) accordingly.

Prerequisites: **config** must be a valid **InputMethod_TextConfig** instance pointer.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be set. It cannot be **NULL**. If **NULL** is passed in, **IME_ERR_NULL_POINTER** will be returned. |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) inputType | [in] Input type of the input box. Value range: [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) enum values, such as **IME_TEXT_INPUT_TYPE_TEXT**, **IME_TEXT_INPUT_TYPE_NUMBER**, and **IME_TEXT_INPUT_TYPE_PHONE**. Effect after use: Different types will trigger the input method to switch to different keyboard layouts. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>IME_ERR_OK = 0: Operation successful.<br>IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired.<br>IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_SetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_SetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType enterKeyType)
```

**Description**

Sets the Enter key function type in the text configuration information. The input method framework will adjust the display label and function of the Enter key accordingly.

Use case: set the Enter key type of the edit box in the **GetTextConfigFunc** callback.

Effect after use: After the setting is successful, the Enter key on the input method keyboard will display the corresponding label (such as "Search", "Done", and so on) and perform the corresponding function.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be set. Cannot be **NULL**. |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enterKeyType | Input parameter, Enter key function type. Value range: [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) enumeration value. Effect after use: Different types correspond to different Enter key behaviors and display labels. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_SetPreviewTextSupport()

```c
InputMethod_ErrorCode OH_TextConfig_SetPreviewTextSupport(InputMethod_TextConfig *config, bool supported)
```

**Description**

Sets the pre-upload support status to the text configuration information. Pre-upload is the candidate text display function of the input method. After **supported** is set to **true**, the input method will enable the pre-upload function.

Use case: Set whether the edit box supports the pre-upload function in the **GetTextConfigFunc** callback.

Effect after use: After it is set to **true**, the input method will enable the pre-upload function and send the pre-upload text to the edit box through the **SetPreviewTextFunc** callback; after it is set to **false**, the input method will not use the pre-upload function.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be set. Cannot be **NULL**. |
| bool supported | [in] Whether the input box supports pre-upload. Value range: **true** or **false**. **true** indicates that pre-upload is supported, and the input method will use the **SetPreviewTextFunc** callback; **false** indicates that pre-upload is not supported. This parameter is required and must be set. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_SetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_SetSelection(InputMethod_TextConfig *config, int32_t start, int32_t end)
```

**Description**

Sets the selected text range in the text configuration information. It is used to inform the input method of the current text selection state of the edit box.

Use case: set the selection range of the current edit box in the **GetTextConfigFunc** callback.

Effect after use: After the setting is successful, the input method will sense the selected state of the edit box accordingly.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be set. Cannot be **NULL**. |
| int32_t start | [in] Start position of the selected text (unit: character offset, counted from 0). Value rule: **start** must be greater than or equal to 0 and less than or equal to **end**. |
| int32_t end | [in] End position of the selected text (unit: character offset, counted from 0). Value rule: **end** must be greater than or equal to **start** and less than or equal to the total text length. When no text is selected, **start** and **end** are equal, indicating the cursor position. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_SetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_SetWindowId(InputMethod_TextConfig *config, int32_t windowId)
```

**Description**

Sets the window ID of the window to which the edit box belongs in the text configuration information. It is used to identify the application window to which the edit box belongs, based on which the input method determines the avoidance area and the positioning of the candidate word window.

Use case: Set the window ID of the window to which the edit box belongs in the **GetTextConfigFunc** callback.

Effect after use: After the setting is successful, the input method will determine the positioning and avoidance strategy of the candidate word window accordingly.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be set. Cannot be **NULL**. |
| int32_t windowId | [in] Window ID of the window to which the application bound to the input method belongs. This parameter is required and must be set. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_SetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_SetPlaceholder(InputMethod_TextConfig *config, const char16_t *placeholder, size_t length)
```

**Description**

Sets the placeholder text information in the text configuration information. The placeholder text is the prompt text displayed in the edit box when there is no user input, based on which the input method senses the prompt content of the edit box.

Use case: Set the placeholder prompt text of the edit box in the **GetTextConfigFunc** callback.

Effect after use: After the setting is successful, the input method will sense the placeholder prompt content of the edit box accordingly, which can be used for context analysis.

**Since**: 20

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the value to be set of the **TextConfig** instance. Cannot be **NULL**. If **NULL** is passed in, **IME_ERR_NULL_POINTER** will be returned. |
| const char16_t *placeholder | Input pointer to a UTF-16 encoded double-byte string. If a NULL pointer is passed, the placeholder text information will be set to an empty string. The function only reads the data and does not modify or release it. |
| size_t length | [in] Number of UTF-16 characters pointed to by the **placeholder** pointer (does not include the terminator). Value range: 0 to 255. 1. If the length is 0, the placeholder text information will be set to an empty string. 2. The maximum encoding length of UTF-16 is 255 characters (does not include the terminator), and characters beyond 255 will be truncated. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): IME_ERR_OK = 0: Operation successful. IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired. IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer, config is NULL. |

### OH_TextConfig_SetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_SetAbilityName(InputMethod_TextConfig *config, const char16_t *abilityName, size_t length)
```

**Description**

Sets the **abilityName** information in the text configuration information. The **abilityName** is used to identify the Ability to which the edit box belongs, based on which the input method senses the business scenario of the edit box.

Use case: Set the name of the Ability to which the edit box belongs in the **GetTextConfigFunc** callback.

Effect after use: After the setting is successful, the input method will sense the business scenario of the edit box accordingly.

**Since**: 20

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance. Cannot be NULL. |
| const char16_t *abilityName | Input pointer to a UTF-16 encoded double-byte string. If a NULL pointer is passed, **abilityName** will be set to an empty string. The function only reads the data. |
| size_t length | [in] Number of UTF-16 characters pointed to by **abilityName** (does not include the terminator). Value range: 0 to 127. 1. If the length is 0, **abilityName** will be set to an empty string. 2. The maximum encoding length of UTF-16 is 127 characters (does not include the terminator), and characters beyond 127 will be truncated. |

**Returns:**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): IME_ERR_OK = 0: Operation successful. IME_ERR_PARAMCHECK = 401: The object handle is not registered or has expired. IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. **config** is **NULL**. |

### OH_TextConfig_SetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_SetConsumeKeyEvents(InputMethod_TextConfig *config, bool consumeKeyEvents)
```

**Description**

Sets whether the edit box has the capability to fully handle keys such as letters, characters, and function keys to the text configuration information. When set to **true**, it indicates that the edit box has the capability to fully handle key events, and the input method framework will skip the handling of these keys; when set to false, it indicates that the edit box does not have this capability, and key events will be handled by the input method framework by itself.

Use case: Set whether the edit box has the key event handling capability in the **GetTextConfigFunc** callback. When the edit box has implemented complete key handling logic (such as handling letter keys, character keys, and function keys by itself), it should be set to **true**; otherwise, it should be set to false.

Effect after use: After being set to **true**, the input method framework will skip the handling of keys such as letters, characters, and function keys, and the edit box will consume these key events by itself; after being set to **false**, the input method framework will handle these key events by itself, and the edit box will no longer consume them.

Precondition: **config** must be a valid **InputMethod_TextConfig** instance pointer.

**Since:** 26.0.0

**Parameters:**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the value to be set of the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance. Cannot be **NULL**. If **NULL** is passed in, **IME_ERR_NULL_POINTER** will be returned. |
| bool consumeKeyEvents | [in] Whether the edit box has the capability to fully handle letters, characters, function keys and other keys. Value range: **true** or **false**. **true** indicates that the edit box has the capability to fully handle key events, the input method framework will skip the handling of letters, characters, function keys and other keys, and the edit box will consume them by itself; **false** indicates that the edit box does not have this capability, and key events will be handled by the input method framework. This parameter is required and must be set. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetInputType()

```c
InputMethod_ErrorCode OH_TextConfig_GetInputType(InputMethod_TextConfig *config, InputMethod_TextInputType *inputType)
```

**Description**

Obtains the text box type.

Use case: Call this function when the set input box type needs to be read.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be obtained. Cannot be **NULL**. |
| [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) *inputType | Output pointer to the [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) variable. Memory allocated by the caller, the function will write the input type value to this address. Cannot be NULL. Value range: [InputMethod_TextInputType](capi-inputmethod-types-capi-h.md#inputmethod_textinputtype) enum value. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, **config** or **inputType** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetEnterKeyType()

```c
InputMethod_ErrorCode OH_TextConfig_GetEnterKeyType(InputMethod_TextConfig *config, InputMethod_EnterKeyType *enterKeyType)
```

**Description**

Obtains the Enter key type.

Use case: Call this function when the set Enter key type needs to be read.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the value to be obtained of the **TextConfig** instance. Cannot be NULL. |
| [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) *enterKeyType | Output pointer to the [InputMethod_EnterKeyType](capi-inputmethod-types-capi-h.md#inputmethod_enterkeytype) variable. Memory allocated by the caller. Cannot be **NULL**. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** or **enterKeyType** is NULL.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_IsPreviewTextSupported()

```c
InputMethod_ErrorCode OH_TextConfig_IsPreviewTextSupported(InputMethod_TextConfig *config, bool *supported)
```

**Description**

Obtains whether the text preview feature is supported.

Use case: Call this function when the set preview text support state needs to be read.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance. Cannot be **NULL**. |
| bool *supported | Output pointer to whether pre-screen display is supported. Memory allocated by the caller. Cannot be NULL. Value range: **true** indicates that pre-screen display is supported, and **false** indicates that pre-screen display is not supported. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** or **supported** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetCursorInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetCursorInfo(InputMethod_TextConfig *config, InputMethod_CursorInfo **cursorInfo)
```

**Description**

Obtains the cursor information in the text configuration information. This API uses a double pointer parameter and allocates memory inside the function to return the **CursorInfo** object.

Use case: Call this function when the set cursor information needs to be read.

Effect after use: After the call is successful, **cursorInfo** points to the **CursorInfo** object allocated inside the function, which contains information such as the cursor position and height.

Memory management: **cursorInfo** is a double pointer (output pointer). The function allocates memory inside the function to create the [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) object and returns it through this parameter. The returned **CursorInfo** object must be released by calling [OH_CursorInfo_Destroy](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy) after use; otherwise, a memory leak will occur. It must not be directly released with free.

**Since**: 12

**Parameters**

| Name                                                                         | Description|
|------------------------------------------------------------------------------| -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be obtained. Cannot be **NULL**. |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) **cursorInfo | Output double pointer to the cursor information object. Memory is allocated inside the function to create an [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance and returned through this double pointer. Cannot be **NULL**. The returned object must be called after use to release it via [OH_CursorInfo_Destroy](capi-inputmethod-cursor-info-capi-h.md#oh_cursorinfo_destroy). It must not be released directly with free; otherwise, a memory leak will occur. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **config** or **cursorInfo** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetTextAvoidInfo()

```c
InputMethod_ErrorCode OH_TextConfig_GetTextAvoidInfo(InputMethod_TextConfig *config, InputMethod_TextAvoidInfo **avoidInfo)
```

**Description**

Obtains the avoidance information in the text configuration information. This API uses a double pointer parameter and allocates memory inside the function to return the **TextAvoidInfo** object.

Use case: Call this function when the set avoidance information needs to be read.

Effect after use: After the call is successful, **avoidInfo** points to the **TextAvoidInfo** object allocated inside the function, which contains information such as the position and size of the avoidance area.

Memory management: **avoidInfo** is a double pointer (output pointer). The function allocates memory inside the function to create the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) object and returns it through this parameter. The returned **TextAvoidInfo** object must be released by calling [OH_TextAvoidInfo_Destroy](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy) after use; otherwise, a memory leak will occur. It must not be directly released with free.

**Since**: 12

**Parameters**

| Name                                                                         | Description|
|------------------------------------------------------------------------------| -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the text configuration information. It cannot be **NULL**. |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) **avoidInfo | Output double pointer to the input box avoidance information object. The function allocates memory inside the function to create an [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance and returns it through this double pointer. It cannot be **NULL**. The returned object must be released by calling [OH_TextAvoidInfo_Destroy](capi-inputmethod-text-avoid-info-capi-h.md#oh_textavoidinfo_destroy) after use. It must not be released directly with **free**; otherwise, a memory leak will occur. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** or **avoidInfo** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetSelection()

```c
InputMethod_ErrorCode OH_TextConfig_GetSelection(InputMethod_TextConfig *config, int32_t *start, int32_t *end)
```

**Description**

Obtains the selected text area.

Use case: Call this function when the set selection range needs to be read.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be obtained. Cannot be NULL. |
| int32_t *start | Output pointer to the start position of the selected text (unit: character offset). Memory allocated by the caller. Cannot be **NULL**. |
| int32_t *end | Output pointer to the end position of the selected text (unit: character offset). Memory allocated by the caller. Cannot be NULL. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **config**, **start**, or **end** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetWindowId()

```c
InputMethod_ErrorCode OH_TextConfig_GetWindowId(InputMethod_TextConfig *config, int32_t *windowId)
```

**Description**

Obtains the window ID.

Use case: Call this function when the set window ID needs to be read.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the value to be obtained of the **TextConfig** instance. Cannot be **NULL**. |
| int32_t *windowId | Output pointer, the window ID of the window to which the application bound to the input method belongs. Memory allocated by the caller. Cannot be **NULL**. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; **config** or **windowId** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextConfig_GetPlaceholder()

```c
InputMethod_ErrorCode OH_TextConfig_GetPlaceholder(InputMethod_TextConfig *config, char16_t *placeholder, size_t *length)
```

**Description**

Obtains the placeholder text information in the text configuration information. This API adopts a two-step call strategy: on the first call, use NULL as the **placeholder** parameter, and **length** will return the actual placeholder text length; allocate sufficient memory based on the returned length and call again to obtain the complete content.

Use case: Call this function when the set placeholder text needs to be read.

Effect after use: After the call is successful, **placeholder** contains the complete placeholder text content, and **length** returns the actual length.

**Since**: 20

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value will be obtained. Cannot be **NULL**. |
| char16_t *placeholder | Output pointer to the placeholder text information. The memory of this pointer is allocated and maintained by the caller. A two-step call strategy is used: NULL can be passed the first time to obtain the actual length; the allocated sufficient memory is passed a second time to obtain the complete content. A maximum of 255 UTF-16 characters (not including the terminator) is supported. It is recommended to reserve length+1 elements when allocating to include the terminator. |
| size_t *length | Input/output pointer to the length of the placeholder text information (unit: number of UTF-16 characters, not including the terminator). As an input parameter, it indicates the available length of the memory pointed to by placeholder (a maximum of 255 characters is supported); as an output parameter, it indicates the actual placeholder text length. Cannot be **NULL**. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode): IME_ERR_OK = 0: Operation successful. IME_ERR_PARAMCHECK = 401: Parameter check failed, possibly because **placeholder** is **NULL** or **length** is insufficient, in which case **length** will be set to the actual length; this error code is also returned when the object handle is not registered or has expired. IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. **config** or **length** is NULL. |

### OH_TextConfig_GetAbilityName()

```c
InputMethod_ErrorCode OH_TextConfig_GetAbilityName(InputMethod_TextConfig *config, char16_t *abilityName, size_t *length)
```

**Description**

Obtain the **abilityName** information in the text configuration information. This API uses a two-step call strategy: on the first call, use **NULL** as the **abilityName** parameter, and **length** will return the actual **abilityName** length; allocate sufficient memory based on the returned length and call again to obtain the complete content.

Use case: Call this function when the set **abilityName** needs to be read.

Effect after use: After the call is successful, **abilityName** contains the complete **abilityName** content, and **length** returns the actual length.

**Since**: 20

**Parameters**

| Name | Description |
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the **TextConfig** instance whose value is to be obtained. Cannot be NULL. |
| char16_t *abilityName | Output pointer to **abilityName**. The memory of this pointer is allocated and maintained by the caller. A two-step call strategy is used: **NULL** can be passed on the first call to obtain the actual length; the allocated sufficient memory is passed a second time to obtain the complete content. A maximum of 127 UTF-16 characters (excluding the terminator) is supported, and it is recommended to reserve length+1 element spaces when allocating. |
| size_t *length | Input/output pointer to the **abilityName** length (unit: number of UTF-16 characters, excluding the terminator). As an input parameter, it indicates the available length of the memory pointed to by **abilityName** (a maximum of 127 characters is supported); as an output parameter, it indicates the actual **abilityName** length. Cannot be **NULL**. |

**Returns:**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode):<br>     IME_ERR_OK = 0: Operation successful.<br>     IME_ERR_PARAMCHECK = 401: Parameter check failed, or the object handle is not registered or has expired.<br>     IME_ERR_NULL_POINTER = 12802000: Unexpected null pointer. |

### OH_TextConfig_GetConsumeKeyEvents()

```c
InputMethod_ErrorCode OH_TextConfig_GetConsumeKeyEvents(InputMethod_TextConfig *config, bool *consumeKeyEvents)
```

**Description**

Obtains whether the edit box in the text configuration has the capability to fully handle keys such as letters, characters, and function keys. That is, reads the key event consumption capability configuration set through [OH_TextConfig_SetConsumeKeyEvents()](#oh_textconfig_setconsumekeyevents).

Use case: Call this function when the set key event handling capability configuration needs to be read, to determine whether the edit box has the capability to fully consume key events.

Effect after use: after the call is successful, **consumeKeyEvents** will return the key event handling capability state of the edit box. true indicates that the edit box has the capability to fully handle key events, and the input method framework will skip the handling of keys such as letters, characters, and function keys; false indicates that the edit box does not have this capability, and key events will be handled by the input method framework.

**Since:** 26.0.0

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) *config | Input pointer to the [InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md) instance whose value is to be obtained. Cannot be **NULL**. If **NULL** is passed in, **IME_ERR_NULL_POINTER** will be returned. |
| bool *consumeKeyEvents | Output pointer to whether the edit box has the capability to fully handle keys such as letters, characters, and function keys. Memory allocated by the caller. Cannot be **NULL**. Value range: **true** indicates that the edit box has the capability to fully handle key events, and the input method framework will skip the handling of keys such as letters, characters, and function keys; **false** indicates that the edit box does not have this capability, and key events will be handled by the input method framework. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. **config** or **consumeKeyEvents** is **NULL**.<br>For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |


