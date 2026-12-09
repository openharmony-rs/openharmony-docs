# inputmethod_preview_text_style_capi.h
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=7e7226389f916a0b22ad1d85f38fc3430686aa8f translatedAt=2026-12-07T04:51:50.830Z pushedAt=2026-12-08T06:37:13.382Z nl=1 -->

## Overview

Provides APIs for creating and destroying a preview text style object and accessing its attributes. The object is an opaque type, and applications cannot directly read or write its members.

**File to include:** \<inputmethod/inputmethod_preview_text_style_capi.h>

**Library:** libohinputmethod.so

**System capability:** SystemCapability.MiscServices.InputMethodFramework

**Since:** 26.1.0

**Related module:** [InputMethod](capi-inputmethod.md)

## Summary

### Structs

| Name | typedef Keyword | Description |
| -- | -- | -- |
| [OH_InputMethod_PreviewTextStyle](capi-inputmethod-oh-inputmethod-previewtextstyle.md) | OH_InputMethod_PreviewTextStyle | Preview text style object. |

### Functions

| Name | Description |
| -- | -- |
| [OH_InputMethod_PreviewTextStyle_Create()](#oh_inputmethod_previewtextstyle_create) | Creates a preview text style object. |
| [OH_InputMethod_PreviewTextStyle_Destroy()](#oh_inputmethod_previewtextstyle_destroy) | Destroys the style object created by Create. |
| [OH_InputMethod_PreviewTextStyle_SetUnderlineStyle()](#oh_inputmethod_previewtextstyle_setunderlinestyle) | Sets the underline style. |
| [OH_InputMethod_PreviewTextStyle_GetUnderlineStyle()](#oh_inputmethod_previewtextstyle_getunderlinestyle) | Obtains the underline style. |
| [OH_InputMethod_PreviewTextStyle_SetUnderlineColor()](#oh_inputmethod_previewtextstyle_setunderlinecolor) | Sets the underline color. The color format is 0xRRGGBB. The alpha channel is invalid and ignored by the edit box. |
| [OH_InputMethod_PreviewTextStyle_GetUnderlineColor()](#oh_inputmethod_previewtextstyle_getunderlinecolor) | Obtains the color value saved in the object. |
| [OH_InputMethod_PreviewTextStyle_HasUnderlineColor()](#oh_inputmethod_previewtextstyle_hasunderlinecolor) | Queries whether the color is explicitly set. |

## Function Description

### OH_InputMethod_PreviewTextStyle_Create()

```c
OH_InputMethod_PreviewTextStyle *OH_InputMethod_PreviewTextStyle_Create(void)
```

**Description**

Creates a preview text style object. The default style is **NONE**, the color is **0**, and the color is not explicitly set.

**Since:** 26.1.0

**Return**

| Type | Description |
| -- | -- |
| [OH_InputMethod_PreviewTextStyle](capi-inputmethod-oh-inputmethod-previewtextstyle.md) * | Newly created style object. **NULL** is returned if the creation fails. |

### OH_InputMethod_PreviewTextStyle_Destroy()

```c
void OH_InputMethod_PreviewTextStyle_Destroy(OH_InputMethod_PreviewTextStyle *style)
```

**Description**

Destroys the style object created by **Create**. No operation is performed when **NULL** is passed in. After the object is released, the pointer must not be accessed again.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Object to destroy. |

### OH_InputMethod_PreviewTextStyle_SetUnderlineStyle()

```c
InputMethod_ErrorCode OH_InputMethod_PreviewTextStyle_SetUnderlineStyle(
    OH_InputMethod_PreviewTextStyle *style, OH_InputMethod_UnderlineStyle underlineStyle)
```

**Description**

Sets the underline style. For available values, see [OH_InputMethod_UnderlineStyle](capi-inputmethod-types-capi-h.md).

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Style object, which must not be **NULL**. |
| underlineStyle | Underline style, which uses the value defined in the enum. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | **IME_ERR_OK**: Operation successful.. **IME_ERR_NULL_POINTER**: An unexpected null pointer is passed in. |

### OH_InputMethod_PreviewTextStyle_GetUnderlineStyle()

```c
InputMethod_ErrorCode OH_InputMethod_PreviewTextStyle_GetUnderlineStyle(
    OH_InputMethod_PreviewTextStyle *style, OH_InputMethod_UnderlineStyle *underlineStyle)
```

**Description**

Obtains the underline style.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Style object, which must not be **NULL**. |
| underlineStyle | Output parameter that stores the underline style, which must not be **NULL**. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | **IME_ERR_OK**: Operation successful.. **IME_ERR_NULL_POINTER**: An unexpected null pointer is passed in. |

### OH_InputMethod_PreviewTextStyle_SetUnderlineColor()

```c
InputMethod_ErrorCode OH_InputMethod_PreviewTextStyle_SetUnderlineColor(
    OH_InputMethod_PreviewTextStyle *style, uint32_t underlineColor)
```

**Description**

Sets the underline color. The color format is 0xRRGGBB. The alpha channel is invalid and ignored by the edit box. After the call succeeds, the color is marked as explicitly set, and **HasUnderlineColor** outputs **true**. This also applies when the color is **0**.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Style object, which must not be **NULL**. |
| underlineColor | Underline color. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | **IME_ERR_OK**: Operation successful.**IME_ERR_NULL_POINTER**: An unexpected null pointer is passed in. |

### OH_InputMethod_PreviewTextStyle_GetUnderlineColor()

```c
InputMethod_ErrorCode OH_InputMethod_PreviewTextStyle_GetUnderlineColor(
    OH_InputMethod_PreviewTextStyle *style, uint32_t *underlineColor)
```

**Description**

Obtains the color value saved in the object. Whether the color is explicitly set must be queried through **HasUnderlineColor**, and cannot be determined by whether the color value is **0**.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Style object, which must not be **NULL**. |
| underlineColor | Output parameter that stores the color value, which must not be **NULL**. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | **IME_ERR_OK**: Operation successful.**IME_ERR_NULL_POINTER**: An unexpected null pointer is passed in. |

### OH_InputMethod_PreviewTextStyle_HasUnderlineColor()

```c
InputMethod_ErrorCode OH_InputMethod_PreviewTextStyle_HasUnderlineColor(
    OH_InputMethod_PreviewTextStyle *style, bool *hasUnderlineColor)
```

**Description**

Queries whether the color is explicitly set. The object created by **Create** outputs false. After **SetUnderlineColor** is called successfully, it outputs **true**. This API only queries and does not modify the color state.

**Since:** 26.1.0

**Parameters**

| Name | Description |
| -- | -- |
| style | Style object, which must not be **NULL**. |
| hasUnderlineColor | [out] **true** indicates that the color is explicitly set, and **false** indicates that it is not set. It must not be **NULL**. |

**Return**

| Type | Description |
| -- | -- |
| [InputMethod_ErrorCode](capi-inputmethod-types-capi-h.md#inputmethod_errorcode) | **IME_ERR_OK**: Operation successful.. **IME_ERR_NULL_POINTER**: An unexpected null pointer is passed in. |
