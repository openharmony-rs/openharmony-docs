# native_avplaybackstate.h

## 概述

提供播放状态的定义。

**库：** libohavsession.so

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**相关模块：** [OHAVSession](capi-avsession-kit-ohavsession.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [AVSession_PlaybackPosition](capi-ohavsession-avsession-playbackposition.md) | AVSession_PlaybackPosition | 媒体播放位置的相关属性。 |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md) | OH_AVSession_AVPlaybackState | 播放状态对象。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [AVSession_ErrCode OH_AVSession_GetPlaybackState(OH_AVSession_AVPlaybackState\* playbackState, AVSession_PlaybackState\* state)](#oh_avsession_getplaybackstate) | 获取播放的状态。 |
| [AVSession_ErrCode OH_AVSession_GetPlaybackPosition(OH_AVSession_AVPlaybackState\* playbackState, AVSession_PlaybackPosition\* position)](#oh_avsession_getplaybackposition) | 获取播放状态的位置。 |
| [AVSession_ErrCode OH_AVSession_GetPlaybackSpeed(OH_AVSession_AVPlaybackState\* playbackState, int32_t\* speed)](#oh_avsession_getplaybackspeed) | 获取播放状态的倍速。 |
| [AVSession_ErrCode OH_AVSession_GetPlaybackVolume(OH_AVSession_AVPlaybackState\* playbackState, int32_t\* volume)](#oh_avsession_getplaybackvolume) | 获取投播音量 |

## 函数说明

### OH_AVSession_GetPlaybackState()

```c
AVSession_ErrCode OH_AVSession_GetPlaybackState(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackState* state)
```

**描述：**

获取播放的状态。

<!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackState(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackState* state)--><!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackState(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackState* state)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\* playbackState | 表示播放状态实例对象。 |
| [AVSession_PlaybackState](capi-native-avsession-base-h.md#avsession_playbackstate)\* state | 指针变量将返回播放状态值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER 参数验证失败原因如下：\n 1. 参数playbackState为nullptr。\n 2. 参数state为nullptr。 |

### OH_AVSession_GetPlaybackPosition()

```c
AVSession_ErrCode OH_AVSession_GetPlaybackPosition(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackPosition* position)
```

**描述：**

获取播放状态的位置。

<!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackPosition(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackPosition* position)--><!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackPosition(OH_AVSession_AVPlaybackState* playbackState, AVSession_PlaybackPosition* position)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\* playbackState | 表示播放状态实例对象。 |
| [AVSession_PlaybackPosition](capi-ohavsession-avsession-playbackposition.md)\* position | 指针变量将返回播放位置值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER 参数验证失败原因如下：\n 1. 参数playbackState为nullptr。\n 2. 参数position为nullptr。 |

### OH_AVSession_GetPlaybackSpeed()

```c
AVSession_ErrCode OH_AVSession_GetPlaybackSpeed(OH_AVSession_AVPlaybackState* playbackState, int32_t* speed)
```

**描述：**

获取播放状态的倍速。

<!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackSpeed(OH_AVSession_AVPlaybackState* playbackState, int32_t* speed)--><!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackSpeed(OH_AVSession_AVPlaybackState* playbackState, int32_t* speed)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\* playbackState | 表示播放状态实例对象。 |
| int32_t\* speed | 指针变量将返回播放倍速值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER 参数验证失败原因如下：\n 1. 参数playbackState为nullptr。\n 2. 参数speed为nullptr。 |

### OH_AVSession_GetPlaybackVolume()

```c
AVSession_ErrCode OH_AVSession_GetPlaybackVolume(OH_AVSession_AVPlaybackState* playbackState, int32_t* volume)
```

**描述：**

获取投播音量

<!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackVolume(OH_AVSession_AVPlaybackState* playbackState, int32_t* volume)--><!--Device-AVSession_ErrCode OH_AVSession_GetPlaybackVolume(OH_AVSession_AVPlaybackState* playbackState, int32_t* volume)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\* playbackState | OH_AVSession_AVPlaybackState对象指针 |
| int32_t\* volume | 返回的音量 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | 返回调用执行结果 |


