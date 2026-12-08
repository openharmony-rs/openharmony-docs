# native_audiocapturer.h

## Overview

Declare audio stream related interfaces for input type.

**Library**: libohaudio.so

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

## Summary

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer\* capturer)](#oh_audiocapturer_release) | - | Request to release the capturer stream. |
| [OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer\* capturer)](#oh_audiocapturer_start) | - | Request to start the capturer stream. |
| [OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer\* capturer)](#oh_audiocapturer_pause) | - | Request to pause the capturer stream. |
| [OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer\* capturer)](#oh_audiocapturer_stop) | - | Request to stop the capturer stream. |
| [OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer\* capturer)](#oh_audiocapturer_flush) | - | Request to flush the capturer stream. |
| [OH_AudioStream_Result OH_AudioCapturer_GetCurrentState(OH_AudioCapturer\* capturer, OH_AudioStream_State\* state)](#oh_audiocapturer_getcurrentstate) | - | Query the current state of the capturer client. This function will return the capturer state without updating the state. |
| [OH_AudioStream_Result OH_AudioCapturer_GetLatencyMode(OH_AudioCapturer\* capturer, OH_AudioStream_LatencyMode\* latencyMode)](#oh_audiocapturer_getlatencymode) | - | Query the latency mode of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetStreamId(OH_AudioCapturer\* capturer, uint32_t\* streamId)](#oh_audiocapturer_getstreamid) | - | Query the stream id of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetSamplingRate(OH_AudioCapturer\* capturer, int32_t\* rate)](#oh_audiocapturer_getsamplingrate) | - | Query the sample rate value of the capturer client. This function will return the capturer sample rate value without updating the state. |
| [OH_AudioStream_Result OH_AudioCapturer_GetChannelCount(OH_AudioCapturer\* capturer, int32_t\* channelCount)](#oh_audiocapturer_getchannelcount) | - | Query the channel count of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetSampleFormat(OH_AudioCapturer\* capturer, OH_AudioStream_SampleFormat\* sampleFormat)](#oh_audiocapturer_getsampleformat) | - | Query the sample format of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetEncodingType(OH_AudioCapturer\* capturer, OH_AudioStream_EncodingType\* encodingType)](#oh_audiocapturer_getencodingtype) | - | Query the encoding type of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetCapturerInfo(OH_AudioCapturer\* capturer, OH_AudioStream_SourceType\* sourceType)](#oh_audiocapturer_getcapturerinfo) | - | Query the capturer info of the capturer client. |
| [OH_AudioStream_Result OH_AudioCapturer_GetFrameSizeInCallback(OH_AudioCapturer\* capturer, int32_t\* frameSize)](#oh_audiocapturer_getframesizeincallback) | - | Query the frame size in callback, it is a fixed length of the buffer returned by each callback. |
| [OH_AudioStream_Result OH_AudioCapturer_GetTimestamp(OH_AudioCapturer\* capturer, clockid_t clockId, int64_t\* framePosition, int64_t\* timestamp)](#oh_audiocapturer_gettimestamp) | - | Query the the time at which a particular frame was presented |
| [OH_AudioStream_Result OH_AudioCapturer_GetFramesRead(OH_AudioCapturer\* capturer, int64_t\* frames)](#oh_audiocapturer_getframesread) | - | Query the the number of frames that have been read since the stream was created. |
| [OH_AudioStream_Result OH_AudioCapturer_GetOverflowCount(OH_AudioCapturer\* capturer, uint32_t\* count)](#oh_audiocapturer_getoverflowcount) | - | Gets the overflow count on this stream. |
| [typedef void (\*OH_AudioCapturer_OnReadDataCallback)(OH_AudioCapturer\* capturer, void\* userData, void\* audioData, int32_t audioDataSize)](#oh_audiocapturer_onreaddatacallback) | OH_AudioCapturer_OnReadDataCallback | Called when audio data is available to read. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnReadData. |
| [typedef void (\*OH_AudioCapturer_OnDeviceChangeCallback)(OH_AudioCapturer\* capturer, void\* userData, OH_AudioDeviceDescriptorArray\* deviceArray)](#oh_audiocapturer_ondevicechangecallback) | OH_AudioCapturer_OnDeviceChangeCallback | Called when the input device of an AudioCapturer instance changes. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnStreamEvent. |
| [typedef void (\*OH_AudioCapturer_OnInterruptCallback)(OH_AudioCapturer\* capturer, void\* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)](#oh_audiocapturer_oninterruptcallback) | OH_AudioCapturer_OnInterruptCallback | Called when an interrupt event occurs in an AudioCapturer instance. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnInterruptEvent. |
| [typedef void (\*OH_AudioCapturer_OnErrorCallback)(OH_AudioCapturer\* capturer, void\* userData, OH_AudioStream_Result error)](#oh_audiocapturer_onerrorcallback) | OH_AudioCapturer_OnErrorCallback | Called when an error event occurs in an AudioCapturer instance. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnError. |
| [OH_AudioStream_Result OH_AudioCapturer_GetFastStatus(OH_AudioCapturer\* capturer, OH_AudioStream_FastStatus\* status)](#oh_audiocapturer_getfaststatus) | - | Gets audio capturer running status, check if it works in fast status. |
| [typedef void (\*OH_AudioCapturer_OnFastStatusChange)(OH_AudioCapturer\* capturer, void\* userData, OH_AudioStream_FastStatus status)](#oh_audiocapturer_onfaststatuschange) | OH_AudioCapturer_OnFastStatusChange | Callback function of fast status change event for audio capturer. |
| [typedef void (\*OH_AudioCapturer_OnPlaybackCaptureStartCallback)(OH_AudioCapturer\* capturer, void\* userData, OH_AudioStream_PlaybackCaptureStartState state)](#oh_audiocapturer_onplaybackcapturestartcallback) | OH_AudioCapturer_OnPlaybackCaptureStartCallback | Callback function to get playback capture start result. |
| [OH_AudioStream_Result OH_AudioCapturer_RequestPlaybackCaptureStart(OH_AudioCapturer\* capturer, OH_AudioCapturer_OnPlaybackCaptureStartCallback callback, void\* userData)](#oh_audiocapturer_requestplaybackcapturestart) | - | Asynchronously request to start the playback capture stream. This function is non-blocking, which means system will continue to process user authorization and stream starting when receiving the start request. And the final result will be returned by callback. |
| [OH_AudioStream_Result OH_AudioCapturer_SetMuteHint(OH_AudioCapturer\* capturer, bool mute)](#oh_audiocapturer_setmutehint) | - | Sets recording mute state to audio system. This method is used as a hint for power optimization, it does not mute the recording stream, only affects internal processing strategy. Audio system may disable some recording effects when application notifies its muted state to system. Mute hint state can only be set when current stream is in running state. |
| [OH_AudioStream_Result OH_AudioCapturer_SetIndependentAudioSessionStrategy(OH_AudioCapturer\* capturer, const OH_AudioSession_Strategy\* strategy, uint32_t behavior)](#oh_audiocapturer_setindependentaudiosessionstrategy) | - | Configure audio session strategy and behavior parameters to adjust the focus preemption policy. Each time you call this interface to set parameters, you need to call the interface [OH_AudioCapturer_Start](capi-native-audiocapturer-h.md#oh_audiocapturer_start) again for the settings to take effect. |
| [typedef void (\*OH_AudioCapturer_SensitiveRecordPermitCallback)(OH_AudioCapturer\* capturer, void\* userData, bool isPermitted)](#oh_audiocapturer_sensitiverecordpermitcallback) | OH_AudioCapturer_SensitiveRecordPermitCallback | Callback used to receive when the sensitive warning message playback for cellular call recording is finished. The application must wait for the permitted result before starting cellular call recording. |
| [OH_AudioStream_Result OH_AudioCapturer_SetNoiseReductionMode(OH_AudioCapturer\* capturer, OH_AudioNoiseReductionMode noiseReductionMode)](#oh_audiocapturer_setnoisereductionmode) | - | Sets noise reduction mode for current audio capturer. The supported mode should be obtained by getSupportedNoiseReductionModes. The actual effect may vary from different audio devices, and will be invalid when there are multiple direct streams running simultaneously. The mode can only be changed in created and stopped state. |
| [OH_AudioStream_Result OH_AudioCapturer_GetNoiseReductionMode(OH_AudioCapturer\* capturer, OH_AudioNoiseReductionMode\* noiseReductionMode)](#oh_audiocapturer_getnoisereductionmode) | - | Gets the noise reduction mode for current audio capturer. The mode will only consider the default and setted status, audio input device and stream concurrency will not be considered. |
| [OH_AudioStream_Result OH_AudioCapturer_GetSupportedNoiseReductionModes(OH_AudioCapturer\* capturer, OH_AudioNoiseReductionMode\* noiseReductionModeArray, uint32_t inModeArraySize, uint32_t \*outModeArraySize)](#oh_audiocapturer_getsupportednoisereductionmodes) | - | Gets all the supported noise reduction modes for current device platform. Currently the noise reduction effect is only supported when using [AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE](capi-native-audiostream-base-h.md#oh_audiostream_sourcetype), other supported usage may be extened later. The supported modes will only consider the audio format and device platform, audio input device and stream concurrency will not be considered. |

## Function description

### OH_AudioCapturer_Release()

```c
OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer* capturer)
```

**Description**

Request to release the capturer stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer* capturer)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_Release(OH_AudioCapturer* capturer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Required permission**: ohos.permission.MICROPHONE

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by OH_AudioStreamBuilder_GenerateCapturer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_Start()

```c
OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer* capturer)
```

**Description**

Request to start the capturer stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer* capturer)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_Start(OH_AudioCapturer* capturer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Required permission**: ohos.permission.MICROPHONE

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by OH_AudioStreamBuilder_GenerateCapturer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_Pause()

```c
OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer* capturer)
```

**Description**

Request to pause the capturer stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer* capturer)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_Pause(OH_AudioCapturer* capturer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Required permission**: ohos.permission.MICROPHONE

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by OH_AudioStreamBuilder_GenerateCapturer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_Stop()

```c
OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer* capturer)
```

**Description**

Request to stop the capturer stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer* capturer)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_Stop(OH_AudioCapturer* capturer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Required permission**: ohos.permission.MICROPHONE

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by OH_AudioStreamBuilder_GenerateCapturer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_Flush()

```c
OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer* capturer)
```

**Description**

Request to flush the capturer stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer* capturer)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_Flush(OH_AudioCapturer* capturer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by OH_AudioStreamBuilder_GenerateCapturer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_GetCurrentState()

```c
OH_AudioStream_Result OH_AudioCapturer_GetCurrentState(OH_AudioCapturer* capturer, OH_AudioStream_State* state)
```

**Description**

Query the current state of the capturer client.This function will return the capturer state without updating the state.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetCurrentState(OH_AudioCapturer* capturer, OH_AudioStream_State* state)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetCurrentState(OH_AudioCapturer* capturer, OH_AudioStream_State* state)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| [OH_AudioStream_State](capi-native-audiostream-base-h.md#oh_audiostream_state)\* state | Pointer to a variable that will be set for the state value. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetLatencyMode()

```c
OH_AudioStream_Result OH_AudioCapturer_GetLatencyMode(OH_AudioCapturer* capturer, OH_AudioStream_LatencyMode* latencyMode)
```

**Description**

Query the latency mode of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetLatencyMode(OH_AudioCapturer* capturer, OH_AudioStream_LatencyMode* latencyMode)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetLatencyMode(OH_AudioCapturer* capturer, OH_AudioStream_LatencyMode* latencyMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| [OH_AudioStream_LatencyMode](capi-native-audiostream-base-h.md#oh_audiostream_latencymode)\* latencyMode | Pointer to a variable that will be set for the latency mode. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetStreamId()

```c
OH_AudioStream_Result OH_AudioCapturer_GetStreamId(OH_AudioCapturer* capturer, uint32_t* streamId)
```

**Description**

Query the stream id of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetStreamId(OH_AudioCapturer* capturer, uint32_t* streamId)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetStreamId(OH_AudioCapturer* capturer, uint32_t* streamId)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| uint32_t\* streamId | Pointer to a variable that will be set for the stream id. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetSamplingRate()

```c
OH_AudioStream_Result OH_AudioCapturer_GetSamplingRate(OH_AudioCapturer* capturer, int32_t* rate)
```

**Description**

Query the sample rate value of the capturer client.This function will return the capturer sample rate value without updating the state.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSamplingRate(OH_AudioCapturer* capturer, int32_t* rate)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSamplingRate(OH_AudioCapturer* capturer, int32_t* rate)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| int32_t\* rate | Pointer to a variable that will be set for the sampling rate. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetChannelCount()

```c
OH_AudioStream_Result OH_AudioCapturer_GetChannelCount(OH_AudioCapturer* capturer, int32_t* channelCount)
```

**Description**

Query the channel count of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetChannelCount(OH_AudioCapturer* capturer, int32_t* channelCount)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetChannelCount(OH_AudioCapturer* capturer, int32_t* channelCount)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| int32_t\* channelCount | Pointer to a variable that will be set for the channel count. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetSampleFormat()

```c
OH_AudioStream_Result OH_AudioCapturer_GetSampleFormat(OH_AudioCapturer* capturer, OH_AudioStream_SampleFormat* sampleFormat)
```

**Description**

Query the sample format of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSampleFormat(OH_AudioCapturer* capturer, OH_AudioStream_SampleFormat* sampleFormat)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSampleFormat(OH_AudioCapturer* capturer, OH_AudioStream_SampleFormat* sampleFormat)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| [OH_AudioStream_SampleFormat](capi-native-audiostream-base-h.md#oh_audiostream_sampleformat)\* sampleFormat | Pointer to a variable that will be set for the sample format. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetEncodingType()

```c
OH_AudioStream_Result OH_AudioCapturer_GetEncodingType(OH_AudioCapturer* capturer, OH_AudioStream_EncodingType* encodingType)
```

**Description**

Query the encoding type of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetEncodingType(OH_AudioCapturer* capturer, OH_AudioStream_EncodingType* encodingType)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetEncodingType(OH_AudioCapturer* capturer, OH_AudioStream_EncodingType* encodingType)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| [OH_AudioStream_EncodingType](capi-native-audiostream-base-h.md#oh_audiostream_encodingtype)\* encodingType | Pointer to a variable that will be set for the encoding type. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetCapturerInfo()

```c
OH_AudioStream_Result OH_AudioCapturer_GetCapturerInfo(OH_AudioCapturer* capturer, OH_AudioStream_SourceType* sourceType)
```

**Description**

Query the capturer info of the capturer client.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetCapturerInfo(OH_AudioCapturer* capturer, OH_AudioStream_SourceType* sourceType)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetCapturerInfo(OH_AudioCapturer* capturer, OH_AudioStream_SourceType* sourceType)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| [OH_AudioStream_SourceType](capi-native-audiostream-base-h.md#oh_audiostream_sourcetype)\* sourceType | Pointer to a variable that will be set for the stream sourceType. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetFrameSizeInCallback()

```c
OH_AudioStream_Result OH_AudioCapturer_GetFrameSizeInCallback(OH_AudioCapturer* capturer, int32_t* frameSize)
```

**Description**

Query the frame size in callback, it is a fixed length of the buffer returned by each callback.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFrameSizeInCallback(OH_AudioCapturer* capturer, int32_t* frameSize)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFrameSizeInCallback(OH_AudioCapturer* capturer, int32_t* frameSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| int32_t\* frameSize | Pointer to a variable that will be set for the frame size. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_GetTimestamp()

```c
OH_AudioStream_Result OH_AudioCapturer_GetTimestamp(OH_AudioCapturer* capturer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)
```

**Description**

Query the the time at which a particular frame was presented

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetTimestamp(OH_AudioCapturer* capturer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetTimestamp(OH_AudioCapturer* capturer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| clockid_t clockId | [CLOCK_MONOTONIC](../../apis-third_party/c-apis/capi-time-h.md#macros) |
| int64_t\* framePosition | Pointer to a variable to receive the position. |
| int64_t\* timestamp | Pointer to a variable to receive the timestamp, unit is nanosecond. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of capturer is nullptr; 2.The param of clockId invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioCapturer_GetFramesRead()

```c
OH_AudioStream_Result OH_AudioCapturer_GetFramesRead(OH_AudioCapturer* capturer, int64_t* frames)
```

**Description**

Query the the number of frames that have been read since the stream was created.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFramesRead(OH_AudioCapturer* capturer, int64_t* frames)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFramesRead(OH_AudioCapturer* capturer, int64_t* frames)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer() |
| int64_t\* frames | Pointer to a variable that will be set for the frame count number. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_GetOverflowCount()

```c
OH_AudioStream_Result OH_AudioCapturer_GetOverflowCount(OH_AudioCapturer* capturer, uint32_t* count)
```

**Description**

Gets the overflow count on this stream.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetOverflowCount(OH_AudioCapturer* capturer, uint32_t* count)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetOverflowCount(OH_AudioCapturer* capturer, uint32_t* count)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Capturer generated by OH_AudioStreamBuilder_GenerateCapturer() |
| uint32_t\* count | Pointer to a variable that will be set for the overflow count number. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. |

### OH_AudioCapturer_OnReadDataCallback()

```c
typedef void (*OH_AudioCapturer_OnReadDataCallback)(OH_AudioCapturer* capturer, void* userData, void* audioData, int32_t audioDataSize)
```

**Description**

Called when audio data is available to read. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnReadData.

<!--Device-typedef void (*OH_AudioCapturer_OnReadDataCallback)(OH_AudioCapturer* capturer, void* userData, void* audioData, int32_t audioDataSize)--><!--Device-typedef void (*OH_AudioCapturer_OnReadDataCallback)(OH_AudioCapturer* capturer, void* userData, void* audioData, int32_t audioDataSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to the AudioCapturer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetCapturerReadDataCallback. |
| void\* audioData | Pointer to the available audio data. |
| int32_t audioDataSize | Size of the available audio data, unit is byte. |

**Reference**:

OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnReadData


### OH_AudioCapturer_OnDeviceChangeCallback()

```c
typedef void (*OH_AudioCapturer_OnDeviceChangeCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioDeviceDescriptorArray* deviceArray)
```

**Description**

Called when the input device of an AudioCapturer instance changes. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnStreamEvent.

<!--Device-typedef void (*OH_AudioCapturer_OnDeviceChangeCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioDeviceDescriptorArray* deviceArray)--><!--Device-typedef void (*OH_AudioCapturer_OnDeviceChangeCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioDeviceDescriptorArray* deviceArray)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to the AudioCapturer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetCapturerDeviceChangeCallback. |
| [OH_AudioDeviceDescriptorArray](capi-ohaudio-oh-audiodevicedescriptorarray.md)\* deviceArray | Pointer to an array of the new input devices. |

**Reference**:

OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnStreamEvent


### OH_AudioCapturer_OnInterruptCallback()

```c
typedef void (*OH_AudioCapturer_OnInterruptCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)
```

**Description**

Called when an interrupt event occurs in an AudioCapturer instance. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnInterruptEvent.

<!--Device-typedef void (*OH_AudioCapturer_OnInterruptCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)--><!--Device-typedef void (*OH_AudioCapturer_OnInterruptCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to the AudioCapturer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetCapturerInterruptCallback. |
| [OH_AudioInterrupt_ForceType](capi-native-audiostream-base-h.md#oh_audiointerrupt_forcetype) type | Type of force that causes the interrupt event. |
| [OH_AudioInterrupt_Hint](capi-native-audiostream-base-h.md#oh_audiointerrupt_hint) hint | Hint provided along with the interrupt event. |

**Reference**:

OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnInterruptEvent


### OH_AudioCapturer_OnErrorCallback()

```c
typedef void (*OH_AudioCapturer_OnErrorCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_Result error)
```

**Description**

Called when an error event occurs in an AudioCapturer instance. This function is similar to OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnError.

<!--Device-typedef void (*OH_AudioCapturer_OnErrorCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_Result error)--><!--Device-typedef void (*OH_AudioCapturer_OnErrorCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_Result error)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to the AudioCapturer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetCapturerErrorCallback. |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) error | Specific error information. |

**Reference**:

OH_AudioCapturer_Callbacks_Struct.OH_AudioCapturer_OnError


### OH_AudioCapturer_GetFastStatus()

```c
OH_AudioStream_Result OH_AudioCapturer_GetFastStatus(OH_AudioCapturer* capturer, OH_AudioStream_FastStatus* status)
```

**Description**

Gets audio capturer running status, check if it works in fast status.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFastStatus(OH_AudioCapturer* capturer, OH_AudioStream_FastStatus* status)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetFastStatus(OH_AudioCapturer* capturer, OH_AudioStream_FastStatus* status)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer. |
| [OH_AudioStream_FastStatus](capi-native-audiostream-base-h.md#oh_audiostream_faststatus)\* status | Pointer to a variable to receive the status. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) if the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) the param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) function called in invalid state, only available before release state. |

### OH_AudioCapturer_OnFastStatusChange()

```c
typedef void (*OH_AudioCapturer_OnFastStatusChange)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_FastStatus status)
```

**Description**

Callback function of fast status change event for audio capturer.

<!--Device-typedef void (*OH_AudioCapturer_OnFastStatusChange)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_FastStatus status)--><!--Device-typedef void (*OH_AudioCapturer_OnFastStatusChange)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_FastStatus status)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to an audio capturer instance for which this callback occurs. |
| void\* userData | Userdata which is passed by register. |
| [OH_AudioStream_FastStatus](capi-native-audiostream-base-h.md#oh_audiostream_faststatus) status | Current fast status. |

### OH_AudioCapturer_OnPlaybackCaptureStartCallback()

```c
typedef void (*OH_AudioCapturer_OnPlaybackCaptureStartCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_PlaybackCaptureStartState state)
```

**Description**

Callback function to get playback capture start result.

<!--Device-typedef void (*OH_AudioCapturer_OnPlaybackCaptureStartCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_PlaybackCaptureStartState state)--><!--Device-typedef void (*OH_AudioCapturer_OnPlaybackCaptureStartCallback)(OH_AudioCapturer* capturer, void* userData, OH_AudioStream_PlaybackCaptureStartState state)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Pointer to the AudioCapturer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via [OH_AudioCapturer_RequestPlaybackCaptureStart](capi-native-audiocapturer-h.md#oh_audiocapturer_requestplaybackcapturestart). |
| [OH_AudioStream_PlaybackCaptureStartState](capi-native-audiostream-base-h.md#oh_audiostream_playbackcapturestartstate) state | The final state to describe whether start request is successful. |

### OH_AudioCapturer_RequestPlaybackCaptureStart()

```c
OH_AudioStream_Result OH_AudioCapturer_RequestPlaybackCaptureStart(OH_AudioCapturer* capturer, OH_AudioCapturer_OnPlaybackCaptureStartCallback callback, void* userData)
```

**Description**

Asynchronously request to start the playback capture stream.This function is non-blocking, which means system will continue to process user authorization andstream starting when receiving the start request. And the final result will be returned by callback.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_RequestPlaybackCaptureStart(OH_AudioCapturer* capturer, OH_AudioCapturer_OnPlaybackCaptureStartCallback callback, void* userData)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_RequestPlaybackCaptureStart(OH_AudioCapturer* capturer, OH_AudioCapturer_OnPlaybackCaptureStartCallback callback, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | reference created by [OH_AudioStreamBuilder_GenerateCapturer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer) |
| [OH_AudioCapturer_OnPlaybackCaptureStartCallback](capi-native-audiocapturer-h.md#oh_audiocapturer_onplaybackcapturestartcallback) callback | Callback function used to receive the final result of start request. |
| void\* userData | Pointer to an application data structure that will be passed to the callback functions. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr or callback is invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Running and released are illegal states. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) System internal error, like audio service error. |

### OH_AudioCapturer_SetMuteHint()

```c
OH_AudioStream_Result OH_AudioCapturer_SetMuteHint(OH_AudioCapturer* capturer, bool mute)
```

**Description**

Sets recording mute state to audio system. This method is used as a hint for power optimization, it does not mute the recording stream, only affects internal processing strategy. Audio system may disable some recording effects when application notifies its muted state to system. Mute hint state can only be set when current stream is in running state.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_SetMuteHint(OH_AudioCapturer* capturer, bool mute)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_SetMuteHint(OH_AudioCapturer* capturer, bool mute)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Reference created by OH_AudioStreamBuilder_GenerateCapturer(). |
| bool mute | use true if application recording stream muted by application itself. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Operation not permitted at current state, stream is not running. |

### OH_AudioCapturer_SetIndependentAudioSessionStrategy()

```c
OH_AudioStream_Result OH_AudioCapturer_SetIndependentAudioSessionStrategy(OH_AudioCapturer* capturer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)
```

**Description**

Configure audio session strategy and behavior parameters to adjust the focus preemption policy. Each time you call this interface to set parameters, you need to call the interface [OH_AudioCapturer_Start](capi-native-audiocapturer-h.md#oh_audiocapturer_start) again for the settings to take effect.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_SetIndependentAudioSessionStrategy(OH_AudioCapturer* capturer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_SetIndependentAudioSessionStrategy(OH_AudioCapturer* capturer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | Capturer generated by OH_AudioStreamBuilder_GenerateCapturer() |
| [const OH_AudioSession_Strategy](capi-ohaudio-oh-audiosession-strategy.md)\* strategy | pointer to [OH_AudioSession_Strategy](capi-ohaudio-oh-audiosession-strategy.md) which is used to set the audio session strategy. |
| uint32_t behavior | Audio session behavior flag, which can be a single flag or a bitwise OR combination of multiple flags [OH_AudioSession_BehaviorFlags](capi-native-audio-session-base-h.md#oh_audiosession_behaviorflags). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. or [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) If the parameter is null or out of range. or [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Running and released are illegal states. |

### OH_AudioCapturer_SensitiveRecordPermitCallback()

```c
typedef void (*OH_AudioCapturer_SensitiveRecordPermitCallback)(OH_AudioCapturer* capturer, void* userData, bool isPermitted)
```

**Description**

Callback used to receive when the sensitive warning message playback for cellular call recording is finished. The application must wait for the permitted result before starting cellular call recording.

<!--Device-typedef void (*OH_AudioCapturer_SensitiveRecordPermitCallback)(OH_AudioCapturer* capturer, void* userData, bool isPermitted)--><!--Device-typedef void (*OH_AudioCapturer_SensitiveRecordPermitCallback)(OH_AudioCapturer* capturer, void* userData, bool isPermitted)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | The pointer to the [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md) object created by [OH_AudioStreamBuilder_GenerateCapturer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer). |
| void\* userData | The pointer to user data which is set in [OH_AudioStreamBuilder_SetSensitiveRecordPermitCallback](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setsensitiverecordpermitcallback). |
| bool isPermitted | Indicates whether the sensitive warning message playback is finished. If the result is true, the recording can start, otherwise the recording is not permitted. |

### OH_AudioCapturer_SetNoiseReductionMode()

```c
OH_AudioStream_Result OH_AudioCapturer_SetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode noiseReductionMode)
```

**Description**

Sets noise reduction mode for current audio capturer. The supported mode should be obtained by getSupportedNoiseReductionModes. The actual effect may vary from different audio devices, and will be invalid when there are multiple direct streams running simultaneously. The mode can only be changed in created and stopped state.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_SetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode noiseReductionMode)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_SetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode noiseReductionMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | [in] Pointer to the audio capturer created by [OH_AudioStreamBuilder_GenerateCapturer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer). |
| OH_AudioNoiseReductionMode noiseReductionMode | [in] The noise reduction mode to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | <ul> <li>[AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful.</li> <li>[AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. The param of noiseReductionMode is invalid.</li> <li>[AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Illegal state, audio capturer is in running state.</li> <li>[AUDIOSTREAM_ERROR_UNSUPPORTED_ABILITY](capi-native-audiostream-base-h.md#oh_audiostream_result) The setted mode is not supported.</li> <li>[AUDIOSTREAM_ERROR_SERVICE_DIED](capi-native-audiostream-base-h.md#oh_audiostream_result) Audio server process died.</li> </ul> |

### OH_AudioCapturer_GetNoiseReductionMode()

```c
OH_AudioStream_Result OH_AudioCapturer_GetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionMode)
```

**Description**

Gets the noise reduction mode for current audio capturer. The mode will only consider the default and setted status, audio input device and stream concurrency will not be considered.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionMode)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetNoiseReductionMode(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | [in] Pointer to the audio capturer created by [OH_AudioStreamBuilder_GenerateCapturer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer). |
| OH_AudioNoiseReductionMode\* noiseReductionMode | [out] Pointer to get the input noise reduction mode, the default value is [AUDIO_NOISE_REDUCTION_MODE_FIDELITY](capi-native-audio-common-h.md#oh_audionoisereductionmode). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | <ul> <li>[AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful.</li> <li>[AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. The param of noiseReductionMode is nullptr.</li> </ul> |

### OH_AudioCapturer_GetSupportedNoiseReductionModes()

```c
OH_AudioStream_Result OH_AudioCapturer_GetSupportedNoiseReductionModes(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionModeArray, uint32_t inModeArraySize, uint32_t *outModeArraySize)
```

**Description**

Gets all the supported noise reduction modes for current device platform. Currently the noise reduction effect is only supported when using [AUDIOSTREAM_SOURCE_TYPE_VOICE_MESSAGE](capi-native-audiostream-base-h.md#oh_audiostream_sourcetype), other supported usage may be extened later. The supported modes will only consider the audio format and device platform, audio input device and stream concurrency will not be considered.

<!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSupportedNoiseReductionModes(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionModeArray, uint32_t inModeArraySize, uint32_t *outModeArraySize)--><!--Device-OH_AudioStream_Result OH_AudioCapturer_GetSupportedNoiseReductionModes(OH_AudioCapturer* capturer, OH_AudioNoiseReductionMode* noiseReductionModeArray, uint32_t inModeArraySize, uint32_t *outModeArraySize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioCapturer](capi-ohaudio-oh-audiocapturerstruct.md)\* capturer | [in] Pointer to the audio capturer created by [OH_AudioStreamBuilder_GenerateCapturer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generatecapturer). |
| OH_AudioNoiseReductionMode\* noiseReductionModeArray | [out] Pointer to a user-allocated array to get the supported noise reduction modes, at least [AUDIO_NOISE_REDUCTION_MODE_FIDELITY](capi-native-audio-common-h.md#oh_audionoisereductionmode) is supported. |
| uint32_t inModeArraySize | [in] The allocated size of the 'noiseReductionModeArray' input parameter, it is recommanded to allocate a larger size, such as 20, to adapt the new modes in the future. |
| uint32_t \*outModeArraySize | [out] Pointer to get the actual modes size. When the supported modes size is larger than 'inModeArraySize', only part of the modes will be filled into 'noiseReductionModeArray', and the 'outModeArraySize' will be equal to 'inModeArraySize'. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | <ul> <li>[AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful.</li> <li>[AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of capturer is nullptr. The param of noiseReductionModeArray is nullptr. The param of outModeArraySize is nullptr.</li> <li>[AUDIOSTREAM_ERROR_SERVICE_DIED](capi-native-audiostream-base-h.md#oh_audiostream_result) Audio server process died.</li> </ul> |


