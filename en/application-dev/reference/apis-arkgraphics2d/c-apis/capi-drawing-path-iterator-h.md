# drawing_path_iterator.h

## Overview

This file declares the functions related to the path operation iterator object.

**Library**: libnative_drawing.so

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

## Summary

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_Drawing_PathIteratorVerb](#oh_drawing_pathiteratorverb) | OH_Drawing_PathIteratorVerb | Enumerates the path operation types contained in an iterator. It is used to read path operation instructions. |

### Functions

| Name | Description |
| -- | -- |
| [OH_Drawing_ErrorCode OH_Drawing_PathIteratorCreate(const OH_Drawing_Path\* path, OH_Drawing_PathIterator\*\* pathIterator)](#oh_drawing_pathiteratorcreate) | Creates an **OH_Drawing_PathIterator** object. |
| [OH_Drawing_ErrorCode OH_Drawing_PathIteratorDestroy(OH_Drawing_PathIterator\* pathIterator)](#oh_drawing_pathiteratordestroy) | Destroys an **OH_Drawing_PathIterator** object and reclaims the memory occupied by the object. |
| [OH_Drawing_ErrorCode OH_Drawing_PathIteratorHasNext(const OH_Drawing_PathIterator\* pathIterator, bool\* hasNext)](#oh_drawing_pathiteratorhasnext) | Checks whether there is any next operation in the path operation iterator. |
| [OH_Drawing_ErrorCode OH_Drawing_PathIteratorNext(OH_Drawing_PathIterator\* pathIterator, OH_Drawing_Point2D\* points, uint32_t count, uint32_t offset, OH_Drawing_PathIteratorVerb\* verb)](#oh_drawing_pathiteratornext) | Retrieves the next operation in this path and moves the iterator to that operation. |
| [OH_Drawing_ErrorCode OH_Drawing_PathIteratorPeek(const OH_Drawing_PathIterator\* pathIterator, OH_Drawing_PathIteratorVerb\* verb)](#oh_drawing_pathiteratorpeek) | Retrieves the next operation in this path, without moving the iterator. |

## Enum type description

### OH_Drawing_PathIteratorVerb

```c
enum OH_Drawing_PathIteratorVerb
```

**Description**

Enumerates the path operation types contained in an iterator. It is used to read path operation instructions.

<!--Device-enum OH_Drawing_PathIteratorVerb--><!--Device-enum OH_Drawing_PathIteratorVerb-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

| Enum item | Description |
| -- | -- |
| MOVE = 0 | Sets the start point of the path.<br><!--Device-MOVE = 0--><!--Device-MOVE = 0-End--> |
| LINE = 1 | Adds a line segment.<br><!--Device-LINE = 1--><!--Device-LINE = 1-End--> |
| QUAD = 2 | Adds a quadratic Bezier curve for smooth transitions.<br><!--Device-QUAD = 2--><!--Device-QUAD = 2-End--> |
| CONIC = 3 | Adds a conic curve.<br><!--Device-CONIC = 3--><!--Device-CONIC = 3-End--> |
| CUBIC = 4 | Adds a cubic Bezier curve for smooth transitions.<br><!--Device-CUBIC = 4--><!--Device-CUBIC = 4-End--> |
| CLOSE = 5 | Closes the path.<br><!--Device-CLOSE = 5--><!--Device-CLOSE = 5-End--> |
| DONE = CLOSE + 1 | Completes the path configuration.<br><!--Device-DONE = CLOSE + 1--><!--Device-DONE = CLOSE + 1-End--> |


## Function description

### OH_Drawing_PathIteratorCreate()

```c
OH_Drawing_ErrorCode OH_Drawing_PathIteratorCreate(const OH_Drawing_Path* path, OH_Drawing_PathIterator** pathIterator)
```

**Description**

Creates an **OH_Drawing_PathIterator** object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorCreate(const OH_Drawing_Path* path, OH_Drawing_PathIterator** pathIterator)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorCreate(const OH_Drawing_Path* path, OH_Drawing_PathIterator** pathIterator)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_Path](capi-drawing-oh-drawing-path.md)\* path | Pointer to an [OH_Drawing_Path](capi-drawing-oh-drawing-path.md) object. |
| [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md)\*\* pathIterator | Double pointer to an [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md) object, which serves as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **path** or **pathIterator** is a null pointer. |

### OH_Drawing_PathIteratorDestroy()

```c
OH_Drawing_ErrorCode OH_Drawing_PathIteratorDestroy(OH_Drawing_PathIterator* pathIterator)
```

**Description**

Destroys an **OH_Drawing_PathIterator** object and reclaims the memory occupied by the object.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorDestroy(OH_Drawing_PathIterator* pathIterator)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorDestroy(OH_Drawing_PathIterator* pathIterator)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md)\* pathIterator | Pointer to an [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md) object. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **pathIterator** is a null pointer. |

### OH_Drawing_PathIteratorHasNext()

```c
OH_Drawing_ErrorCode OH_Drawing_PathIteratorHasNext(const OH_Drawing_PathIterator* pathIterator, bool* hasNext)
```

**Description**

Checks whether there is any next operation in the path operation iterator.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorHasNext(const OH_Drawing_PathIterator* pathIterator, bool* hasNext)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorHasNext(const OH_Drawing_PathIterator* pathIterator, bool* hasNext)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md)\* pathIterator | Pointer to an [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md) object. |
| bool\* hasNext | Whether there is a next operation in the path operation iterator, which serves as an output parameter. A value of **true** means there is a next operation; **false** means the opposite. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **pathIterator** or **hasNext** is a null pointer. |

### OH_Drawing_PathIteratorNext()

```c
OH_Drawing_ErrorCode OH_Drawing_PathIteratorNext(OH_Drawing_PathIterator* pathIterator, OH_Drawing_Point2D* points, uint32_t count, uint32_t offset, OH_Drawing_PathIteratorVerb* verb)
```

**Description**

Retrieves the next operation in this path and moves the iterator to that operation.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorNext(OH_Drawing_PathIterator* pathIterator, OH_Drawing_Point2D* points, uint32_t count, uint32_t offset, OH_Drawing_PathIteratorVerb* verb)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorNext(OH_Drawing_PathIterator* pathIterator, OH_Drawing_Point2D* points, uint32_t count, uint32_t offset, OH_Drawing_PathIteratorVerb* verb)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md)\* pathIterator | Pointer to an [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md) object. |
| [OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* points | Array of coordinate points. |
| uint32_t count | Size of the coordinate point array. |
| uint32_t offset | Offset of the write position relative to the start point in the array. The value range is [0, count - 4]. |
| [OH_Drawing_PathIteratorVerb](capi-drawing-path-iterator-h.md#oh_drawing_pathiteratorverb)\* verb | Next operation of the current path, which serves as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **pathIterator**, **points**, or **verb** is a null pointer. **OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE** if **count** is less than offset + 4. |

### OH_Drawing_PathIteratorPeek()

```c
OH_Drawing_ErrorCode OH_Drawing_PathIteratorPeek(const OH_Drawing_PathIterator* pathIterator, OH_Drawing_PathIteratorVerb* verb)
```

**Description**

Retrieves the next operation in this path, without moving the iterator.

<!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorPeek(const OH_Drawing_PathIterator* pathIterator, OH_Drawing_PathIteratorVerb* verb)--><!--Device-OH_Drawing_ErrorCode OH_Drawing_PathIteratorPeek(const OH_Drawing_PathIterator* pathIterator, OH_Drawing_PathIteratorVerb* verb)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md)\* pathIterator | Pointer to an [OH_Drawing_PathIterator](capi-drawing-oh-drawing-pathiterator.md) object. |
| [OH_Drawing_PathIteratorVerb](capi-drawing-path-iterator-h.md#oh_drawing_pathiteratorverb)\* verb | Next operation of the current path, which serves as an output parameter. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Drawing_ErrorCode](capi-drawing-error-code-h.md#oh_drawing_errorcode) | Execution result. **OH_DRAWING_SUCCESS** if the operation is successful. **OH_DRAWING_ERROR_INCORRECT_PARAMETER** if **pathIterator** or **verb** is a null pointer. |


