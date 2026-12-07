---
kits: ["Audio Kit"]
description: "Use OHAudio in C/C++ to set low-latency mode for fast audio playback in latency-sensitive scenarios such as gaming, karaoke, and live streaming."
keywords: [low-latency playback, low-latency mode, low-latency status, low-latency scenarios, low-latency restrictions]
doctype: guide
status: active
---
# Low-Latency Audio Playback (C/C++)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=17e174502c598422c01a3c341642fded9a75c0a2 translatedAt=2026-12-03T08:47:25.495Z nl=2 -->

Starting from API version 10, low-latency audio playback is available.

Low-latency audio playback is an audio rendering solution that leverages software-hardware-chip synergy. By reducing buffer sizes and optimizing the data read/write architecture, this mode delivers significantly lower audio playback latency.

Starting from API version 26.1.0, ultra-low-latency mode is available in addition to low-latency mode. It further reduces playback latency, but imposes stricter requirements on application processing time and system resources and may increase the risk of stuttering. Use it only in the scenarios described below. Request the ACL permission `ohos.permission.USE_ULTRA_FAST_AUDIO_STREAM` on the developer website to use this mode.

## When to Use

### Low-Latency Mode Scenarios

- For latency-sensitive scenarios such as gaming, karaoke, and live streaming, the low-latency mode is recommended.
- For latency-insensitive scenarios such as video playback and music playback, the low-latency mode is not recommended.

### Ultra-Low-Latency Mode Scenarios

- Consider ultra-low-latency mode if low-latency mode still cannot meet the user experience requirements and the gap from the target latency is about 10 ms, for example, for real-time karaoke loopback. This mode has higher performance requirements and power consumption than low-latency mode, which may increase audio stuttering and power consumption. Evaluate and verify it thoroughly before use.
- Use this mode only for continuous audio playback. Do not use it for short audio clips, as this may affect the user experience.

## Constraints

### Device Constraints

