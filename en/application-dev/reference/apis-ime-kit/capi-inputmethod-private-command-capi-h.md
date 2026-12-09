# inputmethod_private_command_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=9135bccd214b4403f559b570823f4d9466d04fc2 translatedAt=2026-12-07T04:59:00.418Z pushedAt=2026-12-08T06:37:13.386Z nl=1 -->

## Overview

Provides methods for creating, destroying, reading, and writing private data objects. InputMethod_PrivateCommand uses a key-value mechanism to support passing custom private data between the input method application and the editor client, for extending input method functions, passing commands for specific scenarios, or exchanging custom configuration information.

The value of this structure supports three data types: boolean (bool), integer (int32_t), and string. However, the same PrivateCommand instance can only set one type of value. Setting a value overwrites the previously set value and its type. When obtaining a value, it is recommended to first determine the current data type of the value through OH_PrivateCommand_GetValueType, and then call the corresponding GetValue function to obtain the actual value. Otherwise, IME_ERR_QUERY_FAILED will be returned when the requested type does not match the actual stored type.

This structure is mainly used in two scenarios: The input method application sends a private command to the editor client through OH_InputMethodProxy_SendPrivateCommand; the editor client receives the private command from the input method application through the OH_TextEditorProxy_ReceivePrivateCommandFunc callback. The total size of all private data and key values sent in a single operation is limited to 32KB, and up to 5 PrivateCommand instances can be sent.

**Header file**: <inputmethod/inputmethod_private_command_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) | InputMethod_PrivateCommand | Indicates the structure type of private data. The private data used for communication between the input box and the input method application adopts a key-value mechanism and supports three value types: bool, int32_t, and string. |

### Functions

