# lowpower_audio_sink_base.h

## 概述

定义LowPowerAudioSink的结构体和枚举。

**引用文件：** <multimedia/player_framework/lowpower_audio_sink_base.h>

**库：** liblowpower_avsink.so

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**相关模块：** [LowPowerAudioSink](capi-media-kit-lowpoweraudiosink.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md) | OH_LowPowerAudioSink | LowPowerAudioSink的声明。 |
| [OH_LowPowerAudioSinkCallback](capi-lowpoweraudiosink-oh-lowpoweraudiosinkcallback.md) | OH_LowPowerAudioSinkCallback | 包含了LowPowerAudioSink回调函数指针的集合。<br> 应用需注册此实例结构体到[OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)实例中，并对回调上报的信息进行处理， 保证LowPowerAudioSink的正常运行。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_LowPowerAudioSink_OnError)(OH_LowPowerAudioSink\* sink, OH_AVErrCode errCode, const char\* errorMsg, void\* userData)](#oh_lowpoweraudiosink_onerror) | OH_LowPowerAudioSink_OnError | LowPowerAudioSink发生错误时调用该方法。 |
| [typedef void (\*OH_LowPowerAudioSink_OnPositionUpdated)(OH_LowPowerAudioSink\* sink, int64_t currentPosition, void\* userData)](#oh_lowpoweraudiosink_onpositionupdated) | OH_LowPowerAudioSink_OnPositionUpdated | LowPowerAudioSink进度更新时调用该方法。 |
| [typedef void (\*OH_LowPowerAudioSink_OnDataNeeded)(OH_LowPowerAudioSink\* sink, OH_AVSamplesBuffer\* samples, void\* userData)](#oh_lowpoweraudiosink_ondataneeded) | OH_LowPowerAudioSink_OnDataNeeded | LowPowerAudioSink需要数据时调用该方法。 |
| [typedef void (\*OH_LowPowerAudioSink_OnInterrupted)(OH_LowPowerAudioSink\* sink, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint, void\* userData)](#oh_lowpoweraudiosink_oninterrupted) | OH_LowPowerAudioSink_OnInterrupted | LowPowerAudioSink音频焦点被打断时调用该方法。 |
| [typedef void (\*OH_LowPowerAudioSink_OnDeviceChanged)(OH_LowPowerAudioSink\* sink, OH_AudioStream_DeviceChangeReason reason, void\* userData)](#oh_lowpoweraudiosink_ondevicechanged) | OH_LowPowerAudioSink_OnDeviceChanged | LowPowerAudioSink 设备切换时调用该方法。 |
| [typedef void (\*OH_LowPowerAudioSink_OnEos)(OH_LowPowerAudioSink\* sink, void\* userData)](#oh_lowpoweraudiosink_oneos) | OH_LowPowerAudioSink_OnEos | LowPowerAudioSink播放完成时调用该方法。 |

## 函数说明

### OH_LowPowerAudioSink_OnError()

```c
typedef void (*OH_LowPowerAudioSink_OnError)(OH_LowPowerAudioSink* sink, OH_AVErrCode errCode, const char* errorMsg, void* userData)
```

**描述：**

LowPowerAudioSink发生错误时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnError)(OH_LowPowerAudioSink* sink, OH_AVErrCode errCode, const char* errorMsg, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnError)(OH_LowPowerAudioSink* sink, OH_AVErrCode errCode, const char* errorMsg, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| OH_AVErrCode errCode | 发生错误时上报的错误码。请参考[OH_AVErrCode](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode) |
| const char\* errorMsg | 错误描述信息。 |
| void\* userData | 用户自定义数据。 |

### OH_LowPowerAudioSink_OnPositionUpdated()

```c
typedef void (*OH_LowPowerAudioSink_OnPositionUpdated)(OH_LowPowerAudioSink* sink, int64_t currentPosition, void* userData)
```

**描述：**

LowPowerAudioSink进度更新时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnPositionUpdated)(OH_LowPowerAudioSink* sink, int64_t currentPosition, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnPositionUpdated)(OH_LowPowerAudioSink* sink, int64_t currentPosition, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| int64_t currentPosition | 返回服务当前播放的进度值。单位为毫秒。 |
| void\* userData | 用户自定义数据。 |

### OH_LowPowerAudioSink_OnDataNeeded()

```c
typedef void (*OH_LowPowerAudioSink_OnDataNeeded)(OH_LowPowerAudioSink* sink, OH_AVSamplesBuffer* samples, void* userData)
```

**描述：**

LowPowerAudioSink需要数据时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnDataNeeded)(OH_LowPowerAudioSink* sink, OH_AVSamplesBuffer* samples, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnDataNeeded)(OH_LowPowerAudioSink* sink, OH_AVSamplesBuffer* samples, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| [OH_AVSamplesBuffer](capi-avsinkbase-oh-avsamplesbuffer.md)\* samples | 即将写入的 AVSamplesBuffer实例。 |
| void\* userData | 用户自定义数据。 |

### OH_LowPowerAudioSink_OnInterrupted()

```c
typedef void (*OH_LowPowerAudioSink_OnInterrupted)(OH_LowPowerAudioSink* sink, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint, void* userData)
```

**描述：**

LowPowerAudioSink音频焦点被打断时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnInterrupted)(OH_LowPowerAudioSink* sink, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnInterrupted)(OH_LowPowerAudioSink* sink, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| [OH_AudioInterrupt_ForceType](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiointerrupt_forcetype) type | 音频打断类型，请参考[OH_AudioInterrupt_ForceType](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiointerrupt_forcetype) |
| [OH_AudioInterrupt_Hint](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiointerrupt_hint) hint | 音频打断提示类型, 请参考[OH_AudioInterrupt_Hint](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiointerrupt_hint) |
| void\* userData | 用户自定义数据。 |

### OH_LowPowerAudioSink_OnDeviceChanged()

```c
typedef void (*OH_LowPowerAudioSink_OnDeviceChanged)(OH_LowPowerAudioSink* sink, OH_AudioStream_DeviceChangeReason reason, void* userData)
```

**描述：**

LowPowerAudioSink 设备切换时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnDeviceChanged)(OH_LowPowerAudioSink* sink, OH_AudioStream_DeviceChangeReason reason, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnDeviceChanged)(OH_LowPowerAudioSink* sink, OH_AudioStream_DeviceChangeReason reason, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| [OH_AudioStream_DeviceChangeReason](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiostream_devicechangereason) reason | 输出设备发生变化的原因。 请参考[OH_AudioStream_DeviceChangeReason](../../apis-audio-kit/c-apis/capi-native-audiostream-base-h.md#oh_audiostream_devicechangereason) |
| void\* userData | 用户自定义数据。 |

### OH_LowPowerAudioSink_OnEos()

```c
typedef void (*OH_LowPowerAudioSink_OnEos)(OH_LowPowerAudioSink* sink, void* userData)
```

**描述：**

LowPowerAudioSink播放完成时调用该方法。

<!--Device-typedef void (*OH_LowPowerAudioSink_OnEos)(OH_LowPowerAudioSink* sink, void* userData)--><!--Device-typedef void (*OH_LowPowerAudioSink_OnEos)(OH_LowPowerAudioSink* sink, void* userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)\* sink | 指向OH_LowPowerAudioSink实例的指针。 |
| void\* userData | 用户自定义数据。 |


