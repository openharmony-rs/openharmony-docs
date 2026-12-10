# inputmethod_types_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=c8fac2007e9aa828dff9f63e1e598877803f5991 translatedAt=2026-12-09T01:15:04.388Z pushedAt=2026-12-10T07:06:05.071Z nl=1 -->

## Overview

Provides type definitions related to the input method, including keyboard state, Enter key function type, and cursor movement direction. These type definitions are used to describe the interaction between the input method application and the edit box client. The keyboard state defines the display and hide status of the soft keyboard; the Enter key function type defines the triggering behavior of the Enter key in different input scenarios; and the cursor movement direction defines the cursor movement operations in the edit box.

**File to include**: <inputmethod/inputmethod_types_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Enums

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [OH_InputMethod_UnderlineStyle](#oh_inputmethod_underlinestyle) | OH_InputMethod_UnderlineStyle | Enumerates underline styles of the preview text. |
| [InputMethod_KeyboardStatus](#inputmethod_keyboardstatus) | InputMethod_KeyboardStatus | Enumerates display and hide states of the soft keyboard. This enum is used to identify the current keyboard state in the **OH_TextEditorProxy_SendKeyboardStatusFunc** callback. |
| [InputMethod_EnterKeyType](#inputmethod_enterkeytype) | InputMethod_EnterKeyType | Enumerates function types of the Enter key. This enum is used to define the trigger behavior of the Enter key in different input scenarios and is used to configure the functional semantics of the Enter key in the edit box. |
| [InputMethod_Direction](#inputmethod_direction) | InputMethod_Direction | Enumerates movement directions of the cursor or selection area in the edit box. This enum is used to support the input method application in implementing editing operations such as cursor movement and text selection. |
| [InputMethod_ExtendAction](#inputmethod_extendaction) | InputMethod_ExtendAction | Enumerates extended editing operations on text in the edit box, including select all, cut, copy, and paste. These operations work with the system clipboard to implement the text editing function of the input method application. |
| [InputMethod_TextInputType](#inputmethod_textinputtype) | InputMethod_TextInputType | Enumerates input types supported by the text edit box, so that the system can adapt the corresponding input method keyboard. For example, the NUMBER type is used for number input scenarios (such as password input boxes and age input boxes); the EMAIL_ADDRESS type is used for email address input scenarios; the URL type is used for website address input scenarios. |
| [InputMethod_CommandValueType](#inputmethod_commandvaluetype) | InputMethod_CommandValueType | Enumerates private data types for the extended function of the input method. This enum is used to define the data type of value in **InputMethod_PrivateCommand** and is used to support private parameter passing between the input method application and the client. |
| [InputMethod_ErrorCode](#inputmethod_errorcode) | InputMethod_ErrorCode | Enumerates error codes that may occur in the input method framework, covering various error scenarios such as parameter check failure, package management exception, input method application exception, and input box client exception. You should determine the error type based on the specific error code and take appropriate error handling measures. For detailed error handling instructions, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md). |
| [InputMethod_RequestKeyboardReason](#inputmethod_requestkeyboardreason) | InputMethod_RequestKeyboardReason | Enumerates reasons for requesting keyboard input. This enum is used to distinguish different keyboard trigger scenarios so that the input method can perform targeted adaptation. |
| [InputMethod_InputCapabilityType](#inputmethod_inputcapabilitytype) | InputMethod_InputCapabilityType | Enumerates system input capability types. This enum is used to specify the requested system input capability type in **OH_InputMethod_InputMethodProxy_RequestSystemInputCapability**. |

## Enum Description

### OH_InputMethod_UnderlineStyle

```c
enum OH_InputMethod_UnderlineStyle
```

**Description**

Enumerates underline styles of the preview text.

**Since:** 26.1.0

| Enum Item | Description |
| -- | -- |
| OH_INPUTMETHOD_UNDERLINE_STYLE_NONE = 0 | No underline. |
| OH_INPUTMETHOD_UNDERLINE_STYLE_SOLID = 1 | Solid underline. |
| OH_INPUTMETHOD_UNDERLINE_STYLE_WAVY = 2 | Wavy underline. |
| OH_INPUTMETHOD_UNDERLINE_STYLE_DASHED = 3 | Dashed underline. |

### InputMethod_KeyboardStatus

```c
enum InputMethod_KeyboardStatus
```

**Description**

Enumerates the display and hide states of the soft keyboard. This enum is used in the **OH_TextEditorProxy_SendKeyboardStatusFunc** callback to identify the current keyboard state change. The edit box client can adjust the UI layout based on the keyboard state (for example, avoiding the edit box area when the keyboard is displayed).

Purpose: Identifies the current state of the soft keyboard, and is used by the edit box client to respond to keyboard display/hide events.

Value recommendations: When handling the **SendKeyboardStatusFunc** callback, adjust the UI to avoid the keyboard area based on **IME_KEYBOARD_STATUS_SHOW**, and restore the original layout based on **IME_KEYBOARD_STATUS_HIDE**. **IME_KEYBOARD_STATUS_NONE** usually occurs as an initial state or a transitional state, and generally requires no special handling.

Relationships between enum values: The enum values start from 0 and increase continuously (NONE→HIDE→SHOW), indicating the progressive change of the keyboard state from no state → hidden → displayed.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_KEYBOARD_STATUS_NONE = 0 | The keyboard state is NONE, that is, the keyboard state has not been determined or is in the initial state. This value is usually used during the initialization phase of the input method framework, indicating the state in which the keyboard has not yet been displayed or hidden. It rarely occurs in actual interaction, and the edit box client generally does not need to handle the NONE state specially. |
| IME_KEYBOARD_STATUS_HIDE = 1 | The keyboard state is hidden, indicating that the soft keyboard has been collapsed or not popped up. After receiving this state, the edit box client can restore the UI layout (for example, cancel the avoidance area and restore the original position of the edit box), because the keyboard no longer occupies the bottom area of the screen. |
| IME_KEYBOARD_STATUS_SHOW = 2 | The keyboard state is displayed, indicating that the soft keyboard has been popped up and occupies the bottom area of the screen. After receiving this state, the edit box client should adjust the UI layout (for example, avoid the keyboard area and move the edit box upward) to ensure that the input area is not covered by the keyboard. |

### InputMethod_EnterKeyType

```c
enum InputMethod_EnterKeyType
```

**Description**

Enumerates the function types of the Enter key. This enum defines the trigger behavior of the Enter key in different input scenarios and is used to configure the functional semantics of the Enter key of the edit box. The input method framework displays the corresponding function label on the keyboard based on **EnterKeyType** (such as "Search", "Send", "Next", etc.), and triggers the corresponding interaction behavior.

Purpose: Specifies the functional semantics of the Enter key of the edit box, and affects the label and behavior of the Enter key on the input method keyboard.

Value recommendations: Select the corresponding **EnterKeyType** based on the actual interaction scenario of the edit box. Use **IME_ENTER_KEY_SEARCH** in search scenarios, **IME_ENTER_KEY_SEND** in message-sending scenarios, **IME_ENTER_KEY_NEXT** or **IME_ENTER_KEY_DONE** in form-filling scenarios, and **IME_ENTER_KEY_NEWLINE** in multi-line text input scenarios. Use **IME_ENTER_KEY_UNSPECIFIED** in uncertain scenarios, and the system will use the default behavior.

Relationships between enum values: The enum values start from 0 and increase continuously (0-8), with 9 enum items in total. There is no mutual exclusion between the values, and each edit box can independently configure one **EnterKeyType**. The difference between **IME_ENTER_KEY_UNSPECIFIED** (0) and **IME_ENTER_KEY_NONE** (1) is that **UNSPECIFIED** indicates that no type is specified (the system uses the default behavior), while **NONE** explicitly indicates that the Enter key has no special function.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_ENTER_KEY_UNSPECIFIED = 0 | Not specified, indicating that the edit box does not explicitly set the Enter key function type. The system will use the default Enter key behavior (usually equivalent to a newline). Applicable to plain text input scenarios where no special Enter key behavior is required. |
| IME_ENTER_KEY_NONE = 1 | The Enter key function type is NONE, which explicitly specifies that the Enter key has no special function. The Enter key will not trigger any specific behavior and is handled only as a normal key. Applicable to scenarios where the Enter key does not need to trigger any action. |
| IME_ENTER_KEY_GO = 2 | Go, indicating that the function of the Enter key is "Go". Pressing the Enter key triggers the operation of navigating to the target address. Applicable to scenarios such as URL input boxes and browser address bars that need to jump to a specified link. The Enter key label on the keyboard is displayed as "Go". |
| IME_ENTER_KEY_SEARCH = 3 | Search, indicating that the function of the Enter key is "Search". Pressing the Enter key triggers a search operation. Applicable to scenarios such as search input boxes and search engines that need to execute a search query. The Enter key label on the keyboard is displayed as "Search". |
| IME_ENTER_KEY_SEND = 4 | Send, indicating that the function of the Enter key is "Send". Pressing the Enter key triggers the operation of sending a message or data. Applicable to scenarios such as instant message input boxes and email sending that need to submit content to be sent. The Enter key label on the keyboard is displayed as "Send". |
| IME_ENTER_KEY_NEXT = 5 | Next, indicating that the function of the Enter key is "Next". Pressing the Enter key moves the focus to the next input box. Applicable to multi-field form filling scenarios (such as registration forms and address filling), where the user automatically jumps to the next input item after pressing Enter. The Enter key label on the keyboard is displayed as "Next". |
| IME_ENTER_KEY_DONE = 6 | Done, indicating that the function of the Enter key is "Done". Pressing the Enter key ends the current input and closes the keyboard. Applicable to scenarios such as the last input box of a form and input confirmation that need to indicate the completion of input. The Enter key label on the keyboard is displayed as "Done". |
| IME_ENTER_KEY_PREVIOUS = 7 | Previous, indicating that the function of the Enter key is "Previous". Pressing the Enter key moves the focus to the previous input box. Applicable to scenarios in multi-field forms where it is necessary to return to the previous input item. The Enter key label on the keyboard is displayed as "Previous". |
| IME_ENTER_KEY_NEWLINE = 8 | Newline, indicating that the function of the Enter key is "Newline". Pressing the Enter key inserts a new line in the text. Applicable to multi-line text editing scenarios (such as memos and note editing), where the user needs to add a line break in the text through the Enter key. The Enter key label on the keyboard is displayed as "Newline". |

### InputMethod_Direction

```c
enum InputMethod_Direction
```

**Description**

Enumerates movement directions of the cursor or selection area in the edit box, used to support the input method application in implementing editing operations such as cursor movement and text selection. This enum is passed in as a parameter of the **OH_TextEditorProxy_MoveCursorFunc** callback, indicating the direction in which the input method requests the cursor to move.

Purpose: Specifies the movement direction of the cursor in the edit box, and is used by the input method application to control the cursor position.

Value recommendations: When implementing the **MoveCursorFunc** callback, move the cursor according to the direction value. **IME_DIRECTION_NONE** usually indicates that no movement is required. **IME_DIRECTION_UP**/**DOWN** are used for vertical movement (in multi-line text scenarios), and **IME_DIRECTION_LEFT**/**RIGHT** are used for horizontal movement (in single-line or multi-line text scenarios).

Relationships between enum values: The enum values start from 0 and increase continuously (0-4), with 5 enum items in total. The four direction values (**UP**/**DOWN**/**LEFT**/**RIGHT**) cover the basic movement directions on a two-dimensional plane, and **NONE** serves as the identifier for no movement. UP and **DOWN** are opposite to each other, and **LEFT** and **RIGHT** are opposite to each other.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_DIRECTION_NONE = 0 | No movement direction, indicating that the cursor does not need to move. This value is usually used as the default value or placeholder value, and the input method application passes in this value when the cursor does not need to move. |
| IME_DIRECTION_UP = 1 | Up, indicating that the cursor moves up one line. Applicable to multi-line text editing scenarios, the input method application requests through this value to move the cursor from the current line to the previous line. In single-line text scenarios, upward movement usually has no actual effect. |
| IME_DIRECTION_DOWN = 2 | Down, indicating that the cursor moves down one line. Applicable to multi-line text editing scenarios, the input method application requests through this value to move the cursor from the current line to the next line. In single-line text scenarios, downward movement usually has no actual effect. |
| IME_DIRECTION_LEFT = 3 | Left, indicating that the cursor moves left by one character position. Applicable to all text editing scenarios, the input method application requests through this value to move the cursor forward by one character. Commonly used for the cursor rollback operation after deleting forward text. |
| IME_DIRECTION_RIGHT = 4 | Right, indicating that the cursor moves right by one character position. Applicable to all text editing scenarios, the input method application requests through this value to move the cursor backward by one character. Commonly used for the cursor advance operation after inserting text. |

### InputMethod_ExtendAction

```c
enum InputMethod_ExtendAction
```

**Description**

Enumerates extended editing operations on text in the edit box, including select all, cut, copy, and paste. These operations work in conjunction with the system clipboard to implement the text editing function of the input method application. This enum is passed in as a parameter of the **OH_TextEditorProxy_HandleExtendActionFunc** callback, indicating the editing operation that the input method requests to execute.

Purpose: Specifies the type of text editing operation that the input method requests the edit box to execute.

Value recommendations: When implementing the HandleExtendActionFunc callback, execute the corresponding editing operation according to the action value. **IME_EXTEND_ACTION_SELECT_ALL** selects all text. **IME_EXTEND_ACTION_CUT** cuts the selected text to the clipboard and deletes the original text. **IME_EXTEND_ACTION_COPY** copies the selected text to the clipboard (without deleting the original text). **IME_EXTEND_ACTION_PASTE** inserts the clipboard content at the cursor position.

Relationships between enum values: The enum values are not continuous (0, 3, 4, 5). **SELECT_ALL** has a value of 0, and **CUT**/**COPY**/**PASTE** have values of 3-5. This discontinuous design is because **CUT**/**COPY**/**PASTE** belong to the clipboard operation group (with continuous values), while **SELECT_ALL** is an independent operation. **SELECT_ALL** is usually a preceding operation of **CUT**/**COPY** - select all first, then cut/copy. **CUT** and **COPY** are mutually exclusive: **CUT** deletes the original text, while **COPY** retains the original text.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_EXTEND_ACTION_SELECT_ALL = 0 | Select all, which selects all text content in the edit box. This operation does not involve the clipboard and only changes the text selection range. It is usually used as a preceding step for the **CUT** or **COPY** operation - select all first, and then cut or copy. After execution, all text in the edit box is in the selected state, and the user can perform further operations (such as cut and copy). |
| IME_EXTEND_ACTION_CUT = 3 | Cut, which cuts the currently selected text in the edit box to the system clipboard and deletes the selected text from the edit box. This operation can be executed only when there is selected text in the edit box. After cutting, the deleted text content is saved in the clipboard and can be pasted to another position through the **PASTE** operation. This is applicable to the scenario of moving text. |
| IME_EXTEND_ACTION_COPY = 4 | Copy, which copies the currently selected text in the edit box to the system clipboard, while the original text in the edit box remains unchanged. This operation can be executed only when there is selected text in the edit box. After copying, a copy of the text is saved in the clipboard and can be pasted to another position through the **PASTE** operation. This is applicable to the scenario of reusing text. The difference from **CUT** lies in that **COPY** retains the original text, while **CUT** deletes the original text. |
| IME_EXTEND_ACTION_PASTE = 5 | Paste, which inserts the text content in the system clipboard at the cursor position in the edit box. This operation can be executed only when there is text content in the system clipboard. After pasting, the clipboard content is inserted at the cursor position, and the text after the original cursor automatically moves backward. This is applicable to the scenario of inserting clipboard text into the edit box. |

### InputMethod_TextInputType

```c
enum InputMethod_TextInputType
```

**Description**

Enumerates input types supported by the text edit box, so that the system can adapt the corresponding input method keyboard. Different TextInputType values trigger the input method framework to display different keyboard layouts (such as the number keyboard, email keyboard, URL keyboard, etc.) and set the corresponding input filtering rules. This enum serves as the inputType attribute of **InputMethod_TextConfig**, is set through **OH_TextConfig_SetInputType**, and is obtained through **OH_TextConfig_GetInputType**.

Purpose: Specifies the text input type of the edit box, which affects the input method keyboard layout and input filtering rules.

Value recommendations: Select the most appropriate TextInputType based on the actual input content of the edit box. Use **IME_TEXT_INPUT_TYPE_TEXT** for plain text, **IME_TEXT_INPUT_TYPE_MULTILINE** for multi-line text, **IME_TEXT_INPUT_TYPE_NUMBER** for pure numbers, **IME_TEXT_INPUT_TYPE_VISIBLE_PASSWORD** or **IME_TEXT_INPUT_TYPE_NEW_PASSWORD** for passwords, **IME_TEXT_INPUT_TYPE_EMAIL_ADDRESS** for email addresses, and **IME_TEXT_INPUT_TYPE_ONE_TIME_CODE** for one-time codes. When the type is uncertain, use **IME_TEXT_INPUT_TYPE_NONE** (-1), and the system will use the default keyboard layout.

**Relationships between enum values**: The enum values start from -1, with **NONE** being -1, and the remaining values increase continuously from 0 (0-13), for a total of 14 enum items. **NONE** (-1) is a special value indicating that no input type is specified. The difference between **NONE** and **TEXT** (0) is that **NONE** does not trigger specific keyboard adaptation, while **TEXT** triggers the plain text keyboard. The password-related types (VISIBLE_PASSWORD=7, NUMBER_PASSWORD=8, SCREEN_LOCK_PASSWORD=9, NEW_PASSWORD=11) form a group, and the system may enable secure input mode for password-type input boxes. The number-related types (NUMBER=2, NUMBER_PASSWORD=8, NUMBER_DECIMAL=12) trigger the numeric keyboard layout.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_TEXT_INPUT_TYPE_NONE = -1 | The text input type is NONE, indicating that the edit box has not specified a specific input type. The system will use the default keyboard layout and will not optimize for a specific input scenario. It is applicable to scenarios that do not require special keyboard adaptation, or is used as a placeholder value. |
| IME_TEXT_INPUT_TYPE_TEXT = 0 | Text type, indicating that the edit box accepts plain text input. The system will display the standard text keyboard layout, supporting letters, numbers, and symbols. It is applicable to general text input scenarios (such as remarks, comments, etc.). |
| IME_TEXT_INPUT_TYPE_MULTILINE = 1 | Multi-line type, indicating that the edit box supports multi-line text input. The system will display a text keyboard layout that supports line breaks, and the Enter key function is a line break rather than completion. It is applicable to scenarios that require input of multiple paragraphs of text (such as memos, note editing, etc.). |
| IME_TEXT_INPUT_TYPE_NUMBER = 2 | Number type, indicating that the edit box accepts only numeric input. The system will display the numeric keyboard layout, containing only the 0-9 number keys. It is applicable to pure numeric input scenarios (such as age, quantity, password input boxes, etc.). |
| IME_TEXT_INPUT_TYPE_PHONE = 3 | Phone number type, indicating that the edit box accepts phone number input. The system will display the phone number keyboard layout, containing the 0-9 number keys and commonly used phone number symbols (such as +, -, *, #). It is applicable to phone number input scenarios. |
| IME_TEXT_INPUT_TYPE_DATETIME = 4 | Date type, indicating that the edit box accepts date and time input. The system will display the date input keyboard layout, containing numbers and date-related symbols. It is applicable to date and time input scenarios (such as a date picker input box). |
| IME_TEXT_INPUT_TYPE_EMAIL_ADDRESS = 5 | Email address type, indicating that the edit box accepts email address input. The system will display the email keyboard layout, providing shortcut keys for commonly used email address symbols such as @ and .com on the keyboard. It is applicable to email address input scenarios (such as login email and registration form email fields). |
| IME_TEXT_INPUT_TYPE_URL = 6 | Link type, indicating that the edit box accepts URL input. The system will display the URL keyboard layout, providing shortcut keys for commonly used URL symbols such as /, .com, and .cn on the keyboard. It is applicable to URL input scenarios (such as a browser address bar and link input box). |
| IME_TEXT_INPUT_TYPE_VISIBLE_PASSWORD = 7 | Password type, indicating that the edit box accepts password input, and the password content is visible (not hidden). The system will display the text keyboard layout, but may enable secure input mode (such as disabling screenshots and text preview). It is applicable to scenarios where the entered password needs to be viewed (such as a password confirmation input box). |
| IME_TEXT_INPUT_TYPE_NUMBER_PASSWORD = 8 | Numeric password type, indicating that the edit box accepts only numeric password input. The system will display the numeric keyboard layout and may enable secure input mode. It is applicable to scenarios that require only a numeric password (such as a PIN input box and a 4-digit/6-digit numeric password input box). |
| IME_TEXT_INPUT_TYPE_SCREEN_LOCK_PASSWORD = 9 | Screen lock password type, indicating that the edit box accepts screen lock password input. The system will display a dedicated password keyboard layout and enable the highest level of secure input mode. It is applicable to the device screen lock unlock password input scenario. |
| IME_TEXT_INPUT_TYPE_USER_NAME = 10 | User name type, indicating that the edit box accepts user name input. The system will display the text keyboard layout and may provide optimization for user name input (such as auto-completion suggestions). It is applicable to the user name input box in login and registration scenarios. |
| IME_TEXT_INPUT_TYPE_NEW_PASSWORD = 11 | New password type, indicating that the edit box accepts new password input (such as registration or password change scenarios). The system will display the password keyboard layout and may enable secure input mode and password strength hints. It is applicable to input scenarios for creating a new password or changing a password. |
| IME_TEXT_INPUT_TYPE_NUMBER_DECIMAL = 12 | Decimal number type, indicating that the edit box accepts numeric input with a decimal point. The system will display the numeric keyboard layout and additionally provide a decimal point key. It is applicable to scenarios that require decimal input (such as amount input and numeric parameter input). |
| IME_TEXT_INPUT_TYPE_ONE_TIME_CODE = 13 | Verification code type, indicating that the edit box accepts one-time verification code input. The system will display the numeric keyboard layout and may automatically extract the verification code from SMS messages to fill in. It is applicable to auto-fill scenarios such as SMS verification codes and OTP verification codes. **Initial version:** 20 |

### InputMethod_CommandValueType

```c
enum InputMethod_CommandValueType
```

**Description**

Enumerates private data types, defining the data type of value in **InputMethod_PrivateCommand** and used to support private parameter passing between the input method application and the client. Each **PrivateCommand** instance can hold only one type of value. After obtaining the type of the current value through **OH_PrivateCommand_GetValueType**, call the corresponding GetValue function to obtain the actual value.

**Purpose**: Identifies the data type of the value in a **PrivateCommand** instance and guides the receiver to select the correct **GetValue** function.

Value recommendations: Before obtaining the value of a **PrivateCommand**, you must first obtain the type through **OH_PrivateCommand_GetValueType**, and then select the corresponding GetValue function based on the type: call **OH_PrivateCommand_GetBoolValue** for **IME_COMMAND_VALUE_TYPE_BOOL**, **OH_PrivateCommand_GetIntValue** for **IME_COMMAND_VALUE_TYPE_INT32**, and **OH_PrivateCommand_GetStrValue** for **IME_COMMAND_VALUE_TYPE_STRING**. **IME_COMMAND_VALUE_TYPE_NONE** indicates that no value has been set, in which case no **GetValue** function should be called.

**Relationships between enum values**: The enum values increase continuously from 0 (0-3), for a total of 4 enum items. **NONE** (0) is the initial state, indicating that no value has been set after the **PrivateCommand** is created. The three value types STRING, BOOL, and INT32 are mutually exclusive, and the same **PrivateCommand** instance can hold only one of these value types at any time. After a value of one type is set, the previously set value and its type will be overwritten.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_COMMAND_VALUE_TYPE_NONE = 0 | The private data type is **NONE**, indicating that the **PrivateCommand** instance has not set any value yet. This value is the default type state after the **PrivateCommand** is created. Calling any **GetValue** function (**GetBoolValue**/**GetIntValue**/**GetStrValue**) returns the IME_ERR_QUERY_FAILED error code. |
| IME_COMMAND_VALUE_TYPE_STRING = 1 | String type, indicating that the value of the **PrivateCommand** instance is string data. The corresponding set function is **OH_PrivateCommand_SetStrValue**, and the get function is **OH_PrivateCommand_GetStrValue**. It is applicable to passing data with string semantics such as text configuration, URLs, and JSON-format parameters. |
| IME_COMMAND_VALUE_TYPE_BOOL = 2 | Boolean type, indicating that the value of the **PrivateCommand** instance is Boolean data (**true** or **false**). The corresponding set function is **OH_PrivateCommand_SetBoolValue**, and the get function is **OH_PrivateCommand_GetBoolValue**. It is applicable to passing data with Boolean semantics such as switch states and whether a function is enabled. |
| IME_COMMAND_VALUE_TYPE_INT32 = 3 | 32-bit signed integer type, indicating that the value of the **PrivateCommand** instance is int32_t integer data. The corresponding set function is **OH_PrivateCommand_SetIntValue**, and the get function is **OH_PrivateCommand_GetIntValue**. It is applicable to passing data with integer semantics such as numeric parameters, counts, and version numbers. |

### InputMethod_ErrorCode

```c
enum InputMethod_ErrorCode
```

**Description**

Enumerates error codes that may occur in the input method framework, covering various error scenarios such as parameter check failures, package management exceptions, input method application exceptions, and text editor client exceptions. You should determine the error type based on the specific error code and take appropriate error handling measures. For detailed error handling instructions, see [Input Method Framework Error Codes](errorcode-inputmethod-framework.md).

**Purpose**: Identifies the execution result and error type of various operations in the input method framework, and is used for return value judgment and error handling of APIs.

**Value recommendations**: After calling an input method C API, check whether the return value is **IME_ERR_OK** (0). If a value other than **IME_ERR_OK** is returned, take corresponding measures based on the specific error code: for **IME_ERR_NULL_POINTER**, check whether the parameter is **NULL**; for **IME_ERR_PARAMCHECK**, check the parameter type and range; for **IME_ERR_IMCLIENT**/**IME_ERR_DETACHED**, check the connection state between the edit box and the input method service; for **IME_ERR_IMENGINE**, check the running state of the input method application; for **IME_ERR_QUERY_FAILED**, check the query conditions and data state.

Relationships between enum values: The enum values are divided into three groups: general error codes (0, 1, 401), framework service error codes (for example, 12800001-12800016), and C API-specific error codes (12802000-12802001). The general error codes are applicable to all APIs; the framework service error codes are related to the system service state; the C API-specific error codes are for the null pointer and query failure scenarios unique to the C language API. **IME_ERR_OK** (0) is the success identifier, and the remaining values are error identifiers.

**Since**: 12

| Enum Item| Description|
| -- | -- |
| IME_ERR_OK = 0 | Success. Indicates that the operation completed normally and no additional handling is required. All input method C APIs return this value after normal execution. Developers do not need to execute any error handling logic for this error code. |
| IME_ERR_UNDEFINED = 1 | Undefined error. It may be caused by an internal system exception. It is recommended to check the system logs and contact technical support. This error code indicates that an internal exception that cannot be classified into any other specific error code has occurred in the input method framework. |
| OH_INPUTMETHOD_ERR_PERMISSION_DENIED = 201 | Permission verification failed.<br>**Since:** 26.1.0 |
| IME_ERR_PARAMCHECK = 401 | Parameter check failure. The parameter type, range, or format may be incorrect. Check whether the input parameters meet the API requirements. This error code is returned when the passed-in parameters do not meet the API specifications (for example, an incorrect parameter type or a string length exceeding the limit). |
| OH_INPUTMETHOD_ERR_DEVICE_NOT_SUPPORTED = 801 | The current device does not support this API.<br>**Since:** 26.1.0 |
| IME_ERR_PACKAGEMANAGER = 12800001 | Package management exception. The input method application may not be installed correctly or its package information may be abnormal. Check the input method application state and reinstall it. This error code is returned when the system package management service cannot correctly obtain the input method application information. |
| IME_ERR_IMENGINE = 12800002 | Input method application exception. The input method application may have crashed or may not be running. It is recommended to restart the input method application or switch to another input method. This error code is returned when the input method engine cannot work normally. |
| IME_ERR_IMCLIENT = 12800003 | Input box client exception. The connection between the input box and the input method service may be abnormal. Check whether the application is correctly bound to the input method service. This error code is returned when the communication between the edit box client and the input method service is abnormal. |
| IME_ERR_CONFIG_PERSIST = 12800005 | Configuration persistence failure. This error code is reported when saving the input method configuration to persistent storage fails. For example, scenarios such as saving input method settings and switching input methods. This error code is returned when the input method framework cannot persist configuration changes. It is recommended to check whether the storage permission and storage space are sufficient, or retry later. |
| IME_ERR_CONTROLLER = 12800006 | Input method controller exception. The input method controller may have failed to initialize or its service may be abnormal. It is recommended to check the system service state or restart the device. This error code is returned when the input method controller cannot work normally. |
| IME_ERR_SETTINGS = 12800007 | Input method setter exception. The input method setting parameters may be invalid or the permission may be insufficient. Check the setting parameters and permission configuration. This error code is returned when the input method setting service cannot normally handle configuration changes. |
| IME_ERR_IMMS = 12800008 | Input method management service exception. The input method management service may not be started or may have terminated abnormally. It is recommended to check the system service state or restart the input method management service. This error code is returned when the input method management service (IMMS) cannot work normally. |
| IME_ERR_DETACHED = 12800009 | The input box is not bound. The connection between the input box and the input method service may not be established. Call the binding API to re-establish the connection. This error code is returned when an API that requires a binding relationship is called while the edit box is not bound to the input method service through OH_InputMethodController_Attach. |
| OH_INPUTMETHOD_ERR_NOT_DEFAULT_IME = 12800010 | The current input method application is not the default input method configured by the system. When [OH_InputMethod_InputMethodProxy_RequestSystemInputCapability](capi-inputmethod-inputmethod-proxy-capi-h.md#oh_inputmethod_inputmethodproxy_requestsysteminputcapability) is called to request the translation input capability, this error code is returned if the current input method is not the default input method configured by the system. |
| OH_INPUTMETHOD_ERR_EDITABLE = 12800016 | The input box is in a non-editable state. The input box may still remain bound, and this error cannot be treated as equivalent to being unbound. |
| OH_INPUTMETHOD_ERR_INPUT_TYPE_NOT_SUPPORTED = 12800029 | The input type is not supported. This error code is returned when the requested input capability type has no corresponding subtype configured in the current input method. Typical scenario: when [OH_InputMethod_InputMethodProxy_RequestSystemInputCapability](capi-inputmethod-inputmethod-proxy-capi-h.md#oh_inputmethod_inputmethodproxy_requestsysteminputcapability) is called to request the translation input capability, the current input method has no translation subtype configured. |
| IME_ERR_NULL_POINTER = 12802000 | Null pointer exception. A passed-in parameter may be a null pointer. Check whether the input parameters are correctly initialized. Some C APIs return this error code when they receive a NULL pointer parameter. Developers should ensure that all pointer parameters are non-NULL before calling the API. |
| IME_ERR_QUERY_FAILED = 12802001 | Query failure. The query condition may be invalid or the target data may not exist. Check the query parameters and data state. This error code is returned when the query condition of a Get-type API does not match the actual data. Typical scenario: when OH_PrivateCommand_GetBoolValue is called while the actual type of value is int32_t, this error code is returned to indicate a type mismatch - there is no boolean value in the command. |

### InputMethod_RequestKeyboardReason

```c
enum InputMethod_RequestKeyboardReason
```

**Description**

Enumerates reasons for requesting keyboard input, defining the different trigger sources that trigger a keyboard request, and is used to distinguish different keyboard trigger scenarios so that the input method can perform targeted adaptation. This enum serves as the **requestKeyboardReason** property of InputMethod_AttachOptions and is passed to the input method framework through **OH_InputMethodProxy_ShowTextInput**. Distinguishing the trigger reason can help the input method application optimize keyboard behavior and input experience for different interaction scenarios.

**Purpose**: Identifies the reason for triggering the keyboard display (mouse click, touch operation, or other), used for targeted optimization by the input method application.

Value suggestion: Select the corresponding RequestKeyboardReason based on the actual trigger scenario. Use **IME_REQUEST_REASON_MOUSE** when the input box is triggered by a mouse click, **IME_REQUEST_REASON_TOUCH** when the input box is triggered by touch, and **IME_REQUEST_REASON_OTHER** for other trigger methods (such as API calls and focus switching). Use **IME_REQUEST_REASON_NONE** when the trigger reason is uncertain, and the input method will use the default behavior.

Relationship between enum values: The enum values are not continuous (0, 1, 2, 20). **NONE**/**MOUSE**/**TOUCH** are regular trigger sources (values 0 to 2 are continuous), and **OTHER** is a special trigger source (value 20). **MOUSE** and **TOUCH** represent the two most common direct user interaction trigger methods, and **OTHER** covers all non-direct interaction trigger scenarios. **NONE** does not indicate any trigger reason and is usually used as the default value.

**Since**: 15

| Enum Item| Description|
| -- | -- |
| IME_REQUEST_REASON_NONE = 0 | No specific reason triggers the keyboard request. This value is usually used as the default value, and the input method framework will use the default keyboard pop-up behavior. It is applicable to scenarios where the trigger reason does not need to be distinguished, or as the initial value of AttachOptions. |
| IME_REQUEST_REASON_MOUSE = 1 | The keyboard request is triggered by a mouse operation. The user clicks the input box area with the mouse to trigger the keyboard pop-up, and the input method application can optimize the keyboard behavior for mouse interaction scenarios (for example, providing more precise cursor positioning and a keyboard layout adapted to mouse operation habits). It is applicable to desktop devices or tablet devices that support mouse input. |
| IME_REQUEST_REASON_TOUCH = 2 | The keyboard request is triggered by a touch operation. The user touches the input box area with a finger to trigger the keyboard pop-up, and the input method application can optimize the keyboard behavior for touch interaction scenarios (for example, providing larger key spacing and a keyboard layout adapted to touch operations). It is applicable to finger touch interaction scenarios on mobile devices. |
| IME_REQUEST_REASON_OTHER = 20 | The keyboard request is triggered by other reasons, including but not limited to: The program actively calling the ShowKeyboard/ShowTextInput APIs, automatic focus switching, configuration change triggering, and other non-direct user interaction scenarios. The input method application can perform special adaptation for such scenarios (for example, not displaying a transition animation and using a compact keyboard layout). |

### InputMethod_InputCapabilityType

```c
enum InputMethod_InputCapabilityType
```

**Description**

Enumerates system input capability types, defining the system input capability types that can be requested. It is used by [OH_InputMethod_InputMethodProxy_RequestSystemInputCapability](capi-inputmethod-inputmethod-proxy-capi-h.md#oh_inputmethod_inputmethodproxy_requestsysteminputcapability) to specify the requested system input capability type.

Purpose: Identifies the requested system input capability type (translation input capability), used by an application to request the input method to switch to the corresponding input mode.

Value recommendations: Use **IME_INPUT_CAPABILITY_TYPE_TRANSLATION** when the input method needs to be requested to switch to translation mode.

**Since:** 26.1.0

| Enum Item | Description |
| -- | -- |
| IME_INPUT_CAPABILITY_TYPE_TRANSLATION = 0 | Translation input capability. Used to request the input method to switch to translation mode. The current input method must be the default input method configured by the system; otherwise, the request is rejected and the [OH_INPUTMETHOD_ERR_NOT_DEFAULT_IME](#inputmethod_errorcode) error code is returned. |
