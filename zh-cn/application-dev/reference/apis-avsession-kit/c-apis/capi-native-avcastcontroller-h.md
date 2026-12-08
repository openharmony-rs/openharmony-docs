# native_avcastcontroller.h

## 概述

提供播控控制器的定义。

**库：** libohavsession.so

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**相关模块：** [OHAVSession](capi-avsession-kit-ohavsession.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md) | OH_AVCastController | 声明投播控制器对象。<br> 该对象可以使用[OH_AVSession_CreateAVCastController](capi-native-avsession-h.md#oh_avsession_createavcastcontroller)函数创建。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_PlaybackStateChanged)(OH_AVCastController\* avcastcontroller, OH_AVSession_AVPlaybackState\* playbackState, void\* userData)](#oh_avcastcontrollercallback_playbackstatechanged) | OH_AVCastControllerCallback_PlaybackStateChanged | 播放状态改变的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_MediaItemChange)(OH_AVCastController\* avcastcontroller, OH_AVSession_AVQueueItem\* avQueueItem, void\* userData)](#oh_avcastcontrollercallback_mediaitemchange) | OH_AVCastControllerCallback_MediaItemChange | 媒体项目变更的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_PlayNext)(OH_AVCastController\* avcastcontroller, void\* userData)](#oh_avcastcontrollercallback_playnext) | OH_AVCastControllerCallback_PlayNext | 播放下一首的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_PlayPrevious)(OH_AVCastController\* avcastcontroller, void\* userData)](#oh_avcastcontrollercallback_playprevious) | OH_AVCastControllerCallback_PlayPrevious | 播放上一首的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_SeekDone)(OH_AVCastController\* avcastcontroller, int32_t position, void\* userData)](#oh_avcastcontrollercallback_seekdone) | OH_AVCastControllerCallback_SeekDone | 跳转完成的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_EndOfStream)(OH_AVCastController\* avcastcontroller, void\* userData)](#oh_avcastcontrollercallback_endofstream) | OH_AVCastControllerCallback_EndOfStream | 播放流结束的回调函数。 |
| [typedef AVSessionCallback_Result(\*OH_AVCastControllerCallback_Error)(OH_AVCastController\* avcastcontroller, void\* userData, AVSession_ErrCode error)](#oh_avcastcontrollercallback_error) | OH_AVCastControllerCallback_Error | 播放错误的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_Destroy(OH_AVCastController\* avcastcontroller)](#oh_avcastcontroller_destroy) | - | 请求销毁播控控制器对象。 |
| [AVSession_ErrCode OH_AVCastController_GetPlaybackState(OH_AVCastController\* avcastcontroller, OH_AVSession_AVPlaybackState\*\* playbackState)](#oh_avcastcontroller_getplaybackstate) | - | 获取当前播放器的播放状态。<br> 不要单独释放playbackState指针。 当[OH_AVCastController_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)被调用时，该指针将随播控控制器一同销毁。 |
| [AVSession_ErrCode OH_AVCastController_RegisterPlaybackStateChangedCallback(OH_AVCastController\* avcastcontroller, int32_t filter, OH_AVCastControllerCallback_PlaybackStateChanged callback, void\* userData)](#oh_avcastcontroller_registerplaybackstatechangedcallback) | - | 请求注册播放状态改变的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterPlaybackStateChangedCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_PlaybackStateChanged callback)](#oh_avcastcontroller_unregisterplaybackstatechangedcallback) | - | 请求取消注册播放状态改变的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterMediaItemChangedCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback, void\* userData)](#oh_avcastcontroller_registermediaitemchangedcallback) | - | 请求注册当前播放的媒体资源发生改变的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterMediaItemChangedCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback)](#oh_avcastcontroller_unregistermediaitemchangedcallback) | - | 请求取消注册当前播放的媒体资源发生改变的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterPlayNextCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback, void\* userData)](#oh_avcastcontroller_registerplaynextcallback) | - | 请求注册由远程端或媒体中心发送的播放下一首的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterPlayNextCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback)](#oh_avcastcontroller_unregisterplaynextcallback) | - | 请求取消注册由远程端或媒体中心发送的播放下一首的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterPlayPreviousCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback, void\* userData)](#oh_avcastcontroller_registerplaypreviouscallback) | - | 请求注册由远程端或媒体中心发送的播放上一首的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterPlayPreviousCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback)](#oh_avcastcontroller_unregisterplaypreviouscallback) | - | 请求取消注册由远程端或媒体中心发送的播放上一首的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterSeekDoneCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback, void\* userData)](#oh_avcastcontroller_registerseekdonecallback) | - | 请求注册跳转完成的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterSeekDoneCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback)](#oh_avcastcontroller_unregisterseekdonecallback) | - | 请求取消注册跳转完成的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterEndOfStreamCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback, void\* userData)](#oh_avcastcontroller_registerendofstreamcallback) | - | 请求注册播放流结束的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterEndOfStreamCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback)](#oh_avcastcontroller_unregisterendofstreamcallback) | - | 请求取消注册播放流结束的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_RegisterErrorCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_Error callback, void\* userData)](#oh_avcastcontroller_registererrorcallback) | - | 请求注册监听播放错误事件的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_UnregisterErrorCallback(OH_AVCastController\* avcastcontroller, OH_AVCastControllerCallback_Error callback)](#oh_avcastcontroller_unregistererrorcallback) | - | 请求取消注册监听播放错误事件的回调函数。 |
| [AVSession_ErrCode OH_AVCastController_SendCommonCommand(OH_AVCastController\* avcastcontroller, AVSession_AVCastControlCommandType\* avCastControlcommand)](#oh_avcastcontroller_sendcommoncommand) | - | 请求发送普通命令到远程端。 只支持发送播放、暂停、停止、播放下一首和播放上一首等命令。 |
| [AVSession_ErrCode OH_AVCastController_SendSeekCommand(OH_AVCastController\* avcastcontroller, int32_t seekTimeMS)](#oh_avcastcontroller_sendseekcommand) | - | 请求向远程端发送跳转命令。 |
| [AVSession_ErrCode OH_AVCastController_SendFastForwardCommand(OH_AVCastController\* avcastcontroller, int32_t forwardTimeS)](#oh_avcastcontroller_sendfastforwardcommand) | - | 请求向远程端发送快进命令。 |
| [AVSession_ErrCode OH_AVCastController_SendRewindCommand(OH_AVCastController\* avcastcontroller, int32_t rewindTimeS)](#oh_avcastcontroller_sendrewindcommand) | - | 请求向远程端发送快退命令。 |
| [AVSession_ErrCode OH_AVCastController_SendSetSpeedCommand(OH_AVCastController\* avcastcontroller, AVSession_PlaybackSpeed speed)](#oh_avcastcontroller_sendsetspeedcommand) | - | 请求向远程端发送设置倍速命令。 |
| [AVSession_ErrCode OH_AVCastController_SendVolumeCommand(OH_AVCastController\* avcastcontroller, int32_t volume)](#oh_avcastcontroller_sendvolumecommand) | - | 请求向远程端发送音量控制命令。 |
| [AVSession_ErrCode OH_AVCastController_Prepare(OH_AVCastController\* avcastcontroller, OH_AVSession_AVQueueItem \*avqueueItem)](#oh_avcastcontroller_prepare) | - | 准备启动投播资源 |
| [AVSession_ErrCode OH_AVCastController_Start(OH_AVCastController\* avcastcontroller, OH_AVSession_AVQueueItem \*avqueueItem)](#oh_avcastcontroller_start) | - | 开始启动投播资源 |

## 函数说明

### OH_AVCastControllerCallback_PlaybackStateChanged()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlaybackStateChanged)(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState* playbackState, void* userData)
```

**描述：**

播放状态改变的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlaybackStateChanged)(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState* playbackState, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlaybackStateChanged)(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState* playbackState, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\* playbackState | the [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md) pointer variable which will be set the changed playback state. |
| void\* userData | userdata which is passed by register. |

### OH_AVCastControllerCallback_MediaItemChange()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_MediaItemChange)(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem* avQueueItem, void* userData)
```

**描述：**

媒体项目变更的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_MediaItemChange)(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem* avQueueItem, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_MediaItemChange)(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem* avQueueItem, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| [OH_AVSession_AVQueueItem](capi-ohavsession-oh-avsession-avqueueitem.md)\* avQueueItem | the [OH_AVSession_AVQueueItem](capi-ohavsession-oh-avsession-avqueueitem.md) pointer variable which will be set the changed media item info. |
| void\* userData | userdata which is passed by register |

### OH_AVCastControllerCallback_PlayNext()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayNext)(OH_AVCastController* avcastcontroller, void* userData)
```

**描述：**

播放下一首的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayNext)(OH_AVCastController* avcastcontroller, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayNext)(OH_AVCastController* avcastcontroller, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| void\* userData | userdata which is passed by register. |

### OH_AVCastControllerCallback_PlayPrevious()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayPrevious)(OH_AVCastController* avcastcontroller, void* userData)
```

**描述：**

播放上一首的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayPrevious)(OH_AVCastController* avcastcontroller, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_PlayPrevious)(OH_AVCastController* avcastcontroller, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| void\* userData | userdata which is passed by register. |

### OH_AVCastControllerCallback_SeekDone()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_SeekDone)(OH_AVCastController* avcastcontroller, int32_t position, void* userData)
```

**描述：**

跳转完成的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_SeekDone)(OH_AVCastController* avcastcontroller, int32_t position, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_SeekDone)(OH_AVCastController* avcastcontroller, int32_t position, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| int32_t position | position value after seek. |
| void\* userData | userdata which is passed by register. |

### OH_AVCastControllerCallback_EndOfStream()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_EndOfStream)(OH_AVCastController* avcastcontroller, void* userData)
```

**描述：**

播放流结束的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_EndOfStream)(OH_AVCastController* avcastcontroller, void* userData)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_EndOfStream)(OH_AVCastController* avcastcontroller, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| void\* userData | userdata which is passed by register. |

### OH_AVCastControllerCallback_Error()

```c
typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_Error)(OH_AVCastController* avcastcontroller, void* userData, AVSession_ErrCode error)
```

**描述：**

播放错误的回调函数。

<!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_Error)(OH_AVCastController* avcastcontroller, void* userData, AVSession_ErrCode error)--><!--Device-typedef AVSessionCallback_Result(*OH_AVCastControllerCallback_Error)(OH_AVCastController* avcastcontroller, void* userData, AVSession_ErrCode error)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | the OH_AVCastController instance pointer. |
| void\* userData | userdata which is passed by register. |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) error | cast play error code |

### OH_AVCastController_Destroy()

```c
AVSession_ErrCode OH_AVCastController_Destroy(OH_AVCastController* avcastcontroller)
```

**描述：**

请求销毁播控控制器对象。

<!--Device-AVSession_ErrCode OH_AVCastController_Destroy(OH_AVCastController* avcastcontroller)--><!--Device-AVSession_ErrCode OH_AVCastController_Destroy(OH_AVCastController* avcastcontroller)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avcastcontroller为nullptr。 |

### OH_AVCastController_GetPlaybackState()

```c
AVSession_ErrCode OH_AVCastController_GetPlaybackState(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState** playbackState)
```

**描述：**

获取当前播放器的播放状态。<br> 不要单独释放playbackState指针。 当[OH_AVCastController_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)被调用时，该指针将随播控控制器一同销毁。

<!--Device-AVSession_ErrCode OH_AVCastController_GetPlaybackState(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState** playbackState)--><!--Device-AVSession_ErrCode OH_AVCastController_GetPlaybackState(OH_AVCastController* avcastcontroller, OH_AVSession_AVPlaybackState** playbackState)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVSession_AVPlaybackState](capi-ohavsession-oh-avsession-avplaybackstate.md)\*\* playbackState | 返回的播放状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数playbackState为nullptr。 |

### OH_AVCastController_RegisterPlaybackStateChangedCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, int32_t filter, OH_AVCastControllerCallback_PlaybackStateChanged callback, void* userData)
```

**描述：**

请求注册播放状态改变的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, int32_t filter, OH_AVCastControllerCallback_PlaybackStateChanged callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, int32_t filter, OH_AVCastControllerCallback_PlaybackStateChanged callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| int32_t filter | 通过播放状态的过滤器[AVSession_PlaybackFilter](capi-native-avsession-base-h.md#avsession_playbackfilter)来决定需要包含在回调中的参数。 |
| [OH_AVCastControllerCallback_PlaybackStateChanged](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playbackstatechanged) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。\n 3. 参数filter是无效的。 |

### OH_AVCastController_UnregisterPlaybackStateChangedCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlaybackStateChanged callback)
```

**描述：**

请求取消注册播放状态改变的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlaybackStateChanged callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlaybackStateChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlaybackStateChanged callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_PlaybackStateChanged](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playbackstatechanged) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterMediaItemChangedCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback, void* userData)
```

**描述：**

请求注册当前播放的媒体资源发生改变的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_MediaItemChange](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_mediaitemchange) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterMediaItemChangedCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback)
```

**描述：**

请求取消注册当前播放的媒体资源发生改变的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterMediaItemChangedCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_MediaItemChange callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_MediaItemChange](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_mediaitemchange) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterPlayNextCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback, void* userData)
```

**描述：**

请求注册由远程端或媒体中心发送的播放下一首的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_PlayNext](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playnext) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterPlayNextCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback)
```

**描述：**

请求取消注册由远程端或媒体中心发送的播放下一首的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlayNextCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayNext callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_PlayNext](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playnext) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterPlayPreviousCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback, void* userData)
```

**描述：**

请求注册由远程端或媒体中心发送的播放上一首的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_PlayPrevious](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playprevious) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterPlayPreviousCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback)
```

**描述：**

请求取消注册由远程端或媒体中心发送的播放上一首的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterPlayPreviousCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_PlayPrevious callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_PlayPrevious](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_playprevious) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterSeekDoneCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback, void* userData)
```

**描述：**

请求注册跳转完成的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_SeekDone](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_seekdone) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterSeekDoneCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback)
```

**描述：**

请求取消注册跳转完成的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterSeekDoneCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_SeekDone callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_SeekDone](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_seekdone) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterEndOfStreamCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback, void* userData)
```

**描述：**

请求注册播放流结束的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_EndOfStream](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_endofstream) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterEndOfStreamCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback)
```

**描述：**

请求取消注册播放流结束的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterEndOfStreamCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_EndOfStream callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_EndOfStream](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_endofstream) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_RegisterErrorCallback()

```c
AVSession_ErrCode OH_AVCastController_RegisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback, void* userData)
```

**描述：**

请求注册监听播放错误事件的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_RegisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVCastController_RegisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_Error](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_error) callback | 要注册的回调函数。 |
| void\* userData | 由用户传递的用户数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_UnregisterErrorCallback()

```c
AVSession_ErrCode OH_AVCastController_UnregisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback)
```

**描述：**

请求取消注册监听播放错误事件的回调函数。

<!--Device-AVSession_ErrCode OH_AVCastController_UnregisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback)--><!--Device-AVSession_ErrCode OH_AVCastController_UnregisterErrorCallback(OH_AVCastController* avcastcontroller, OH_AVCastControllerCallback_Error callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| [OH_AVCastControllerCallback_Error](capi-native-avcastcontroller-h.md#oh_avcastcontrollercallback_error) callback | 要取消注册的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVCastController_SendCommonCommand()

```c
AVSession_ErrCode OH_AVCastController_SendCommonCommand(OH_AVCastController* avcastcontroller, AVSession_AVCastControlCommandType* avCastControlcommand)
```

**描述：**

请求发送普通命令到远程端。 只支持发送播放、暂停、停止、播放下一首和播放上一首等命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendCommonCommand(OH_AVCastController* avcastcontroller, AVSession_AVCastControlCommandType* avCastControlcommand)--><!--Device-AVSession_ErrCode OH_AVCastController_SendCommonCommand(OH_AVCastController* avcastcontroller, AVSession_AVCastControlCommandType* avCastControlcommand)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| AVSession_AVCastControlCommandType\* avCastControlcommand | 控制命令。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avcastcontroller为nullptr。\n AV_SESSION_ERR_CODE_COMMAND_INVALID：参数avCastControlcommand是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_SendSeekCommand()

```c
AVSession_ErrCode OH_AVCastController_SendSeekCommand(OH_AVCastController* avcastcontroller, int32_t seekTimeMS)
```

**描述：**

请求向远程端发送跳转命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendSeekCommand(OH_AVCastController* avcastcontroller, int32_t seekTimeMS)--><!--Device-AVSession_ErrCode OH_AVCastController_SendSeekCommand(OH_AVCastController* avcastcontroller, int32_t seekTimeMS)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| int32_t seekTimeMS | 跳转时间。单位为毫秒（ms）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数seekTimeMS是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_SendFastForwardCommand()

```c
AVSession_ErrCode OH_AVCastController_SendFastForwardCommand(OH_AVCastController* avcastcontroller, int32_t forwardTimeS)
```

**描述：**

请求向远程端发送快进命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendFastForwardCommand(OH_AVCastController* avcastcontroller, int32_t forwardTimeS)--><!--Device-AVSession_ErrCode OH_AVCastController_SendFastForwardCommand(OH_AVCastController* avcastcontroller, int32_t forwardTimeS)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| int32_t forwardTimeS | 快进时间。单位为秒（s）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数forwardTimeS是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_SendRewindCommand()

```c
AVSession_ErrCode OH_AVCastController_SendRewindCommand(OH_AVCastController* avcastcontroller, int32_t rewindTimeS)
```

**描述：**

请求向远程端发送快退命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendRewindCommand(OH_AVCastController* avcastcontroller, int32_t rewindTimeS)--><!--Device-AVSession_ErrCode OH_AVCastController_SendRewindCommand(OH_AVCastController* avcastcontroller, int32_t rewindTimeS)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| int32_t rewindTimeS | 快退时间。单位为秒（s）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数rewindTimeS是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_SendSetSpeedCommand()

```c
AVSession_ErrCode OH_AVCastController_SendSetSpeedCommand(OH_AVCastController* avcastcontroller, AVSession_PlaybackSpeed speed)
```

**描述：**

请求向远程端发送设置倍速命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendSetSpeedCommand(OH_AVCastController* avcastcontroller, AVSession_PlaybackSpeed speed)--><!--Device-AVSession_ErrCode OH_AVCastController_SendSetSpeedCommand(OH_AVCastController* avcastcontroller, AVSession_PlaybackSpeed speed)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| AVSession_PlaybackSpeed speed | 倍速控制命令。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数speed是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_SendVolumeCommand()

```c
AVSession_ErrCode OH_AVCastController_SendVolumeCommand(OH_AVCastController* avcastcontroller, int32_t volume)
```

**描述：**

请求向远程端发送音量控制命令。

<!--Device-AVSession_ErrCode OH_AVCastController_SendVolumeCommand(OH_AVCastController* avcastcontroller, int32_t volume)--><!--Device-AVSession_ErrCode OH_AVCastController_SendVolumeCommand(OH_AVCastController* avcastcontroller, int32_t volume)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 播控控制器的实例对象。 |
| int32_t volume | 音量控制。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avcastcontroller为nullptr。\n 2. 参数volume是无效的。\n AV_SESSION_ERR_CODE_REMOTE_CONNECTION_NOT_EXIST：远程连接未建立。 |

### OH_AVCastController_Prepare()

```c
AVSession_ErrCode OH_AVCastController_Prepare(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)
```

**描述：**

准备启动投播资源

<!--Device-AVSession_ErrCode OH_AVCastController_Prepare(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)--><!--Device-AVSession_ErrCode OH_AVCastController_Prepare(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 投播控制器对象指针 |
| [OH_AVSession_AVQueueItem](capi-ohavsession-oh-avsession-avqueueitem.md) \*avqueueItem |  投播资源结构 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | 返回接口执行结果 |

### OH_AVCastController_Start()

```c
AVSession_ErrCode OH_AVCastController_Start(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)
```

**描述：**

开始启动投播资源

<!--Device-AVSession_ErrCode OH_AVCastController_Start(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)--><!--Device-AVSession_ErrCode OH_AVCastController_Start(OH_AVCastController* avcastcontroller, OH_AVSession_AVQueueItem *avqueueItem)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\* avcastcontroller | 投播控制器对象指针 |
| [OH_AVSession_AVQueueItem](capi-ohavsession-oh-avsession-avqueueitem.md) \*avqueueItem |  投播资源结构 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | 返回接口执行结果 |


