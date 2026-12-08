# drawing_record_cmd.h

## Overview

This file declares the functions related to a recording command object.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_RecordCmdUtils\* OH_Drawing_RecordCmdUtilsCreate(void)](#oh_drawing_recordcmdutilscreate) | Creates an **OH_Drawing_RecordCmdUtils** object. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsDestroy(OH_Drawing_RecordCmdUtils\* recordCmdUtils)](#oh_drawing_recordcmdutilsdestroy) | Destroys an **OH_Drawing_RecordCmdUtils** object and reclaims the memory occupied by the object. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsBeginRecording(OH_Drawing_RecordCmdUtils\* recordCmdUtils, int32_t width, int32_t height, OH_Drawing_Canvas\*\* canvas)](#oh_drawing_recordcmdutilsbeginrecording) | Starts recording. This interface must be used in pair with the [OH_Drawing_RecordCmdUtilsFinishRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsfinishrecording) interface. <br>The record command utility generates a recording-type canvas object, on which the drawing interfaces can be called to record all subsequent drawing commands. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsFinishRecording(OH_Drawing_RecordCmdUtils\* recordCmdUtils, OH_Drawing_RecordCmd\*\* recordCmd)](#oh_drawing_recordcmdutilsfinishrecording) | Stops video recording. This function must be called after [OH_Drawing_RecordCmdUtilsBeginRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsbeginrecording). The **OH_Drawing_RecordCmdUtils** object ends recording and stores the drawing commands recorded by the canvas object of the recording type into the generated [OH_Drawing_RecordCmdUtilsBeginRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsbeginrecording) object. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetHeight(const OH_Drawing_RecordCmdUtils \*recordCmdUtils, int32_t \*height)](#oh_drawing_recordcmdutilsgetheight) | Gets the height of recording canvas. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetWidth(const OH_Drawing_RecordCmdUtils \*recordCmdUtils, int32_t \*width)](#oh_drawing_recordcmdutilsgetwidth) | Gets the width of recording canvas. |
| [OH_Drawing_ErrorCode OH_Drawing_RecordCmdDestroy(OH_Drawing_RecordCmd\* recordCmd)](#oh_drawing_recordcmddestroy) | Destroys an **OH_Drawing_RecordCmd** object and reclaims the memory occupied by the object. |

## Function description

### OH_Drawing_RecordCmdUtilsCreate()

```c
OH_Drawing_RecordCmdUtils* OH_Drawing_RecordCmdUtilsCreate(void)
```

**Description**

Creates an **OH_Drawing_RecordCmdUtils** object.

<!--Device-OH_Drawing_RecordCmdUtils* OH_Drawing_RecordCmdUtilsCreate(void)--><!--Device-OH_Drawing_RecordCmdUtils* OH_Drawing_RecordCmdUtilsCreate(void)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_RecordCmdUtils\*](capi-drawing-oh-drawing-recordcmdutils.md) | Returns the pointer to the **OH_Drawing_RecordCmdUtils** object created. |

### OH_Drawing_RecordCmdUtilsDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsDestroy(OH_Drawing_RecordCmdUtils* recordCmdUtils)
```

**Description**

Destroys an **OH_Drawing_RecordCmdUtils** object and reclaims the memory occupied by the object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsDestroy(OH_Drawing_RecordCmdUtils* recordCmdUtils)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsDestroy(OH_Drawing_RecordCmdUtils* recordCmdUtils)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md)\* recordCmdUtils | Pointer to an [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **recordCmdUtils** is NULL. |

### OH_Drawing_RecordCmdUtilsBeginRecording()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsBeginRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, int32_t width, int32_t height, OH_Drawing_Canvas** canvas)
```

**Description**

Starts recording. This interface must be used in pair with the [OH_Drawing_RecordCmdUtilsFinishRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsfinishrecording) interface. <br>The record command utility generates a recording-type canvas object, on which the drawing interfaces can be called to record all subsequent drawing commands.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsBeginRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, int32_t width, int32_t height, OH_Drawing_Canvas** canvas)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsBeginRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, int32_t width, int32_t height, OH_Drawing_Canvas** canvas)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md)\* recordCmdUtils | Pointer to the record command utility object [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md). |
| int32_t width | Width of the canvas, which must be greater than 0. |
| int32_t height | Height of the canvas, which must be greater than 0. |
| [OH_Drawing_Canvas](capi-drawing-oh-drawing-canvas.md)\*\* canvas | Double pointer to the [OH_Drawing_Canvas](capi-drawing-oh-drawing-canvas.md) object. You do not need to release this pointer. <br>This object does not support nested calling of [OH_Drawing_CanvasDrawRecordCmd](capi-drawing-canvas-h.md#oh_drawing_canvasdrawrecordcmd). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Result code. <br>Returns OH_DRAWING_SUCCESS if the operation is successful. <br>Returns OH_DRAWING_ERROR_INVALID_PARAMETER if recordCmdUtils or canvas is null. <br>Returns OH_DRAWING_ERROR_INVALID_PARAMETER if width or height is less than or equal to 0. <br>Returns OH_DRAWING_ERROR_ALLOCATION_FAILED if the system memory is insufficient. |

### OH_Drawing_RecordCmdUtilsFinishRecording()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsFinishRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, OH_Drawing_RecordCmd** recordCmd)
```

**Description**

Stops video recording. This function must be called after [OH_Drawing_RecordCmdUtilsBeginRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsbeginrecording). The **OH_Drawing_RecordCmdUtils** object ends recording and stores the drawing commands recorded by the canvas object of the recording type into the generated [OH_Drawing_RecordCmdUtilsBeginRecording](capi-drawing-record-cmd-h.md#oh_drawing_recordcmdutilsbeginrecording) object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsFinishRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, OH_Drawing_RecordCmd** recordCmd)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsFinishRecording(OH_Drawing_RecordCmdUtils* recordCmdUtils, OH_Drawing_RecordCmd** recordCmd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md)\* recordCmdUtils | Pointer to an [OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md) object. |
| [OH_Drawing_RecordCmd](capi-drawing-oh-drawing-recordcmd.md)\*\* recordCmd | Double pointer to the  [OH_Drawing_RecordCmd](capi-drawing-oh-drawing-recordcmd.md)  object. You need to call [OH_Drawing_CanvasDrawRecordCmd](capi-drawing-canvas-h.md#oh_drawing_canvasdrawrecordcmd) to draw the object, and call [OH_Drawing_RecordCmdDestroy](capi-drawing-record-cmd-h.md#oh_drawing_recordcmddestroy) to release it. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if either **recordCmdUtils** or **recordCmd** is NULL. **OH_DRAWING_ERROR_ALLOCATION_FAILED** if the system memory is insufficient. |

### OH_Drawing_RecordCmdUtilsGetHeight()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetHeight(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *height)
```

**Description**

Gets the height of recording canvas.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetHeight(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *height)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetHeight(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *height)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md) \*recordCmdUtils | [in] Indicates the pointer to an <b>OH_Drawing_RecordCmdUtils</b> object. |
| int32_t \*height | [out] Indicates the height of canvas, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if recordCmdUtils or height is nullptr.</li> </ul> |

