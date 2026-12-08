---
kits: ["Audio Kit"]
description: "Select SourceType for speech recognition, calls, live streaming, and other purposes to match audio focus, input devices, and processing strategies."
keywords: [SourceType, speech recognition, VoIP, live streaming recording, recording focus strategy, recording input device selection, echo cancellation, low-latency recording]
doctype: guide
status: active
---

# Choosing the Right Recording Stream Type
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=d480eee3223e1f9d7e25ebd69962c15303a2b92b translatedAt=2026-12-03T08:47:25.495Z nl=1 -->

The recording stream type is defined by [SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8), which identifies the usage scenario of the recording stream to the system. The system uses it for the [audio focus strategy](audio-playback-concurrency.md#audio-focus-strategy) and [audio channel configuration](audio-performance.md#understanding-the-system-audio-channel). Certain types also correspond to specific audio recording processing scenarios.

When selecting a `SourceType`, first determine the actual purpose of the recorded data, and then choose the type that matches your business scenario. Use `SOURCE_TYPE_MIC` only when the service involves general audio recording and has no specific requirements such as speech recognition, calling, voice messaging, video recording, live streaming, or raw audio capture. Using this type for all recording scenarios is not recommended, because different recording stream types correspond to different system optimization policies. If the type is selected incorrectly, the corresponding optimization policies will not take effect, which affects recording quality and user experience. For example, incorrectly using `SOURCE_TYPE_MIC` in a VoIP calling scenario prevents optimization policies such as noise reduction and ambient sound suppression from taking effect, resulting in poor call quality. The actual input device, audio channel, and available processing capabilities also depend on the device capabilities and system configuration.

## Common Recording Stream Types and Their Applicable Scenarios

| Audio Stream Type (SourceType) | Applicable Scenario | Main Effect |
| ---------- | ---------- | ---------- |
| SOURCE_TYPE_MIC | Normal recording, such as a recorder. | The system configures the default input path and recording processing according to the normal recording scenario. If a more specific service type exists, preferentially select the corresponding type. |
| SOURCE_TYPE_VOICE_RECOGNITION<sup>9+</sup> | Speech recognition. | Corresponds to the speech recognition processing scenario. The system can match the speech recognition input path based on the device configuration. |
| SOURCE_TYPE_PLAYBACK_CAPTURE | Records the raw audio data that other applications send to the system for playback. | Uses the audio played inside the device as the capture source for recording, unaffected by ambient noise. Deprecated since API version 12. To implement internal recording, use [AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture.md). Since API version 26.0.0, you can also configure the internal recording mode through [AudioCapturer](../../reference/apis-audio-kit/arkts-apis-audio-AudioCapturer.md) (ArkTS) or [native_audiocapturer.h](../../reference/apis-audio-kit/capi-native-audiocapturer-h.md) (C API). For details, see [Implementing System Audio Recording](implement-system-audio-recording.md). |
| SOURCE_TYPE_VOICE_COMMUNICATION | VoIP voice or video calls. | Enhances voice recording and suppresses non-voice sounds such as ambient noise. According to the [SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8) definition, starting recording alone enables the 3A algorithm. |
| SOURCE_TYPE_VOICE_MESSAGE<sup>12+</sup> | Records voice messages. | Identifies the voice message recording scenario. According to the system default [audio focus policy](audio-playback-concurrency.md#audio-focus-strategy), starting recording pauses the currently playing music, and notifies the music application to resume playback after recording ends. |
| SOURCE_TYPE_CAMCORDER<sup>13+</sup> | Camera recording. | Identifies the recording purpose to the system. The system can match the recording input path based on the device configuration. |
| SOURCE_TYPE_UNPROCESSED<sup>14+</sup> | Obtains the raw audio collected by the microphone. | According to the [SourceType](../../reference/apis-audio-kit/arkts-apis-audio-e.md#sourcetype8) definition, the system does not apply algorithm processing to the collected data. |
| SOURCE_TYPE_LIVE<sup>20+</sup> | Live streaming. | On supported devices, the system provides [echo cancellation](using-audiocapturer-for-recording.md#echo-cancellation). Before use, call [isAcousticEchoCancelerSupported](../../reference/apis-audio-kit/arkts-apis-audio-AudioStreamManager.md#isacousticechocancelersupported20) to check whether the current device supports this capability. |

## Impact of Recording Stream Type on Audio Services

The system configures the corresponding audio focus, input channel, and optimization processing strategy based on the recording stream type. Therefore, `SourceType` affects recording quality. For example, using `SOURCE_TYPE_MIC` instead of `SOURCE_TYPE_VOICE_COMMUNICATION` in a VoIP call scenario may prevent optimization strategies such as noise reduction and ambient sound suppression from taking effect, resulting in a poor call experience.

### Audio Focus Adjustment

The system makes audio focus decisions based on the recording stream type and the audio stream start order. For example, when you start recording a voice short message (`VoiceMessage`), the currently playing music (`Music`) is paused; after the recording ends, the app playing music receives a notification to resume playback. For more information, see [Audio Focus Strategy](audio-playback-concurrency.md#audio-focus-strategy).

### Input Device Selection

The system selects the appropriate input device based on the recording stream type. For example, `SOURCE_TYPE_MIC` uses the built-in microphone for recording by default, while the input device for `SOURCE_TYPE_VOICE_COMMUNICATION` follows the current output device. If the default input device does not meet your requirements, refer to [Switching Audio Input Devices](audio-input-device-switcher.md).

## Setting the Recording Stream Type

An app can implement audio recording in several ways. The methods for setting the recording stream type in each approach are as follows:

- [Using AudioCapturer for Audio Recording (ArkTS)](using-audiocapturer-for-recording.md): When calling [createAudioCapturer](../../reference/apis-audio-kit/arkts-apis-audio-f.md#audiocreateaudiocapturer8), specify SourceType through AudioCapturerInfo.source in AudioCapturerOptions.
- [(Recommended) Using OHAudio for Audio Recording (C/C++)](using-ohaudio-for-recording.md): When calling [OH_AudioStreamBuilder_SetCapturerInfo](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setcapturerinfo), pass in [OH_AudioStream_SourceType](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_sourcetype).
- [Using AVRecorder to Record Audio (ArkTS)](../media/using-avrecorder-for-recording.md): When calling [AVRecorder.prepare](../../reference/apis-media-kit/arkts-apis-media-AVRecorder.md#prepare9-1), specify [AudioSourceType](../../reference/apis-media-kit/arkts-apis-media-e.md#audiosourcetype9) through `AVRecorderConfig.audioSourceType`.

## Using Different Recording Channels

An audio channel is the transmission and processing path of audio data within the system. The system obtains recording scenario information through SourceType and selects an appropriate audio channel based on parameters such as the sampling rate, number of channels, and encoding format. Common recording channels are as follows:

| Audio Channel Type | Characteristic | Applicable Scenario |
| ---------- | ---------- | ---------- |
| Low-latency recording | Reduces latency by shortening the buffer and minimizing audio effect algorithms. | Karaoke |
| Normal recording | General-purpose channel that inputs audio in the current device's default audio format. | Recorder, camera recording, voice messages, etc. |

You can call [isFastRecordingSupported](../../reference/apis-audio-kit/arkts-apis-audio-AudioStreamManager.md#isfastrecordingsupported) to check whether the device supports low-latency recording before creating an audio stream.

> **NOTE**
>
> - Support for audio channels depends on the device's hardware capabilities and system configuration, and varies by device.
> - The result returned by the query API only indicates whether the system supports the corresponding audio channel under the specified parameters. The channel actually used must also be determined in combination with the system's current running state and resource configuration.

## Related Resources

- [Recording Concurrency Strategy Description](audio-recording-concurrency.md)
