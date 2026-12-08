---
kits: ["Audio Kit"]
description: "Configure OHAudio low-latency recording for karaoke and live streaming, query mode status, and optimize data callbacks to avoid recording noise and stuttering."
keywords: [OHAudio, low-latency audio recording, karaoke recording, live stream recording, recording data callback, recording low-latency status]
doctype: guide
status: active
---

# Low-Latency Audio Recording (C/C++)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=bb2a7b8e1f088f1467b041ec041d0636bf196778 translatedAt=2026-12-03T08:47:25.495Z nl=1 -->

Starting from API version 10, low-latency audio recording is available.

Low-latency audio recording is an audio capture solution implemented through software-hardware co-design. Its core mechanism reduces the buffer size and optimizes the data read/write architecture, so that audio recording in this mode has lower latency.

Starting from API version 26.1.0, ultra-low-latency mode is available in addition to low-latency mode. It further reduces recording latency, but imposes stricter requirements on application processing time and system resources and may increase the risk of stuttering. Use it only in the scenarios described below. Request the ACL permission `ohos.permission.USE_ULTRA_FAST_AUDIO_STREAM` on the developer website to use this mode.

## When to Use

### Low-Latency Mode Scenarios

- For latency-sensitive scenarios such as karaoke and live streaming, the low-latency mode is recommended.
- For non-real-time scenarios such as common audio recording, video recording, and screen capture, neither low-latency nor ultra-low-latency mode is recommended.

### Ultra-Low-Latency Mode Scenarios

- Consider ultra-low-latency mode if low-latency mode still cannot meet the user experience requirements and the gap from the target latency is about 10 ms, for example, for real-time karaoke loopback. This mode has higher performance requirements and power consumption than low-latency mode, which may increase audio stuttering and power consumption. Evaluate and verify it thoroughly before use.
- Use this mode only for continuous audio recording. Do not use it for short audio clips, as this may affect the user experience.

## Constraints

### Device Constraints

