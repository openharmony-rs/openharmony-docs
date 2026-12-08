# OH_Drawing_String

```c
typedef struct OH_Drawing_String {...} OH_Drawing_String
```

## Overview

This struct describes a string of characters encoded in UTF-16.

<!--Device-typedef struct OH_Drawing_String {...} OH_Drawing_String--><!--Device-typedef struct OH_Drawing_String {...} OH_Drawing_String-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.NativeDrawing

**Since**: 14

**Related module**: [Drawing](capi-arkgraphics2d-drawing.md)

**Header file**: [drawing_types.h](capi-drawing-types-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint8_t\* strData | Pointer to a byte array that stores characters in the UTF-16 encoding format.<br>**Since**: 14<br><!--Device-uint8_t* strData--><!--Device-uint8_t* strData-End--> |
| uint32_t strLen | Actual length of the string that **strData** points to, in bytes.<br>**Since**: 14<br><!--Device-uint32_t strLen--><!--Device-uint32_t strLen-End--> |


