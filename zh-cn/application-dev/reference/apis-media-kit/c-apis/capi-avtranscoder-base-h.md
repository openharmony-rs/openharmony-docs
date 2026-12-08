# avtranscoder_base.h

## 概述

定义了媒体AVTranscoder的结构体和枚举。

**引用文件：** <multimedia/player_framework/avtranscoder_base.h>

**库：** libavtranscoder.so

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 20

**相关模块：** [AVTranscoder](capi-media-kit-avtranscoder.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) | OH_AVTranscoder | 定义AVTranscoder结构体类型。 |
| [OH_AVTranscoder_Config](capi-avtranscoder-oh-avtranscoder-config.md) | OH_AVTranscoder_Config | 配置AVTranscoder参数的结构体。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVTranscoder_State](#oh_avtranscoder_state) | OH_AVTranscoder_State | 转码状态。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| MULTIMEDIA_PLAYER_FRAMEWORK_AVTRANSCODER_BASE_H | 定义了媒体AVTranscoder的结构体和枚举。<br>**起始版本：** 20<br>**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder \*transcoder, OH_AVTranscoder_State state, void \*userData)](#oh_avtranscoder_onstatechange) | OH_AVTranscoder_OnStateChange | 转码过程的状态回调函数。 |
| [typedef void (\*OH_AVTranscoder_OnError)(OH_AVTranscoder \*transcoder, int32_t errorCode, const char \*errorMsg, void \*userData)](#oh_avtranscoder_onerror) | OH_AVTranscoder_OnError | 转码过程中错误事件的回调函数。 |
| [typedef void (\*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder \*transcoder, int32_t progress, void \*userData)](#oh_avtranscoder_onprogressupdate) | OH_AVTranscoder_OnProgressUpdate | 转码进度更新时的回调函数。 |

## 枚举类型说明

### OH_AVTranscoder_State

```c
enum OH_AVTranscoder_State
```

**描述：**

转码状态。

<!--Device-enum OH_AVTranscoder_State--><!--Device-enum OH_AVTranscoder_State-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 20

| 枚举项 | 描述 |
| -- | -- |
| AVTRANSCODER_PREPARED = 1 | 准备<br><!--Device-AVTRANSCODER_PREPARED = 1--><!--Device-AVTRANSCODER_PREPARED = 1-End--> |
| AVTRANSCODER_STARTED = 2 | 开始<br><!--Device-AVTRANSCODER_STARTED = 2--><!--Device-AVTRANSCODER_STARTED = 2-End--> |
| AVTRANSCODER_PAUSED = 3 | 暂停<br><!--Device-AVTRANSCODER_PAUSED = 3--><!--Device-AVTRANSCODER_PAUSED = 3-End--> |
| AVTRANSCODER_CANCELLED = 4 | 取消<br><!--Device-AVTRANSCODER_CANCELLED = 4--><!--Device-AVTRANSCODER_CANCELLED = 4-End--> |
| AVTRANSCODER_COMPLETED = 5 | 完成<br><!--Device-AVTRANSCODER_COMPLETED = 5--><!--Device-AVTRANSCODER_COMPLETED = 5-End--> |


## 函数说明

### OH_AVTranscoder_OnStateChange()

```c
typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)
```

**描述：**

转码过程的状态回调函数。

<!--Device-typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnStateChange)(OH_AVTranscoder *transcoder, OH_AVTranscoder_State state, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | OH_AVTranscoder实例的指针。 |
| [OH_AVTranscoder_State](capi-avtranscoder-base-h.md#oh_avtranscoder_state) state | 转码状态，详细说明请参见[OH_AVTranscoder_State](capi-avtranscoder-base-h.md#oh_avtranscoder_state). |
| void \*userData | 用户特定数据的指针。 |

### OH_AVTranscoder_OnError()

```c
typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)
```

**描述：**

转码过程中错误事件的回调函数。

<!--Device-typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnError)(OH_AVTranscoder *transcoder, int32_t errorCode, const char *errorMsg, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | OH_AVTranscoder实例的指针。 |
| int32_t errorCode | 错误码。<br> AV_ERR_NO_MEMORY 无内存，取值为1。<br> AV_ERR_OPERATE_NOT_PERMIT 操作不允许，取值为2。<br> AV_ERR_INVALID_VAL 参数检查失败，取值为3。<br> AV_ERR_IO IO错误，取值为4。<br> AV_ERR_INVALID_STATE 当前状态不支持此操作，取值为8。<br> AV_ERR_UNSUPPORT 不支持的接口，取值为9。 |
| const char \*errorMsg | 错误消息。 |
| void \*userData | 用户特定数据的指针。 |

### OH_AVTranscoder_OnProgressUpdate()

```c
typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)
```

**描述：**

转码进度更新时的回调函数。

<!--Device-typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)--><!--Device-typedef void (*OH_AVTranscoder_OnProgressUpdate)(OH_AVTranscoder *transcoder, int32_t progress, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.AVTranscoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md) \*transcoder | OH_AVTranscoder实例的指针。 |
| int32_t progress | 转码百分比进度。 |
| void \*userData | 用户特定数据的指针。 |