- Before using low-latency mode, call [OH_AudioStreamManager_IsFastPlaybackSupported()](../../reference/apis-audio-kit/capi-native-audio-stream-manager-h.md#oh_audiostreammanager_isfastplaybacksupported) to check whether the output device for the current stream type supports it.
- Before using ultra-low-latency mode, call [OH_AudioStreamManager_IsUltraFastPlaybackSupported()](../../reference/apis-audio-kit/capi-native-audio-stream-manager-h.md#oh_audiostreammanager_isultrafastplaybacksupported) to check whether the output device for the current stream type supports it.

### Concurrency Restrictions

The system uses the normal mode under the following conditions, even if the low-latency mode is set:
- The current device does not support the low-latency mode.
- The current stream format does not support the low-latency mode.
- All low-latency resources are already in use.
- A higher-priority stream (for example, cellular call) is active.

Ultra-low-latency mode has restrictions similar to those of low-latency mode. If these limits are exceeded, the system falls back to low-latency or normal mode.

## How to Develop

  The examples below are code snippets. You can obtain the [complete sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) via the link at the bottom right of each code example.

To use low-latency or ultra-low-latency mode, develop audio playback by referring to [(Recommended) Using OHAudio for Audio Playback (C/C++)](using-ohaudio-for-playback.md).

Currently, OHAudio supports three modes: normal mode (**AUDIOSTREAM_LATENCY_MODE_NORMAL**), low-latency mode (**AUDIOSTREAM_LATENCY_MODE_FAST**), and ultra-low-latency mode (**AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST**).


### Setting the Low-Latency Mode

1. Check whether the current device and audio scenario support low latency.

    <!-- @[Render_IsFastPlaybackSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->  

    ``` C++
    // Construct audio stream parameters that match the playback stream to be created.
    const int samplingRate48K = 48000;
    OH_AudioStreamInfo streamInfo;
    streamInfo.samplingRate = samplingRate48K;
    streamInfo.channelLayout = CH_LAYOUT_STEREO;
    streamInfo.encodingType = AUDIOSTREAM_ENCODING_TYPE_RAW;
    streamInfo.sampleFormat = AUDIOSTREAM_SAMPLE_S16LE;
     
    // Check whether the current device supports low-latency playback.
    bool supported = false;
    supported = OH_AudioStreamManager_IsFastPlaybackSupported(
        audioStreamManager, &streamInfo, AUDIOSTREAM_USAGE_MUSIC);
    ```

2. Set low-latency mode.

    If the query indicates support, set low-latency mode through `OH_AudioStreamBuilder_SetLatencyMode`.
    <!-- @[OH_AudioStreamBuilder_SetLatencyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
    
    ``` C++
    OH_AudioStream_LatencyMode latencyMode = AUDIOSTREAM_LATENCY_MODE_FAST;
    OH_AudioStreamBuilder_SetLatencyMode(builder, latencyMode);
    ```

3. Listen for status changes.

    Before creating the audio stream, register the `OH_AudioRenderer_OnFastStatusChange` callback to detect mode changes while the stream is running.
    <!-- @[Render_SetRendererFastStatusChangeCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
    
    ``` C++
    OH_AudioStreamBuilder_SetRendererFastStatusChangeCallback(builder, MyOnFastStatusChange, nullptr);
    ```

4. Query the actual operating status of low-latency mode.

    After creating and starting the stream, call [OH_AudioRenderer_GetFastStatus()](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getfaststatus) to check whether the playback stream is operating in low-latency mode. The returned **OH_AudioStream_FastStatus** value is **AUDIOSTREAM_FASTSTATUS_NORMAL** for normal mode, **AUDIOSTREAM_FASTSTATUS_FAST** for low-latency mode, or **AUDIOSTREAM_FASTSTATUS_ULTRA_FAST** for ultra-low-latency mode (available as a return value since API version 26.1.0).
    <!-- @[Render_GetFastStatus](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

    ``` C++
    OH_AudioStream_FastStatus fastStatus = AUDIOSTREAM_FASTSTATUS_NORMAL;
    OH_AudioStream_Result result = OH_AudioRenderer_GetFastStatus(audioRenderer, &fastStatus);
    ```

### Setting Ultra-Low-Latency Mode

1. Request the ACL permission.

    The application must request `ohos.permission.USE_ULTRA_FAST_AUDIO_STREAM` before requesting ultra-low-latency audio streams. For details, see [Declaring Restricted Permissions](../../security/AccessToken/declare-permissions-in-acl.md). Without this permission, `OH_AudioStreamBuilder_GenerateRenderer` or `OH_AudioStreamBuilder_GenerateCapturer` may return `AUDIOSTREAM_RESULT_ERROR_PERMISSION_DENIED` when creating an ultra-low-latency stream. After obtaining the permission, the application must still query capability support. The permission only allows the application to request this mode; it does not guarantee that the current device, route, or stream configuration supports ultra-low latency.

2. Check whether the current device and audio scenario support ultra-low latency.

    <!-- @[Render_IsUltraFastPlaybackSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

    ``` C++
    // Construct audio stream parameters that match the playback stream to be created.
    const int samplingRate48K = 48000;
    OH_AudioStreamInfo streamInfo;
    streamInfo.samplingRate = samplingRate48K;
    streamInfo.channelLayout = CH_LAYOUT_STEREO;
    streamInfo.encodingType = AUDIOSTREAM_ENCODING_TYPE_RAW;
    streamInfo.sampleFormat = AUDIOSTREAM_SAMPLE_S16LE;
 
    // Check whether the current device supports ultra-low-latency playback.
    bool supported = false;
    OH_AudioCommon_Result result = OH_AudioStreamManager_IsUltraFastPlaybackSupported(
        audioStreamManager, &streamInfo, AUDIOSTREAM_USAGE_MUSIC, &supported);
    ```

3. Set ultra-low-latency mode.

    If the query indicates support, set ultra-low-latency mode through `OH_AudioStreamBuilder_SetLatencyMode`.
    <!-- @[Render_SetUltraFastLatencyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

    ``` C++
    OH_AudioStream_LatencyMode latencyMode = AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST;
    OH_AudioStreamBuilder_SetLatencyMode(g_ultraBuilder, latencyMode);
    ```

4. Listen for status changes.

    Before creating the audio stream, register the `OH_AudioRenderer_OnFastStatusChange` callback to detect mode changes while the stream is running.
    <!-- @[Render_SetRendererUltraFastStatusChangeCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->
    
    ``` C++
    OH_AudioStreamBuilder_SetRendererFastStatusChangeCallback(g_ultraBuilder, MyOnUltraFastStatusChange, nullptr);
    ```

5. Query the actual operating status of ultra-low-latency mode.

    After creating and starting the stream, call [OH_AudioRenderer_GetFastStatus()](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getfaststatus) to check whether the playback stream is operating in ultra-low-latency mode. The returned **OH_AudioStream_FastStatus** value is **AUDIOSTREAM_FASTSTATUS_NORMAL** for normal mode, **AUDIOSTREAM_FASTSTATUS_FAST** for low-latency mode, or **AUDIOSTREAM_FASTSTATUS_ULTRA_FAST** for ultra-low-latency mode (available as a return value since API version 26.1.0).
    <!-- @[Render_GetUltraFastStatus](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

    ``` C++
    OH_AudioStream_FastStatus fastStatus = AUDIOSTREAM_FASTSTATUS_NORMAL;
    OH_AudioStream_Result result = OH_AudioRenderer_GetFastStatus(g_ultraAudioRenderer, &fastStatus);
    ```

The following sample is provided to help you better understand how to develop audio playback with **OHAudio**:

- [OHAudio Recording and Playback](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio)

## Precautions

### Functional Restrictions

The playback speed cannot be adjusted in low-latency or ultra-low-latency mode.

### Data Processing

1. Ensure timely data supply.

    In low-latency and ultra-low-latency modes, the system requests data from the application more frequently than in normal playback mode. Delays in data transmission may cause audio artifacts such as noise. Avoid time-consuming operations in the data callback thread to ensure it returns promptly.

2. Implement the data callback API.

    Audio data to be played is written through the callback API. Implement the callback API and call [OH_AudioStreamBuilder_SetRendererWriteDataCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setrendererwritedatacallback) to set the callback function [OH_AudioRenderer_OnWriteDataCallback](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiorenderer_onwritedatacallback). This function is used to write audio data and supported since API version 12.

For details about the sample code for developing audio playback, please refer to [(Recommended) Using OHAudio for Audio Playback (C/C++)](using-ohaudio-for-playback.md).

The following is an example of setting the data callback function:

<!-- @[Render_SetRendererWriteDataCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->  

``` C++
// Customize a function to write data.
static OH_AudioData_Callback_Result MyOnWriteData_New(
    OH_AudioRenderer* renderer,
    void* userData,
    void* audioData,
    int32_t audioDataSize)
{
    // Write the data to be played to audioData by audioDataSize.
    // If you do not want to play a segment of audioData, return AUDIO_DATA_CALLBACK_RESULT_INVALID.
    size_t readCount = fread(audioData, audioDataSize, 1, g_fp);
    if (readCount == 0) {
        return AUDIO_DATA_CALLBACK_RESULT_INVALID;
    }
    if (feof(g_fp)) {
        fseek(g_fp, 0, SEEK_SET);
    }
    return AUDIO_DATA_CALLBACK_RESULT_VALID;
}
// ...
    // Configure the callback function for writing audio data.
    OH_AudioRenderer_OnWriteDataCallback writeDataCb = MyOnWriteData_New;
    OH_AudioStreamBuilder_SetRendererWriteDataCallback(builder, writeDataCb, nullptr);
```

- To prevent audio stuttering, do not perform time-consuming operations in the callback function **OH_AudioRenderer_OnWriteDataCallback**.
- To maintain independence between data writing logic and stream state control, do not call the audio stream control APIs in the callback function **OH_AudioRenderer_OnWriteDataCallback**.

    | Audio Stream Control API                                                   | Description        |
    | ------------------------------------------------------------ | ------------ |
    | OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer* renderer) | Starts the audio renderer.    |
    | OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer* renderer) | Pauses the audio renderer.    |
    | OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer* renderer) | Stops the audio renderer.    |
    | OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer* renderer) | Flushes obtained audio data.|
    | OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer* renderer) | Releases the audio renderer.|

    > **NOTE**
    >
    > The execution of audio stream control APIs is time-consuming (for example, a single execution of **OH_AudioRenderer_Stop** generally takes more than 50 ms as it needs to play through the cache). Direct calls to these APIs on the main thread should be avoided to prevent interface display freezes.