| Name| Description                                                 |
| -- |-----------------------------------------------------|
| [InputMethod_PrivateCommand *OH_PrivateCommand_Create(char key[], size_t keyLength)](#oh_privatecommand_create) | Creates an [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance.     |
| [void OH_PrivateCommand_Destroy(InputMethod_PrivateCommand *command)](#oh_privatecommand_destroy) | Destroys an [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance.          |
| [InputMethod_ErrorCode OH_PrivateCommand_SetKey(InputMethod_PrivateCommand *command, char key[], size_t keyLength)](#oh_privatecommand_setkey) | Sets the key value for [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).         |
| [InputMethod_ErrorCode OH_PrivateCommand_SetBoolValue(InputMethod_PrivateCommand *command, bool value)](#oh_privatecommand_setboolvalue) | Sets the value of the Boolean type for [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).   |
| [InputMethod_ErrorCode OH_PrivateCommand_SetIntValue(InputMethod_PrivateCommand *command, int32_t value)](#oh_privatecommand_setintvalue) | Sets the value of the integer type for [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).   |
| [InputMethod_ErrorCode OH_PrivateCommand_SetStrValue(InputMethod_PrivateCommand *command, char value[], size_t valueLength)](#oh_privatecommand_setstrvalue) | Sets the value of the string type for [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).  |
| [InputMethod_ErrorCode OH_PrivateCommand_GetKey(InputMethod_PrivateCommand *command, const char **key, size_t *keyLength)](#oh_privatecommand_getkey) | Obtains the key value from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).         |
| [InputMethod_ErrorCode OH_PrivateCommand_GetValueType(InputMethod_PrivateCommand *command, InputMethod_CommandValueType *type)](#oh_privatecommand_getvaluetype) | Obtains the data type of value from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).   |
| [InputMethod_ErrorCode OH_PrivateCommand_GetBoolValue(InputMethod_PrivateCommand *command, bool *value)](#oh_privatecommand_getboolvalue) | Obtains the value of the Boolean type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). |
| [InputMethod_ErrorCode OH_PrivateCommand_GetIntValue(InputMethod_PrivateCommand *command, int32_t *value)](#oh_privatecommand_getintvalue) | Obtains the value of the integer type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). |
| [InputMethod_ErrorCode OH_PrivateCommand_GetStrValue(InputMethod_PrivateCommand *command, const char **value, size_t *valueLength)](#oh_privatecommand_getstrvalue) | Obtains the value of the string type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).|

## Function Description

### OH_PrivateCommand_Create()

```c
InputMethod_PrivateCommand *OH_PrivateCommand_Create(char key[], size_t keyLength)
```

**Description**

Creates a new [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance. A key value must be specified during creation. The key is the identifier of the private command and is used to distinguish different private data items. The value type of the created instance defaults to IME_COMMAND_VALUE_TYPE_NONE. The value and its type must be set subsequently through SetBoolValue/SetIntValue/SetStrValue.

Usage scenario: When the input method application needs to pass private data to the editor client, call this function first to create a PrivateCommand instance, set the key and value, and then send it through OH_InputMethodProxy_SendPrivateCommand. The PrivateCommand instance received by the editor client in the OH_TextEditorProxy_ReceivePrivateCommandFunc callback can also use this function to create a new reply command.

Prerequisites: The key parameter must be a non-NULL pointer. keyLength must be greater than 0 and must not exceed the 32KB limit on the total size of all private data and key values sent in a single operation.

Effect after use: After a successful call, a pointer to a newly created InputMethod_PrivateCommand instance is returned. The value type of this instance is initially IME_COMMAND_VALUE_TYPE_NONE. The caller needs to manage the lifecycle of this instance and must call OH_PrivateCommand_Destroy to destroy the instance to release memory after use.

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| char key[] | Key value of the private data, used to identify the meaning of the private command. The key value is in string form, and a NULL pointer must not be passed in. The total size of all private data sent in a single and key values is limited to 32KB (including the key and value data of all PrivateCommand instances). It is recommended that the key value have clear semantic identification for the receiver to parse. |
| size_t keyLength | Byte length of the key value, excluding the terminating null character. It must be greater than 0. The size limit of all private data and key values in a single is 32KB. If keyLength is 0, the create behavior is undefined. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) * | Pointer to the newly created [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance if the creation succeeds. The caller must manage the lifecycle of this instance. After use, call [OH_PrivateCommand_Destroy()](#oh_privatecommand_destroy) to destroy the instance to release memory.<br> NULL if the creation fails. Possible failure cause: insufficient memory allocation (the application address space is full). Subsequent operations on a NULL pointer (such as the Set/Get functions) return IME_ERR_NULL_POINTER. |

### OH_PrivateCommand_Destroy()

```c
void OH_PrivateCommand_Destroy(InputMethod_PrivateCommand *command)
```

**Description**

Destroys an [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance and releases the memory resources it occupies, including the internal memory occupied by the key value and the value (string type value).

Usage scenario: When a PrivateCommand instance is no longer used, call this function to destroy the instance. It must be called after the Create function returns successfully and when the instance is no longer referenced by any other object. Note: After sending through OH_InputMethodProxy_SendPrivateCommand, the original instance must still be destroyed by the sender. The lifecycle of an instance received through the ReceivePrivateCommandFunc callback is managed during the callback invocation. After the callback returns, the memory of this instance will be released, and it should no longer be destroyed or accessed.

Lifecycle management: OH_PrivateCommand_Create and OH_PrivateCommand_Destroy must be used in pairs. Each instance created by Create must have a corresponding Destroy call. Otherwise, a memory leak will occur. After calling Destroy, the original pointer becomes an invalid pointer and should no longer be used.

Prerequisites: The command parameter must be a non-NULL pointer returned on success by OH_PrivateCommand_Create.

Effect after use: The memory pointed to by command is released, including the memory of the internally stored key string and value string. The command pointer becomes an invalid pointer. Any subsequent access to a destroyed pointer is undefined behavior.

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance to be destroyed. If NULL is passed in, the function performs no operation and returns safely. It is recommended that the pointer be set to NULL after destruction to avoid misuse of a dangling pointer. |

### OH_PrivateCommand_SetKey()

```c
InputMethod_ErrorCode OH_PrivateCommand_SetKey(InputMethod_PrivateCommand *command, char key[], size_t keyLength)
```

**Description**

Sets the key value of [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). The key value is the identifier of the private command, used by the receiver to distinguish private data with different meanings.

Usage scenario: Call this function when the key value of an existing PrivateCommand instance needs to be modified. The initial key value is usually set during Create. Call this function again if the key needs to be updated.

Prerequisites: The command parameter must be a non-NULL pointer returned on success by OH_PrivateCommand_Create. The key parameter must be a non-NULL pointer. keyLength must be greater than 0.

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance to be set. A NULL pointer must not be passed in; otherwise, IME_ERR_NULL_POINTER is returned. |
| char key[] | Key value used to identify the meaning of the private command. A NULL pointer must not be passed in; otherwise, IME_ERR_NULL_POINTER is returned. It is recommended to use a string with clear semantics as the key, for the receiver to parse and handle. |
| size_t keyLength | Byte length of the key value, excluding the terminating null character. It must be greater than 0. The size limit of all private data and the key value in a single operation is 32KB. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The **command** or **key** parameter passed in is a null pointer.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_SetBoolValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_SetBoolValue(InputMethod_PrivateCommand *command, bool value)
```

**Description**

Sets the boolean type value of [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). After calling this function, the value type of the **PrivateCommand** instance will become **IME_COMMAND_VALUE_TYPE_BOOL**, and other types of value previously set (int32_t or string) will be overwritten.

Usage scenario: Call this function when the value of a private command needs to pass boolean type data, such as passing data with boolean semantics like switch states and whether a feature is enabled.

Prerequisites: The **command** parameter must be a non-NULL pointer returned on success by **OH_PrivateCommand_Create**.

Value type rules: The same **PrivateCommand** instance can hold only one type of value. After calling **SetBoolValue**, the value type becomes **IME_COMMAND_VALUE_TYPE_BOOL**, and the value previously set through **SetIntValue** or **SetStrValue** will be overwritten. Subsequently obtaining the value through **GetIntValue** or **GetStrValue** will return **IME_ERR_QUERY_FAILED**.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance to be set. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| bool value | Boolean value, **true** or **false**. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The value type has been set to **IME_COMMAND_VALUE_TYPE_BOOL**.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, that is, the command parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_SetIntValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_SetIntValue(InputMethod_PrivateCommand *command, int32_t value)
```

**Description**

Sets the integer type value of [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). After calling this function, the value type of the **PrivateCommand** instance will become **IME_COMMAND_VALUE_TYPE_INT32**, and other types of value previously set (bool or string) will be overwritten.

Usage scenario: Call this function when the value of a private command needs to pass integer type data, such as data with integer semantics like numeric parameters, counts, and version numbers.

Prerequisites: The command parameter must be a non-NULL pointer returned on success by **OH_PrivateCommand_Create**.

Value type rules: The same **PrivateCommand** instance can hold only one type of value. After **SetIntValue** is called, the value type becomes **IME_COMMAND_VALUE_TYPE_INT32**, and the value previously set through **SetBoolValue** or **SetStrValue** will be overwritten. Subsequently, **IME_ERR_QUERY_FAILED** will be returned when getting the value through **GetBoolValue** or **GetStrValue**.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance to be set. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| int32_t value | Value of the integer type, a 32-bit signed integer. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The value type has been set to **IME_COMMAND_VALUE_TYPE_INT32**.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, that is, the command parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_SetStrValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_SetStrValue(InputMethod_PrivateCommand *command, char value[], size_t valueLength)
```

**Description**

Sets the string type value of [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). After calling this function, the value type of the **PrivateCommand** instance will become **IME_COMMAND_VALUE_TYPE_STRING**, and other types of value previously set (bool or int32_t) will be overwritten.

Usage scenario: Call this function when the value of a private command needs to pass string type data, such as data with string semantics like text configuration, URLs, and JSON format parameters.

Prerequisites: The command parameter must be a non-NULL pointer returned on success by **OH_PrivateCommand_Create**; the value parameter must be a non-NULL pointer; **valueLength** must be greater than 0.

Value type rules: The same **PrivateCommand** instance can hold only one type of value. After **SetStrValue** is called, the value type becomes **IME_COMMAND_VALUE_TYPE_STRING**, and the value previously set through **SetBoolValue** or **SetIntValue** will be overwritten. Subsequently, **IME_ERR_QUERY_FAILED** will be returned when getting the value through **GetBoolValue** or **GetIntValue**.

Memory management: The value string is provided by the caller. The **SetStrValue** function copies the string content into the internal storage of the **PrivateCommand** instance. The caller can release the original value memory immediately after calling **SetStrValue**, without needing to keep the value pointer valid.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance that is about to be set. A NULL pointer must not be passed in, otherwise **IME_ERR_NULL_POINTER** is returned. |
| char value[] | String type value. A NULL pointer must not be passed in, otherwise **IME_ERR_NULL_POINTER** is returned. The string content is copied to the internal storage of the **PrivateCommand** instance. The caller does not need to keep the value pointer valid after calling **SetStrValue**. |
| size_t valueLength | Byte length of the string data value, excluding the terminating null character. Must be greater than 0. The size limit of all private data and key values in a single call is 32KB. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The value type has been set to **IME_COMMAND_VALUE_TYPE_STRING**.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The command parameter or the value parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_GetKey()

```c
InputMethod_ErrorCode OH_PrivateCommand_GetKey(InputMethod_PrivateCommand *command, const char **key, size_t *keyLength)
```

**Description**

Obtains the key value from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). The key value is the identifier of the private command.

Usage scenario: After the receiver obtains the **PrivateCommand** instance in the **OH_TextEditorProxy_ReceivePrivateCommandFunc** callback, it first obtains the key value through this function, and then decides how to handle the corresponding value data according to the meaning of the key.

Prerequisites: The **command** parameter must be a non-NULL pointer. The **key** and **keyLength** output parameters must be non-NULL pointers, and the memory is allocated by the caller.

Memory management: The lifecycle of the string pointed to by the key pointer is consistent with that of the **command** instance. Do not directly save the key address, because the key pointer will become invalid after the **command** is destroyed. Also, do not directly modify the key content. The recommended practice is to copy the key string into the caller's own memory before use. After the **command** instance is destroyed (after **OH_PrivateCommand_Destroy** is called or after the callback returns), the key pointer becomes invalid. Accessing an invalid pointer is undefined behavior.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance whose key value is to be obtained. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| const char **key | [out] Double pointer to the key value. The lifecycle of key is consistent with that of command. Do not directly save the key address or directly operate on the key content; it is recommended to copy it before use. After the **command** instance is destroyed, the key pointer becomes invalid and should not be accessed again. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| size_t *keyLength | [out] Pointer the byte length of the key value. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The **key** and **keyLength** have been written with a value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **command**, **key**, or **keyLength** is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_GetValueType()

```c
InputMethod_ErrorCode OH_PrivateCommand_GetValueType(InputMethod_PrivateCommand *command, InputMethod_CommandValueType *type)
```

**Description**

Obtains the data type of the **value** from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md). The returned type indicates the type of the **value** currently stored in this instance, and is used to guide which **GetValue** function should be called subsequently to obtain the actual **value**.

Usage scenario: Before obtaining the **value**, you must call this function first to determine the data type of the value, and then call the corresponding **GetValue** function (**GetBoolValue**, **GetIntValue**, or **GetStrValue**) according to the type. If a **GetValue** function that does not match the actual type is called directly, the error code **IME_ERR_QUERY_FAILED** will be returned.

Prerequisites: The **command** parameter must be a non-NULL pointer. The type output parameter must be a non-NULL pointer, and the memory is allocated by the caller.

Usage recommendation: It is recommended that you call **GetValueType** to confirm the type before each retrieval of the **value**, to avoid the **IME_ERR_QUERY_FAILED** error caused by a type mismatch. Typical call sequence: 1. Call **OH_PrivateCommand_GetValueType** to obtain the type; 2. Determine whether to call **OH_PrivateCommand_GetBoolValue**, **OH_PrivateCommand_GetIntValue**, or **OH_PrivateCommand_GetStrValue** according to the type.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance whose value type is to be obtained. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| [InputMethod_CommandValueType](capi-inputmethod-types-capi-h.md#inputmethod_commandvaluetype) *type | [out] Pointer to the data type of the value. The return value is a [InputMethod_CommandValueType](capi-inputmethod-types-capi-h.md#inputmethod_commandvaluetype) enum value: **IME_COMMAND_VALUE_TYPE_NONE** indicates that no value is set; **IME_COMMAND_VALUE_TYPE_STRING** indicates a string type; **IME_COMMAND_VALUE_TYPE_BOOL** indicates a boolean type; **IME_COMMAND_VALUE_TYPE_INT32** indicates a 32-bit signed integer type. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The type has been written to the data type of the current value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer, the command or type parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_GetBoolValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_GetBoolValue(InputMethod_PrivateCommand *command, bool *value)
```

**Description**

Obtains the value of the Boolean type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).

Usage scenario: After confirming through **OH_PrivateCommand_GetValueType** that the value type is **IME_COMMAND_VALUE_TYPE_BOOL**, call this function to obtain the boolean value.

Prerequisites: The **command** parameter must be a non-NULL pointer. The value output parameter must be a non-NULL pointer, and the memory is allocated by the caller. The value type of the current **PrivateCommand** instance must be **IME_COMMAND_VALUE_TYPE_BOOL**; otherwise, it will return **IME_ERR_QUERY_FAILED**.

Type mismatch handling: If the current value type is not **IME_COMMAND_VALUE_TYPE_BOOL** (for example, **IME_COMMAND_VALUE_TYPE_INT32** or **IME_COMMAND_VALUE_TYPE_STRING**), this function will return the error code **IME_ERR_QUERY_FAILED**, which indicates a query failure, meaning there is no boolean value in the command. It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type before obtaining the value.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance whose value is to be obtained. **NULL** must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| bool *value | [out] Pointer to the boolean type value. This parameter is an output pointer. The caller needs to allocate memory of a bool type variable and pass its address. **NULL** must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The memory pointed to by the value pointer has been written with a boolean value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer; the **command** or **value** parameter is **NULL**.<br>     [IME_ERR_QUERY_FAILED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Query failure; there is no boolean value in the command, that is, the current value type is not **IME_COMMAND_VALUE_TYPE_BOOL** (type mismatch). It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_GetIntValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_GetIntValue(InputMethod_PrivateCommand *command, int32_t *value)
```

**Description**

Obtains the value of the integer type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).

Usage scenario: After confirming through **OH_PrivateCommand_GetValueType** that the value type is **IME_COMMAND_VALUE_TYPE_INT32**, call this function to obtain the integer value.

Prerequisites: The command parameter must be a non-NULL pointer. The value output parameter must be a non-NULL pointer, and the memory is allocated by the caller. The value type of the current **PrivateCommand** instance must be **IME_COMMAND_VALUE_TYPE_INT32**. Otherwise, it will return **IME_ERR_QUERY_FAILED**.

Type mismatch handling: If the current value type is not **IME_COMMAND_VALUE_TYPE_INT32** (for example, **IME_COMMAND_VALUE_TYPE_BOOL** or **IME_COMMAND_VALUE_TYPE_STRING**), this function will return the **IME_ERR_QUERY_FAILED** error code, which indicates a query failure: There is no integer value in the command. It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type before obtaining the value.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance whose value is to be obtained. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| int32_t *value | Output parameter used to receive the value of the integer type. This parameter is an output pointer. The caller needs to allocate memory of an int32_t type variable and pass its address. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The memory pointed to by the value pointer has been written with an integer value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **command** or **value** parameter is **NULL**.<br>     [IME_ERR_QUERY_FAILED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Query failure. There is no integer value in the command, that is, the current value type is not **IME_COMMAND_VALUE_TYPE_INT32** (type mismatch). It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_PrivateCommand_GetStrValue()

```c
InputMethod_ErrorCode OH_PrivateCommand_GetStrValue(InputMethod_PrivateCommand *command, const char **value, size_t *valueLength)
```

**Description**

Obtains the value of the string type from [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md).

Usage scenario: After the value type is confirmed as **IME_COMMAND_VALUE_TYPE_STRING** through **OH_PrivateCommand_GetValueType**, call this function to obtain the string value.

Prerequisites: The **command** parameter must be a non-NULL pointer. The **value** and **valueLength** output parameters must be non-NULL pointers, and the memory is allocated by the caller. The value type of the current **PrivateCommand** instance must be **IME_COMMAND_VALUE_TYPE_STRING**. Otherwise, it will return **IME_ERR_QUERY_FAILED**.

Type mismatch handling: If the current value type is not **IME_COMMAND_VALUE_TYPE_STRING** (for example, **IME_COMMAND_VALUE_TYPE_BOOL** or **IME_COMMAND_VALUE_TYPE_INT32**), this function will return the **IME_ERR_QUERY_FAILED** error code, which indicates a query failure: There is no string value in the command. It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type before obtaining the value.

Memory management: The lifecycle of the string pointed to by the value pointer is consistent with that of the **command** instance. Do not directly save the value address, because the value pointer will become invalid after the **command** is destroyed. You should not directly modify the value content. The recommended practice is to copy the string into the caller's own memory before use. After the **command** instance is destroyed (after **OH_PrivateCommand_Destroy** or after the callback returns), the value pointer becomes invalid. Accessing an invalid pointer is undefined behavior.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) *command | Pointer to the [InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md) instance whose value is to be obtained. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| const char **value | [out] Double pointer to the string type value. The lifecycle of value is consistent with that of command. Do not directly save the value address or modify the value content. It is recommended to copy it before use. After the command instance is destroyed, the value pointer becomes invalid and should not be accessed again. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |
| size_t *valueLength | [out] Pointer to the byte length of the string type value. A NULL pointer must not be passed in; otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The **value** and **valueLength** have been written with a value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **command**, **value**, or **valueLength** parameter is **NULL**.<br>     [IME_ERR_QUERY_FAILED](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Query failure. There is no string value in the command, that is, the current value type is not **IME_COMMAND_VALUE_TYPE_STRING** (type mismatch). It is recommended that you call **OH_PrivateCommand_GetValueType** to confirm the type.<br>  For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |
