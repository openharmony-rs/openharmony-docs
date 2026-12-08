# inputmethod_cursor_info_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=9135bccd214b4403f559b570823f4d9466d04fc2 translatedAt=2026-12-07T04:50:55.934Z pushedAt=2026-12-08T06:37:13.379Z nl=1 -->

## Overview

Provides methods for creating, destroying, reading, and writing cursor information objects.

Functionality: Creates and manages **InputMethod_CursorInfo** instances to describe the position and size of the cursor on the physical screen during text input. Cursor information is the key data for the input method service to determine the cursor area and implement precise input and cursor following.

Usage scenario: **CursorInfo** is used in the following two scenarios:
1. Set cursor information in **TextConfig**: When the application returns **TextConfig** in the **GetTextConfig** callback, the **CursorInfo** contained in it notifies the input method of the current cursor position, and the input method locates the cursor area accordingly.
2. Actively notify cursor update: When the cursor position changes (for example, the user moves the cursor or text insertion causes the cursor to shift), the application actively notifies the input method of the latest cursor position through **OH_InputMethodProxy_NotifyCursorUpdate**.

Effect after use: The input method adjusts the keyboard panel position based on the cursor position in **CursorInfo** to implement the cursor following effect, and displays the candidate word area near the cursor.

**File to include**: <inputmethod/inputmethod_cursor_info_capi.h>

**Library**: libohinputmethod.so

**System capability**: SystemCapability.MiscServices.InputMethodFramework

**Since**: 12

**Related module**: [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name| typedef Keyword| Description|
| -- | -- | -- |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) | InputMethod_CursorInfo | Cursor information, which describes the position and size of the cursor on the physical screen. This is an opaque type. The caller must not directly access its member variables and can only operate on it through the functions provided by this header file. The coordinates must be absolute coordinates of the physical screen, in px. |

### Function

| Name| Description                                        |
| -- |--------------------------------------------|
| [InputMethod_CursorInfo *OH_CursorInfo_Create(double left, double top, double width, double height)](#oh_cursorinfo_create) | Creates a new **InputMethod_CursorInfo** instance. It must be used in a paired call with **OH_CursorInfo_Destroy**. |
| [void OH_CursorInfo_Destroy(InputMethod_CursorInfo *cursorInfo)](#oh_cursorinfo_destroy) | Destroys an **InputMethod_CursorInfo** instance and releases the memory allocated by the **Create** function. |
| [InputMethod_ErrorCode OH_CursorInfo_SetRect(InputMethod_CursorInfo *cursorInfo, double left, double top, double width, double height)](#oh_cursorinfo_setrect) | Sets cursor information content. The coordinates must be absolute coordinates of the physical screen, in px, with a value range greater than or equal to 0. |
| [InputMethod_ErrorCode OH_CursorInfo_GetRect(InputMethod_CursorInfo *cursorInfo, double *left, double *top, double *width, double *height)](#oh_cursorinfo_getrect) | Obtains cursor information content. The output values are absolute coordinates of the physical screen, in px, with a value range greater than or equal to 0. |

## Function Description

### OH_CursorInfo_Create()

```c
InputMethod_CursorInfo *OH_CursorInfo_Create(double left, double top, double width, double height)
```

**Description**

Creates a new [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance and initializes the position and size information of the cursor.

Paired call: This function must be called in pair with [OH_CursorInfo_Destroy()](#oh_cursorinfo_destroy). The object created by **Create** must be destroyed through **Destroy**; otherwise, it will cause a memory leak.

Lifecycle management:
- After creation, the cursor information can be modified through **SetRect** and read through **GetRect**.
- A **CursorInfo** instance can be passed to the input method as a property of **TextConfig** (returned in the **GetTextConfig** callback).
- A **CursorInfo** instance can also be used as a parameter of **NotifyCursorUpdate** to actively notify the input method of a cursor update.
- In both scenarios, the memory of **CursorInfo** is managed by the caller. The input method reads the data only during callback execution or during the **NotifyCursorUpdate** call, and no longer holds a reference after completion.
- It must be destroyed through **Destroy** when no longer needed.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| double left | [in] Absolute value of the distance from the cursor leftmost point to the left edge of the physical screen.<br>Usage scenario: identifies the horizontal start position of the cursor on the screen, and the input method locates the cursor area accordingly.<br>Effect after use: The input method determines the horizontal position of the cursor based on the left value to implement the cursor following effect of the keyboard panel.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It must be the absolute coordinate value of the physical screen, and must not use relative coordinates (such as coordinates relative to the parent component or window). In multi-window scenarios, the absolute coordinates of the physical screen must still be used.<br>Effective mechanism: The input method service calculates the actual position of the cursor on the screen based on this value. |
| double top | Input parameter, the absolute value of the distance from the cursor top vertex to the top edge of the physical screen.<br>Usage scenario: identifies the vertical start position of the cursor on the screen.<br>Effect after use: The input method determines the vertical position of the cursor based on the top value, which is used for keyboard avoidance calculation and candidate word positioning.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It must be the absolute coordinate value of the physical screen, and must not use relative coordinates. |
| double width | [in] Width of the cursor.<br>Usage scenario: describes the horizontal size of the cursor, and the input method determines the cursor area size accordingly.<br>Effect after use: The input method adjusts the positioning of the candidate word area based on the cursor width.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It is usually set to the actual display width of the cursor. The width of a single-character cursor is usually 1-2px, and the width of the selection cursor is the width of the selected text. |
| double height | [in] Height of the cursor.<br>Usage scenario: describes the vertical size of the cursor, and the input method determines the cursor area size and calculates the avoidance area accordingly.<br>Effect after use: The input method adjusts the avoidance area of the keyboard panel based on the cursor height.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It is usually set to the actual display height of the cursor, which is consistent with the text line height. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) * | Pointer type.<br>On success: A pointer to the newly created **InputMethod_CursorInfo** instance is returned. The pointer is valid and can be used for subsequent operations.<br>On failure: **NULL** is returned. Possible failure causes include exhaustion of the application's address space (insufficient memory).<br>NULL check: The caller must check whether the return value is **NULL** before using it. If it is **NULL**, the pointer must not be used. The memory status should be investigated or the operation retried later.<br>Memory management: The memory of the returned pointer is allocated internally by the **Create** function. The caller must release it through **OH_CursorInfo_Destroy** and must not use **free()** or any other method to release it. |

### OH_CursorInfo_Destroy()

```c
void OH_CursorInfo_Destroy(InputMethod_CursorInfo *cursorInfo)
```

**Description**

Destroys an [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) instance and releases the memory resources allocated by the **Create** function.

Paired call: It must be called in pair with **OH_CursorInfo_Create**. Each instance created by **Create** must be destroyed by calling **Destroy** exactly once.

Lifecycle management:
- After **Destroy** is called, the **cursorInfo** pointer is no longer valid and must not be used.
- Destroy must not be called twice on the same **cursorInfo** pointer; otherwise it will cause a double-free.
- If **cursorInfo** is being used by an input method callback (for example, during **GetTextConfig** callback execution), **Destroy** must not be called during this period. It should be destroyed after the callback returns.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) *cursorInfo | Input pointer to the **InputMethod_CursorInfo** instance to be destroyed.<br>Usage scenario: called when the **CursorInfo** is no longer needed, typically after the **NotifyCursorUpdate** call is completed or when the application exits.<br>Effect after use: The memory of the **cursorInfo** is released, and the pointer is no longer valid.<br>NULL pointer handling: if **cursorInfo** is **NULL**, the **Destroy** function does nothing (safe handling) and will not cause a crash. However, it is recommended that the caller avoid passing in **NULL**.<br>Memory release responsibility: The caller is responsible for calling Destroy at an appropriate time to release the memory. |

### OH_CursorInfo_SetRect()

```c
InputMethod_ErrorCode OH_CursorInfo_SetRect(InputMethod_CursorInfo *cursorInfo, double left, double top, double width, double height)
```

**Description**

Sets the cursor information content and updates the position and size of the cursor. This is suitable for modifying cursor information on an existing **CursorInfo** instance without recreating the instance.

Prerequisites: **cursorInfo** must be a valid instance created through **OH_CursorInfo_Create**.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) *cursorInfo | [in] Pointer to the **InputMethod_CursorInfo** instance.<br>NULL pointer handling: It must not be **NULL**. Passing **NULL** returns **IME_ERR_NULL_POINTER**.<br>Prerequisites: It must be a valid instance created through **OH_CursorInfo_Create**. |
| double left | [in] Absolute value of the distance from the leftmost point to the left edge of the physical screen.<br>Parameter unit: px (physical pixels).<br>Value range: ≥ 0.<br>Value selection principles: It must be the absolute coordinate value of the physical screen, must not use relative coordinates.<br>Effective mechanism: after setting, the original **left** value is overwritten, and the next **GetRect** returns the new value. |
| double top | [in] Absolute value of the distance from the top vertex to the top edge of the physical screen.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It must be the absolute coordinate value of the physical screen, must not use relative coordinates. |
| double width | [in] Width of the cursor.<br>Usage scenario: describe the horizontal size of the cursor, the input method determines the cursor area size accordingly.<br>Effect after use: The input method adjusts the positioning of the candidate word area based on the cursor width.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It is usually set to the actual display width of the cursor, the width of a single-character cursor is usually 1-2px, the width of the selection cursor is the width of the selected text. |
| double height | [in] Height of the cursor.<br>Usage scenario: describe the vertical size of the cursor, the input method determines the cursor area size and calculates the avoidance area accordingly.<br>Effect after use: The input method adjusts the avoidance area of the keyboard panel based on the cursor height.<br>Parameter unit: px (physical pixel).<br>Value range: ≥ 0.<br>Value selection principles: It is usually set to the actual display height of the cursor, which is consistent with the text line height. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. The cursor information has been updated.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. This error code is returned when **cursorInfo** is **NULL**. Ensure before calling that **cursorInfo** is a valid pointer.<br>Error handling recommendation: If **IME_ERR_NULL_POINTER** is returned, check whether **cursorInfo** is a valid pointer. For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |

### OH_CursorInfo_GetRect()

```c
InputMethod_ErrorCode OH_CursorInfo_GetRect(InputMethod_CursorInfo *cursorInfo, double *left, double *top, double *width, double *height)
```

**Description**

Obtains cursor information content and reads the position and size of the cursor.

Prerequisites: **cursorInfo** must be a valid instance created through **OH_CursorInfo_Create**. **left**, **top**, **width**, and **height** must point to valid **double** variables.

**Since**: 12

**Parameters**

| Name| Description|
| -- | -- |
| [InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md) *cursorInfo | Input pointer to an **InputMethod_CursorInfo** instance.<br>NULL pointer handling: It must not be **NULL**. Passing in **NULL** returns **IME_ERR_NULL_POINTER**.<br>Prerequisites: It must be a valid instance created through **OH_CursorInfo_Create**. |
| double *left | Output pointer to the absolute value of the distance from the leftmost point to the left edge of the physical screen.<br>Parameter unit: px (physical pixel).<br>Output value range: ≥ 0.<br>NULL pointer handling: It must not be **NULL**. Passing in **NULL** returns **IME_ERR_NULL_POINTER**.<br>Memory allocation responsibility: The memory of the double variable is allocated by the caller. **GetRect** only writes the value and does not allocate memory. |
| double *top | Output pointer to the absolute value of the distance from the top vertex to the top edge of the physical screen.<br>Parameter unit: px (physical pixel).<br>Output value range: ≥ 0.<br>NULL pointer handling: It must not be **NULL**.<br>Memory allocation responsibility: The memory of the double variable is allocated by the caller. |
| double *width | Output pointer to the width of the cursor.<br>Parameter unit: px (physical pixel).<br>Output value range: ≥ 0.<br>NULL pointer handling: It must not be **NULL**.<br>Memory allocation responsibility: The memory of the double variable is allocated by the caller. |
| double *height | Output pointer to the height of the cursor.<br>Parameter unit: px (physical pixel).<br>Output value range: ≥ 0.<br>NULL pointer handling: It must not be NULL.<br>Memory allocation responsibility: The memory of the double variable is allocated by the caller. |

**Returns**

| Type| Description|
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | Result code.<br>[IME_ERR_OK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Operation successful. **left**, **top**, **width**, and **height** have been assigned the correct cursor information.<br>[IME_ERR_PARAMCHECK](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - The object handle is not registered or has become invalid.<br>[IME_ERR_NULL_POINTER](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) - Unexpected null pointer. This error code is returned when **cursorInfo**, **left**, **top**, **width**, or **height** is **NULL**. Ensure before calling that all parameters are valid pointers.<br>Error handling recommendation: If **IME_ERR_NULL_POINTER** is returned, check whether all parameters are valid pointers; if **IME_ERR_OK** is returned, the four output parameters are the correct cursor information values. For details about the error codes, see [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode). |
