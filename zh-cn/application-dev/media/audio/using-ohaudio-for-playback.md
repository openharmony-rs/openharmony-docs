---
kits: ["Audio Kit / 音频服务"]
description: "指导C/C++开发者使用OHAudio的OH_AudioRenderer播放PCM音频，涵盖低时延模式、声道布局、Audio Vivid及播放状态管理。"
keywords: [OHAudio, 音频播放, OH_AudioRenderer, 低时延播放, Audio Vivid, 声道布局]
doctype: guide
status: active
---
# 推荐使用OHAudio开发音频播放功能(C/C++)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

OHAudio是系统在API version 10中引入的一套C API，此API在设计上实现归一，同时支持普通音频通路和低时延通路。仅支持PCM格式，适用于依赖Native层实现音频输出功能的场景。

当音频流处于工作状态（非released状态）时，会占用系统的音频流资源。由于系统对音频流数量有限制，所以当客户端暂时不使用音频流时，调用OH_AudioRenderer_Release()回收音频资源，做好资源利用，避免后续创建音频流失败。

OHAudio音频播放状态变化示意图：

![OHAudioRenderer status change](figures/ohaudiorenderer-status-change.png)


## 使用入门

开发者要使用OHAudio提供的播放能力，需要添加对应的头文件。

以下各步骤示例为片段代码，可通过示例代码右下方链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC)。

### 在 CMake 脚本中链接动态库

``` cmake
target_link_libraries(sample PUBLIC libohaudio.so)
```

### 添加头文件

开发者通过引入<[native_audiostreambuilder.h](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md)>和<[native_audiorenderer.h](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md)>头文件，使用音频播放相关API。

