# Handling Audio Timestamps (C/C++)
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=15dded7574e2b3de1c7f8f1209cdd7be1bb0b8f2 translatedAt=2026-12-03T08:47:25.495Z nl=1 -->

During audio and video playback, you need audio playback latency and precise playback position information to synchronize audio and video and align the progress bar with playback. A timestamp identifies the time associated with a frame of audio data. It lets you determine the current audio playback position precisely and synchronize it with the video.

After audio data is written through a callback, it passes through software processing, buffer queues, and hardware transmission before the device produces sound. This introduces a delay: the position where the application writes data is always ahead of the position the user actually hears. Calculating playback progress solely from the amount of data written makes the progress bar run ahead of actual playback. Aligning audio and video solely by the write time causes the video to be out of sync with the sound the user hears. Use dedicated APIs to obtain the actual playback latency and position.

## Available APIs

OHAudio provides the following APIs for obtaining audio latency and timestamp information:

| Name | Since | Description |
| --- | --- | --- |
| [OH_AudioRenderer_GetLatency](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getlatency) | API version 23 | Obtains the overall latency, in milliseconds, from writing audio data to actual sound output. |
| [OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) | API version 15 | Obtains the playback position (framePosition) of a frame and its corresponding timestamp (timestampNs). Supports variable-speed playback. |
| [OH_AudioRenderer_GetTimestamp](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_gettimestamp) | API version 10 | Obtains the timestamp and position of an output audio stream. Does not support variable-speed playback. For API version 15 or later, use OH_AudioRenderer_GetAudioTimestampInfo instead. |

## How to Develop

For detailed API descriptions, see [OHAudio](../../reference/apis-audio-kit/capi-ohaudio.md).

For basic development steps, such as creating a player, configuring audio stream parameters, and setting callbacks, see [(Recommended) Using OHAudio for Audio Playback (C/C++)](using-ohaudio-for-playback.md). The examples in the following steps are code snippets. You can obtain the [complete sample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/BasicFeature/Media/AudioMusicPlayer) through the link in the lower-right corner of each snippet.

### Linking the Dynamic Library in the CMake Script

``` cmake
target_link_libraries(sample PUBLIC libohaudio.so)
```

### Adding Header Files

Include the <[native_audiostreambuilder.h](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md)> and <[native_audiorenderer.h](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md)> header files to use audio playback APIs. The examples use hilog to output logs, so also include <[hilog/log.h](../../reference/apis-performance-analysis-kit/capi-hilog.md)>.

``` C++
#include <ohaudio/native_audiorenderer.h>
#include <ohaudio/native_audiostreambuilder.h>
#include <hilog/log.h>
```

### Obtaining Playback Latency

Call [OH_AudioRenderer_GetLatency](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getlatency), available since API version 23, to obtain the estimated latency of the current audio route in milliseconds. This is the overall time from writing audio data to actual sound output, including software processing and hardware transmission latency. It does not account for the amount of data currently buffered during playback, so you only need to obtain it once before playback starts. To obtain the real-time playback position during playback, use [OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo).

If the target device runs an API version earlier than 23, this API is not supported. You can skip obtaining the initial latency and calculate it yourself using [OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) or [OH_AudioRenderer_GetTimestamp](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_gettimestamp).

Use [OH_AudioStream_LatencyType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_latencytype), available since API version 23, to specify the latency type:

| Latency Type | Description |
| --- | --- |
| AUDIOSTREAM_LATENCY_TYPE_ALL | Obtains the overall audio processing latency, including software and hardware latency. |
| AUDIOSTREAM_LATENCY_TYPE_SOFTWARE | Obtains software latency, including software-side audio effect processing. |
| AUDIOSTREAM_LATENCY_TYPE_HARDWARE | Obtains hardware latency, including the hardware abstraction layer (HAL), drivers, and hardware-side audio effect processing. |