### OH_Drawing_RecordCmdUtilsGetWidth()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetWidth(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *width)
```

**Description**

Gets the width of recording canvas.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetWidth(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *width)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdUtilsGetWidth(const OH_Drawing_RecordCmdUtils *recordCmdUtils, int32_t *width)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md) \*recordCmdUtils | [in] Indicates the pointer to an <b>OH_Drawing_RecordCmdUtils</b> object. |
| int32_t \*width | [out] Indicates the width of canvas, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | <ul> <li>[OH_DRAWING_SUCCESS](capi-drawing-error-code-h.md#oh_drawing_errorcode) if the operation is successful.</li> <li>[OH_DRAWING_ERROR_INCORRECT_PARAMETER](capi-drawing-error-code-h.md#oh_drawing_errorcode) if recordCmdUtils or width is nullptr.</li> </ul> |

### OH_Drawing_RecordCmdDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_RecordCmdDestroy(OH_Drawing_RecordCmd* recordCmd)
```

**Description**

Destroys an **OH_Drawing_RecordCmd** object and reclaims the memory occupied by the object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdDestroy(OH_Drawing_RecordCmd* recordCmd)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_RecordCmdDestroy(OH_Drawing_RecordCmd* recordCmd)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_RecordCmd](capi-drawing-oh-drawing-recordcmd.md)\* recordCmd | Pointer to an [OH_Drawing_RecordCmd](capi-drawing-oh-drawing-recordcmd.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Returns one of the following result codes: **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INVALID_PARAMETER** if **recordCmd** is NULL. |