<!-- @[Render_headFile](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
#include <ohaudio/native_audiorenderer.h>
#include <ohaudio/native_audiostreambuilder.h>
```

## 开发步骤

详细的API说明请参考[OHAudio](../../reference/apis-audio-kit/capi-ohaudio.md)。

### 音频流构造器

OHAudio提供OH_AudioStreamBuilder接口，遵循构造器设计模式，用于构建音频流。开发者需要根据业务场景，指定对应的[OH_AudioStream_Type](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_type)。

`OH_AudioStream_Type`包含两种类型：

- AUDIOSTREAM_TYPE_RENDERER
- AUDIOSTREAM_TYPE_CAPTURER

使用[OH_AudioStreamBuilder_Create](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_create)创建构造器示例：

<!-- @[Render_Create](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
OH_AudioStreamBuilder* builder;
// ...
    OH_AudioStreamBuilder_Create(&builder, AUDIOSTREAM_TYPE_RENDERER);
```

在音频业务结束之后，开发者应该执行[OH_AudioStreamBuilder_Destroy](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_destroy)接口来销毁构造器。

<!-- @[Render_Destroy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
OH_AudioStreamBuilder_Destroy(builder);
```

开发者可以通过以下几个步骤来实现一个简单的播放功能。

### 实现音频播放

1. 创建构造器。

   <!-- @[Render_Create](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

   ``` C++
   OH_AudioStreamBuilder* builder;
   // ...
       OH_AudioStreamBuilder_Create(&builder, AUDIOSTREAM_TYPE_RENDERER);
   ```

2. 配置音频流参数。

   关于音频采样率可参考[配置合适的音频采样率](using-audiorenderer-for-playback.md#配置合适的音频采样率)。<br>
   创建音频播放构造器后，可以设置音频流所需要的参数，可以参考下面的案例。

   <!-- @[Render_ConfigStream](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
   
   ``` C++
   // 设置音频采样率。
   // 从API版本26.0.0开始：音频渲染扩展支持8000Hz到384000Hz范围内以10Hz为步长的采样率值。具体设备支持的采样率规格会存在差异。
   const int SAMPLING_RATE_48K = 48000;
   OH_AudioStreamBuilder_SetSamplingRate(builder, SAMPLING_RATE_48K);
   // 设置音频声道。
   const int channelCount = 2;
   OH_AudioStreamBuilder_SetChannelCount(builder, channelCount);
   // 设置音频采样格式。
   OH_AudioStreamBuilder_SetSampleFormat(builder, AUDIOSTREAM_SAMPLE_S16LE);
   // 设置音频流的编码类型。
   OH_AudioStreamBuilder_SetEncodingType(builder, AUDIOSTREAM_ENCODING_TYPE_RAW);
   // 设置输出音频流的工作场景。
   OH_AudioStreamBuilder_SetRendererInfo(builder, AUDIOSTREAM_USAGE_MUSIC);
   ```

   注意，播放的音频数据要通过回调接口写入，开发者要实现回调接口，从API version 12开始支持使用[OH_AudioStreamBuilder_SetRendererWriteDataCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setrendererwritedatacallback)设置数据回调函数。数据回调函数的声明请查看[OH_AudioRenderer_OnWriteDataCallback](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiorenderer_onwritedatacallback)。

3. 设置音频回调函数。

   多音频并发处理可参考文档[处理音频焦点事件](audio-playback-concurrency.md)，仅接口语言差异。

   - 从API version 12开始**推荐**使用[OH_AudioRenderer_OnWriteDataCallback](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiorenderer_onwritedatacallback)用于写入音频数据。

     > **注意：**
     > 
     > - 能填满回调所需长度数据的情况下，返回AUDIO_DATA_CALLBACK_RESULT_VALID，系统会取用完整长度的数据缓冲进行播放。请不要在未填满数据的情况下返回AUDIO_DATA_CALLBACK_RESULT_VALID，否则会导致杂音、卡顿等现象。
     > 
     > - 在无法填满回调所需长度数据的情况下，建议开发者返回AUDIO_DATA_CALLBACK_RESULT_INVALID，系统不会处理该段音频数据，然后会再次向应用请求数据，确认数据填满后返回AUDIO_DATA_CALLBACK_RESULT_VALID。
     > 
     > - 回调函数结束后，音频服务会把缓冲中数据放入队列里等待播放，因此请勿在回调外再次更改缓冲中的数据。对于最后一帧，如果数据不够填满缓冲长度，开发者需要使用剩余数据拼接空数据的方式，将缓冲填满，避免缓冲内的历史脏数据对播放效果产生不良的影响。

    - 从API version 12开始可通过[OH_AudioStreamBuilder_SetFrameSizeInCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setframesizeincallback)设置audioDataSize。

   <!-- @[Render_Callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
   
   ``` C++
   // 自定义写入数据函数。
   static OH_AudioData_Callback_Result MyOnWriteData_New(
       OH_AudioRenderer* renderer,
       void* userData,
       void* audioData,
       int32_t audioDataSize)
   {
       // 将待播放的数据，按audioDataSize长度写入audioData。
       // 如果开发者不希望播放某段audioData，返回AUDIO_DATA_CALLBACK_RESULT_INVALID即可。
       size_t readCount = fread(audioData, audioDataSize, 1, g_fp);
       if (readCount == 0) {
           return AUDIO_DATA_CALLBACK_RESULT_INVALID;
       }
       if (feof(g_fp)) {
           fseek(g_fp, 0, SEEK_SET);
       }
       return AUDIO_DATA_CALLBACK_RESULT_VALID;
   }
   
   // 自定义音频中断事件函数。
   void MyOnInterruptEvent_New(
       OH_AudioRenderer* renderer,
       void* userData,
       OH_AudioInterrupt_ForceType type,
       OH_AudioInterrupt_Hint hint)
   {
       // 根据type和hint表示的音频中断信息，更新播放器状态和界面。
   }
   
   // 自定义异常回调函数。
   void MyOnError_New(
       OH_AudioRenderer* renderer,
       void* userData,
       OH_AudioStream_Result error)
   {
       // 根据error表示的音频异常信息，做出相应的处理。
   }
   // ...
       // 配置音频中断事件回调函数。
       OH_AudioRenderer_OnInterruptCallback OnInterruptCb = MyOnInterruptEvent_New;
       OH_AudioStreamBuilder_SetRendererInterruptCallback(builder, OnInterruptCb, nullptr);
       
       // 配置音频异常回调函数。
       OH_AudioRenderer_OnErrorCallback OnErrorCb = MyOnError_New;
       OH_AudioStreamBuilder_SetRendererErrorCallback(builder, OnErrorCb, nullptr);
       
       // 配置写入音频数据回调函数。
       OH_AudioRenderer_OnWriteDataCallback writeDataCb = MyOnWriteData_New;
       OH_AudioStreamBuilder_SetRendererWriteDataCallback(builder, writeDataCb, nullptr);
   ```

4. 构造播放音频流。

   <!-- @[Render_GenerateRenderer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
   
   ``` C++
   OH_AudioRenderer* audioRenderer;
   // ...
       OH_AudioStreamBuilder_GenerateRenderer(builder, &audioRenderer);
   ```

5. 使用音频流。

   音频流中包含以下接口，用来实现对音频流的控制。
    
    | 接口                                                         | 说明         |
    | ------------------------------------------------------------ | ------------ |
    | OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer* renderer) | 开始播放。     |
    | OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer* renderer) | 暂停播放。     |
    | OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer* renderer) | 停止播放。     |
    | OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer* renderer) | 释放缓存数据。 |
    | OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer* renderer) | 释放播放实例。 |

    > **注意：**
    >
    > 音频流控制接口执行会有耗时（例如OH_AudioRenderer_Stop接口需要播完缓存，单次执行普遍超过50ms），应避免在主线程中直接调用，以免造成界面显示卡顿。

6. 释放构造器。

   构造器不再使用时，需要释放相关资源。

   应用需根据实际业务需求合理使用构造器，按需创建并及时释放，避免占用过多音频资源导致异常。

   <!-- @[Render_Destroy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

   ``` C++
   OH_AudioStreamBuilder_Destroy(builder);
   ```

### 设置音频流音量

开发者可使用[OH_AudioRenderer_SetVolume](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_setvolume)接口设置当前音频流音量值。

<!-- @[Render_SetVolume](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->  

``` C++
static float volume = 0.1f;
volume = volume > 0.5f ? 0.1f : 0.8f;

// 设置当前音频流音量值。
OH_AudioRenderer_SetVolume(audioRenderer, volume);
```

### 设置低时延模式

当设备支持低时延通路且采样率设置为48000Hz时，开发者可以使用低时延模式创建播放器，获得更高质量的音频体验。

开发流程与普通播放（[实现音频播放](#实现音频播放)）场景一致，仅需要在步骤1创建音频流构造器时，调用[OH_AudioStreamBuilder_SetLatencyMode()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setlatencymode)设置低时延模式。

> **注意：**
>
> - 当音频播放场景[OH_AudioStream_Usage](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_usage)为`AUDIOSTREAM_USAGE_VOICE_COMMUNICATION`和`AUDIOSTREAM_USAGE_VIDEO_COMMUNICATION`时，不支持主动设置低时延模式，系统会根据设备的能力，决策输出的音频通路。
> - 低时延通路对于数据处理性能要求较高，应用数据生成缓慢时容易导致卡顿。普通音乐、视频播放场景下不建议设置该模式，仅推荐游戏、K歌等对时延敏感的应用设置低时延模式。

<!-- @[Render_SetLatencyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->  

``` C++
OH_AudioStream_LatencyMode latencyMode = g_mode == 0 ? AUDIOSTREAM_LATENCY_MODE_NORMAL :
    AUDIOSTREAM_LATENCY_MODE_FAST;
OH_AudioStreamBuilder_SetLatencyMode(builder, latencyMode);
```

### 设置音频声道布局

播放音频文件时，可以通过设置音频的声道布局信息，指定渲染或播放时的扬声器摆位，使得渲染和播放效果更佳，获得更高质量的音频体验。

开发流程与普通播放（[实现音频播放](#实现音频播放)）场景一致，仅需要在步骤1创建音频流构造器时，调用[OH_AudioStreamBuilder_SetChannelLayout()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setchannellayout)设置声道布局信息。

当声道布局与声道数不匹配时，创建音频流会失败。建议在设置声道布局时，确认下发的声道布局信息是否正确。

如果不知道准确的声道布局信息，或者开发者需要使用默认声道布局，可以不调用设置声道布局接口，或者设置为CH_LAYOUT_UNKNOWN，以使用基于声道数的默认声道布局。

对于HOA（高阶立体环绕声）格式的音频，想要获得正确的渲染和播放效果，必须指定声道布局信息。

<!-- @[Render_SetChannelLayout](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
OH_AudioStreamBuilder_SetChannelLayout(builder, CH_LAYOUT_STEREO);
```

### 播放Audio Vivid格式音源

播放Audio Vivid（菁彩三维声）格式音频文件时，需要使用与普通播放不同的数据写入回调函数，该回调可以同时写入PCM（脉冲编码调制）数据与元数据。

开发流程与普通播放（[实现音频播放](#实现音频播放)）场景一致，仅需要在步骤1创建音频流构造器时，调用[OH_AudioStreamBuilder_SetWriteDataWithMetadataCallback()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setwritedatawithmetadatacallback)设置PCM数据与元数据同时写入的回调函数，同时调用[OH_AudioStreamBuilder_SetEncodingType()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setencodingtype)设置编码类型为AUDIOSTREAM_ENCODING_TYPE_AUDIOVIVID。

在播放Audio Vivid时，帧长是固定的，不可通过[OH_AudioStreamBuilder_SetFrameSizeInCallback()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setframesizeincallback)设置回调帧长。同时，在设置播放声道数和声道布局时，需要将写入音源的声床数和对象数相加后进行设置。

<!-- @[Render_SetWriteDataWithMetadataCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
// 自定义同时写入PCM数据和元数据函数。
int32_t MyOnWriteDataWithMetadata_New(
    OH_AudioRenderer* renderer,
    void* userData,
    void* audioData,
    int32_t audioDataSize,
    void* metadata,
    int32_t metadataSize)
{
    // 将待播放的PCM数据和元数据，分别按audioDataSize和metadataSize写入buffer。
    return 0;
}
// ...
    // 设置编码类型。
    OH_AudioStreamBuilder_SetEncodingType(builder, AUDIOSTREAM_ENCODING_TYPE_AUDIOVIVID);
    // 配置回调函数。
    OH_AudioRenderer_WriteDataWithMetadataCallback metadataCallback = MyOnWriteDataWithMetadata_New;
    // 设置同时写入PCM数据和元数据的回调。
    OH_AudioStreamBuilder_SetWriteDataWithMetadataCallback(builder, metadataCallback, nullptr);
```

### 等待音频数据场景的处理建议

在音频播放过程中，应用可能因网络下载等待等原因暂时无法提供音频数据。从API版本26.1.0开始，应用可以调用[OH_AudioRenderer_Standby](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_standby)接口让音频流进入standby状态，暂停数据回调，避免空转。已写入系统的缓存数据会继续播放完毕。退出standby后，数据回调恢复。仅AUDIOSTREAM_USAGE_MUSIC、AUDIOSTREAM_USAGE_MOVIE、AUDIOSTREAM_USAGE_GAME、AUDIOSTREAM_USAGE_AUDIOBOOK类型的播放流支持standby。

<!-- @[Render_Standby](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) --> 

``` C++
// 进入standby状态。仅在STATE_RUNNING状态下可调用。
OH_AudioStream_Result result = OH_AudioRenderer_Standby(audioRenderer, true);
if (result == AUDIOSTREAM_SUCCESS) {
    // 数据回调已暂停，已写入的缓存继续播放。
}

// 退出standby状态。仅在standby状态下可调用。
result = OH_AudioRenderer_Standby(audioRenderer, false);
if (result == AUDIOSTREAM_SUCCESS) {
    // 数据回调恢复。
}
```

### 适配屏幕投射

> **注意：**
>
> 投射VoIP（Voice over IP，网络语音通话）类音频可能涉及通话内容等个人信息，开发者需要结合业务场景做好用户授权与隐私保护。

屏幕投射（无线投屏）场景可以将手机上的声音和画面远程投到PC等设备上，直播业务可以基于系统无线投屏能力获取手机侧音频数据。音频数据按照“应用→音频系统→隐私类型管控→远程投到对端”的链路传递。

媒体类音频默认不受隐私类型管控，通话、语音会议、游戏类语音等隐私场景的音频默认不会被捕获并投送到直播中；如果业务将隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`，这些音频将会被投送到直播中。

音频流[OH_AudioStream_Usage](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_usage)的用途与隐私类型[OH_AudioStream_PrivacyType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_privacytype)会影响两类行为：其他应用直接录制本应用播放的音频流（内录），以及音频随屏幕投射输出到远端设备。内录和投射在音频系统侧均按隐私类型进行管控。下文以使用OHAudio播放音频为例说明。

从API版本12开始，可以调用[OH_AudioStreamBuilder_SetRendererPrivacy()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setrendererprivacy)设置隐私类型。需要在调用[OH_AudioStreamBuilder_GenerateRenderer()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generaterenderer)创建输出音频流实例前完成设置，并检查返回值是否为`AUDIOSTREAM_SUCCESS`。媒体场景无需关注隐私类型，使用默认值`AUDIO_STREAM_PRIVACY_TYPE_PUBLIC`即可。需要投射VoIP类音频的场景，将隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`；需要同时禁止音频被录制和投射的场景，设置为`AUDIO_STREAM_PRIVACY_TYPE_PRIVATE`。

在默认隐私类型`AUDIO_STREAM_PRIVACY_TYPE_PUBLIC`下：

- 媒体类音频流（例如`AUDIOSTREAM_USAGE_MUSIC`、`AUDIOSTREAM_USAGE_MOVIE`、`AUDIOSTREAM_USAGE_GAME`、`AUDIOSTREAM_USAGE_AUDIOBOOK`）可以被其他应用录制，也可以被屏幕投射。
- 出于隐私安全考虑，非系统应用不支持录制其他应用的VoIP类音频流（例如`AUDIOSTREAM_USAGE_VOICE_COMMUNICATION`、`AUDIOSTREAM_USAGE_VIDEO_COMMUNICATION`），这些音频流也不会被屏幕投射。

`AUDIO_STREAM_PRIVACY_TYPE_SHARED`主要用于VoIP类音频投射。从API版本21开始，如需投射VoIP类音频，开发者需要将隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`。设置后，VoIP类音频可以被投射，但音频流不可以被其他应用录制。

各隐私类型的录制与投射行为如下。

| 隐私类型 | 是否可被其他应用录制 | 是否允许屏幕投射 | 说明 |
| --- | --- | --- | --- |
| AUDIO_STREAM_PRIVACY_TYPE_PUBLIC | 是 | 是 | 默认隐私类型。媒体类音频可以被其他应用录制，也可以被屏幕投射；出于隐私安全考虑，非系统应用不支持录制其他应用的VoIP类音频（如`AUDIOSTREAM_USAGE_VOICE_COMMUNICATION`、`AUDIOSTREAM_USAGE_VIDEO_COMMUNICATION`），这些音频流不会被投射。 |
| AUDIO_STREAM_PRIVACY_TYPE_PRIVATE | 否 | 否 | 音频流不可以被其他应用录制或屏幕投射。 |
| AUDIO_STREAM_PRIVACY_TYPE_SHARED | 否 | 是 | 媒体类音频和VoIP类音频均可被投射，但音频流不可以被其他应用录制。适用于游戏直播中的语音通话、语音通话投射、会议投射等场景。<br>从API版本21开始支持。 |

典型场景与推荐配置如下。

- 游戏直播：游戏自身的媒体类音频默认可被投射。若游戏内的语音通话音频需要一并投射，应将通话音频流的隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`。
- 语音通话投射：将通话音频流的隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`，通话音频即可通过屏幕投射输出到远端设备。
- 会议投射：将会议音频流的隐私类型设置为`AUDIO_STREAM_PRIVACY_TYPE_SHARED`，会议音频即可通过屏幕投射输出到远端设备。

### 相关实例

针对OHAudio开发音频播放的相关实例请参考：[OHAudio录制和播放](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio)。

## 注意事项

从API version 12开始**不再推荐**使用[OH_AudioRenderer_Callbacks](../../reference/apis-audio-kit/capi-ohaudio-oh-audiorenderer-callbacks-struct.md)的方式设置音频回调函数。若必须使用，需注意通过下面两种方式中的任意一种进行配置，避免不可预期的行为。

- 方式1：请确保[OH_AudioRenderer_Callbacks](../../reference/apis-audio-kit/capi-ohaudio-oh-audiorenderer-callbacks-struct.md)的每一个回调都被**自定义的回调方法**或**空指针**初始化。

  <!-- @[Render_CustomCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
  
  ``` C++
  OH_AudioRenderer_Callbacks callbacks;
  // ...
  // 自定义写入数据函数。
  int32_t MyOnWriteData_Legacy(
      OH_AudioRenderer* renderer,
      void* userData,
      void* buffer,
      int32_t length)
  {
      // 将待播放的数据，按length长度写入buffer。
      return 0;
  }
  
  // 自定义音频中断事件函数。
  int32_t MyOnInterruptEvent_Legacy(
      OH_AudioRenderer* renderer,
      void* userData,
      OH_AudioInterrupt_ForceType type,
      OH_AudioInterrupt_Hint hint)
  {
      // 根据type和hint表示的音频中断信息，更新播放器状态和界面。
      return 0;
  }
  // ...
      // 配置回调函数，如果需要监听，则赋值。
      callbacks.OH_AudioRenderer_OnWriteData = MyOnWriteData_Legacy;
      callbacks.OH_AudioRenderer_OnInterruptEvent = MyOnInterruptEvent_Legacy;
  
      // （必选）无触发回调场景，使用空指针初始化。从API version 11开始，开发者如果需要监听设备变化，
      // 可直接使用OH_AudioRenderer_OutputDeviceChangeCallback替代。
      callbacks.OH_AudioRenderer_OnStreamEvent = nullptr;
      // （必选）如果不需要监听，使用空指针初始化。
      callbacks.OH_AudioRenderer_OnError = nullptr;
  ```

- 方式2：使用前，初始化并清零结构体。

  <!-- @[Render_callBackInit](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
  
  ``` C++
  OH_AudioRenderer_Callbacks callbacks;
  // ...
  // 自定义写入数据函数。
  int32_t MyOnWriteData_Legacy(
      OH_AudioRenderer* renderer,
      void* userData,
      void* buffer,
      int32_t length)
  {
      // 将待播放的数据，按length长度写入buffer。
      return 0;
  }
  
  // 自定义音频中断事件函数。
  int32_t MyOnInterruptEvent_Legacy(
      OH_AudioRenderer* renderer,
      void* userData,
      OH_AudioInterrupt_ForceType type,
      OH_AudioInterrupt_Hint hint)
  {
      // 根据type和hint表示的音频中断信息，更新播放器状态和界面。
      return 0;
  }
  // ...
      // 使用前，初始化并清零结构体。
      OH_AudioRenderer_Callbacks callbacks = {0};
  
      // 配置需要的回调函数。
      callbacks.OH_AudioRenderer_OnWriteData = MyOnWriteData_Legacy;
      callbacks.OH_AudioRenderer_OnInterruptEvent = MyOnInterruptEvent_Legacy;
  ```

<!--RP1-->
<!--RP1End-->