> **CAUTION**
>
> - Call this API after creating the player (OH_AudioStreamBuilder_GenerateRenderer) and before starting it (OH_AudioRenderer_Start). Normally, one call after player creation is sufficient.
> - Because the latency does not account for real-time buffering, frequent calls may block this API during route switching.
> - For wirelessly connected audio devices, such as Bluetooth headsets, actual latency is unstable and may differ from the estimate. The result is for reference only.
> - After audio data is output to the hardware, use [OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) for audio-video synchronization.

In the following example, `audioRenderer` is created by `OH_AudioStreamBuilder_GenerateRenderer()`, and `audioLatencyMs` is the latency value, in milliseconds, saved in the player class. Player creation and configuration are omitted. For details, see [(Recommended) Using OHAudio for Audio Playback (C/C++)](using-ohaudio-for-playback.md).

After creating the player and before starting it, call this API to obtain latency information for subsequent operations such as playback progress calibration:

<!-- @[GetLatency](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioMusicPlayer/entry/src/main/cpp/player/oh_audio_playing.cpp) -->

``` C++
int32_t latencyMs = 0;
auto latencyRet = OH_AudioRenderer_GetLatency(audioRenderer, AUDIOSTREAM_LATENCY_TYPE_ALL, &latencyMs);
if (latencyRet == AUDIOSTREAM_SUCCESS) {
    // After creating the player and before starting it, use the latency information to calibrate music playback progress.
    audioLatencyMs = latencyMs;
    OH_LOG_INFO(LOG_APP, "Audio latency after create: %{public}d ms", latencyMs);
} else {
    OH_LOG_ERROR(LOG_APP, "Get audio latency after create failed, ret: %{public}d", latencyRet);
}
```

### Handling Audio Timestamps

Call [OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo), available since API version 15, to obtain the current actual playback position of the output audio stream and the corresponding system timestamp. The API returns two values:

- **framePosition**: The position of audio frames submitted to the hardware as of timestampNs, measured in samples. Use the sampling rate to convert it to elapsed media playback time: `Elapsed playback time (ms) = framePosition × 1000 / Sampling rate`.
- **timestampNs**: The system monotonic clock time, in ns, corresponding to playback at framePosition. After calculation, it can be used for alignment and comparison with video timestamps.

This API supports variable-speed playback. For example, when playback speed is set to 2x, framePosition increases twice as fast as at normal speed. You can use the returned information in the following scenarios:

- **Audio-video synchronization**: Convert framePosition to the elapsed audio frame playback time, then compare it with the PTS of the video frame to be displayed. Determine whether audio leads or lags behind video and decide whether to drop frames, wait, or speed up. Use timestampNs to calibrate the relationship between the system clock and playback position for more precise synchronization.
- **Playback progress display**: The elapsed playback time calculated from framePosition reflects the playback position submitted to the hardware and serves as the reference point for audio-video synchronization. Hardware-side buffering may still cause a difference from the position the user actually hears. When high progress accuracy is not required, you can use the media file time corresponding to frames already written without calling this API. However, in power-saving playback mode, the system buffer is large, so the write position differs significantly from the actual playback position. You must use this API to obtain the actual playback position for accurate progress. For details, see [Low-Power Audio Playback](power-saving-for-playback.md).

Audio-video synchronization compares the audio and video PTS values so that the picture and sound are presented together. Calculate them as follows:

1. Buffer latency (μs) = (Samples written - framePosition) ÷ Sampling rate × 1000000
   - Obtain the number of samples written using [OH_AudioRenderer_GetFramesWritten](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getframeswritten) (Samples = Frames × Channels). The sampling rate is the rate configured when creating the player. Note that after OH_AudioRenderer_Flush() is called, GetFramesWritten is not cleared, but framePosition is reset. You must establish a new baseline. This formula applies only to continuous playback without Flush.
