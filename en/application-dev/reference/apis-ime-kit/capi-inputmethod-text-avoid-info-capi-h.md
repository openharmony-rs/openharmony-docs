# inputmethod_text_avoid_info_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=9135bccd214b4403f559b570823f4d9466d04fc2 translatedAt=2026-12-07T04:58:21.043Z pushedAt=2026-12-08T06:37:13.385Z nl=1 -->

## Overview

Provides methods for creating, destroying, and reading/writing an input box avoidance information object, used to dynamically adjust the position of the input box when the soft keyboard pops up, so as to avoid occluding the input content.

**InputMethod_TextAvoidInfo** describes the position and height information of the edit box on the screen. The input method framework calculates the avoidance area based on this information, so that the edit box can automatically move up or adjust its layout when the keyboard pops up, ensuring that the input area remains visible and operable to the user. As a sub-property of **InputMethod_TextConfig**, this struct is obtained from TextConfig through **OH_TextConfig_GetTextAvoidInfo**, and is used to pass the avoidance parameters of the edit box to the input method framework.

**File to include**: <inputmethod/inputmethod_text_avoid_info_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) | InputMethod_TextAvoidInfo | Input box avoidance information. Information used by the input box to avoid the keyboard display area, including the Y coordinate and height of the edit box. |

### Function

