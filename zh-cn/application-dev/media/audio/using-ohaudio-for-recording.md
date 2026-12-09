---
kits: ["Audio Kit / 音频服务"]
description: "使用OHAudio的C API配置PCM采集与回调，控制录制流并设置低时延、耳返音效和静音策略。"
keywords: [OHAudio, 录音数据回调, 低时延录音, 耳返音效采集, 静音打断模式, 录音流静音提示, 回声消除]
doctype: guide
status: active
---

# 推荐使用OHAudio开发音频录制功能(C/C++)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

OHAudio是系统在API version 10中引入的一套C API，此API在设计上实现归一，同时支持普通音频通路和低时延通路。仅支持PCM格式，适用于依赖Native层实现音频输入功能的场景。

当音频流处于工作状态（非released状态）时，会占用系统的音频流资源。由于系统对音频流数量有限制，所以当客户端暂时不使用音频流时，调用OH_AudioCapturer_Release()回收音频资源，做好资源利用，避免后续创建音频流失败。

OHAudio音频录制状态变化示意图：

![OHAudioCapturer status change](figures/ohaudiocapturer-status-change.png)


## 使用入门

开发者要使用OHAudio提供的录制能力，需要添加对应的头文件。

以下各步骤示例为片段代码，可通过示例代码右下方链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC)。

### 在 CMake 脚本中链接动态库

``` cmake
target_link_libraries(sample PUBLIC libohaudio.so)
```
### 添加头文件
开发者通过引入<[native_audiostreambuilder.h](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md)>和<[native_audiocapturer.h](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md)>头文件，使用音频录制相关API。

