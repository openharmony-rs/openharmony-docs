# native_avcodec_videodecoder.h

## 概述

声明用于视频解码的Native API。

**引用文件：** <multimedia/player_framework/native_avcodec_videodecoder.h>

**库：** libnative_media_vdec.so

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**相关模块：** [VideoDecoder](capi-avcodec-kit-videodecoder.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [MediaKeySession](capi-videodecoder-mediakeysession.md) | MediaKeySession | 为MediaKeySession定义native层对象。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AVCodec \*OH_VideoDecoder_CreateByMime(const char \*mime)](#oh_videodecoder_createbymime) | - | 根据MIME类型创建视频解码器实例，大多数情况下建议使用。 |
| [OH_AVCodec \*OH_VideoDecoder_CreateByName(const char \*name)](#oh_videodecoder_createbyname) | - | 根据视频解码器名称创建视频解码器实例。使用此接口的前提是知道解码器的确切名称，解码器的名称可以通过能力查询获取。<br> 详情请参见：[获取支持的编解码能力](../../../media/avcodec/obtain-supported-codecs.md#创建指定名称的编解码器)。 |
| [OH_AVErrCode OH_VideoDecoder_Destroy(OH_AVCodec \*codec)](#oh_videodecoder_destroy) | - | 清理解码器内部资源，销毁解码器实例。不能重复销毁。 |
| [OH_AVErrCode OH_VideoDecoder_SetCallback(OH_AVCodec \*codec, OH_AVCodecAsyncCallback callback, void \*userData)](#oh_videodecoder_setcallback) | - | 设置异步回调函数，让应用可以响应视频解码器生成的事件。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。(已废弃) |
| [OH_AVErrCode OH_VideoDecoder_RegisterCallback(OH_AVCodec \*codec, OH_AVCodecCallback callback, void \*userData)](#oh_videodecoder_registercallback) | - | 注册异步回调函数，让应用可以响应视频解码器生成的事件。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。 |
| [OH_AVErrCode OH_VideoDecoder_SetSurface(OH_AVCodec \*codec, OHNativeWindow \*window)](#oh_videodecoder_setsurface) | - | 设置输出surface以提供视频解码输出。<br> 在初始化阶段，必须在调用OH_VideoDecoder_Prepare接口之前调用此接口。在Executing状态可以直接调用该接口。 |
| [OH_AVErrCode OH_VideoDecoder_Configure(OH_AVCodec \*codec, OH_AVFormat \*format)](#oh_videodecoder_configure) | - | 配置视频解码器，通常需要配置解码视频的描述信息，这些信息可以从[OH_AVSource](capi-avsource-oh-avsource.md)中提取。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。<br> 以下参数的配置范围可通过[能力查询](../../../media/avcodec/obtain-supported-codecs.md)获取，OH_MD_KEY_ROTATION配置的参数都支持。<br> 设置OH_MD_KEY_VIDEO_ENABLE_LOW_LATENCY接口时如果当前平台不支持，不报错，走正常解码流程。<br> 参数校验规则：<br>\| Key \| 配置正常范围的值 \| 配置超出范围的值 \| 不配置该参数 \|<br>\| ----------\| -------- \| -------- \| ------ \|<br>\| OH_MD_KEY_WIDTH \| AV_ERR_OK \| AV_ERR_INVALID_VAL \| AV_ERR_INVALID_VAL \|<br>\| OH_MD_KEY_HEIGHT \| AV_ERR_OK \| AV_ERR_INVALID_VAL \| AV_ERR_INVALID_VAL \|<br>\| OH_MD_KEY_PIXEL_FORMAT 请参阅[OH_AVPixelFormat](capi-native-avformat-h.md#oh_avpixelformat) \| AV_ERR_OK \| AV_ERR_UNSUPPORT \| AV_ERR_OK \|<br>\| OH_MD_KEY_FRAME_RATE \| AV_ERR_OK \| AV_ERR_INVALID_VAL \| AV_ERR_OK \|<br>\| OH_MD_KEY_ROTATION \| AV_ERR_OK \| AV_ERR_INVALID_VAL \| AV_ERR_OK \| |
| [OH_AVErrCode OH_VideoDecoder_Prepare(OH_AVCodec \*codec)](#oh_videodecoder_prepare) | - | 准备解码器的内部资源，在调用该接口之前，必须调用OH_VideoDecoder_Configure接口。 |
| [OH_AVErrCode OH_VideoDecoder_Start(OH_AVCodec \*codec)](#oh_videodecoder_start) | - | 调用[OH_VideoDecoder_Prepare](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_prepare)接口成功后调用此接口启动解码器。成功启动后，解码器将开始报告注册的回调事件。 |
| [OH_AVErrCode OH_VideoDecoder_Stop(OH_AVCodec \*codec)](#oh_videodecoder_stop) | - | 停止解码器，释放输入输出buffer。停止后，可以通过调用OH_VideoDecoder_Start接口重新进入Running状态。<br> 需要注意的是，如果编解码器特定数据以前已输入到解码器，则需要再次输入。 |
| [OH_AVErrCode OH_VideoDecoder_Flush(OH_AVCodec \*codec)](#oh_videodecoder_flush) | - | 清除解码器中缓存的输入和输出数据及参数集如H.264格式的PPS/SPS。 调用此接口后，以前通过异步回调上报的所有缓冲区index都将失效，请确保不要访问这些index对应的缓冲区。 |
| [OH_AVErrCode OH_VideoDecoder_Reset(OH_AVCodec \*codec)](#oh_videodecoder_reset) | - | 重置解码器，解码器回到初始化状态。如果要继续解码，需要再次调用OH_VideoDecoder_Configure接口配置解码器实例。 |
| [OH_AVFormat \*OH_VideoDecoder_GetOutputDescription(OH_AVCodec \*codec)](#oh_videodecoder_getoutputdescription) | - | 获取解码器输出数据的OH_AVFormat信息，请参阅[OH_AVFormat](capi-core-oh-avformat.md)。<br> 需要注意的是，指向的OH_AVFormat实例在生命周期结束时需开发者通过调用接口[OH_AVFormat_Destroy](capi-native-avformat-h.md#oh_avformat_destroy)释放。 |
| [OH_AVErrCode OH_VideoDecoder_SetParameter(OH_AVCodec \*codec, OH_AVFormat \*format)](#oh_videodecoder_setparameter) | - | 设置解码器的动态参数。<br> 注意，该接口只能在解码器启动后调用。同时，参数配置错误可能会导致解码失败。 |
| [OH_AVErrCode OH_VideoDecoder_PushInputData(OH_AVCodec \*codec, uint32_t index, OH_AVCodecBufferAttr attr)](#oh_videodecoder_pushinputdata) | - | 将填充数据的输入缓冲区提交给视频解码器。<br> 输入回调将报告可用的输入缓冲区和相应的index值，请参阅[OH_AVCodecOnNeedInputData](capi-native-avcodec-base-h.md#oh_avcodeconneedinputdata)。 一旦具有指定index的缓冲区提交到视频解码器，则无法再次访问缓冲区，直到再次收到输入回调，报告具有相同index的缓冲区可用。 此外，如果所使用的编码格式或解码器能力说明要求输入编解码特定数据，则需要在开始时向解码器输入该数据，以初始化解码器的解码过程，如H.264格式的PPS/SPS数据。(已废弃) |
| [OH_AVErrCode OH_VideoDecoder_RenderOutputData(OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_renderoutputdata) | - | 将处理后的输出buffer返回给解码器，并通知解码器完成在输出surface上渲染buffer中包含的解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。(已废弃) |
| [OH_AVErrCode OH_VideoDecoder_FreeOutputData(OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_freeoutputdata) | - | 将处理后的输出缓冲区返回到解码器。(已废弃) |
| [OH_AVErrCode OH_VideoDecoder_PushInputBuffer(OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_pushinputbuffer) | - | 通知视频解码器已对index对应的缓冲区完成输入数据的填充。<br> 输入回调将报告可用的输入缓冲区和相应的index值，请参阅[OH_AVCodecOnNeedInputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconneedinputbuffer)。 一旦具有指定index的缓冲区提交到视频解码器，则无法再次访问缓冲区，直到再次收到输入回调，报告具有相同index的缓冲区可用。 此外，如果所使用的编码格式或解码器能力说明要求输入编解码特定数据，则需要在开始时向解码器输入该数据，以初始化解码器的解码过程，如H.264格式的PPS/SPS数据。<br> 开发者可以使用该接口把解码需要的参数集如H.264格式的PPS/SPS传递给解码器，该参数集可以单独送入解码器也可以和要解码的数据一起传入。 |
| [OH_AVErrCode OH_VideoDecoder_RenderOutputBuffer(OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_renderoutputbuffer) | - | 将index对应的输出缓冲返回给解码器，并通知解码器完成在输出surface上渲染其中的解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。 |
| [OH_AVErrCode OH_VideoDecoder_RenderOutputBufferAtTime(OH_AVCodec \*codec, uint32_t index, int64_t renderTimestampNs)](#oh_videodecoder_renderoutputbufferattime) | - | 将index对应的输出缓冲返回给解码器，缓冲区中携带解码输出数据，并通知解码器在开发者指定的时间内完成在输出surface上渲染，输出缓冲包含解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。<br> 开发者可以使用时间戳在特定时间（在VSYNC或者缓冲区时间戳之后）渲染缓冲区。若要在指定的时间戳显示，时间戳需要合理接近系统时间，有几点需要注意：<br> 1. 缓冲区是按照顺序处理的，因此可能会阻塞后续缓冲区在surface上的显示，如果想要对用户的一些行为做出反应，例如停止或者快进快退视频，这一点很重要。<br> 2. 如果多个缓冲区被发送到surface要在同一个VSYNC上渲染，那么最后一个将会被显示，其他的将被丢弃。<br> 3. 如果时间戳与当前的系统时间不是“合理接近”，surface将会忽略时间戳，并在可行的最早时间里显示buffer。在此模式下不会丢弃帧。<br> 4. 如果需要由系统根据显示刷新率来丢帧，则必须调用此接口，否则应用需自行实现丢帧逻辑。 |
| [OH_AVErrCode OH_VideoDecoder_FreeOutputBuffer(OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_freeoutputbuffer) | - | 将处理后的输出缓冲区返回到解码器。用户使用完需要及时调用此接口释放输出缓冲区，否则会阻塞解码流程。 |
| [OH_AVErrCode OH_VideoDecoder_IsValid(OH_AVCodec \*codec, bool \*isValid)](#oh_videodecoder_isvalid) | - | 检查当前编解码器实例是否有效。 |
| [OH_AVErrCode OH_VideoDecoder_SetDecryptionConfig(OH_AVCodec \*codec, MediaKeySession \*mediaKeySession, bool secureVideoPath)](#oh_videodecoder_setdecryptionconfig) | - | 设置解密配置。在调用OH_VideoDecoder_Prepare接口之前，可选择调用此接口。 |
| [OH_AVErrCode OH_VideoDecoder_QueryInputBuffer(struct OH_AVCodec \*codec, uint32_t \*index, int64_t timeoutUs)](#oh_videodecoder_queryinputbuffer) | - | 查询下一个可用输入缓冲区的索引。<br> 调用此接口后需要接着调用[OH_VideoDecoder_GetInputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getinputbuffer)接口获取缓冲区实例，并通过[OH_VideoDecoder_PushInputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_pushinputbuffer)接口传递给解码器。<br> 需要注意的是，上述操作仅在同步模式下支持。 |
| [OH_AVBuffer \*OH_VideoDecoder_GetInputBuffer(struct OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_getinputbuffer) | - | 获取可用输入缓冲区的实例。<br> 需要注意的是，此接口仅适用于同步模式。 |
| [OH_AVErrCode OH_VideoDecoder_QueryOutputBuffer(struct OH_AVCodec \*codec, uint32_t \*index, int64_t timeoutUs)](#oh_videodecoder_queryoutputbuffer) | - | 查询下一个可用输出缓冲区的索引。<br> 通过[OH_VideoDecoder_GetOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getoutputbuffer)接口获取的缓冲区实例可以通过执行以下操作来显示或释放解码帧：<br> 1. 通过[OH_VideoDecoder_FreeOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_freeoutputbuffer)接口将处理后的输出缓冲区返回到解码器。<br> 2. 通过[OH_VideoDecoder_RenderOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbuffer)在输出surface上渲染。<br> 3. 通过[OH_VideoDecoder_RenderOutputBufferAtTime](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbufferattime)在指定时间内完成输出surface上渲染。<br> 需要注意的是，上述操作仅在同步模式下支持。 |
| [OH_AVBuffer \*OH_VideoDecoder_GetOutputBuffer(struct OH_AVCodec \*codec, uint32_t index)](#oh_videodecoder_getoutputbuffer) | - | 获取可用输出缓冲区的实例。需要注意的是，此接口仅适用于同步模式。 |
| [typedef void (\*OH_AVCodecOnReclaim)(OH_AVCodec \*codec, void \*userData)](#oh_avcodeconreclaim) | OH_AVCodecOnReclaim | OH_AVCodec实例由于资源压力被系统回收，例如： 硬件解码资源或内存占用率高。影响系统体验。 该函数指针将被调用。 调用该回调后，[OH_VideoDecoder_Destroy](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_destroy)可以正常调用。 对编解码器的任何其他接口调用都返回[AV_ERR_RECLAIM](capi-native-averrors-h.md#oh_averrcode)。 用户收到回调后，需要及时释放业务对象。 如果还需要解码，请重新创建解码器实例。 |
| [OH_AVErrCode OH_VideoDecoder_RegisterReclaimCallback(OH_AVCodec \*codec, OH_AVCodecOnReclaim onReclaim, void \*userData)](#oh_videodecoder_registerreclaimcallback) | - | 视频解码器注册回收回调函数，使应用能够在解码实例被系统回收时收到通知。 该接口必须在[OH_VideoDecoder_Prepare](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_prepare)之前调用。注册成功后不允许重复注册， 但在[OH_VideoDecoder_Reset](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_reset)成功后允许重新注册。 只有已注册回收回调的实例才会进入回收候选名单，并在实例被回收后回调通知。 |

## 函数说明

### OH_VideoDecoder_CreateByMime()

```c
OH_AVCodec *OH_VideoDecoder_CreateByMime(const char *mime)
```

**描述：**

根据MIME类型创建视频解码器实例，大多数情况下建议使用。

<!--Device-OH_AVCodec *OH_VideoDecoder_CreateByMime(const char *mime)--><!--Device-OH_AVCodec *OH_VideoDecoder_CreateByMime(const char *mime)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*mime | MIME类型描述字符串，请参阅AVCODEC_MIME_TYPE。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AVCodec \*](capi-codecbase-oh-avcodec.md) | 返回一个指向视频解码实例的指针。当传入的解码器类型不支持或者内存资源耗尽时，返回NULL。 |

### OH_VideoDecoder_CreateByName()

```c
OH_AVCodec *OH_VideoDecoder_CreateByName(const char *name)
```

**描述：**

根据视频解码器名称创建视频解码器实例。使用此接口的前提是知道解码器的确切名称，解码器的名称可以通过能力查询获取。<br> 详情请参见：[获取支持的编解码能力](../../../media/avcodec/obtain-supported-codecs.md#创建指定名称的编解码器)。

<!--Device-OH_AVCodec *OH_VideoDecoder_CreateByName(const char *name)--><!--Device-OH_AVCodec *OH_VideoDecoder_CreateByName(const char *name)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char \*name | 视频解码器名称。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_AVCodec \*](capi-codecbase-oh-avcodec.md) | 返回指向视频解码实例的指针。当输入的解码器名称不支持或者内存资源耗尽时，返回NULL。 |

### OH_VideoDecoder_Destroy()

```c
OH_AVErrCode OH_VideoDecoder_Destroy(OH_AVCodec *codec)
```

**描述：**

清理解码器内部资源，销毁解码器实例。不能重复销毁。

<!--Device-OH_AVErrCode OH_VideoDecoder_Destroy(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Destroy(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。 |

### OH_VideoDecoder_SetCallback()

```c
OH_AVErrCode OH_VideoDecoder_SetCallback(OH_AVCodec *codec, OH_AVCodecAsyncCallback callback, void *userData)
```

**描述：**

设置异步回调函数，让应用可以响应视频解码器生成的事件。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。

<!--Device-OH_AVErrCode OH_VideoDecoder_SetCallback(OH_AVCodec *codec, OH_AVCodecAsyncCallback callback, void *userData)--><!--Device-OH_AVErrCode OH_VideoDecoder_SetCallback(OH_AVCodec *codec, OH_AVCodecAsyncCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**废弃版本：** 11

**替代接口：** OH_VideoDecoder_RegisterCallback

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| [OH_AVCodecAsyncCallback](capi-codecbase-oh-avcodecasynccallback.md) callback | 视频解码器异步回调函数集合。 |
| void \*userData | 开发者执行回调所依赖的数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_RegisterCallback()

```c
OH_AVErrCode OH_VideoDecoder_RegisterCallback(OH_AVCodec *codec, OH_AVCodecCallback callback, void *userData)
```

**描述：**

注册异步回调函数，让应用可以响应视频解码器生成的事件。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。

<!--Device-OH_AVErrCode OH_VideoDecoder_RegisterCallback(OH_AVCodec *codec, OH_AVCodecCallback callback, void *userData)--><!--Device-OH_AVErrCode OH_VideoDecoder_RegisterCallback(OH_AVCodec *codec, OH_AVCodecCallback callback, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码器实例的指针。 |
| [OH_AVCodecCallback](capi-codecbase-oh-avcodeccallback.md) callback | 视频解码器异步回调函数集合。 |
| void \*userData | 开发者执行回调所依赖的数据。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_SetSurface()

```c
OH_AVErrCode OH_VideoDecoder_SetSurface(OH_AVCodec *codec, OHNativeWindow *window)
```

**描述：**

设置输出surface以提供视频解码输出。<br> 在初始化阶段，必须在调用OH_VideoDecoder_Prepare接口之前调用此接口。在Executing状态可以直接调用该接口。

<!--Device-OH_AVErrCode OH_VideoDecoder_SetSurface(OH_AVCodec *codec, OHNativeWindow *window)--><!--Device-OH_AVErrCode OH_VideoDecoder_SetSurface(OH_AVCodec *codec, OHNativeWindow *window)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| [OHNativeWindow](capi-codecbase-nativewindow.md) \*window | 指向OHNativeWindow实例的指针，请参阅[OHNativeWindow](capi-codecbase-nativewindow.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_OPERATE_NOT_PERMIT：本接口仅支持在Surface模式下调用, 如果在Buffer模式调用, 则返回此错误码。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. window为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Configure()

```c
OH_AVErrCode OH_VideoDecoder_Configure(OH_AVCodec *codec, OH_AVFormat *format)
```

**描述：**

配置视频解码器，通常需要配置解码视频的描述信息，这些信息可以从[OH_AVSource](capi-avsource-oh-avsource.md)中提取。在调用OH_VideoDecoder_Prepare接口之前，必须调用此接口。<br> 以下参数的配置范围可通过[能力查询](../../../media/avcodec/obtain-supported-codecs.md)获取，OH_MD_KEY_ROTATION配置的参数都支持。<br> 设置OH_MD_KEY_VIDEO_ENABLE_LOW_LATENCY接口时如果当前平台不支持，不报错，走正常解码流程。<br> 参数校验规则：

| Key | 配置正常范围的值 | 配置超出范围的值 | 不配置该参数 |
| ----------| -------- | -------- | ------ |
| OH_MD_KEY_WIDTH | AV_ERR_OK | AV_ERR_INVALID_VAL | AV_ERR_INVALID_VAL |
| OH_MD_KEY_HEIGHT | AV_ERR_OK | AV_ERR_INVALID_VAL | AV_ERR_INVALID_VAL |
| OH_MD_KEY_PIXEL_FORMAT 请参阅[OH_AVPixelFormat](capi-native-avformat-h.md#oh_avpixelformat) | AV_ERR_OK | AV_ERR_UNSUPPORT | AV_ERR_OK |
| OH_MD_KEY_FRAME_RATE | AV_ERR_OK | AV_ERR_INVALID_VAL | AV_ERR_OK |
| OH_MD_KEY_ROTATION | AV_ERR_OK | AV_ERR_INVALID_VAL | AV_ERR_OK |

> **说明：**
>
> 建议按照该实例需要支持的最大分辨率来配置，否则可能会出现高于该分辨率的码流解码会触发异常。该设置直接影响应用的内存使用情况。

<!--Device-OH_AVErrCode OH_VideoDecoder_Configure(OH_AVCodec *codec, OH_AVFormat *format)--><!--Device-OH_AVErrCode OH_VideoDecoder_Configure(OH_AVCodec *codec, OH_AVFormat *format)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| OH_AVFormat \*format | 指向OH_AVFormat的指针，用于给出要解码的视频轨道的描述。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. 输入format参数不支持。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_INVALID_STATE：本接口必须在OH_VideoDecoder_Prepare接口前调用，如果在其他状态时调用，则返回此错误码。<br>AV_ERR_VIDEO_UNSUPPORTED_COLOR_SPACE_CONVERSION：不支持色彩空间转换功能。<br>AV_ERR_UNSUPPORT：不支持的像素格式。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Prepare()

```c
OH_AVErrCode OH_VideoDecoder_Prepare(OH_AVCodec *codec)
```

**描述：**

准备解码器的内部资源，在调用该接口之前，必须调用OH_VideoDecoder_Configure接口。

<!--Device-OH_AVErrCode OH_VideoDecoder_Prepare(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Prepare(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：<br>1. 操作不允许；<br>2. 配置了色彩空间转换功能，但解码器处于Buffer模式。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Start()

```c
OH_AVErrCode OH_VideoDecoder_Start(OH_AVCodec *codec)
```

**描述：**

调用[OH_VideoDecoder_Prepare](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_prepare)接口成功后调用此接口启动解码器。成功启动后，解码器将开始报告注册的回调事件。

<!--Device-OH_AVErrCode OH_VideoDecoder_Start(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Start(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：<br>1. 操作不允许；<br>2. 视频色彩空间转换功能已配置，但是没有调用OH_VideoDecoder_Prepare接口。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Stop()

```c
OH_AVErrCode OH_VideoDecoder_Stop(OH_AVCodec *codec)
```

**描述：**

停止解码器，释放输入输出buffer。停止后，可以通过调用OH_VideoDecoder_Start接口重新进入Running状态。<br> 需要注意的是，如果编解码器特定数据以前已输入到解码器，则需要再次输入。

<!--Device-OH_AVErrCode OH_VideoDecoder_Stop(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Stop(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Flush()

```c
OH_AVErrCode OH_VideoDecoder_Flush(OH_AVCodec *codec)
```

**描述：**

清除解码器中缓存的输入和输出数据及参数集如H.264格式的PPS/SPS。 调用此接口后，以前通过异步回调上报的所有缓冲区index都将失效，请确保不要访问这些index对应的缓冲区。

<!--Device-OH_AVErrCode OH_VideoDecoder_Flush(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Flush(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_Reset()

```c
OH_AVErrCode OH_VideoDecoder_Reset(OH_AVCodec *codec)
```

**描述：**

重置解码器，解码器回到初始化状态。如果要继续解码，需要再次调用OH_VideoDecoder_Configure接口配置解码器实例。

<!--Device-OH_AVErrCode OH_VideoDecoder_Reset(OH_AVCodec *codec)--><!--Device-OH_AVErrCode OH_VideoDecoder_Reset(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_GetOutputDescription()

```c
OH_AVFormat *OH_VideoDecoder_GetOutputDescription(OH_AVCodec *codec)
```

**描述：**

获取解码器输出数据的OH_AVFormat信息，请参阅[OH_AVFormat](capi-core-oh-avformat.md)。<br> 需要注意的是，指向的OH_AVFormat实例在生命周期结束时需开发者通过调用接口[OH_AVFormat_Destroy](capi-native-avformat-h.md#oh_avformat_destroy)释放。

<!--Device-OH_AVFormat *OH_VideoDecoder_GetOutputDescription(OH_AVCodec *codec)--><!--Device-OH_AVFormat *OH_VideoDecoder_GetOutputDescription(OH_AVCodec *codec)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVFormat \* | 返回指向OH_AVFormat实例的指针。当输入的codec指针非解码器实例，或者为空指针，则返回NULL。 |

### OH_VideoDecoder_SetParameter()

```c
OH_AVErrCode OH_VideoDecoder_SetParameter(OH_AVCodec *codec, OH_AVFormat *format)
```

**描述：**

设置解码器的动态参数。<br> 注意，该接口只能在解码器启动后调用。同时，参数配置错误可能会导致解码失败。

<!--Device-OH_AVErrCode OH_VideoDecoder_SetParameter(OH_AVCodec *codec, OH_AVFormat *format)--><!--Device-OH_AVErrCode OH_VideoDecoder_SetParameter(OH_AVCodec *codec, OH_AVFormat *format)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| OH_AVFormat \*format | 指向OH_AVFormat实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. 输入format参数不支持。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_PushInputData()

```c
OH_AVErrCode OH_VideoDecoder_PushInputData(OH_AVCodec *codec, uint32_t index, OH_AVCodecBufferAttr attr)
```

**描述：**

将填充数据的输入缓冲区提交给视频解码器。<br> 输入回调将报告可用的输入缓冲区和相应的index值，请参阅[OH_AVCodecOnNeedInputData](capi-native-avcodec-base-h.md#oh_avcodeconneedinputdata)。 一旦具有指定index的缓冲区提交到视频解码器，则无法再次访问缓冲区，直到再次收到输入回调，报告具有相同index的缓冲区可用。 此外，如果所使用的编码格式或解码器能力说明要求输入编解码特定数据，则需要在开始时向解码器输入该数据，以初始化解码器的解码过程，如H.264格式的PPS/SPS数据。

<!--Device-OH_AVErrCode OH_VideoDecoder_PushInputData(OH_AVCodec *codec, uint32_t index, OH_AVCodecBufferAttr attr)--><!--Device-OH_AVErrCode OH_VideoDecoder_PushInputData(OH_AVCodec *codec, uint32_t index, OH_AVCodecBufferAttr attr)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**废弃版本：** 11

**替代接口：** OH_VideoDecoder_PushInputBuffer

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输入Buffer对应的索引值。由[OH_AVCodecOnNeedInputData](capi-native-avcodec-base-h.md#oh_avcodeconneedinputdata)给出。 |
| OH_AVCodecBufferAttr attr | 描述缓冲区中包含的数据的信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_RenderOutputData()

```c
OH_AVErrCode OH_VideoDecoder_RenderOutputData(OH_AVCodec *codec, uint32_t index)
```

**描述：**

将处理后的输出buffer返回给解码器，并通知解码器完成在输出surface上渲染buffer中包含的解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。

<!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputData(OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputData(OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**废弃版本：** 11

**替代接口：** OH_VideoDecoder_RenderOutputBuffer

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输出Buffer对应的索引值。由[OH_AVCodecOnNewOutputData](capi-native-avcodec-base-h.md#oh_avcodeconnewoutputdata)给出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_FreeOutputData()

```c
OH_AVErrCode OH_VideoDecoder_FreeOutputData(OH_AVCodec *codec, uint32_t index)
```

**描述：**

将处理后的输出缓冲区返回到解码器。

<!--Device-OH_AVErrCode OH_VideoDecoder_FreeOutputData(OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVErrCode OH_VideoDecoder_FreeOutputData(OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 9

**废弃版本：** 11

**替代接口：** OH_VideoDecoder_FreeOutputBuffer

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输出buffer对应的索引值。由[OH_AVCodecOnNewOutputData](capi-native-avcodec-base-h.md#oh_avcodeconnewoutputdata)给出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_PushInputBuffer()

```c
OH_AVErrCode OH_VideoDecoder_PushInputBuffer(OH_AVCodec *codec, uint32_t index)
```

**描述：**

通知视频解码器已对index对应的缓冲区完成输入数据的填充。<br> 输入回调将报告可用的输入缓冲区和相应的index值，请参阅[OH_AVCodecOnNeedInputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconneedinputbuffer)。 一旦具有指定index的缓冲区提交到视频解码器，则无法再次访问缓冲区，直到再次收到输入回调，报告具有相同index的缓冲区可用。 此外，如果所使用的编码格式或解码器能力说明要求输入编解码特定数据，则需要在开始时向解码器输入该数据，以初始化解码器的解码过程，如H.264格式的PPS/SPS数据。<br> 开发者可以使用该接口把解码需要的参数集如H.264格式的PPS/SPS传递给解码器，该参数集可以单独送入解码器也可以和要解码的数据一起传入。

<!--Device-OH_AVErrCode OH_VideoDecoder_PushInputBuffer(OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVErrCode OH_VideoDecoder_PushInputBuffer(OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输入buffer对应的索引值。由[OH_AVCodecOnNeedInputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconneedinputbuffer)给出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_DRM_DECRYPT_FAILED: 受DRM保护的视频缓冲区解密失败，建议查看日志。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_RenderOutputBuffer()

```c
OH_AVErrCode OH_VideoDecoder_RenderOutputBuffer(OH_AVCodec *codec, uint32_t index)
```

**描述：**

将index对应的输出缓冲返回给解码器，并通知解码器完成在输出surface上渲染其中的解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。

<!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputBuffer(OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputBuffer(OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输出buffer对应的索引值。由[OH_AVCodecOnNewOutputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconnewoutputbuffer)给出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_RenderOutputBufferAtTime()

```c
OH_AVErrCode OH_VideoDecoder_RenderOutputBufferAtTime(OH_AVCodec *codec, uint32_t index, int64_t renderTimestampNs)
```

**描述：**

将index对应的输出缓冲返回给解码器，缓冲区中携带解码输出数据，并通知解码器在开发者指定的时间内完成在输出surface上渲染，输出缓冲包含解码数据。<br> 如果之前没有配置输出surface，则调用此接口仅将指定index对应的输出缓冲区返回给解码器。<br> 开发者可以使用时间戳在特定时间（在VSYNC或者缓冲区时间戳之后）渲染缓冲区。若要在指定的时间戳显示，时间戳需要合理接近系统时间，有几点需要注意：<br>
1. 缓冲区是按照顺序处理的，因此可能会阻塞后续缓冲区在surface上的显示，如果想要对用户的一些行为做出反应，例如停止或者快进快退视频，这一点很重要。<br>
2. 如果多个缓冲区被发送到surface要在同一个VSYNC上渲染，那么最后一个将会被显示，其他的将被丢弃。<br>
3. 如果时间戳与当前的系统时间不是“合理接近”，surface将会忽略时间戳，并在可行的最早时间里显示buffer。在此模式下不会丢弃帧。<br>
4. 如果需要由系统根据显示刷新率来丢帧，则必须调用此接口，否则应用需自行实现丢帧逻辑。

<!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputBufferAtTime(OH_AVCodec *codec, uint32_t index, int64_t renderTimestampNs)--><!--Device-OH_AVErrCode OH_VideoDecoder_RenderOutputBufferAtTime(OH_AVCodec *codec, uint32_t index, int64_t renderTimestampNs)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输出buffer对应的索引值。由[OH_AVCodecOnNewOutputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconnewoutputbuffer)给出。 |
| int64_t renderTimestampNs | 输出buffer被发送到surface的时间戳，取值范围大于0，应由std::chrono::steady_clock标准库时钟生成，且单位为纳秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_FreeOutputBuffer()

```c
OH_AVErrCode OH_VideoDecoder_FreeOutputBuffer(OH_AVCodec *codec, uint32_t index)
```

**描述：**

将处理后的输出缓冲区返回到解码器。用户使用完需要及时调用此接口释放输出缓冲区，否则会阻塞解码流程。

<!--Device-OH_AVErrCode OH_VideoDecoder_FreeOutputBuffer(OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVErrCode OH_VideoDecoder_FreeOutputBuffer(OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针 |
| uint32_t index | 输出buffer对应的索引值。由[OH_AVCodecOnNewOutputBuffer](capi-native-avcodec-base-h.md#oh_avcodeconnewoutputbuffer)给出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例，或者为空指针；<br>2. index非法或者连续给同一个index，该错误不影响后续解码流程。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：操作不允许。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_IsValid()

```c
OH_AVErrCode OH_VideoDecoder_IsValid(OH_AVCodec *codec, bool *isValid)
```

**描述：**

检查当前编解码器实例是否有效。

<!--Device-OH_AVErrCode OH_VideoDecoder_IsValid(OH_AVCodec *codec, bool *isValid)--><!--Device-OH_AVErrCode OH_VideoDecoder_IsValid(OH_AVCodec *codec, bool *isValid)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| bool \*isValid | 输出参数，指向布尔类型的指针。只有当接口返回AV_ERR_OK时，该值表示解码器实例的有效性（true为有效，false为无效）。建议开发者将isValid初始化为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。 |

### OH_VideoDecoder_SetDecryptionConfig()

```c
OH_AVErrCode OH_VideoDecoder_SetDecryptionConfig(OH_AVCodec *codec, MediaKeySession *mediaKeySession, bool secureVideoPath)
```

**描述：**

设置解密配置。在调用OH_VideoDecoder_Prepare接口之前，可选择调用此接口。

<!--Device-OH_AVErrCode OH_VideoDecoder_SetDecryptionConfig(OH_AVCodec *codec, MediaKeySession *mediaKeySession, bool secureVideoPath)--><!--Device-OH_AVErrCode OH_VideoDecoder_SetDecryptionConfig(OH_AVCodec *codec, MediaKeySession *mediaKeySession, bool secureVideoPath)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| [MediaKeySession](capi-videodecoder-mediakeysession.md) \*mediaKeySession | 指向带有解密功能的DRM会话实例的指针。 |
| bool secureVideoPath | 安全视频通路。指定安全视频通路为true，非安全视频通路为false。 在Surface模式下，既支持安全视频通路，也支持非安全视频通路。在Buffer模式下，仅支持非安全视频通路。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_OPERATE_NOT_PERMIT：<br>1. 操作不允许；<br>2. 解码服务进程异常；<br>3. 媒体密钥会话服务处于错误状态。<br>AV_ERR_INVALID_VAL：<br>1. 输入的codec指针为非解码器实例或为空指针；<br>2. mediaKeySession为nullptr或无效。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_QueryInputBuffer()

```c
OH_AVErrCode OH_VideoDecoder_QueryInputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)
```

**描述：**

查询下一个可用输入缓冲区的索引。<br> 调用此接口后需要接着调用[OH_VideoDecoder_GetInputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getinputbuffer)接口获取缓冲区实例，并通过[OH_VideoDecoder_PushInputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_pushinputbuffer)接口传递给解码器。<br> 需要注意的是，上述操作仅在同步模式下支持。

<!--Device-OH_AVErrCode OH_VideoDecoder_QueryInputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)--><!--Device-OH_AVErrCode OH_VideoDecoder_QueryInputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t \*index | 输入buffer对应的索引值。 |
| int64_t timeoutUs | 超时时长，单位为微秒。负值：无限等待；0：立即退出；正值：等待指定时长后退出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：禁止异步模式下使用。<br>AV_ERR_TRY_AGAIN_LATER：查询失败，建议等待短暂间隔后重试。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_GetInputBuffer()

```c
OH_AVBuffer *OH_VideoDecoder_GetInputBuffer(struct OH_AVCodec *codec, uint32_t index)
```

**描述：**

获取可用输入缓冲区的实例。<br> 需要注意的是，此接口仅适用于同步模式。

<!--Device-OH_AVBuffer *OH_VideoDecoder_GetInputBuffer(struct OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVBuffer *OH_VideoDecoder_GetInputBuffer(struct OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输入buffer对应的索引值，可通过[OH_VideoDecoder_QueryInputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryinputbuffer)接口获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVBuffer \* | 如果执行成功，则返回一个指向OH_AVBuffer实例的指针，否则返回NULL。 |

### OH_VideoDecoder_QueryOutputBuffer()

```c
OH_AVErrCode OH_VideoDecoder_QueryOutputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)
```

**描述：**

查询下一个可用输出缓冲区的索引。<br> 通过[OH_VideoDecoder_GetOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getoutputbuffer)接口获取的缓冲区实例可以通过执行以下操作来显示或释放解码帧：<br>
1. 通过[OH_VideoDecoder_FreeOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_freeoutputbuffer)接口将处理后的输出缓冲区返回到解码器。<br>
2. 通过[OH_VideoDecoder_RenderOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbuffer)在输出surface上渲染。<br>
3. 通过[OH_VideoDecoder_RenderOutputBufferAtTime](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbufferattime)在指定时间内完成输出surface上渲染。<br> 需要注意的是，上述操作仅在同步模式下支持。

<!--Device-OH_AVErrCode OH_VideoDecoder_QueryOutputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)--><!--Device-OH_AVErrCode OH_VideoDecoder_QueryOutputBuffer(struct OH_AVCodec *codec, uint32_t *index, int64_t timeoutUs)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t \*index | 输出buffer对应的索引值。 |
| int64_t timeoutUs | 超时时长，单位为微秒。负值：无限等待；0：立即退出；正值：等待指定时长后退出。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | AV_ERR_OK：执行成功。<br>AV_ERR_NO_MEMORY：输入的解码器实例已经销毁。<br>AV_ERR_INVALID_VAL：输入的codec指针为非解码器实例，或者为空指针。<br>AV_ERR_UNKNOWN：未知错误。<br>AV_ERR_INVALID_STATE：当前解码器状态不支持调用本接口。<br>AV_ERR_OPERATE_NOT_PERMIT：禁止异步模式下使用。<br>AV_ERR_STREAM_CHANGED：流格式已变更，可以通过调用[OH_VideoDecoder_GetOutputDescription](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getoutputdescription)接口获取新的流信息。<br>AV_ERR_TRY_AGAIN_LATER：查询失败，建议等待短暂间隔后重试。<br>AV_ERR_RECLAIM：实例已被系统回收。适用版本：26.1.0+ |

### OH_VideoDecoder_GetOutputBuffer()

```c
OH_AVBuffer *OH_VideoDecoder_GetOutputBuffer(struct OH_AVCodec *codec, uint32_t index)
```

**描述：**

获取可用输出缓冲区的实例。需要注意的是，此接口仅适用于同步模式。

<!--Device-OH_AVBuffer *OH_VideoDecoder_GetOutputBuffer(struct OH_AVCodec *codec, uint32_t index)--><!--Device-OH_AVBuffer *OH_VideoDecoder_GetOutputBuffer(struct OH_AVCodec *codec, uint32_t index)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | 指向视频解码实例的指针。 |
| uint32_t index | 输出buffer对应的索引值，可通过[OH_VideoDecoder_QueryOutputBuffer](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryoutputbuffer)接口获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVBuffer \* | 如果执行成功，则返回一个指向OH_AVBuffer实例的指针，否则返回NULL。 |

### OH_AVCodecOnReclaim()

```c
typedef void (*OH_AVCodecOnReclaim)(OH_AVCodec *codec, void *userData)
```

**描述：**

OH_AVCodec实例由于资源压力被系统回收，例如： 硬件解码资源或内存占用率高。影响系统体验。 该函数指针将被调用。 调用该回调后，[OH_VideoDecoder_Destroy](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_destroy)可以正常调用。 对编解码器的任何其他接口调用都返回[AV_ERR_RECLAIM](capi-native-averrors-h.md#oh_averrcode)。 用户收到回调后，需要及时释放业务对象。 如果还需要解码，请重新创建解码器实例。

<!--Device-typedef void (*OH_AVCodecOnReclaim)(OH_AVCodec *codec, void *userData)--><!--Device-typedef void (*OH_AVCodecOnReclaim)(OH_AVCodec *codec, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | [in] OH_AV编解码器实例. 该值不能为NULL，在函数执行期间保证codec有效 |
| void \*userData | [in] 用户用于执行回调的数据， 该值可以为NULL |

### OH_VideoDecoder_RegisterReclaimCallback()

```c
OH_AVErrCode OH_VideoDecoder_RegisterReclaimCallback(OH_AVCodec *codec, OH_AVCodecOnReclaim onReclaim, void *userData)
```

**描述：**

视频解码器注册回收回调函数，使应用能够在解码实例被系统回收时收到通知。 该接口必须在[OH_VideoDecoder_Prepare](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_prepare)之前调用。注册成功后不允许重复注册， 但在[OH_VideoDecoder_Reset](capi-native-avcodec-videodecoder-h.md#oh_videodecoder_reset)成功后允许重新注册。 只有已注册回收回调的实例才会进入回收候选名单，并在实例被回收后回调通知。

<!--Device-OH_AVErrCode OH_VideoDecoder_RegisterReclaimCallback(OH_AVCodec *codec, OH_AVCodecOnReclaim onReclaim, void *userData)--><!--Device-OH_AVErrCode OH_VideoDecoder_RegisterReclaimCallback(OH_AVCodec *codec, OH_AVCodecOnReclaim onReclaim, void *userData)-End-->

**系统能力：** SystemCapability.Multimedia.Media.VideoDecoder

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AVCodec](capi-codecbase-oh-avcodec.md) \*codec | [in] 指向OH_AVCodec实例的指针。不允许为NULL。codec在执行期间必须有效。 |
| [OH_AVCodecOnReclaim](capi-native-avcodec-videodecoder-h.md#oh_avcodeconreclaim) onReclaim | [in] 回调函数[in]。详情请参见OH_AVCodecReclaimCallback。 该值不能为NULL。 |
| void \*userData | [in] 用户执行回调时使用的数据[in]， 该值可以为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| OH_AVErrCode | 接口执行成功返回[AV_ERR_OK](capi-native-averrors-h.md#oh_averrcode)，否则返回错误码。详情请参见[OH_AVErrCode](capi-native-averrors-h.md#oh_averrcode)。不同返回值及其可能的原因如下：<ul><li>[AV_ERR_RECLAIM](capi-native-averrors-h.md#oh_averrcode)：实例已被系统回收。[AV_ERR_INVALID_STATE](capi-native-averrors-h.md#oh_averrcode)，在无效状态下调用了该接口。[AV_ERR_INVALID_VAL](capi-native-averrors-h.md#oh_averrcode)，错误原因：1. 输入的codec指针不是解码器实例或为空。2. 回调值为NULL。[AV_ERR_OPERATE_NOT_PERMIT](capi-native-averrors-h.md#oh_averrcode)：重复注册。</li></ul> |


