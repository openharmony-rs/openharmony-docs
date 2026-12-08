# avtranscoder_base.h

## Overview

The file declares the struct and enums used by the AVTranscoder.

**Library**: libavtranscoder.so

**Since**: 20

**Related module**: [AVTranscoder](capi-media-kit-avtranscoder.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) | OH_AVTranscoder | The struct initializes an AVTranscoder. |
| [OH_AVTranscoder_Config](capi-avtranscoder-oh-avtranscoder-config.md) | OH_AVTranscoder_Config | The struct initializes an AVTranscoder_Config. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AVTranscoder_State](#oh_avtranscoder_state) | OH_AVTranscoder_State | Enumerates the transcoding states. |

### Macros

| Name | Description |
| -- | -- |
| MULTIMEDIA_PLAYER_FRAMEWORK_AVTRANSCODER_BASE_H | The file declares the struct and enums used by the AVTranscoder.<br>**Since**: 20 |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder \*transcoder, OH_AVTranscoder_State state, void \*userData)](#oh_avtranscoder_onstatechange) | OH_AVTranscoder_OnStateChange | Defines a callback invoked when the state of the transcoding process changes. |
| [typedef void (\*OH_AVTranscoder_OnError)(OH_AVTranscoder \*transcoder, int32_t errorCode, const char \*errorMsg, void \*userData)](#oh_avtranscoder_onerror) | OH_AVTranscoder_OnError | Defines a callback invoked when an error occurs during the transcoding process. |
| [typedef void (\*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder \*transcoder, int32_t progress, void \*userData)](#oh_avtranscoder_onprogressupdate) | OH_AVTranscoder_OnProgressUpdate | Defines a callback invoked when the progress of the transcoding process is updated. |

## Enum type description

### OH_AVTranscoder_State

```c
enum OH_AVTranscoder_State
```

**Description**

Enumerates the transcoding states.

<!--Device-enum OH_AVTranscoder_State--><!--Device-enum OH_AVTranscoder_State-End-->

**Since**: 20

| Enum item | Description |
| -- | -- |
| AVTRANSCODER_PREPARED = 1 | The transcoding process is prepared and ready to start.<br><!--Device-AVTRANSCODER_PREPARED = 1--><!--Device-AVTRANSCODER_PREPARED = 1-End--> |
| AVTRANSCODER_STARTED = 2 | The transcoding process has started.<br><!--Device-AVTRANSCODER_STARTED = 2--><!--Device-AVTRANSCODER_STARTED = 2-End--> |
| AVTRANSCODER_PAUSED = 3 | The transcoding process is paused.<br><!--Device-AVTRANSCODER_PAUSED = 3--><!--Device-AVTRANSCODER_PAUSED = 3-End--> |
| AVTRANSCODER_CANCELLED = 4 | The transcoding process has been canceled.<br><!--Device-AVTRANSCODER_CANCELLED = 4--><!--Device-AVTRANSCODER_CANCELLED = 4-End--> |
| AVTRANSCODER_COMPLETED = 5 | The transcoding process is completed.<br><!--Device-AVTRANSCODER_COMPLETED = 5--><!--Device-AVTRANSCODER_COMPLETED = 5-End--> |


## Function description

### OH_AVTranscoder_OnStateChange()

```c
typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)
```

**Description**

Defines a callback invoked when the state of the transcoding process changes.

<!--Device-typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)-End-->

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | The pointer to an OH_AVTranscoder instance. |
| [OH_AVTranscoder_State](capi-avtranscoder-base-h.md#oh_avtranscoder_state) state | Indicates the transcoder state. For details, see [OH_AVTranscoder_State](capi-avtranscoder-base-h.md#oh_avtranscoder_state). |
| void \*userData | Pointer to user specific data. |

### OH_AVTranscoder_OnError()

```c
typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)
```

**Description**

Defines a callback invoked when an error occurs during the transcoding process.

<!--Device-typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)-End-->

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | Pointer to an OH_AVTranscoder instance. |
| int32_t errorCode | Error code. [AV_ERR_NO_MEMORY](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): memory is insufficient. [AV_ERR_IO](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): IO access failed. [AV_ERR_INVALID_STATE](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): current state does not support this operation. [AV_ERR_UNSUPPORT](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): unsupported function. [AV_ERR_INVALID_VAL](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): the parameter check failed. [AV_ERR_OPERATE_NOT_PERMIT](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode): operation not allowed. |
| const char \*errorMsg | Error message. |
| void \*userData | Pointer to user specific data. |

### OH_AVTranscoder_OnProgressUpdate()

```c
typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)
```

**Description**

Defines a callback invoked when the progress of the transcoding process is updated.

<!--Device-typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)-End-->

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | Pointer to an OH_AVTranscoder instance. |
| int32_t progress | Transcoding progress, in percentage. |
| void \*userData | Pointer to user specific data. |


