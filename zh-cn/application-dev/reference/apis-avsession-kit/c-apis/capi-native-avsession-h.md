# native_avsession.h

## 概述

提供媒体会话定义，可用于设置元数据、播放状态信息等操作。

**库：** libohavsession.so

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**相关模块：** [OHAVSession](capi-avsession-kit-ohavsession.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md) | OH_AVSession | 播控会话结构体定义。<br> 可通过[OH_AVSession_Create](capi-native-avsession-h.md#oh_avsession_create)创建一个会话对象。 |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md) | OH_AVCastController | 声明投播控制器对象。<br> 该对象可以使用[OH_AVSession_CreateAVCastController](capi-native-avsession-h.md#oh_avsession_createavcastcontroller)函数创建。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnCommand)(OH_AVSession\* session, AVSession_ControlCommand command, void\* userData)](#oh_avsessioncallback_oncommand) | OH_AVSessionCallback_OnCommand | 通用的执行播控命令的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnFastForward)(OH_AVSession\* session, uint32_t seekTime, void\* userData)](#oh_avsessioncallback_onfastforward) | OH_AVSessionCallback_OnFastForward | 快进的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnRewind)(OH_AVSession\* session, uint32_t seekTime, void\* userData)](#oh_avsessioncallback_onrewind) | OH_AVSessionCallback_OnRewind | 快退的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnSeek)(OH_AVSession\* session, uint64_t seekTime, void\* userData)](#oh_avsessioncallback_onseek) | OH_AVSessionCallback_OnSeek | 进度调节的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnSetLoopMode)(OH_AVSession\* session, AVSession_LoopMode curLoopMode, void\* userData)](#oh_avsessioncallback_onsetloopmode) | OH_AVSessionCallback_OnSetLoopMode | 设置循环模式的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OnToggleFavorite)(OH_AVSession\* session, const char\* assetId, void\* userData)](#oh_avsessioncallback_ontogglefavorite) | OH_AVSessionCallback_OnToggleFavorite | 收藏的回调。 |
| [typedef AVSessionCallback_Result (\*OH_AVSessionCallback_OutputDeviceChange)(OH_AVSession\* session, AVSession_ConnectionState state, AVSession_OutputDeviceInfo\* outputDeviceInfo)](#oh_avsessioncallback_outputdevicechange) | OH_AVSessionCallback_OutputDeviceChange | 设备变化的回调。 |
| [AVSession_ErrCode OH_AVSession_Create(AVSession_Type sessionType, const char\* sessionTag, const char\* bundleName, const char\* abilityName, OH_AVSession\*\* avsession)](#oh_avsession_create) | - | 创建会话对象。 |
| [AVSession_ErrCode OH_AVSession_Destroy(OH_AVSession\* avsession)](#oh_avsession_destroy) | - | 销毁会话对象。 |
| [AVSession_ErrCode OH_AVSession_Activate(OH_AVSession\* avsession)](#oh_avsession_activate) | - | 激活会话。 |
| [AVSession_ErrCode OH_AVSession_Deactivate(OH_AVSession\* avsession)](#oh_avsession_deactivate) | - | 取消激活媒体会话。 |
| [AVSession_ErrCode OH_AVSession_GetSessionType(OH_AVSession\* avsession, AVSession_Type\* sessionType)](#oh_avsession_getsessiontype) | - | 获取会话类型。 |
| [AVSession_ErrCode OH_AVSession_GetSessionId(OH_AVSession\* avsession, const char\*\* sessionId)](#oh_avsession_getsessionid) | - | 获取会话ID。 |
| [AVSession_ErrCode OH_AVSession_SetAVMetadata(OH_AVSession\* avsession, OH_AVMetadata\* avmetadata)](#oh_avsession_setavmetadata) | - | 设置媒体元数据。 |
| [AVSession_ErrCode OH_AVSession_SetPlaybackState(OH_AVSession\* avsession, AVSession_PlaybackState playbackState)](#oh_avsession_setplaybackstate) | - | 设置播放状态。 |
| [AVSession_ErrCode OH_AVSession_SetPlaybackPosition(OH_AVSession\* avsession, AVSession_PlaybackPosition\* playbackPosition)](#oh_avsession_setplaybackposition) | - | 设置播放位置。 |
| [AVSession_ErrCode OH_AVSession_SetFavorite(OH_AVSession\* avsession, bool favorite)](#oh_avsession_setfavorite) | - | 设置收藏状态。 |
| [AVSession_ErrCode OH_AVSession_SetLoopMode(OH_AVSession\* avsession, AVSession_LoopMode loopMode)](#oh_avsession_setloopmode) | - | 设置循环模式。 |
| [AVSession_ErrCode OH_AVSession_SetRemoteCastEnabled(OH_AVSession\* avsession, bool enabled)](#oh_avsession_setremotecastenabled) | - | 请求使能远程投播。 |
| [AVSession_ErrCode OH_AVSession_RegisterCommandCallback(OH_AVSession\* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback, void\* userData)](#oh_avsession_registercommandcallback) | - | 注册通用播控的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterCommandCallback(OH_AVSession\* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback)](#oh_avsession_unregistercommandcallback) | - | 取消注册通用播控的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterForwardCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnFastForward callback, void\* userData)](#oh_avsession_registerforwardcallback) | - | 注册快进的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterForwardCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnFastForward callback)](#oh_avsession_unregisterforwardcallback) | - | 取消注册快进的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterRewindCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnRewind callback, void\* userData)](#oh_avsession_registerrewindcallback) | - | 注册快退的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterRewindCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnRewind callback)](#oh_avsession_unregisterrewindcallback) | - | 取消注册快退的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterSeekCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnSeek callback, void\* userData)](#oh_avsession_registerseekcallback) | - | 注册跳转的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterSeekCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnSeek callback)](#oh_avsession_unregisterseekcallback) | - | 取消注册跳转的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterSetLoopModeCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnSetLoopMode callback, void\* userData)](#oh_avsession_registersetloopmodecallback) | - | 注册设置循环模式的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterSetLoopModeCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnSetLoopMode callback)](#oh_avsession_unregistersetloopmodecallback) | - | 取消注册设置循环模式的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterToggleFavoriteCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnToggleFavorite callback, void\* userData)](#oh_avsession_registertogglefavoritecallback) | - | 设置收藏的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterToggleFavoriteCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OnToggleFavorite callback)](#oh_avsession_unregistertogglefavoritecallback) | - | 取消设置收藏的回调。 |
| [AVSession_ErrCode OH_AVSession_RegisterOutputDeviceChangeCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OutputDeviceChange callback)](#oh_avsession_registeroutputdevicechangecallback) | - | 注册设备变化的回调。 |
| [AVSession_ErrCode OH_AVSession_UnregisterOutputDeviceChangeCallback(OH_AVSession\* avsession, OH_AVSessionCallback_OutputDeviceChange callback)](#oh_avsession_unregisteroutputdevicechangecallback) | - | 取消注册设备变化的回调。 |
| [AVSession_ErrCode OH_AVSession_AcquireSession(const char\* sessionTag, const char\* bundleName, const char\* abilityName, OH_AVSession\*\* avsession)](#oh_avsession_acquiresession) | - | 获取已经存在的媒体会话对象。 当不再使用媒体会话对象时，调用[OH_AVSession_Destroy](capi-native-avsession-h.md#oh_avsession_destroy)进行释放。 |
| [AVSession_ErrCode OH_AVSession_CreateAVCastController(OH_AVSession\* avsession, OH_AVCastController\*\* avcastcontroller)](#oh_avsession_createavcastcontroller) | - | 创建投播控制器对象。 当投播控制器对象不再使用时，调用[OH_AVCastController_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)进行释放。 |
| [AVSession_ErrCode OH_AVSession_StopCasting(OH_AVSession\* avsession)](#oh_avsession_stopcasting) | - | 停止当前投播并断开设备连接。 |
| [AVSession_ErrCode OH_AVSession_AcquireOutputDevice(OH_AVSession\* avsession, AVSession_OutputDeviceInfo\*\* outputDeviceInfo)](#oh_avsession_acquireoutputdevice) | - | 获取当前输出设备。 |
| [AVSession_ErrCode OH_AVSession_ReleaseOutputDevice(OH_AVSession\* avsession, AVSession_OutputDeviceInfo \*outputDeviceInfo)](#oh_avsession_releaseoutputdevice) | - | 释放输出设备对象。 |

## 函数说明

### OH_AVSessionCallback_OnCommand()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnCommand)(OH_AVSession* session, AVSession_ControlCommand command, void* userData)
```

**描述：**

通用的执行播控命令的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnCommand)(OH_AVSession* session, AVSession_ControlCommand command, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnCommand)(OH_AVSession* session, AVSession_ControlCommand command, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| [AVSession_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | playback command |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OnFastForward()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnFastForward)(OH_AVSession* session, uint32_t seekTime, void* userData)
```

**描述：**

快进的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnFastForward)(OH_AVSession* session, uint32_t seekTime, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnFastForward)(OH_AVSession* session, uint32_t seekTime, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| uint32_t seekTime | forward time, described by milliseconds. |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OnRewind()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnRewind)(OH_AVSession* session, uint32_t seekTime, void* userData)
```

**描述：**

快退的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnRewind)(OH_AVSession* session, uint32_t seekTime, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnRewind)(OH_AVSession* session, uint32_t seekTime, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| uint32_t seekTime | rewind time, described by milliseconds. |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OnSeek()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSeek)(OH_AVSession* session, uint64_t seekTime, void* userData)
```

**描述：**

进度调节的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSeek)(OH_AVSession* session, uint64_t seekTime, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSeek)(OH_AVSession* session, uint64_t seekTime, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| uint64_t seekTime | position after seek, described by milliseconds. |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OnSetLoopMode()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSetLoopMode)(OH_AVSession* session, AVSession_LoopMode curLoopMode, void* userData)
```

**描述：**

设置循环模式的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSetLoopMode)(OH_AVSession* session, AVSession_LoopMode curLoopMode, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSetLoopMode)(OH_AVSession* session, AVSession_LoopMode curLoopMode, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| [AVSession_LoopMode](capi-native-avsession-base-h.md#avsession_loopmode) curLoopMode | current loop mode. |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OnToggleFavorite()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnToggleFavorite)(OH_AVSession* session, const char* assetId, void* userData)
```

**描述：**

收藏的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnToggleFavorite)(OH_AVSession* session, const char* assetId, void* userData)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnToggleFavorite)(OH_AVSession* session, const char* assetId, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| const char\* assetId | the assetId for which the favorite status needs to be switched. |
| void\* userData | userdata which is passed by register. |

### OH_AVSessionCallback_OutputDeviceChange()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OutputDeviceChange)(OH_AVSession* session, AVSession_ConnectionState state, AVSession_OutputDeviceInfo* outputDeviceInfo)
```

**描述：**

设备变化的回调。

<!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OutputDeviceChange)(OH_AVSession* session, AVSession_ConnectionState state, AVSession_OutputDeviceInfo* outputDeviceInfo)--><!--Device-typedef AVSessionCallback_Result (*OH_AVSessionCallback_OutputDeviceChange)(OH_AVSession* session, AVSession_ConnectionState state, AVSession_OutputDeviceInfo* outputDeviceInfo)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* session | the OH_AVSession instance pointer. |
| [AVSession_ConnectionState](capi-native-avsession-base-h.md#avsession_connectionstate) state | the [AVSession_ConnectionState](capi-native-avsession-base-h.md#avsession_connectionstate) of output device. |
| [AVSession_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md)\* outputDeviceInfo | the [AVSession_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md) pointer variable which will be set current output device info. Do not release the outputDeviceInfo pointer separately, instead call [OH_AVSession_ReleaseOutputDevice](capi-native-avsession-h.md#oh_avsession_releaseoutputdevice) to release the outputDeviceInfo when it is not used anymore. |

### OH_AVSession_Create()

```c
AVSession_ErrCode OH_AVSession_Create(AVSession_Type sessionType, const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)
```

**描述：**

创建会话对象。

<!--Device-AVSession_ErrCode OH_AVSession_Create(AVSession_Type sessionType, const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)--><!--Device-AVSession_ErrCode OH_AVSession_Create(AVSession_Type sessionType, const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [AVSession_Type](capi-native-avsession-base-h.md#avsession_type) sessionType | 会话类型[AVSession_Type](capi-native-avsession-base-h.md#avsession_type)。 |
| const char\* sessionTag | 会话标签。 |
| const char\* bundleName | 创建会话的包名。 |
| const char\* abilityName | 创建会话的Ability组件名。 |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\*\* avsession | 返回的媒体会话对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：服务器内部错误。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数sessionType无效。\n 2. 参数sessionTag为nullptr。\n 3. 参数bundleName为nullptr。\n 4. 参数abilityName为nullptr。\n 5. 参数avsession为nullptr。 |

### OH_AVSession_Destroy()

```c
AVSession_ErrCode OH_AVSession_Destroy(OH_AVSession* avsession)
```

**描述：**

销毁会话对象。

<!--Device-AVSession_ErrCode OH_AVSession_Destroy(OH_AVSession* avsession)--><!--Device-AVSession_ErrCode OH_AVSession_Destroy(OH_AVSession* avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。 |

### OH_AVSession_Activate()

```c
AVSession_ErrCode OH_AVSession_Activate(OH_AVSession* avsession)
```

**描述：**

激活会话。

<!--Device-AVSession_ErrCode OH_AVSession_Activate(OH_AVSession* avsession)--><!--Device-AVSession_ErrCode OH_AVSession_Activate(OH_AVSession* avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。 |

### OH_AVSession_Deactivate()

```c
AVSession_ErrCode OH_AVSession_Deactivate(OH_AVSession* avsession)
```

**描述：**

取消激活媒体会话。

<!--Device-AVSession_ErrCode OH_AVSession_Deactivate(OH_AVSession* avsession)--><!--Device-AVSession_ErrCode OH_AVSession_Deactivate(OH_AVSession* avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。 |

### OH_AVSession_GetSessionType()

```c
AVSession_ErrCode OH_AVSession_GetSessionType(OH_AVSession* avsession, AVSession_Type* sessionType)
```

**描述：**

获取会话类型。

<!--Device-AVSession_ErrCode OH_AVSession_GetSessionType(OH_AVSession* avsession, AVSession_Type* sessionType)--><!--Device-AVSession_ErrCode OH_AVSession_GetSessionType(OH_AVSession* avsession, AVSession_Type* sessionType)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_Type](capi-native-avsession-base-h.md#avsession_type)\* sessionType | 返回的会话类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数sessionType为nullptr。 |

### OH_AVSession_GetSessionId()

```c
AVSession_ErrCode OH_AVSession_GetSessionId(OH_AVSession* avsession, const char** sessionId)
```

**描述：**

获取会话ID。

<!--Device-AVSession_ErrCode OH_AVSession_GetSessionId(OH_AVSession* avsession, const char** sessionId)--><!--Device-AVSession_ErrCode OH_AVSession_GetSessionId(OH_AVSession* avsession, const char** sessionId)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| const char\*\* sessionId | 返回的会话ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数sessionId为nullptr。 |

### OH_AVSession_SetAVMetadata()

```c
AVSession_ErrCode OH_AVSession_SetAVMetadata(OH_AVSession* avsession, OH_AVMetadata* avmetadata)
```

**描述：**

设置媒体元数据。

<!--Device-AVSession_ErrCode OH_AVSession_SetAVMetadata(OH_AVSession* avsession, OH_AVMetadata* avmetadata)--><!--Device-AVSession_ErrCode OH_AVSession_SetAVMetadata(OH_AVSession* avsession, OH_AVMetadata* avmetadata)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVMetadata](capi-ohavsession-oh-avmetadatastruct.md)\* avmetadata | 设置媒体元数据信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数avmetadata为nullptr。 |

### OH_AVSession_SetPlaybackState()

```c
AVSession_ErrCode OH_AVSession_SetPlaybackState(OH_AVSession* avsession, AVSession_PlaybackState playbackState)
```

**描述：**

设置播放状态。

<!--Device-AVSession_ErrCode OH_AVSession_SetPlaybackState(OH_AVSession* avsession, AVSession_PlaybackState playbackState)--><!--Device-AVSession_ErrCode OH_AVSession_SetPlaybackState(OH_AVSession* avsession, AVSession_PlaybackState playbackState)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_PlaybackState](capi-native-avsession-base-h.md#avsession_playbackstate) playbackState | 播放状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数playbackState是无效的。 |

### OH_AVSession_SetPlaybackPosition()

```c
AVSession_ErrCode OH_AVSession_SetPlaybackPosition(OH_AVSession* avsession, AVSession_PlaybackPosition* playbackPosition)
```

**描述：**

设置播放位置。

<!--Device-AVSession_ErrCode OH_AVSession_SetPlaybackPosition(OH_AVSession* avsession, AVSession_PlaybackPosition* playbackPosition)--><!--Device-AVSession_ErrCode OH_AVSession_SetPlaybackPosition(OH_AVSession* avsession, AVSession_PlaybackPosition* playbackPosition)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_PlaybackPosition](capi-ohavsession-avsession-playbackposition.md)\* playbackPosition | 播放位置对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数playbackPosition为nullptr。 |

### OH_AVSession_SetFavorite()

```c
AVSession_ErrCode OH_AVSession_SetFavorite(OH_AVSession* avsession, bool favorite)
```

**描述：**

设置收藏状态。

<!--Device-AVSession_ErrCode OH_AVSession_SetFavorite(OH_AVSession* avsession, bool favorite)--><!--Device-AVSession_ErrCode OH_AVSession_SetFavorite(OH_AVSession* avsession, bool favorite)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| bool favorite | 收藏状态，true表示收藏，false表示取消收藏。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。 |

### OH_AVSession_SetLoopMode()

```c
AVSession_ErrCode OH_AVSession_SetLoopMode(OH_AVSession* avsession, AVSession_LoopMode loopMode)
```

**描述：**

设置循环模式。

<!--Device-AVSession_ErrCode OH_AVSession_SetLoopMode(OH_AVSession* avsession, AVSession_LoopMode loopMode)--><!--Device-AVSession_ErrCode OH_AVSession_SetLoopMode(OH_AVSession* avsession, AVSession_LoopMode loopMode)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_LoopMode](capi-native-avsession-base-h.md#avsession_loopmode) loopMode | 循环模式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数loopMode是无效的。 |

### OH_AVSession_SetRemoteCastEnabled()

```c
AVSession_ErrCode OH_AVSession_SetRemoteCastEnabled(OH_AVSession* avsession, bool enabled)
```

**描述：**

请求使能远程投播。

<!--Device-AVSession_ErrCode OH_AVSession_SetRemoteCastEnabled(OH_AVSession* avsession, bool enabled)--><!--Device-AVSession_ErrCode OH_AVSession_SetRemoteCastEnabled(OH_AVSession* avsession, bool enabled)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| bool enabled | 是否使能远程投播。true表示使能，false表示不使能。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_CODE_SESSION_NOT_EXIST：会话不存在。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。\n |

### OH_AVSession_RegisterCommandCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback, void* userData)
```

**描述：**

注册通用播控的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | 播控的控制命令。 |
| [OH_AVSessionCallback_OnCommand](capi-native-avsession-h.md#oh_avsessioncallback_oncommand) callback | 控制命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_CODE_COMMAND_INVALID：控制命令无效。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterCommandCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback)
```

**描述：**

取消注册通用播控的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | 播控的控制命令。 |
| [OH_AVSessionCallback_OnCommand](capi-native-avsession-h.md#oh_avsessioncallback_oncommand) callback | 控制命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_CODE_COMMAND_INVALID：控制命令无效。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterForwardCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback, void* userData)
```

**描述：**

注册快进的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnFastForward](capi-native-avsession-h.md#oh_avsessioncallback_onfastforward) callback | 快进命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterForwardCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback)
```

**描述：**

取消注册快进的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnFastForward](capi-native-avsession-h.md#oh_avsessioncallback_onfastforward) callback | 快进命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterRewindCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback, void* userData)
```

**描述：**

注册快退的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnRewind](capi-native-avsession-h.md#oh_avsessioncallback_onrewind) callback | 快退命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterRewindCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback)
```

**描述：**

取消注册快退的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnRewind](capi-native-avsession-h.md#oh_avsessioncallback_onrewind) callback | 快退命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterSeekCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback, void* userData)
```

**描述：**

注册跳转的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnSeek](capi-native-avsession-h.md#oh_avsessioncallback_onseek) callback | 跳转命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterSeekCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback)
```

**描述：**

取消注册跳转的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnSeek](capi-native-avsession-h.md#oh_avsessioncallback_onseek) callback | 跳转命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterSetLoopModeCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback, void* userData)
```

**描述：**

注册设置循环模式的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnSetLoopMode](capi-native-avsession-h.md#oh_avsessioncallback_onsetloopmode) callback | 设置循环模式命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterSetLoopModeCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback)
```

**描述：**

取消注册设置循环模式的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnSetLoopMode](capi-native-avsession-h.md#oh_avsessioncallback_onsetloopmode) callback | 设置循环模式命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterToggleFavoriteCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback, void* userData)
```

**描述：**

设置收藏的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback, void* userData)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnToggleFavorite](capi-native-avsession-h.md#oh_avsessioncallback_ontogglefavorite) callback | 设置收藏命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterToggleFavoriteCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback)
```

**描述：**

取消设置收藏的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OnToggleFavorite](capi-native-avsession-h.md#oh_avsessioncallback_ontogglefavorite) callback | 设置收藏命令的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_RegisterOutputDeviceChangeCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)
```

**描述：**

注册设备变化的回调。

<!--Device-AVSession_ErrCode OH_AVSession_RegisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)--><!--Device-AVSession_ErrCode OH_AVSession_RegisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OutputDeviceChange](capi-native-avsession-h.md#oh_avsessioncallback_outputdevicechange) callback | 设置设备变化的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_UnregisterOutputDeviceChangeCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)
```

**描述：**

取消注册设备变化的回调。

<!--Device-AVSession_ErrCode OH_AVSession_UnregisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)--><!--Device-AVSession_ErrCode OH_AVSession_UnregisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVSessionCallback_OutputDeviceChange](capi-native-avsession-h.md#oh_avsessioncallback_outputdevicechange) callback | 设置设备变化的回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数callback为nullptr。 |

### OH_AVSession_AcquireSession()

```c
AVSession_ErrCode OH_AVSession_AcquireSession(const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)
```

**描述：**

获取已经存在的媒体会话对象。 当不再使用媒体会话对象时，调用[OH_AVSession_Destroy](capi-native-avsession-h.md#oh_avsession_destroy)进行释放。

<!--Device-AVSession_ErrCode OH_AVSession_AcquireSession(const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)--><!--Device-AVSession_ErrCode OH_AVSession_AcquireSession(const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* sessionTag | 应用设置的会话自定义标签。 |
| const char\* bundleName | 应用包名。 |
| const char\* abilityName | 应用的Ability组件名。 |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\*\* avsession | 用于接收OH_AVSession的变量指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_CODE_SESSION_NOT_EXIST：会话不存在。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数sessionTag无效。\n 2. 参数bundleName无效。\n 3. 参数abilityName无效。\n 4. 参数avsession为nullptr。 |

### OH_AVSession_CreateAVCastController()

```c
AVSession_ErrCode OH_AVSession_CreateAVCastController(OH_AVSession* avsession, OH_AVCastController** avcastcontroller)
```

**描述：**

创建投播控制器对象。 当投播控制器对象不再使用时，调用[OH_AVCastController_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)进行释放。

<!--Device-AVSession_ErrCode OH_AVSession_CreateAVCastController(OH_AVSession* avsession, OH_AVCastController** avcastcontroller)--><!--Device-AVSession_ErrCode OH_AVSession_CreateAVCastController(OH_AVSession* avsession, OH_AVCastController** avcastcontroller)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\*\* avcastcontroller | 指向用于接收投播控制器OH_AVCastController的变量的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_CODE_SESSION_NOT_EXIST：会话不存在。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数avcastcontroller为nullptr。 |

### OH_AVSession_StopCasting()

```c
AVSession_ErrCode OH_AVSession_StopCasting(OH_AVSession* avsession)
```

**描述：**

停止当前投播并断开设备连接。

<!--Device-AVSession_ErrCode OH_AVSession_StopCasting(OH_AVSession* avsession)--><!--Device-AVSession_ErrCode OH_AVSession_StopCasting(OH_AVSession* avsession)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_CODE_SESSION_NOT_EXIST：会话不存在。\n AV_SESSION_ERR_INVALID_PARAMETER：参数avsession为nullptr。 |

### OH_AVSession_AcquireOutputDevice()

```c
AVSession_ErrCode OH_AVSession_AcquireOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo** outputDeviceInfo)
```

**描述：**

获取当前输出设备。

<!--Device-AVSession_ErrCode OH_AVSession_AcquireOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo** outputDeviceInfo)--><!--Device-AVSession_ErrCode OH_AVSession_AcquireOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo** outputDeviceInfo)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md)\*\* outputDeviceInfo | 指向用于接收输出设备信息AVSession_OutputDeviceInfo的变量的指针。 不可以单独释放outputDeviceInfo指针。 当不再使用outputDeviceInfo时，调用[OH_AVSession_ReleaseOutputDevice](capi-native-avsession-h.md#oh_avsession_releaseoutputdevice)进行释放。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_SERVICE_EXCEPTION：会话服务异常。\n AV_SESSION_ERR_CODE_SESSION_NOT_EXIST：会话不存在。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数outputDeviceInfo为nullptr。 |

### OH_AVSession_ReleaseOutputDevice()

```c
AVSession_ErrCode OH_AVSession_ReleaseOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo *outputDeviceInfo)
```

**描述：**

释放输出设备对象。

<!--Device-AVSession_ErrCode OH_AVSession_ReleaseOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo *outputDeviceInfo)--><!--Device-AVSession_ErrCode OH_AVSession_ReleaseOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo *outputDeviceInfo)-End-->

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md) \*outputDeviceInfo | 应当释放的输出设备。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [AVSession_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV_SESSION_ERR_SUCCESS：函数执行成功。\n AV_SESSION_ERR_INVALID_PARAMETER：\n 1. 参数avsession为nullptr。\n 2. 参数outputDeviceInfo为nullptr。 |