2. Timestamp offset (μs) = (Current system time - timestampNs) ÷ 1000
   - Obtain the current system time using the same system monotonic clock as timestampNs, for example, clock_gettime(CLOCK_MONOTONIC, &ts), and convert it to ns.
3. Current audio playback time = PTS of the audio frame most recently written to the buffer - Buffer latency + Timestamp offset
   - The audio frame PTS is provided by the decoder and marks the frame's presentation time in the media file. Here, "buffer latency" is the duration of data in the buffer that has not yet been played, which differs from the overall latency returned by OH_AudioRenderer_GetLatency. If the decoder provides PTS in ms, convert it to μs first.
4. Video wait time = Video frame PTS - Current audio playback time (wait for positive values; drop frames for negative values)
   - The video frame PTS is provided by the video decoder and marks when the frame should be displayed.

> **CAUTION**
>
> - Call this API after starting the player (OH_AudioRenderer_Start).
> - During playback of the first few frames, the playback path may not yet be stable, and valid data may not be available. Call this API after playback stabilizes. For example, playback is considered stable when the difference in framePosition between two consecutive calls matches the sampling rate calculation and no longer jumps.
> - When switching devices or resuming from a pause, the playback path takes time to recover. The playback position and timestamp returned by this API briefly remain at their values before the switch or pause.
> - When the audio stream route changes, for example, due to a device or output type change, the playback position may be reset, but the timestamp continues increasing. Use the values returned by this API after changes in the actual playback position and timestamp stabilize.
> - Leave at least 200 ms between calls; once per second is recommended. As long as audio-video synchronization is maintained, avoid frequent queries to prevent excessive power consumption.

In the following example, `audioRenderer` is an OH_AudioRenderer instance, and `audioLatencyMs` is the latency value saved in the player class. Player creation and configuration are omitted. For details, see [(Recommended) Using OHAudio for Audio Playback (C/C++)](using-ohaudio-for-playback.md).

After starting the player, call this API periodically and use framePosition and timestampNs to perform operations such as calibrating music playback progress:

<!-- @[GetAudioTimestampInfo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AudioMusicPlayer/entry/src/main/cpp/player/oh_audio_playing.cpp) -->

``` C++
int64_t framePosition = 0;
int64_t timestampNs = 0;
auto tsRet = OH_AudioRenderer_GetAudioTimestampInfo(audioRenderer, &framePosition, &timestampNs);
if (tsRet == AUDIOSTREAM_SUCCESS) {
    // After starting the player, use framePosition and timestampNs to calibrate music playback progress.
    OH_LOG_INFO(LOG_APP,
        "AudioTimestamp: framePos=%{public}lld, ts=%{public}lld ns, latency=%{public}d ms",
        (long long)framePosition, (long long)timestampNs, audioLatencyMs);
} else {
    OH_LOG_ERROR(LOG_APP, "GetAudioTimestampInfo failed, ret: %{public}d", tsRet);
}
```

## Precautions

[OH_AudioRenderer_GetAudioTimestampInfo](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) is available since API version 15. If the target device runs an API version earlier than 15, use [OH_AudioRenderer_GetTimestamp](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_gettimestamp), available since API version 10, instead.

Both APIs obtain the playback position (framePosition) and timestamp (timestamp) of an audio stream, but they differ as follows:

| API | Difference |
| --- | --- |
| OH_AudioRenderer_GetAudioTimestampInfo | Supports variable-speed playback. For example, at 2x playback speed, the playback position increases twice as fast as at normal speed. |
| OH_AudioRenderer_GetTimestamp | Does not support variable-speed playback. Changing the playback speed does not change the rate at which the playback position increases. Pass the `clockId` parameter and set it to `CLOCK_MONOTONIC`. |

Use OH_AudioRenderer_GetAudioTimestampInfo when variable-speed playback is required or the target API version is 15 or later. For compatibility with API versions 10 through 14, use OH_AudioRenderer_GetTimestamp with `clockId` set to `CLOCK_MONOTONIC`.