<!-- @[header_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
#include <ohaudio/native_audiocapturer.h>
#include <ohaudio/native_audio_stream_manager.h>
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

<!-- @[create_StreamType](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
OH_AudioStreamBuilder* builder;
OH_AudioStreamBuilder_Create(&builder, streamType);
```

在音频业务结束之后，开发者应该执行[OH_AudioStreamBuilder_Destroy](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_destroy)接口来销毁构造器。

<!-- @[Destroy_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
OH_AudioStreamBuilder_Destroy(builder);
```

开发者可以通过以下几个步骤来实现一个简单的录制功能。

### 实现音频录制

1. 创建构造器。

   <!-- @[Create_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

   ``` C++
   OH_AudioStreamBuilder* builder;
   OH_AudioStreamBuilder_Create(&builder, AUDIOSTREAM_TYPE_CAPTURER);
   ```

2. 配置音频流参数。

   创建音频录制构造器后，可以设置音频流所需要的参数，可以参考下面的案例。

   <!-- @[Configure_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

   ``` C++
   // 设置音频采样率。
   const int SAMPLING_RATE_48K = 48000;
   OH_AudioStreamBuilder_SetSamplingRate(builder, SAMPLING_RATE_48K);
   // 设置音频声道。
   const int channelCount = 2;
   OH_AudioStreamBuilder_SetChannelCount(builder, channelCount);
   // 设置音频采样格式。
   OH_AudioStreamBuilder_SetSampleFormat(builder, AUDIOSTREAM_SAMPLE_S16LE);
   // 设置音频流的编码类型。
   OH_AudioStreamBuilder_SetEncodingType(builder, AUDIOSTREAM_ENCODING_TYPE_RAW);
   // 设置输入音频流的工作场景。
   OH_AudioStreamBuilder_SetCapturerInfo(builder, AUDIOSTREAM_SOURCE_TYPE_MIC);
   ```

   注意，音频录制的音频数据需要通过回调接口读入，开发者要实现回调接口，从API version 12开始支持使用[OH_AudioStreamBuilder_SetCapturerReadDataCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerreaddatacallback)设置回调函数。回调函数的声明请查看[OH_AudioCapturer_OnReadDataCallback](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_onreaddatacallback)。

3. 设置音频回调函数。

   多音频并发处理可参考文档[处理音频焦点事件](audio-playback-concurrency.md)，仅接口语言差异。

   <!-- @[Set_AudioCallbackFunction](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->
   
   ``` C++
   void MyOnReadData_NewAPI(
       OH_AudioCapturer* capturer,
       void* userData,
       void* audioData,
       int32_t audioDataSize)
   {
       // 从buffer中取出length长度的录音数据。
   }
   
   void MyOnInterruptEvent_NewAPI(
       OH_AudioCapturer* capturer,
       void* userData,
       OH_AudioInterrupt_ForceType type,
       OH_AudioInterrupt_Hint hint)
   {
       // 根据type和hint表示的音频中断信息，更新录制器状态和界面。
   }
   
   void MyOnError_NewAPI(
       OH_AudioCapturer* capturer,
       void* userData,
       OH_AudioStream_Result error)
   {
       // 根据error表示的音频异常信息，做出相应的处理。
   }
   // ...
       // 配置音频中断事件回调函数。
       OH_AudioCapturer_OnInterruptCallback OnInterruptCb = MyOnInterruptEvent_NewAPI;
       OH_AudioStreamBuilder_SetCapturerInterruptCallback(builder, OnInterruptCb, nullptr);
   
       // 配置音频异常回调函数。
       OH_AudioCapturer_OnErrorCallback OnErrorCb = MyOnError_NewAPI;
       OH_AudioStreamBuilder_SetCapturerErrorCallback(builder, OnErrorCb, nullptr);
   
       // 配置音频输入流的回调。
       OH_AudioCapturer_OnReadDataCallback OnReadDataCb = MyOnReadData_NewAPI;
       OH_AudioStreamBuilder_SetCapturerReadDataCallback(builder, OnReadDataCb, nullptr);
   ```

4. 构造录制音频流。

   <!-- @[GenerateCapturer_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

   ``` C++
   OH_AudioCapturer* audioCapturer;
   OH_AudioStreamBuilder_GenerateCapturer(builder, &audioCapturer);
   ```

5. 使用音频流。

   录制音频流中包含以下接口，用来实现对音频流的控制。

    | 接口                                                         | 说明         |
    | ------------------------------------------------------------ | ------------ |
    | OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer* capturer) | 开始录制。    |
    | OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer* capturer) | 暂停录制。     |
    | OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer* capturer) | 停止录制。     |
    | OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer* capturer) | 释放缓存数据。 |
    | OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer* capturer) | 释放录制实例。 |

    > **注意：**
    >
    > 音频流控制接口执行会有耗时（例如OH_AudioCapturer_Stop接口单次执行普遍超过50ms），应避免在主线程中直接调用，以免造成界面显示卡顿。

6. 释放构造器。

   构造器不再使用时，需要释放相关资源。

   <!-- @[Destroy_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

   ``` C++
   OH_AudioStreamBuilder_Destroy(builder);
   ```

### 设置低时延模式

当设备支持低时延通路时，开发者可以使用低时延模式创建音频录制构造器，获得更低时延的音频体验。

开发流程与普通录制（[实现音频录制](#实现音频录制)）场景一致，仅需要在步骤1创建音频录制构造器时，调用[OH_AudioStreamBuilder_SetLatencyMode()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setlatencymode)设置低时延模式。

> **注意：**
>
> - 当音频录制场景[OH_AudioStream_SourceType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_sourcetype)为`AUDIOSTREAM_SOURCE_TYPE_VOICE_COMMUNICATION`时，不支持主动设置低时延模式，系统会根据设备的能力，决策输入的音频通路。
> - 部分场景（如通话来电）下系统能力受限会回落至普通音频通路模式，缓冲区大小也会发生变化，此时应同普通音频通路模式一样根据缓冲区大小将缓冲区中数据一次性全部取走，否则录制的数据会出现不连续，导致杂音。

<!-- @[latencyMode_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
OH_AudioStream_LatencyMode latencyMode = AUDIOSTREAM_LATENCY_MODE_FAST;
OH_AudioStreamBuilder_SetLatencyMode(builder, latencyMode);
```

### 采集回环音效数据

从API版本26.0.0开始，当应用已在同一进程中通过[硬件返听模式](../../media/audio/audio-ear-monitor-loopback.md#开发步骤及注意事项)开启耳返并配置混响等耳返音效时，可以在创建录制流时调用[OH_AudioStreamBuilder_SetCapturerLoopbackEffectEnabled](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerloopbackeffectenabled)接口，设置录制流采集受耳返音效影响后的音频数据。该能力适用于需要录制耳返音效处理结果的K歌、直播等场景。

需要在调用[OH_AudioStreamBuilder_GenerateCapturer](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer)生成录制流前设置该接口，且目标录制流需配置为[AUDIOSTREAM_LATENCY_MODE_FAST](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_latencymode)低时延模式。

<!-- @[SetCapturerLoopbackEffectEnabled](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
OH_AudioStream_Result result = OH_AudioStreamBuilder_SetCapturerLoopbackEffectEnabled(builder, true);
```

### 设置静音打断模式
静音打断模式提供将打断策略从停止录音切换为静音录制的功能，可以实现录音全程不被系统基于焦点并发规则打断的效果，并且录音过程中也不影响其他应用启动录音。开发者在创建音频录制构造器时，调用[OH_AudioStreamBuilder_SetCapturerWillMuteWhenInterrupted](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerwillmutewheninterrupted)接口设置是否开启静音打断模式。默认不开启，此时由音频焦点策略管理并发音频流的执行顺序。开启后，被其他应用打断导致停止或暂停录制时会进入静音录制状态，在此状态下录制的音频没有声音。

### 设置录音流静音提示

从API version 24开始，当应用已在业务侧将某条录音流静音时，可以调用[OH_AudioCapturer_SetMuteHint](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_setmutehint)接口将该状态上报给系统音频模块，系统音频模块会基于上报的状态调整策略以降低功耗。注意，此功能当前仅在部分PC/2in1设备上生效。该接口不会实际触发静音，也不会对录音数据做静音处理。它只是告知系统音频模块，应用已将当前录音流进行过静音。应用仍需自行处理录音数据，例如不发送采集数据或发送静音数据。

该接口仅允许在录音流处于运行态时调用，否则会返回`AUDIOSTREAM_ERROR_ILLEGAL_STATE`。如果同一录音流同时设置了流级静音提示和会话级静音提示[OH_AudioSessionManager_SetCaptureMuteHint](../../reference/apis-audio-kit/capi-native-audio-session-manager-h.md#oh_audiosessionmanager_setcapturemutehint)，流级静音提示优先级更高，以流级设置值为准。当前未提供系统查询接口，如需在界面展示静音提示状态，应用需要自行维护最近一次设置成功的状态。

<!-- @[cset_mute_hint](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) --> 

``` C++
bool mute = true;
OH_AudioStream_Result setResult = OH_AudioCapturer_SetMuteHint(audioCapturer, mute);
if (setResult != AUDIOSTREAM_SUCCESS) {
    // 根据返回值处理异常，如AUDIOSTREAM_ERROR_ILLEGAL_STATE。
}

mute = false;
OH_AudioStream_Result unsetResult = OH_AudioCapturer_SetMuteHint(audioCapturer, mute);
```

### 回声消除功能

回声消除功能可在支持的设备上有效消除录音过程中的回声干扰，提升音频采集质量。开发者可通过指定特定的音频输入源类型[OH_AudioStream_SourceType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_sourcetype)（AUDIOSTREAM_SOURCE_TYPE_VOICE_COMMUNICATION、AUDIOSTREAM_SOURCE_TYPE_LIVE）来启用该功能，系统将会自动对采集的音频信号进行回声消除处理。

在启用前，建议先调用[OH_AudioStreamManager_IsAcousticEchoCancelerSupported](../../reference/apis-audio-kit/capi-native-audio-stream-manager-h.md#oh_audiostreammanager_isacousticechocancelersupported)接口（从API version 20开始支持）查询当前设备对音频输入源类型[OH_AudioStream_SourceType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_sourcetype)是否支持回声消除功能，以确保功能的可用性。若支持，则可在创建音频录制构造器时通过[OH_AudioStreamBuilder_SetCapturerInfo](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerinfo) 设置相应的音频输入源类型，从而激活回声消除处理流程。

### 降噪模式设置与感知

从API版本26.0.0开始，OHAudio支持降噪模式设置；从API版本26.1.0开始，支持降噪模式变更回调。录音降噪能力由系统内音频服务下发到HAL执行，应用无需额外设计降噪算法。

**降噪模式介绍**

降噪模式共有三种：

| 降噪模式 | 值 | 说明 |
| -------- | -- | ---- |
| AUDIO_NOISE_REDUCTION_MODE_FIDELITY | 0 | 保真模式，不做降噪，默认值。 |
| AUDIO_NOISE_REDUCTION_MODE_PURE_VOCALS | 1 | 纯人声模式，强降噪。 |
| AUDIO_NOISE_REDUCTION_MODE_STANDARD | 2 | 标准模式，弱降噪。 |

不同音源类型支持的降噪能力不同：

| 音源类型 | 降噪能力 |
| -------- | -------- |
| AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE | 应用可主动设置降噪模式，查询完整能力集。 |
| AUDIOSTREAM_SOURCE_TYPE_LIVE、AUDIOSTREAM_SOURCE_TYPE_VOICE_COMMUNICATION | 由系统录音面板控制，应用通过回调感知。 |
| AUDIOSTREAM_SOURCE_TYPE_MIC、AUDIOSTREAM_SOURCE_TYPE_CAMCORDER | 当前不支持降噪，查询到的能力集仅包含FIDELITY。 |

**降噪模式感知**

降噪模式感知有两种方式：主动查询获取当前状态，回调监听实时感知变更。

**主动查询**

1. 调用[OH_AudioCapturer_GetSupportedNoiseReductionModes()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_getsupportednoisereductionmodes)查询当前支持的降噪模式。返回结果与当前输入设备有关，不同设备具备的降噪能力不同。

    > **说明：**
    >
    > 收到reason为DEVICE_CHANGE的降噪模式变更回调后，应重新查询能力集，避免继续使用已失效的能力集。

    <!-- @[OH_AudioCapturer_GetSupportedNoiseReductionModes](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->
    
    ``` C++
    OH_AudioNoiseReductionMode modes[MODE_ARRAY_SIZE] = {0};
    uint32_t outSize = 0;
    (void)OH_AudioCapturer_GetSupportedNoiseReductionModes(audioCapturer, modes, MODE_ARRAY_SIZE, &outSize);
    ```

2. 调用[OH_AudioCapturer_GetNoiseReductionMode()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_getnoisereductionmode)获取当前实际生效的降噪效果。该返回值反映当前实际生效的降噪效果，会因输入设备变更或流并发等情况发生改变，不应缓存长期使用。

    <!-- @[OH_AudioCapturer_GetNoiseReductionMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->
    
    ``` C++
    OH_AudioNoiseReductionMode actual = AUDIO_NOISE_REDUCTION_MODE_FIDELITY;
    (void)OH_AudioCapturer_GetNoiseReductionMode(audioCapturer, &actual);
    ```

**回调监听**

录音过程中实际生效的降噪效果可能被系统改变，开发者可通过注册回调感知变化并调整业务处理。使用场景包括：

- 用户在系统录音面板上切换降噪效果时，应用需要同步更新界面显示或提示文案。
- 音频输入设备变更（如插入或拔出耳机）后，设备具备的降噪能力可能不同，实际生效的降噪模式可能随之改变。
- 多个录音流并发时，系统会仲裁降噪效果，当前录音流的降噪模式可能被改变或回退为AUDIO_NOISE_REDUCTION_MODE_FIDELITY。
- 应用调用[OH_AudioCapturer_SetNoiseReductionMode()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_setnoisereductionmode)设置降噪模式后（仅支持AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE音源类型），可通过回调确认设置是否已实际生效。

1. 实现降噪模式变更回调函数。回调参数[OH_Audio_NoiseReductionModeChangeInfo](../../reference/apis-audio-kit/capi-ohaudio-oh-audio-noisereductionmodechangeinfo.md)包含变更原因reason与变更后的降噪模式noiseReductionMode。

    > **注意：**
    >
    > 调用方必须先将structSize初始化为sizeof(OH_Audio_NoiseReductionModeChangeInfo)，框架据此判断结构体版本。

    <!-- @[OnNoiseReductionModeChange](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->
    
    ``` C++
    static void OnNoiseReductionModeChange(OH_AudioCapturer *capturer, void *userData,
        OH_Audio_NoiseReductionModeChangeInfo *changeInfo)
    {
        if (changeInfo == nullptr) {
            return;
        }
        printf("noise reduction changed: mode=%d, reason=%d\n",
            changeInfo->noiseReductionMode, changeInfo->reason);
        if (changeInfo->reason == OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_DEVICE_CHANGE) {
            // 输入设备变更后能力集可能变化，重新查询。
            OH_AudioNoiseReductionMode modes[MODE_ARRAY_SIZE] = {0};
            uint32_t outSize = 0;
            (void)OH_AudioCapturer_GetSupportedNoiseReductionModes(capturer, modes, MODE_ARRAY_SIZE, &outSize);
        }
    }
    ```

2. 调用[OH_AudioCapturer_RegisterNoiseReductionModeChangeCallback()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_registernoisereductionmodechangecallback)注册回调。建议在生成AudioCapturer实例后立即注册，避免遗漏录音开始前的模式变更。

    <!-- @[OH_AudioCapturer_RegisterNoiseReductionModeChangeCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->
    
    ``` C++
    (void)OH_AudioCapturer_RegisterNoiseReductionModeChangeCallback(
        audioCapturer, OnNoiseReductionModeChange, nullptr);
    ```

3. 在回调中根据reason区分变更来源，并做对应业务处理。各变更原因取值如下。

    | 变更原因 | 值 | 说明 |
    | -------- | -- | ---- |
    | OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_USER_SETTING_BY_SYSTEM_RECORD_CONTROLLER | 0 | 用户通过系统录音控制面板手动切换降噪模式，导致降噪模式变化。 |
    | OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_APP_SETTING | 1 | 应用调用[OH_AudioCapturer_SetNoiseReductionMode()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_setnoisereductionmode)接口设置降噪模式，导致降噪模式变化。 |
    | OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_DEVICE_CHANGE | 2 | 音频输入设备变更导致降噪模式变化。 |
    | OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_STREAM_CONCURRENCY | 3 | 并发录音流冲突导致降噪模式变化。 |

4. 录音结束、释放实例前，调用[OH_AudioCapturer_UnregisterNoiseReductionModeChangeCallback()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_unregisternoisereductionmodechangecallback)注销回调。

    <!-- @[OH_AudioCapturer_UnregisterNoiseReductionModeChangeCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->
    
    ``` C++
    (void)OH_AudioCapturer_UnregisterNoiseReductionModeChangeCallback(
        audioCapturer, OnNoiseReductionModeChange);
    ```

**降噪模式设置**

仅AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE音源类型支持应用主动设置降噪模式。只能在AUDIOSTREAM_STATE_PREPARED或AUDIOSTREAM_STATE_STOPPED状态设置，设置的降噪模式必须在getSupportedNoiseReductionModes()的返回列表中。

<!-- @[OH_AudioCapturer_SetNoiseReductionMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->

``` C++
OH_AudioNoiseReductionMode target = AUDIO_NOISE_REDUCTION_MODE_PURE_VOCALS;
(void)OH_AudioCapturer_SetNoiseReductionMode(audioCapturer, target);
```

**完整示例**

下面展示了使用OHAudio进行降噪模式设置与感知的完整示例代码：

<!-- @[all_noiseReductionRecordingC](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioNoiseReduction/entry/src/main/cpp/NoiseReductionSimpleExample.cpp) -->

``` C++

OH_AudioCapturer *capturer = nullptr;

// 创建构造器并配置采集参数。
OH_AudioStreamBuilder *builder = nullptr;
OH_AudioStreamBuilder_Create(&builder, AUDIOSTREAM_TYPE_CAPTURER);
OH_AudioStreamBuilder_SetSamplingRate(builder, 48000);
OH_AudioStreamBuilder_SetChannelCount(builder, 2);
OH_AudioStreamBuilder_SetSampleFormat(builder, AUDIOSTREAM_SAMPLE_S16LE);
OH_AudioStreamBuilder_SetEncodingType(builder, AUDIOSTREAM_ENCODING_TYPE_RAW);
OH_AudioStreamBuilder_SetCapturerInfo(builder, AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE);
OH_AudioStreamBuilder_GenerateCapturer(builder, &capturer);

// 降噪模式变更回调。
static void OnNoiseReductionModeChange(OH_AudioCapturer *capturer, void *userData,
    OH_Audio_NoiseReductionModeChangeInfo *changeInfo)
{
    if (changeInfo == nullptr) {
        return;
    }
    printf("noise reduction changed: mode=%d, reason=%d\n",
        changeInfo->noiseReductionMode, changeInfo->reason);
    if (changeInfo->reason == OH_AUDIO_NOISE_REDUCTION_MODE_CHANGE_REASON_DEVICE_CHANGE) {
        // 输入设备变更后能力集可能变化，重新查询。
        OH_AudioNoiseReductionMode modes[MODE_ARRAY_SIZE] = {0};
        uint32_t outSize = 0;
        (void)OH_AudioCapturer_GetSupportedNoiseReductionModes(capturer, modes, MODE_ARRAY_SIZE, &outSize);
    }
}

// 查询支持的降噪模式。
OH_AudioNoiseReductionMode modes[MODE_ARRAY_SIZE] = {0};
uint32_t outSize = 0;
(void)OH_AudioCapturer_GetSupportedNoiseReductionModes(capturer, modes, MODE_ARRAY_SIZE, &outSize);

// 查询当前实际生效的降噪模式。
OH_AudioNoiseReductionMode actual = AUDIO_NOISE_REDUCTION_MODE_FIDELITY;
(void)OH_AudioCapturer_GetNoiseReductionMode(capturer, &actual);

// 注册降噪模式变更回调。
(void)OH_AudioCapturer_RegisterNoiseReductionModeChangeCallback(
    capturer, OnNoiseReductionModeChange, nullptr);

// 设置降噪模式（仅在PREPARED或STOPPED状态可设置）。
(void)OH_AudioCapturer_SetNoiseReductionMode(capturer, AUDIO_NOISE_REDUCTION_MODE_PURE_VOCALS);

// 启动采集。
(void)OH_AudioCapturer_Start(capturer);
// ... 录音 ...
(void)OH_AudioCapturer_Stop(capturer);

// 注销回调并释放资源。
(void)OH_AudioCapturer_UnregisterNoiseReductionModeChangeCallback(
    capturer, OnNoiseReductionModeChange);
(void)OH_AudioCapturer_Release(capturer);
(void)OH_AudioStreamBuilder_Destroy(builder);
```

### 相关实例
针对OHAudio开发音频录制相关实例请参考：[OHAudio录制和播放](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio)。

## 注意事项

从API version 12开始**不再推荐**使用[OH_AudioCapturer_Callbacks](../../reference/apis-audio-kit/capi-ohaudio-oh-audiocapturer-callbacks-struct.md)的方式设置音频回调函数。若必须使用，请通过下面任意一种方式完成初始化，再配置回调函数。

> **注意：**
>
> 必须完成`OH_AudioCapturer_Callbacks`结构体的初始化。未初始化的回调字段可能包含随机地址，系统触发回调时可能将其误当作回调函数执行，产生野指针并导致进程崩溃。

- 方式1：请确保[OH_AudioCapturer_Callbacks](../../reference/apis-audio-kit/capi-ohaudio-oh-audiocapturer-callbacks-struct.md)的每一个回调都被**自定义的回调方法**或**空指针**显式初始化。未使用的回调必须设置为空指针，不能保留未初始化的值。

  <!-- @[callback_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->
  
  ``` C++
  int32_t MyOnReadData_Legacy(
      OH_AudioCapturer* capturer,
      void* userData,
      void* buffer,
      int32_t length)
  {
      // 从buffer中取出length长度的录音数据。
      return 0;
  }
  int32_t MyOnInterruptEvent_Legacy(
      OH_AudioCapturer* capturer,
      void* userData,
      OH_AudioInterrupt_ForceType type,
      OH_AudioInterrupt_Hint hint)
  {
      // 根据type和hint表示的音频中断信息，更新录制器状态和界面。
      return 0;
  }
  // ...
      // 配置回调函数，如果需要监听，则赋值。
      callbacks.OH_AudioCapturer_OnReadData = MyOnReadData_Legacy;
      callbacks.OH_AudioCapturer_OnInterruptEvent = MyOnInterruptEvent_Legacy;
      
      // （必选）如果不需要监听，使用空指针初始化。
      callbacks.OH_AudioCapturer_OnStreamEvent = nullptr;
      callbacks.OH_AudioCapturer_OnError = nullptr;
  ```

- 方式2：使用前，必须初始化并清零结构体，确保所有未配置的回调字段为空指针。

  <!-- @[callbackNullptr_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->
  
  ``` C++
  int32_t MyOnReadData_Legacy(
      OH_AudioCapturer* capturer,
      void* userData,
      void* buffer,
      int32_t length)
  {
      // 从buffer中取出length长度的录音数据。
      return 0;
  }
  int32_t MyOnInterruptEvent_Legacy(
      OH_AudioCapturer* capturer,
      void* userData,
      OH_AudioInterrupt_ForceType type,
      OH_AudioInterrupt_Hint hint)
  {
      // 根据type和hint表示的音频中断信息，更新录制器状态和界面。
      return 0;
  }
  // ...
      // 使用前，初始化并清零结构体。
      OH_AudioCapturer_Callbacks callbacks = {0};
      // 配置需要的回调函数。
      callbacks.OH_AudioCapturer_OnReadData = MyOnReadData_Legacy;
      callbacks.OH_AudioCapturer_OnInterruptEvent = MyOnInterruptEvent_Legacy;
  ```
<!--RP1-->
<!--RP1End-->

## 相关资源

- [低时延音频录制(C/C++)](audio-fast-recording.md)
- [选择合适的录制流类型](using-right-sourcetype-for-recording.md)