- Before using low-latency mode, call [OH_AudioStreamManager_IsFastRecordingSupported()](../../reference/apis-audio-kit/capi-native-audio-stream-manager-h.md#oh_audiostreammanager_isfastrecordingsupported) to check whether the input device for the current stream type supports it.
- Before using ultra-low-latency mode, call `OH_AudioStreamManager_IsUltraFastRecordingSupported()` to check whether the input device for the current stream type supports it.

### Concurrency Restrictions

The system uses the normal mode under the following conditions, even if the low-latency mode is set:
- The current device does not support the low-latency mode.
- The current stream format does not support the low-latency mode.
- All low-latency resources are already in use.
- A higher-priority stream (for example, VoIP call) is active.

Ultra-low-latency mode has restrictions similar to those of low-latency mode. If these limits are exceeded, the system falls back to low-latency or normal mode.

## How to Develop

The examples in each of the following steps are code snippets. You can click the link at the bottom right of the sample code to obtain the [complete sample codes](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC).

To use low-latency or ultra-low-latency mode, develop audio recording by referring to [(Recommended) Using OHAudio for Audio Recording (C/C++)](using-ohaudio-for-recording.md).

Currently, OHAudio supports three modes: normal mode (**AUDIOSTREAM_LATENCY_MODE_NORMAL**), low-latency mode (**AUDIOSTREAM_LATENCY_MODE_FAST**), and ultra-low-latency mode (**AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST**).

### Setting the Low-Latency Mode

1. Check whether the current device and audio scenario support low latency.

    <!-- @[IsFastRecordingSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    // Construct audio stream parameters that match the recording stream to be created.
    OH_AudioStreamInfo streamInfo;
    const int32_t SAMPLING_RATE_48K = 48000;
    streamInfo.samplingRate = SAMPLING_RATE_48K;
    streamInfo.channelLayout = CH_LAYOUT_STEREO;
    streamInfo.encodingType = AUDIOSTREAM_ENCODING_TYPE_RAW;
    streamInfo.sampleFormat = AUDIOSTREAM_SAMPLE_S16LE;

    // Check whether the current device supports low-latency recording.
    // Note: OH_AudioStreamManager_IsFastRecordingSupported returns bool directly, unlike
    // OH_AudioStreamManager_IsUltraFastRecordingSupported, which returns the result through an output parameter.
    bool supported = false;
    supported = OH_AudioStreamManager_IsFastRecordingSupported(
        streamManager, &streamInfo, AUDIOSTREAM_SOURCE_TYPE_MIC);
    ```

2. Set low-latency mode.

    If the query indicates support, set low-latency mode through `OH_AudioStreamBuilder_SetLatencyMode`.
    <!-- @[latencyMode_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStream_LatencyMode latencyMode = AUDIOSTREAM_LATENCY_MODE_FAST;
    OH_AudioStreamBuilder_SetLatencyMode(builder, latencyMode);
    ```

3. Listen for status changes.

    Before creating the audio stream, register the `OH_AudioCapturer_OnFastStatusChange` callback to detect mode changes while the stream is running.
    <!-- @[SetCapturerFastStatusChangeCallback_Fast](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStreamBuilder_SetCapturerFastStatusChangeCallback(builder, MyOnFastStatusChange, nullptr);
    ```

4. Query the actual operating status of low-latency mode.

    After creating and starting the stream, call [OH_AudioCapturer_GetFastStatus()](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_getfaststatus) to check whether the recording stream is operating in low-latency mode. The returned **OH_AudioStream_FastStatus** value is **AUDIOSTREAM_FASTSTATUS_NORMAL** for normal mode, **AUDIOSTREAM_FASTSTATUS_FAST** for low-latency mode, or **AUDIOSTREAM_FASTSTATUS_ULTRA_FAST** for ultra-low-latency mode (available as a return value since API version 26.1.0).
    <!-- @[GetFastStatus_UltraFast](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStream_FastStatus fastStatus = AUDIOSTREAM_FASTSTATUS_NORMAL;
    OH_AudioCapturer_GetFastStatus(g_ultraFastCapturer, &fastStatus);
    ```

### Setting Ultra-Low-Latency Mode

1. Request the ACL permission.

    The application must request `ohos.permission.USE_ULTRA_FAST_AUDIO_STREAM` before requesting ultra-low-latency audio streams. For details, see [Declaring Restricted Permissions](../../security/AccessToken/declare-permissions-in-acl.md). Without this permission, `OH_AudioStreamBuilder_GenerateCapturer` may return `AUDIOSTREAM_RESULT_ERROR_PERMISSION_DENIED` when creating an ultra-low-latency stream. After obtaining the permission, the application must still query capability support. The permission only allows the application to request this mode; it does not guarantee that the current device, route, or stream configuration supports ultra-low latency.

2. Check whether the current device and audio scenario support ultra-low latency.

    <!-- @[IsUltraFastRecordingSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    // Construct audio stream parameters that match the recording stream to be created.
    OH_AudioStreamInfo streamInfo;
    const int32_t SAMPLING_RATE_48K = 48000;
    streamInfo.samplingRate = SAMPLING_RATE_48K;
    streamInfo.channelLayout = CH_LAYOUT_STEREO;
    streamInfo.encodingType = AUDIOSTREAM_ENCODING_TYPE_RAW;
    streamInfo.sampleFormat = AUDIOSTREAM_SAMPLE_S16LE;

    // Check whether the current device supports ultra-low-latency recording.
    bool supported = false;
    OH_AudioCommon_Result queryRet = OH_AudioStreamManager_IsUltraFastRecordingSupported(
        streamManager, &streamInfo, AUDIOSTREAM_SOURCE_TYPE_MIC, &supported);
    ```

3. Set ultra-low-latency mode.

    If the query indicates support, set ultra-low-latency mode through `OH_AudioStreamBuilder_SetLatencyMode`.
    <!-- @[latencyMode_UltraFast_Capture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStreamBuilder_SetLatencyMode(builder, AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST);
    ```

4. Listen for status changes.

    Before creating the audio stream, register the `OH_AudioCapturer_OnFastStatusChange` callback to detect mode changes while the stream is running.
    <!-- @[SetCapturerFastStatusChangeCallback_UltraFast](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStreamBuilder_SetCapturerFastStatusChangeCallback(builder, MyOnUltraFastStatusChange, nullptr);
    ```

5. Query the actual operating status of ultra-low-latency mode.

    After creating and starting the stream, call `OH_AudioCapturer_GetFastStatus` to query its actual operating status.
    <!-- @[GetFastStatus_UltraFast](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

    ``` C++
    OH_AudioStream_FastStatus fastStatus = AUDIOSTREAM_FASTSTATUS_NORMAL;
    OH_AudioCapturer_GetFastStatus(g_ultraFastCapturer, &fastStatus);
    ```

The following sample is provided to help you better understand how to develop audio recording with OHAudio:

- [OHAudio Recording and Playback](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio)

## Precautions

### Ensuring Timely Data Reading
In low-latency and ultra-low-latency modes, the system requests data from the application more frequently than in normal recording mode. Delays in obtaining data may cause audio artifacts such as noise. Avoid time-consuming operations in the data callback thread to ensure it returns promptly.

### Data Callback Thread
Audio data to be recorded is read through the callback API. Implement the callback API and call [OH_AudioStreamBuilder_SetCapturerReadDataCallback](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerreaddatacallback) to set the callback function [OH_AudioCapturer_OnReadDataCallback](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md#oh_audiocapturer_onreaddatacallback). This function is used to read audio data and supported since API version 12.

For details about the sample code for developing audio recording, please refer to [(Recommended) Using OHAudio for Audio Recording (C/C++)](using-ohaudio-for-recording.md).

The following is an example of setting the data callback function:

<!-- @[SetCapturerReadDataCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioCapturerSampleC/entry/src/main/cpp/AudioCapture.cpp) -->

``` C++
int32_t MyOnReadData_Legacy(
    OH_AudioCapturer* capturer,
    void* userData,
    void* buffer,
    int32_t length)
{
    // Obtain captured data of the specified length from the buffer.
    return 0;
}
// ...
    // Configure the callback function for reading audio data.
    OH_AudioCapturer_OnReadDataCallback readDataCb = MyOnReadData_NewAPI;
    OH_AudioStreamBuilder_SetCapturerReadDataCallback(builder, readDataCb, nullptr);
```

- To prevent audio stuttering, do not perform time-consuming operations in the callback function **OH_AudioCapturer_OnReadDataCallback**.
- To maintain independence between **OH_AudioCapturer_OnReadDataCallback** and stream state control, do not call the audio stream control APIs in the callback function **OH_AudioCapturer_OnReadDataCallback**.
  
    | Audio Stream Control API                                                   | Description        |
    | ------------------------------------------------------------ | ------------ |
    | OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer* capturer) | Starts the audio capturer.    |
    | OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer* capturer) | Pauses the audio capturer.    |
    | OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer* capturer) | Stops the audio capturer.    |
    | OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer* capturer) | Flushes obtained audio data.|
    | OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer* capturer) | Releases the audio capturer instance.|

    > **NOTE**
    >
    > The execution of audio stream control APIs is time-consuming (for example, a single execution of **OH_AudioCapturer_Stop** generally takes more than 50 ms). Direct calls to these APIs on the main thread should be avoided to prevent interface display freezes.

