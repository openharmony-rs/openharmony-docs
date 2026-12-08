# native_avbuffer.h

## Overview

The file declares the functions of the media struct AVBuffer.

**Library**: libnative_media_core.so

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Related module**: [Core](capi-avcodec-kit-core.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) | OH_AVBuffer | Describes a native object for the media memory interface. |
| [OH_NativeBuffer](capi-core-oh-nativebuffer.md) | OH_NativeBuffer | Describes a native object for the graphics memory interface. |

### Functions

| Name | Description |
| -- | -- |
| [OH_AVBuffer \*OH_AVBuffer_Create(int32_t capacity)](#oh_avbuffer_create) | Creates an OH_AVBuffer instance. You must call [OH_AVBuffer_Destroy](capi-native-avbuffer-h.md#oh_avbuffer_destroy) to manually release the OH_AVBuffer instance returned. |
| [OH_AVErrCode OH_AVBuffer_Destroy(OH_AVBuffer \*buffer)](#oh_avbuffer_destroy) | Releases an OH_AVBuffer instance. A buffer cannot be destroyed repeatedly. |
| [OH_AVErrCode OH_AVBuffer_GetBufferAttr(OH_AVBuffer \*buffer, OH_AVCodecBufferAttr \*attr)](#oh_avbuffer_getbufferattr) | Obtains the basic attributes, including **pts**, **size**, **offset**, and **flags**, of a buffer. |
| [OH_AVErrCode OH_AVBuffer_SetBufferAttr(OH_AVBuffer \*buffer, const OH_AVCodecBufferAttr \*attr)](#oh_avbuffer_setbufferattr) | Sets the basic attributes, including **pts**, **size**, **offset**, and **flags**, of a buffer. |
| [OH_AVFormat \*OH_AVBuffer_GetParameter(OH_AVBuffer \*buffer)](#oh_avbuffer_getparameter) | Obtains parameters except basic attributes of a buffer. The information is carried in an OH_AVFormat instance. You must call [OH_AVFormat_Destroy](capi-native-avformat-h.md#oh_avformat_destroy) to manually release the OH_AVFormat instance returned. |
| [OH_AVErrCode OH_AVBuffer_SetParameter(OH_AVBuffer \*buffer, const OH_AVFormat \*format)](#oh_avbuffer_setparameter) | Sets parameters except basic attributes of a buffer. The information is carried in an OH_AVFormat instance. |
| [uint8_t \*OH_AVBuffer_GetAddr(OH_AVBuffer \*buffer)](#oh_avbuffer_getaddr) | Obtains the virtual address of a data buffer. |
| [int32_t OH_AVBuffer_GetCapacity(OH_AVBuffer \*buffer)](#oh_avbuffer_getcapacity) | Obtains the capacity (in bytes) of a buffer. |
| [OH_NativeBuffer \*OH_AVBuffer_GetNativeBuffer(OH_AVBuffer \*buffer)](#oh_avbuffer_getnativebuffer) | Obtains the pointer to an OH_NativeBuffer instance. You must call [OH_NativeBuffer_Unreference](../../apis-arkgraphics2d/c-apis/capi-native-buffer-h.md#oh_nativebuffer_unreference) to manually release the OH_NativeBuffer instance returned. |

## Function description

### OH_AVBuffer_Create()

```c
OH_AVBuffer *OH_AVBuffer_Create(int32_t capacity)
```

**Description**

Creates an OH_AVBuffer instance. You must call [OH_AVBuffer_Destroy](capi-native-avbuffer-h.md#oh_avbuffer_destroy) to manually release the OH_AVBuffer instance returned.

<!--Device-OH_AVBuffer *OH_AVBuffer_Create(int32_t capacity)--><!--Device-OH_AVBuffer *OH_AVBuffer_Create(int32_t capacity)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t capacity | Size of the created memory, in bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVBuffer \*](capi-core-oh-avbuffer.md) | Pointer to the OH_AVBuffer instance created. If the operation fails, NULL is returned. <br>The possible causes of an operation failure are as follows: <br>1. The value of **capacity** is less than or equal to **0**. <br>2. An internal error occurs, or the system does not have resources. |

### OH_AVBuffer_Destroy()

```c
OH_AVErrCode OH_AVBuffer_Destroy(OH_AVBuffer *buffer)
```

**Description**

Releases an OH_AVBuffer instance. A buffer cannot be destroyed repeatedly.

<!--Device-OH_AVErrCode OH_AVBuffer_Destroy(OH_AVBuffer *buffer)--><!--Device-OH_AVErrCode OH_AVBuffer_Destroy(OH_AVBuffer *buffer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVErrCode](capi-native-averrors-h.md#oh_averrcode) | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The value of **buffer** is nullptr or fails format verification. <br>[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode): The input buffer is not created by the user. |

### OH_AVBuffer_GetBufferAttr()

```c
OH_AVErrCode OH_AVBuffer_GetBufferAttr(OH_AVBuffer *buffer, OH_AVCodecBufferAttr *attr)
```

**Description**

Obtains the basic attributes, including **pts**, **size**, **offset**, and **flags**, of a buffer.

<!--Device-OH_AVErrCode OH_AVBuffer_GetBufferAttr(OH_AVBuffer *buffer, OH_AVCodecBufferAttr *attr)--><!--Device-OH_AVErrCode OH_AVBuffer_GetBufferAttr(OH_AVBuffer *buffer, OH_AVCodecBufferAttr *attr)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |
| [OH_AVCodecBufferAttr](capi-core-oh-avcodecbufferattr.md) \*attr | Pointer to an OH_AVCodecBufferAttr instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVErrCode](capi-native-averrors-h.md#oh_averrcode) | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The possible causes are as follows: <br>1. The value of **buffer** or **attr** is nullptr. <br>2. The value of **buffer** fails parameter structure verification. |

### OH_AVBuffer_SetBufferAttr()

```c
OH_AVErrCode OH_AVBuffer_SetBufferAttr(OH_AVBuffer *buffer, const OH_AVCodecBufferAttr *attr)
```

**Description**

Sets the basic attributes, including **pts**, **size**, **offset**, and **flags**, of a buffer.

<!--Device-OH_AVErrCode OH_AVBuffer_SetBufferAttr(OH_AVBuffer *buffer, const OH_AVCodecBufferAttr *attr)--><!--Device-OH_AVErrCode OH_AVBuffer_SetBufferAttr(OH_AVBuffer *buffer, const OH_AVCodecBufferAttr *attr)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |
| [const OH_AVCodecBufferAttr](capi-core-oh-avcodecbufferattr.md) \*attr | Pointer to an OH_AVCodecBufferAttr instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVErrCode](capi-native-averrors-h.md#oh_averrcode) | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. <br>[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The possible causes are as follows: <br>1. The value of **buffer** or **attr** is nullptr. <br>2. The value of **buffer** fails parameter structure verification. <br>3. The memory size or offset of the buffer is invalid. |

### OH_AVBuffer_GetParameter()

```c
OH_AVFormat *OH_AVBuffer_GetParameter(OH_AVBuffer *buffer)
```

**Description**

Obtains parameters except basic attributes of a buffer. The information is carried in an OH_AVFormat instance. You must call [OH_AVFormat_Destroy](capi-native-avformat-h.md#oh_avformat_destroy) to manually release the OH_AVFormat instance returned.

<!--Device-OH_AVFormat *OH_AVBuffer_GetParameter(OH_AVBuffer *buffer)--><!--Device-OH_AVFormat *OH_AVBuffer_GetParameter(OH_AVBuffer *buffer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVFormat \*](capi-core-oh-avformat.md) | If the operation is successful, the pointer to the OH_AVFormat instance is returned. Otherwise, NULL is returned. <br>The possible causes are as follows: <br>1. The value of **buffer** is nullptr. <br>2. The meta of the buffer is nullptr. <br>3. The value of **buffer** fails parameter structure verification. |

### OH_AVBuffer_SetParameter()

```c
OH_AVErrCode OH_AVBuffer_SetParameter(OH_AVBuffer *buffer, const OH_AVFormat *format)
```

**Description**

Sets parameters except basic attributes of a buffer. The information is carried in an OH_AVFormat instance.

<!--Device-OH_AVErrCode OH_AVBuffer_SetParameter(OH_AVBuffer *buffer, const OH_AVFormat *format)--><!--Device-OH_AVErrCode OH_AVBuffer_SetParameter(OH_AVBuffer *buffer, const OH_AVFormat *format)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |
| [const OH_AVFormat](capi-core-oh-avformat.md) \*format | Pointer to an OH_AVFormat instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AVErrCode](capi-native-averrors-h.md#oh_averrcode) | [AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode): The operation is successful. [AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode): The possible causes are as follows: <br>1. The value of **buffer** or **format** is nullptr. <br>2. The meta of the buffer is nullptr. <br>3. The value of **buffer** fails parameter structure verification. |

### OH_AVBuffer_GetAddr()

```c
uint8_t *OH_AVBuffer_GetAddr(OH_AVBuffer *buffer)
```

**Description**

Obtains the virtual address of a data buffer.

<!--Device-uint8_t *OH_AVBuffer_GetAddr(OH_AVBuffer *buffer)--><!--Device-uint8_t *OH_AVBuffer_GetAddr(OH_AVBuffer *buffer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| uint8_t \* | Virtual address. If the operation fails, NULL is returned. <br>The possible causes of an operation failure are as follows: <br>1. The value of **buffer** is a null pointer. <br>2. The value of **OH_AVBuffer** fails parameter structure verification. <br>3. An internal error occurs. |

### OH_AVBuffer_GetCapacity()

```c
int32_t OH_AVBuffer_GetCapacity(OH_AVBuffer *buffer)
```

**Description**

Obtains the capacity (in bytes) of a buffer.

<!--Device-int32_t OH_AVBuffer_GetCapacity(OH_AVBuffer *buffer)--><!--Device-int32_t OH_AVBuffer_GetCapacity(OH_AVBuffer *buffer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Capacity. If the operation fails, **-1** is returned. <br>The possible causes of an operation failure are as follows: <br>1. The value of **buffer** is a null pointer. <br>2. The value of **OH_AVBuffer** fails parameter structure verification. <br>3. An internal error occurs. |

### OH_AVBuffer_GetNativeBuffer()

```c
OH_NativeBuffer *OH_AVBuffer_GetNativeBuffer(OH_AVBuffer *buffer)
```

**Description**

Obtains the pointer to an OH_NativeBuffer instance. You must call [OH_NativeBuffer_Unreference](../../apis-arkgraphics2d/c-apis/capi-native-buffer-h.md#oh_nativebuffer_unreference) to manually release the OH_NativeBuffer instance returned.

<!--Device-OH_NativeBuffer *OH_AVBuffer_GetNativeBuffer(OH_AVBuffer *buffer)--><!--Device-OH_NativeBuffer *OH_AVBuffer_GetNativeBuffer(OH_AVBuffer *buffer)-End-->

**System capability**: SystemCapability.Multimedia.Media.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVBuffer](capi-core-oh-avbuffer.md) \*buffer | Pointer to an OH_AVBuffer instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeBuffer \*](capi-core-oh-nativebuffer.md) | Pointer to the OH_NativeBuffer instance created. If the operation fails, NULL is returned. <br>The possible causes of an operation failure are as follows: <br>1. The value of **buffer** is a null pointer. <br>2. The value of **OH_AVBuffer** fails parameter structure verification. <br>3. An internal error occurs. |