| Name| Description                                           |
| -- |-----------------------------------------------|
| [InputMethod_TextAvoidInfo *OH_TextAvoidInfo_Create(double positionY, double height)](#oh_textavoidinfo_create) | Creates an [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance.|
| [void OH_TextAvoidInfo_Destroy(InputMethod_TextAvoidInfo *info)](#oh_textavoidinfo_destroy) | Destroys an [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance.     |
| [InputMethod_ErrorCode OH_TextAvoidInfo_SetPositionY(InputMethod_TextAvoidInfo *info, double positionY)](#oh_textavoidinfo_setpositiony) | Sets the Y coordinate in [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md).   |
| [InputMethod_ErrorCode OH_TextAvoidInfo_SetHeight(InputMethod_TextAvoidInfo *info, double height)](#oh_textavoidinfo_setheight) | Sets the height in [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md).    |
| [InputMethod_ErrorCode OH_TextAvoidInfo_GetPositionY(InputMethod_TextAvoidInfo *info, double *positionY)](#oh_textavoidinfo_getpositiony) | Obtains the Y coordinate from [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md).    |
| [InputMethod_ErrorCode OH_TextAvoidInfo_GetHeight(InputMethod_TextAvoidInfo *info, double *height)](#oh_textavoidinfo_getheight) | Obtains the height from [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md).     |

## Function Description

### OH_TextAvoidInfo_Create()

```c
InputMethod_TextAvoidInfo *OH_TextAvoidInfo_Create(double positionY, double height)
```

**Description**

Creates a new [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance. This function creates an avoidance information object based on the specified Y coordinate and height, used to describe the position and size of the edit box on the physical screen.

Use case: When the edit box needs to pass avoidance parameters to the input method framework, first call this function to create a **TextAvoidInfo** instance, set the Y coordinate and height of the edit box, and then pass the information to the input method framework through **InputMethod_TextConfig**. The input method framework calculates the adjustment area of the edit box after the keyboard pops up based on the avoidance information.

Postcondition: On success, a pointer to a newly created **InputMethod_TextAvoidInfo** instance is returned, and the instance contains the specified **positionY** and **height** values. The caller is responsible for the lifecycle management of the instance, and must call **OH_TextAvoidInfo_Destroy** to destroy the instance to release memory after use.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| double positionY | Y coordinate value of the input box position, in px. The Y coordinate value is the absolute value of the distance between the input box vertex and the top side of the physical screen. The value range is ≥ 0. It is recommended to use the actual coordinate values of the physical screen. If a negative value is passed in, the creation still succeeds, but the value is meaningless in the actual avoidance calculation. |
| double height | Input box height, in px. The value range is ≥ 0. It is recommended to use the actual pixel height of the edit box. If a negative value is passed in, the creation still succeeds, but the value is meaningless in the actual avoidance calculation. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) * | If the creation succeeds, returns a pointer to the newly created [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance. The caller must be responsible for the lifecycle management of the instance and call [OH_TextAvoidInfo_Destroy()](#oh_textavoidinfo_destroy) to destroy the instance to release memory after use.<br> If the creation fails, returns **NULL**. Possible failure cause: Insufficient memory allocation (the application address space is full). Subsequent operations on a NULL pointer (such as **Set**/**Get** functions) **IME_ERR_NULL_POINTER** is returned. |

### OH_TextAvoidInfo_Destroy()

```c
void OH_TextAvoidInfo_Destroy(InputMethod_TextAvoidInfo *info)
```

**Description**

Destroys an [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance and releases the memory resources it occupies.

Use case: When a **TextAvoidInfo** instance is no longer in use, call this function to destroy the instance. It must be called after the **Create** function returns success and when the instance is no longer referenced by any other object.

Lifecycle management: **OH_TextAvoidInfo_Create** and **OH_TextAvoidInfo_Destroy** must be used in pairs. Each instance created by Create must have a corresponding **Destroy** call; otherwise, a memory leak occurs. After **Destroy** is called, the original pointer becomes invalid and must no longer be used.

Precondition: The **info** parameter must be a non-NULL pointer returned on success by **OH_TextAvoidInfo_Create**.

Postcondition: The memory pointed to by **info** is released, and the info pointer becomes invalid. Any subsequent access to a destroyed pointer is undefined behavior.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) *info | Pointer to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance to be destroyed. If **NULL** is passed in, the function performs no operation and returns safely. It is recommended to set the pointer to **NULL** after destruction to avoid misuse of the dangling pointer. |

### OH_TextAvoidInfo_SetPositionY()

```c
InputMethod_ErrorCode OH_TextAvoidInfo_SetPositionY(InputMethod_TextAvoidInfo *info, double positionY)
```

**Description**

Sets the Y coordinate value in [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md). The Y coordinate value indicates the absolute value of the distance between the input box vertex and the upper side of the physical screen.

Use case: When the text box position changes (for example, window movement or layout adjustment), the Y coordinate value in the avoidance information needs to be updated, so that the input method framework can, based on the latest position, recalculate the avoidance area.

Precondition: The **info** parameter must be a non-NULL pointer returned on success by **OH_TextAvoidInfo_Create**.

**Since**: 12


**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) *info | Pointer to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance whose value is to be set. Passing in a NULL pointer is not allowed, otherwise **IME_ERR_NULL_POINTER** is returned. |
| double positionY | Y coordinate value, that is, the absolute value of the distance between the input box vertex and the upper side of the physical screen, in px. The value range is ≥ 0, and it is recommended to use the actual coordinate values of the physical screen. Passing in a negative value does not report an error, but it is meaningless in the actual avoidance calculation. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **info** parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextAvoidInfo_SetHeight()

```c
InputMethod_ErrorCode OH_TextAvoidInfo_SetHeight(InputMethod_TextAvoidInfo *info, double height)
```

**Description**

Sets the height value in [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md). The height value indicates the vertical pixel size occupied by the edit box on the screen.

Use case: when the edit box height changes (for example, layout adjustment or window scaling), the height value in the avoidance information needs to be updated, so that the input method framework can, based on the latest height, recalculate the avoidance area. The calculation of the avoidance area depends on the combination of **positionY** and **height**, ensuring that the edit box is not occluded when the keyboard pops up.

Precondition: The **info** parameter must be a non-NULL pointer returned on success by **OH_TextAvoidInfo_Create**.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) *info | Pointer to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance whose value is to be set. Passing in a NULL pointer is not allowed, otherwise, **IME_ERR_NULL_POINTER** is returned. |
| double height | Height value, in px. The value range is ≥ 0, and it is recommended to use the actual pixel height of the edit box. Passing in a negative value does not report an error, but it is meaningless in the actual avoidance calculation. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **info** parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextAvoidInfo_GetPositionY()

```c
InputMethod_ErrorCode OH_TextAvoidInfo_GetPositionY(InputMethod_TextAvoidInfo *info, double *positionY)
```

**Description**

Obtains the Y coordinate value from [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md). The Y coordinate value is the absolute value of the distance between the input box vertex and the upper side of the physical screen.

Use case: When the input method application processes the avoidance logic, it needs to obtain the Y coordinate value of the edit box to determine the vertical position of the edit box on the screen, so as to determine whether the text box position or layout needs to be adjusted.

Precondition: The **info** parameter must be a non-NULL pointer returned on success by **OH_TextAvoidInfo_Create**; the **positionY** output parameter must be a non-NULL pointer of the double type, and must be allocated by the caller.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) *info | Pointer to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance whose value is to be obtained. Passing in a NULL pointer is not allowed, otherwise **IME_ERR_NULL_POINTER** is returned. |
| double *positionY | [out] Pointer to the Y coordinate value, that is, the absolute value of the distance between the input box vertex and the upper side of the physical screen, in px. This parameter is an output pointer. The caller must allocate memory of a double type variable and pass its address. Passing in a NULL pointer is not allowed, otherwise **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The memory pointed to by the positionY pointer has been written with the Y coordinate value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **info** or **positionY** parameter is **NULL**. **positionY** must point to a valid double type variable.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_TextAvoidInfo_GetHeight()

```c
InputMethod_ErrorCode OH_TextAvoidInfo_GetHeight(InputMethod_TextAvoidInfo *info, double *height)
```

**Description**

Obtains the height value from [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md). The height value indicates the vertical pixel size occupied by the edit box on the screen.

Use case: When the input method application processes the avoidance logic, it needs to obtain the height value of the edit box and combine it with the Y coordinate value to determine the complete vertical range of the edit box on the screen (from **positionY** to **positionY**+**height**), so as to determine whether the edit box will be occluded by the keyboard.

Precondition: The **info** parameter must be a non-NULL pointer returned on success by **OH_TextAvoidInfo_Create**; the **height** output parameter must be a non-NULL double type pointer, and the memory is allocated by the caller.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) *info | Pointer to the [InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md) instance whose value is to be obtained. Passing in a NULL pointer is not allowed, otherwise, **IME_ERR_NULL_POINTER** is returned. |
| double *height | Output parameter used to receive the input box height, in px. This parameter is an output pointer. The caller must allocate memory of a double type variable and pass its address. Passing in a NULL pointer is not allowed, otherwise, **IME_ERR_NULL_POINTER** is returned. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>     [IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The memory pointed to by the height pointer has been written with the height value.<br>     [IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has expired.<br>     [IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. The **info** or **height** parameter is **NULL**.<br> For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |
