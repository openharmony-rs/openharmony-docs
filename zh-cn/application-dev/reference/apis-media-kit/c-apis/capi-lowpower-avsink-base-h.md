# lowpower_avsink_base.h

## 概述

定义OH_LowPowerAudioSink和OH_LowPowerVideoSink的基础依赖。

**引用文件：** <multimedia/player_framework/lowpower_avsink_base.h>

**库：** liblowpower_avsink.so

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**相关模块：** [AVSinkBase](capi-media-kit-avsinkbase.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVSamplesBuffer](capi-avsinkbase-oh-avsamplesbuffer.md) | OH_AVSamplesBuffer | LowPowerAVSink输入数据的结构体。应用在收到DataNeeded回调后需要将数据打包装进OH_AVSamplesBuffer实例中送给对应的LowPowerAVSink。 |
| [OH_LowPowerAVSink_Capability](capi-avsinkbase-oh-lowpoweravsink-capability.md) | OH_LowPowerAVSink_Capability | OH_LowPowerAVSink_Capability的前向声明。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_AVErrCode OH_AVSamplesBuffer_AppendOneBuffer(OH_AVSamplesBuffer \*samplesBuffer, OH_AVBuffer \*avBuffer)](#oh_avsamplesbuffer_appendonebuffer) | 将一个OH_AVBuffer中的数据添加到OH_AVSamplesBuffer实例中。 |
| [int32_t OH_AVSamplesBuffer_GetRemainedCapacity(OH_AVSamplesBuffer \*samplesBuffer)](#oh_avsamplesbuffer_getremainedcapacity) | 获取OH_AVSamplesBuffer实例的剩余可使用容量。 |
| [OH_LowPowerAVSink_Capability \*OH_LowPowerAVSink_GetCapability()](#oh_lowpoweravsink_getcapability) | 获取LPP播放器能力。该函数的主要作用是获取当前低功耗播放器所支持的功能和媒体格式。<br> 通过调用此函数，可以了解设备在音频或视频处理方面的支持能力，例如支持的编码格式、解码格式、码率范围等。 |

## 函数说明

### OH_AVSamplesBuffer_AppendOneBuffer()

```c
OH_AVErrCode OH_AVSamplesBuffer_AppendOneBuffer(OH_AVSamplesBuffer *samplesBuffer, OH_AVBuffer *avBuffer)
```

**描述：**

将一个OH_AVBuffer中的数据添加到OH_AVSamplesBuffer实例中。

<!--Device-OH_AVErrCode OH_AVSamplesBuffer_AppendOneBuffer(OH_AVSamplesBuffer *samplesBuffer, OH_AVBuffer *avBuffer)--><!--Device-OH_AVErrCode OH_AVSamplesBuffer_AppendOneBuffer(OH_AVSamplesBuffer *samplesBuffer, OH_AVBuffer *avBuffer)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSamplesBuffer](capi-avsinkbase-oh-avsamplesbuffer.md) \*samplesBuffer | 指向OH_AVSamplesBuffer实例的指针。 |
| [OH_AVBuffer](../../apis-avcodec-kit/c-apis/capi-core-oh-avbuffer.md) \*avBuffer | 指向OH_AVBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AVErrCode](../../apis-avcodec-kit/c-apis/capi-native-averrors-h.md#oh_averrcode) | AV_ERR_OK：执行成功。<br> AV_ERR_INVALID_VAL：参数为nullptr或参数非法。<br> AV_ERR_NO_MEMORY：OH_AVSamplesBuffer没有足够的剩余容量来追加一个OH_AVBuffer。<br> AV_ERR_UNKNOWN：未知错误。 |

### OH_AVSamplesBuffer_GetRemainedCapacity()

```c
int32_t OH_AVSamplesBuffer_GetRemainedCapacity(OH_AVSamplesBuffer *samplesBuffer)
```

**描述：**

获取OH_AVSamplesBuffer实例的剩余可使用容量。

<!--Device-int32_t OH_AVSamplesBuffer_GetRemainedCapacity(OH_AVSamplesBuffer *samplesBuffer)--><!--Device-int32_t OH_AVSamplesBuffer_GetRemainedCapacity(OH_AVSamplesBuffer *samplesBuffer)-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVSamplesBuffer](capi-avsinkbase-oh-avsamplesbuffer.md) \*samplesBuffer | 指向OH_AVSamplesBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_AVSamplesBuffer实例剩余可使用容量，单位为字节。如果OH_AVSamplesBuffer或data pointer为nullptr或无效，则返回3。 |

### OH_LowPowerAVSink_GetCapability()

```c
OH_LowPowerAVSink_Capability *OH_LowPowerAVSink_GetCapability()
```

**描述：**

获取LPP播放器能力。该函数的主要作用是获取当前低功耗播放器所支持的功能和媒体格式。<br> 通过调用此函数，可以了解设备在音频或视频处理方面的支持能力，例如支持的编码格式、解码格式、码率范围等。

<!--Device-OH_LowPowerAVSink_Capability *OH_LowPowerAVSink_GetCapability()--><!--Device-OH_LowPowerAVSink_Capability *OH_LowPowerAVSink_GetCapability()-End-->

**系统能力：** SystemCapability.Multimedia.Media.LowPowerAVSink

**起始版本：** 21

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_LowPowerAVSink_Capability \*](capi-avsinkbase-oh-lowpoweravsink-capability.md) | OH_LowPowerAVSink_Capability：支持LPP播放器。<br> nullptr：不支持LPP播放器或者获取失败。 |


