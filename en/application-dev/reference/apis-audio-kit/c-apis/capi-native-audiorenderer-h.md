# native_audiorenderer.h

## Overview

Declare audio stream related interfaces for output type.

**Library**: libohaudio.so

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Related module**: [OHAudio](capi-audio-kit-ohaudio.md)

## Summary

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer\* renderer)](#oh_audiorenderer_release) | - | Request to release the renderer stream. |
| [OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer\* renderer)](#oh_audiorenderer_start) | - | Request to start the renderer stream. |
| [OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer\* renderer)](#oh_audiorenderer_pause) | - | Request to pause the renderer stream. |
| [OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer\* renderer)](#oh_audiorenderer_stop) | - | Request to stop renderer stream. |
| [OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer\* renderer)](#oh_audiorenderer_flush) | - | Request to flush the renderer stream. |
| [OH_AudioStream_Result OH_AudioRenderer_GetCurrentState(OH_AudioRenderer\* renderer, OH_AudioStream_State\* state)](#oh_audiorenderer_getcurrentstate) | - | Query the current state of the renderer client. This function will return the renderer state without updating the state. |
| [OH_AudioStream_Result OH_AudioRenderer_GetSamplingRate(OH_AudioRenderer\* renderer, int32_t\* rate)](#oh_audiorenderer_getsamplingrate) | - | Query the sample rate value of the renderer client This function will return the renderer sample rate value without updating the state. |
| [OH_AudioStream_Result OH_AudioRenderer_GetStreamId(OH_AudioRenderer\* renderer, uint32_t\* streamId)](#oh_audiorenderer_getstreamid) | - | Query the stream id of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetChannelCount(OH_AudioRenderer\* renderer, int32_t\* channelCount)](#oh_audiorenderer_getchannelcount) | - | Query the channel count of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetSampleFormat(OH_AudioRenderer\* renderer, OH_AudioStream_SampleFormat\* sampleFormat)](#oh_audiorenderer_getsampleformat) | - | Query the sample format of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetLatencyMode(OH_AudioRenderer\* renderer, OH_AudioStream_LatencyMode\* latencyMode)](#oh_audiorenderer_getlatencymode) | - | Query the latency mode of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetRendererInfo(OH_AudioRenderer\* renderer, OH_AudioStream_Usage\* usage)](#oh_audiorenderer_getrendererinfo) | - | Query the renderer info of the renderer client. The renderer info includes [OH_AudioStream_Usage](capi-native-audiostream-base-h.md#oh_audiostream_usage) value. |
| [OH_AudioStream_Result OH_AudioRenderer_GetEncodingType(OH_AudioRenderer\* renderer, OH_AudioStream_EncodingType\* encodingType)](#oh_audiorenderer_getencodingtype) | - | Query the encoding type of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetFramesWritten(OH_AudioRenderer\* renderer, int64_t\* frames)](#oh_audiorenderer_getframeswritten) | - | Query the number of frames that have been written since the stream was created. |
| [OH_AudioStream_Result OH_AudioRenderer_GetTimestamp(OH_AudioRenderer\* renderer, clockid_t clockId, int64_t\* framePosition, int64_t\* timestamp)](#oh_audiorenderer_gettimestamp) | - | Query the time at which a particular frame was presented. It is recommended to use new api [OH_AudioRenderer_GetAudioTimestampInfo](capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) because it adapts to playback speed change, but current api does not. The increasing speed for position will not change when speed become fast. |
| [OH_AudioStream_Result OH_AudioRenderer_GetFrameSizeInCallback(OH_AudioRenderer\* renderer, int32_t\* frameSize)](#oh_audiorenderer_getframesizeincallback) | - | Query the frame size in callback, it is a fixed length that the stream want to be filled for each callback. |
| [OH_AudioStream_Result OH_AudioRenderer_GetSpeed(OH_AudioRenderer\* renderer, float\* speed)](#oh_audiorenderer_getspeed) | - | Query the playback speed of the stream client |
| [OH_AudioStream_Result OH_AudioRenderer_SetSpeed(OH_AudioRenderer\* renderer, float speed)](#oh_audiorenderer_setspeed) | - | Set the playback speed of the stream client |
| [OH_AudioStream_Result OH_AudioRenderer_SetVolume(OH_AudioRenderer\* renderer, float volume)](#oh_audiorenderer_setvolume) | - | Set volume of current renderer. |
| [OH_AudioStream_Result OH_AudioRenderer_SetVolumeWithRamp(OH_AudioRenderer\* renderer, float volume, int32_t durationMs)](#oh_audiorenderer_setvolumewithramp) | - | Changes the volume with ramp for a duration. |
| [OH_AudioStream_Result OH_AudioRenderer_GetVolume(OH_AudioRenderer\* renderer, float\* volume)](#oh_audiorenderer_getvolume) | - | Get the volume of current renderer. |
| [OH_AudioStream_Result OH_AudioRenderer_SetMarkPosition(OH_AudioRenderer\* renderer, uint32_t samplePos, OH_AudioRenderer_OnMarkReachedCallback callback, void\* userData)](#oh_audiorenderer_setmarkposition) | - | Set mark position on current renderer. Calling this function will overwrite the mark postion which has already set. |
| [OH_AudioStream_Result OH_AudioRenderer_CancelMark(OH_AudioRenderer\* renderer)](#oh_audiorenderer_cancelmark) | - | Cancel mark which has set by [OH_AudioRenderer_SetMarkPosition](capi-native-audiorenderer-h.md#oh_audiorenderer_setmarkposition). |
| [OH_AudioStream_Result OH_AudioRenderer_GetUnderflowCount(OH_AudioRenderer\* renderer, uint32_t\* count)](#oh_audiorenderer_getunderflowcount) | - | Gets the underflow count on this stream. |
| [OH_AudioStream_Result OH_AudioRenderer_GetChannelLayout(OH_AudioRenderer\* renderer, OH_AudioChannelLayout\* channelLayout)](#oh_audiorenderer_getchannellayout) | - | Query the channel layout of the renderer client. |
| [OH_AudioStream_Result OH_AudioRenderer_GetEffectMode(OH_AudioRenderer\* renderer, OH_AudioStream_AudioEffectMode\* effectMode)](#oh_audiorenderer_geteffectmode) | - | Query current audio effect mode. |
| [OH_AudioStream_Result OH_AudioRenderer_SetEffectMode(OH_AudioRenderer\* renderer, OH_AudioStream_AudioEffectMode effectMode)](#oh_audiorenderer_seteffectmode) | - | Set current audio effect mode. |
| [OH_AudioStream_Result OH_AudioRenderer_GetRendererPrivacy(OH_AudioRenderer\* renderer, OH_AudioStream_PrivacyType\* privacy)](#oh_audiorenderer_getrendererprivacy) | - | Get the privacy of this stream. |
| [OH_AudioStream_Result OH_AudioRenderer_SetSilentModeAndMixWithOthers(OH_AudioRenderer\* renderer, bool on)](#oh_audiorenderer_setsilentmodeandmixwithothers) | - | Set silent and mix with other streams for this stream. |
| [OH_AudioStream_Result OH_AudioRenderer_GetSilentModeAndMixWithOthers(OH_AudioRenderer\* renderer, bool\* on)](#oh_audiorenderer_getsilentmodeandmixwithothers) | - | Query silent and mix with other streams status for this stream. |
| [OH_AudioStream_Result OH_AudioRenderer_SetDefaultOutputDevice(OH_AudioRenderer\* renderer, OH_AudioDevice_Type deviceType)](#oh_audiorenderer_setdefaultoutputdevice) | - | Temporarily changes the current audio device This function applys on audiorenderers whose StreamUsage are STREAM_USAGE_VOICE_COMMUNICATIN/STREAM_USAGE_VIDEO_COMMUNICATION/STREAM_USAGE_VOICE_MESSAGE. Setting the device will only takes effect if no other accessory such as headphones are in use. |
| [OH_AudioStream_Result OH_AudioRenderer_GetAudioTimestampInfo(OH_AudioRenderer\* renderer, int64_t\* framePosition, int64_t\* timestamp)](#oh_audiorenderer_getaudiotimestampinfo) | - | Query the timestamp at which a particular frame was presented in clock monotonic timebase, the frame at the returned position was just committed to hardware. This is often used in video synchronization and recording stream alignment.<br> Position is 0 and timestamp is fixed until stream really runs and frame is committed. Position will also be reset while flush function is called. When a audio route change happens, like in device or output type change situations, the position may also be reset but timestamp remains monotonically increasing. So it is better to use the values until they becomes regularly after the change. This interface also adapts to playback speed change. For example, the increseing speed for position will be double for 2x speed playback.<br> For video synchronization usage, there is a best practice document for developer to refer **AV Synchronization**. |
| [typedef void (\*OH_AudioRenderer_OnInterruptCallback)(OH_AudioRenderer\* renderer, void\* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)](#oh_audiorenderer_oninterruptcallback) | OH_AudioRenderer_OnInterruptCallback | Called when an interrupt event occurs in an AudioRenderer instance. This function is similar to OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnInterruptEvent. |
| [typedef void (\*OH_AudioRenderer_OnErrorCallback)(OH_AudioRenderer\* renderer, void\* userData, OH_AudioStream_Result error)](#oh_audiorenderer_onerrorcallback) | OH_AudioRenderer_OnErrorCallback | Called when an error event occurs in an AudioRenderer instance. This function is similar to OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnError. |
| [OH_AudioStream_Result OH_AudioRenderer_GetFastStatus(OH_AudioRenderer\* renderer, OH_AudioStream_FastStatus\* status)](#oh_audiorenderer_getfaststatus) | - | Gets audio renderer running status, check if it works in fast status. |
| [typedef void (\*OH_AudioRenderer_OnFastStatusChange)(OH_AudioRenderer\* renderer, void\* userData, OH_AudioStream_FastStatus status)](#oh_audiorenderer_onfaststatuschange) | OH_AudioRenderer_OnFastStatusChange | Callback function of fast status change event for audio renderer. |
| [OH_AudioStream_Result OH_AudioRenderer_SetLoudnessGain(OH_AudioRenderer\* renderer, float loudnessGain)](#oh_audiorenderer_setloudnessgain) | - | Sets the loudness gain of current renderer. The default loudness gain is 0.0dB. The stream usage of the audio renderer must be [AUDIOSTREAM_USAGE_MUSIC](capi-native-audiostream-base-h.md#oh_audiostream_usage), [AUDIOSTREAM_USAGE_MOVIE](capi-native-audiostream-base-h.md#oh_audiostream_usage) or [AUDIOSTREAM_USAGE_AUDIOBOOK](capi-native-audiostream-base-h.md#oh_audiostream_usage). The latency mode of the audio renderer must be [AUDIOSTREAM_LATENCY_MODE_NORMAL](capi-native-audiostream-base-h.md#oh_audiostream_latencymode). If AudioRenderer is played through the high-resolution pipe, this operation is not supported. |
| [OH_AudioStream_Result OH_AudioRenderer_GetLoudnessGain(OH_AudioRenderer\* renderer, float\* loudnessGain)](#oh_audiorenderer_getloudnessgain) | - | Get the loudness gain of current renderer. |
| [typedef int32_t (\*OH_AudioRenderer_OnWriteDataCallbackAdvanced)(OH_AudioRenderer\* renderer, void\* userData, void\* audioData, int32_t audioDataSize)](#oh_audiorenderer_onwritedatacallbackadvanced) | OH_AudioRenderer_OnWriteDataCallbackAdvanced | Callback function of write data on Render.<br> Different with OH_AudioRenderer_OnWriteDataCallback, this function allows the caller to write partial data which ranges from 0 to the callback buffer size. If 0 is returned, the callback thread will sleep for a while. Otherwise, the system may callback again immediately. |
| [OH_AudioStream_Result OH_AudioRenderer_GetLatency(OH_AudioRenderer\* renderer, OH_AudioStream_LatencyType type, int32_t\* latencyMs)](#oh_audiorenderer_getlatency) | - | Gets the estimated audio latency in milliseconds for current audio route. For wireless connection audio devices cases, the latency result may not be very accurate, system just provides it for reference only. The real-time buffer status is also not taken into consideration, so it is recommended to get it only at the beginning of audio playback, and do not call th function very frequently because it may be blocked by route change. Applications should still use [OH_AudioRenderer_GetAudioTimestampInfo](capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) to handle A/V sync after audio data has been output to hardware. |
| [OH_AudioStream_Result OH_AudioRenderer_SetIndependentAudioSessionStrategy(OH_AudioRenderer\* renderer, const OH_AudioSession_Strategy\* strategy, uint32_t behavior)](#oh_audiorenderer_setindependentaudiosessionstrategy) | - | Configure audio session strategy and behavior parameters to adjust the focus preemption policy. Each time you call this interface to set parameters, you need to call the interface [OH_AudioRenderer_Start](capi-native-audiorenderer-h.md#oh_audiorenderer_start) again for the settings to take effect. |
| [OH_AudioStream_Result OH_AudioRenderer_Standby(OH_AudioRenderer\* renderer, bool on)](#oh_audiorenderer_standby) | - | Enters or exits the audio standby state. The standby state is used when there is no data for a short period of time during audio playing. For example, the streaming media is waiting for network download. After the audio channel enters the standby state, the audio channel remains unchanged. The cyclic thread that only requests data from applications pauses and does not receive proactively written data. The data that has been written to the system continues to be played. You can invoke this interface to enter the standby state only when the stream is in AUDIOFLOW_STATE_RUNNING state. The interface can be invoked to exit only when the interface is in standby state. In the standby state, you can also directly call [OH_AudioRenderer_Pause](capi-native-audiorenderer-h.md#oh_audiorenderer_pause), [OH_AudioRenderer_Stop](capi-native-audiorenderer-h.md#oh_audiorenderer_stop), [OH_AudioRenderer_Release](capi-native-audiorenderer-h.md#oh_audiorenderer_release) stops playing, but [OH_AudioRenderer_Start](capi-native-audiorenderer-h.md#oh_audiorenderer_start) cannot be called. Note that this interface does not change the state obtained through [OH_AudioRenderer_GetCurrentState](capi-native-audiorenderer-h.md#oh_audiorenderer_getcurrentstate). |

## Function description

### OH_AudioRenderer_Release()

```c
OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer* renderer)
```

**Description**

Request to release the renderer stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Release(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_Start()

```c
OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer* renderer)
```

**Description**

Request to start the renderer stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Start(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | reference created by OH_AudioStreamBuilder |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_Pause()

```c
OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer* renderer)
```

**Description**

Request to pause the renderer stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Pause(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_Stop()

```c
OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer* renderer)
```

**Description**

Request to stop renderer stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Stop(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_Flush()

```c
OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer* renderer)
```

**Description**

Request to flush the renderer stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Flush(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_GetCurrentState()

```c
OH_AudioStream_Result OH_AudioRenderer_GetCurrentState(OH_AudioRenderer* renderer, OH_AudioStream_State* state)
```

**Description**

Query the current state of the renderer client.This function will return the renderer state without updating the state.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetCurrentState(OH_AudioRenderer* renderer, OH_AudioStream_State* state)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetCurrentState(OH_AudioRenderer* renderer, OH_AudioStream_State* state)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_State](capi-native-audiostream-base-h.md#oh_audiostream_state)\* state | Pointer to a variable that will be set for the state value. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetSamplingRate()

```c
OH_AudioStream_Result OH_AudioRenderer_GetSamplingRate(OH_AudioRenderer* renderer, int32_t* rate)
```

**Description**

Query the sample rate value of the renderer clientThis function will return the renderer sample rate value without updating the state.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSamplingRate(OH_AudioRenderer* renderer, int32_t* rate)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSamplingRate(OH_AudioRenderer* renderer, int32_t* rate)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| int32_t\* rate | Pointer to a variable that will be set for the sampling rate. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetStreamId()

```c
OH_AudioStream_Result OH_AudioRenderer_GetStreamId(OH_AudioRenderer* renderer, uint32_t* streamId)
```

**Description**

Query the stream id of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetStreamId(OH_AudioRenderer* renderer, uint32_t* streamId)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetStreamId(OH_AudioRenderer* renderer, uint32_t* streamId)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| uint32_t\* streamId | Pointer to a variable that will be set for the stream id. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetChannelCount()

```c
OH_AudioStream_Result OH_AudioRenderer_GetChannelCount(OH_AudioRenderer* renderer, int32_t* channelCount)
```

**Description**

Query the channel count of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetChannelCount(OH_AudioRenderer* renderer, int32_t* channelCount)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetChannelCount(OH_AudioRenderer* renderer, int32_t* channelCount)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| int32_t\* channelCount | Pointer to a variable that will be set for the channel count. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetSampleFormat()

```c
OH_AudioStream_Result OH_AudioRenderer_GetSampleFormat(OH_AudioRenderer* renderer, OH_AudioStream_SampleFormat* sampleFormat)
```

**Description**

Query the sample format of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSampleFormat(OH_AudioRenderer* renderer, OH_AudioStream_SampleFormat* sampleFormat)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSampleFormat(OH_AudioRenderer* renderer, OH_AudioStream_SampleFormat* sampleFormat)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_SampleFormat](capi-native-audiostream-base-h.md#oh_audiostream_sampleformat)\* sampleFormat | Pointer to a variable that will be set for the sample format. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetLatencyMode()

```c
OH_AudioStream_Result OH_AudioRenderer_GetLatencyMode(OH_AudioRenderer* renderer, OH_AudioStream_LatencyMode* latencyMode)
```

**Description**

Query the latency mode of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLatencyMode(OH_AudioRenderer* renderer, OH_AudioStream_LatencyMode* latencyMode)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLatencyMode(OH_AudioRenderer* renderer, OH_AudioStream_LatencyMode* latencyMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_LatencyMode](capi-native-audiostream-base-h.md#oh_audiostream_latencymode)\* latencyMode | Pointer to a variable that will be set for the latency mode. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetRendererInfo()

```c
OH_AudioStream_Result OH_AudioRenderer_GetRendererInfo(OH_AudioRenderer* renderer, OH_AudioStream_Usage* usage)
```

**Description**

Query the renderer info of the renderer client.The renderer info includes [OH_AudioStream_Usage](capi-native-audiostream-base-h.md#oh_audiostream_usage) value.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetRendererInfo(OH_AudioRenderer* renderer, OH_AudioStream_Usage* usage)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetRendererInfo(OH_AudioRenderer* renderer, OH_AudioStream_Usage* usage)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_Usage](capi-native-audiostream-base-h.md#oh_audiostream_usage)\* usage | Pointer to a variable that will be set for the stream usage. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetEncodingType()

```c
OH_AudioStream_Result OH_AudioRenderer_GetEncodingType(OH_AudioRenderer* renderer, OH_AudioStream_EncodingType* encodingType)
```

**Description**

Query the encoding type of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetEncodingType(OH_AudioRenderer* renderer, OH_AudioStream_EncodingType* encodingType)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetEncodingType(OH_AudioRenderer* renderer, OH_AudioStream_EncodingType* encodingType)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_EncodingType](capi-native-audiostream-base-h.md#oh_audiostream_encodingtype)\* encodingType | Pointer to a variable that will be set for the encoding type. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetFramesWritten()

```c
OH_AudioStream_Result OH_AudioRenderer_GetFramesWritten(OH_AudioRenderer* renderer, int64_t* frames)
```

**Description**

Query the number of frames that have been written since the stream was created.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFramesWritten(OH_AudioRenderer* renderer, int64_t* frames)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFramesWritten(OH_AudioRenderer* renderer, int64_t* frames)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| int64_t\* frames | Pointer to a variable that will be set for the frame count number. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetTimestamp()

```c
OH_AudioStream_Result OH_AudioRenderer_GetTimestamp(OH_AudioRenderer* renderer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)
```

**Description**

Query the time at which a particular frame was presented.It is recommended to use new api [OH_AudioRenderer_GetAudioTimestampInfo](capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo)because it adapts to playback speed change, but current api does not. Theincreasing speed for position will not change when speed become fast.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetTimestamp(OH_AudioRenderer* renderer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetTimestamp(OH_AudioRenderer* renderer, clockid_t clockId, int64_t* framePosition, int64_t* timestamp)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| clockid_t clockId | [CLOCK_MONOTONIC](../../apis-third_party/c-apis/capi-time-h.md#macros) |
| int64_t\* framePosition | Pointer to a variable to receive the position. |
| int64_t\* timestamp | Pointer to a variable to receive the timestamp, unit is nanosecond. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of clockId invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. |

### OH_AudioRenderer_GetFrameSizeInCallback()

```c
OH_AudioStream_Result OH_AudioRenderer_GetFrameSizeInCallback(OH_AudioRenderer* renderer, int32_t* frameSize)
```

**Description**

Query the frame size in callback, it is a fixed length that the stream want to be filled for each callback.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFrameSizeInCallback(OH_AudioRenderer* renderer, int32_t* frameSize)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFrameSizeInCallback(OH_AudioRenderer* renderer, int32_t* frameSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| int32_t\* frameSize | Pointer to a variable that will be set for the frame size. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetSpeed()

```c
OH_AudioStream_Result OH_AudioRenderer_GetSpeed(OH_AudioRenderer* renderer, float* speed)
```

**Description**

Query the playback speed of the stream client

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSpeed(OH_AudioRenderer* renderer, float* speed)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSpeed(OH_AudioRenderer* renderer, float* speed)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| float\* speed | Pointer to a variable to receive the playback speed. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_SetSpeed()

```c
OH_AudioStream_Result OH_AudioRenderer_SetSpeed(OH_AudioRenderer* renderer, float speed)
```

**Description**

Set the playback speed of the stream client

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetSpeed(OH_AudioRenderer* renderer, float speed)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetSpeed(OH_AudioRenderer* renderer, float speed)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| float speed | The playback speed, from 0.25 to 4.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_SetVolume()

```c
OH_AudioStream_Result OH_AudioRenderer_SetVolume(OH_AudioRenderer* renderer, float volume)
```

**Description**

Set volume of current renderer.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetVolume(OH_AudioRenderer* renderer, float volume)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetVolume(OH_AudioRenderer* renderer, float volume)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| float volume | Volume to set which changes from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of volume invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) An system error has occurred. |

### OH_AudioRenderer_SetVolumeWithRamp()

```c
OH_AudioStream_Result OH_AudioRenderer_SetVolumeWithRamp(OH_AudioRenderer* renderer, float volume, int32_t durationMs)
```

**Description**

Changes the volume with ramp for a duration.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetVolumeWithRamp(OH_AudioRenderer* renderer, float volume, int32_t durationMs)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetVolumeWithRamp(OH_AudioRenderer* renderer, float volume, int32_t durationMs)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| float volume | Volume to set which changes from 0.0 to 1.0. |
| int32_t durationMs | Duration for volume ramp, in millisecond. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of volume invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) An system error has occurred. |

### OH_AudioRenderer_GetVolume()

```c
OH_AudioStream_Result OH_AudioRenderer_GetVolume(OH_AudioRenderer* renderer, float* volume)
```

**Description**

Get the volume of current renderer.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetVolume(OH_AudioRenderer* renderer, float* volume)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetVolume(OH_AudioRenderer* renderer, float* volume)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| float\* volume | Pointer to a variable to receive the volume. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of volume is nullptr. |

### OH_AudioRenderer_SetMarkPosition()

```c
OH_AudioStream_Result OH_AudioRenderer_SetMarkPosition(OH_AudioRenderer* renderer, uint32_t samplePos, OH_AudioRenderer_OnMarkReachedCallback callback, void* userData)
```

**Description**

Set mark position on current renderer. Calling this function will overwrite the mark postion which has already set.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetMarkPosition(OH_AudioRenderer* renderer, uint32_t samplePos, OH_AudioRenderer_OnMarkReachedCallback callback, void* userData)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetMarkPosition(OH_AudioRenderer* renderer, uint32_t samplePos, OH_AudioRenderer_OnMarkReachedCallback callback, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| uint32_t samplePos | Mark position in samples. |
| [OH_AudioRenderer_OnMarkReachedCallback](capi-native-audiostream-base-h.md#oh_audiorenderer_onmarkreachedcallback) callback | Callback used when the samplePos has reached. |
| void\* userData | User data which is passed by user. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of samplePos invalid. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Execution status exception. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) An system error has occurred. |

### OH_AudioRenderer_CancelMark()

```c
OH_AudioStream_Result OH_AudioRenderer_CancelMark(OH_AudioRenderer* renderer)
```

**Description**

Cancel mark which has set by [OH_AudioRenderer_SetMarkPosition](capi-native-audiorenderer-h.md#oh_audiorenderer_setmarkposition).

<!--Device-OH_AudioStream_Result OH_AudioRenderer_CancelMark(OH_AudioRenderer* renderer)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_CancelMark(OH_AudioRenderer* renderer)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetUnderflowCount()

```c
OH_AudioStream_Result OH_AudioRenderer_GetUnderflowCount(OH_AudioRenderer* renderer, uint32_t* count)
```

**Description**

Gets the underflow count on this stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetUnderflowCount(OH_AudioRenderer* renderer, uint32_t* count)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetUnderflowCount(OH_AudioRenderer* renderer, uint32_t* count)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| uint32_t\* count | Pointer to a variable to receive the underflow count number. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of count is nullptr. |

### OH_AudioRenderer_GetChannelLayout()

```c
OH_AudioStream_Result OH_AudioRenderer_GetChannelLayout(OH_AudioRenderer* renderer, OH_AudioChannelLayout* channelLayout)
```

**Description**

Query the channel layout of the renderer client.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetChannelLayout(OH_AudioRenderer* renderer, OH_AudioChannelLayout* channelLayout)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetChannelLayout(OH_AudioRenderer* renderer, OH_AudioChannelLayout* channelLayout)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioChannelLayout](../../apis-avcodec-kit/c-apis/capi-native-audio-channel-layout-h.md#oh_audiochannellayout)\* channelLayout | Pointer to a variable to receive the channel layout |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetEffectMode()

```c
OH_AudioStream_Result OH_AudioRenderer_GetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode* effectMode)
```

**Description**

Query current audio effect mode.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode* effectMode)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode* effectMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_AudioEffectMode](capi-native-audiostream-base-h.md#oh_audiostream_audioeffectmode)\* effectMode | Pointer to a variable to receive current audio effect mode |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_SetEffectMode()

```c
OH_AudioStream_Result OH_AudioRenderer_SetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode effectMode)
```

**Description**

Set current audio effect mode.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode effectMode)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetEffectMode(OH_AudioRenderer* renderer, OH_AudioStream_AudioEffectMode effectMode)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_AudioEffectMode](capi-native-audiostream-base-h.md#oh_audiostream_audioeffectmode) effectMode | Audio effect mode that will be set for the stream |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_GetRendererPrivacy()

```c
OH_AudioStream_Result OH_AudioRenderer_GetRendererPrivacy(OH_AudioRenderer* renderer, OH_AudioStream_PrivacyType* privacy)
```

**Description**

Get the privacy of this stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetRendererPrivacy(OH_AudioRenderer* renderer, OH_AudioStream_PrivacyType* privacy)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetRendererPrivacy(OH_AudioRenderer* renderer, OH_AudioStream_PrivacyType* privacy)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioStream_PrivacyType](capi-native-audiostream-base-h.md#oh_audiostream_privacytype)\* privacy | Pointer to a variable which receives the results. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) The param of renderer is nullptr. |

### OH_AudioRenderer_SetSilentModeAndMixWithOthers()

```c
OH_AudioStream_Result OH_AudioRenderer_SetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool on)
```

**Description**

Set silent and mix with other streams for this stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool on)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool on)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| bool on | The silent and mix with other streams mode. true: set the silent mode and mix with other streams. false: unset the silent mode, current stream will trigger the audio focus internally. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | result code for this function. [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) succeed in setting to the silent and mix with other streams. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) this stream is not allowed to set/unset the silent mode. |

### OH_AudioRenderer_GetSilentModeAndMixWithOthers()

```c
OH_AudioStream_Result OH_AudioRenderer_GetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool* on)
```

**Description**

Query silent and mix with other streams status for this stream.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool* on)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetSilentModeAndMixWithOthers(OH_AudioRenderer* renderer, bool* on)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| bool\* on | Pointer to the silent and mix with other streams status. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | result code for this function. [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) succeed in getting silent and mix with other streams status [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) system error when calling this function. |

### OH_AudioRenderer_SetDefaultOutputDevice()

```c
OH_AudioStream_Result OH_AudioRenderer_SetDefaultOutputDevice(OH_AudioRenderer* renderer, OH_AudioDevice_Type deviceType)
```

**Description**

Temporarily changes the current audio device This function applys on audiorenderers whose StreamUsage are STREAM_USAGE_VOICE_COMMUNICATIN/STREAM_USAGE_VIDEO_COMMUNICATION/STREAM_USAGE_VOICE_MESSAGE. Setting the device will only takes effect if no other accessory such as headphones are in use.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetDefaultOutputDevice(OH_AudioRenderer* renderer, OH_AudioDevice_Type deviceType)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetDefaultOutputDevice(OH_AudioRenderer* renderer, OH_AudioDevice_Type deviceType)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Renderer generated by OH_AudioStreamBuilder_GenerateRenderer() |
| [OH_AudioDevice_Type](capi-native-audio-device-base-h.md#oh_audiodevice_type) deviceType | The target device. The available deviceTypes are: EARPIECE: Built-in earpiece SPEAKER: Built-in speaker DEFAULT: System default output device |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | result code for this function. [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) succeed in setting the default output device [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of deviceType is not valid [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) This audiorenderer can not reset the output device [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) system error when calling this function. |

### OH_AudioRenderer_GetAudioTimestampInfo()

```c
OH_AudioStream_Result OH_AudioRenderer_GetAudioTimestampInfo(OH_AudioRenderer* renderer, int64_t* framePosition, int64_t* timestamp)
```

**Description**

Query the timestamp at which a particular frame was presented in clock monotonic timebase, the frame at the returned position was just committed to hardware. This is often used in video synchronization and recording stream alignment.<br> Position is 0 and timestamp is fixed until stream really runs and frame is committed. Position will also be reset while flush function is called. When a audio route change happens, like in device or output type change situations, the position may also be reset but timestamp remains monotonically increasing. So it is better to use the values until they becomes regularly after the change. This interface also adapts to playback speed change. For example, the increseing speed for position will be double for 2x speed playback.<br> For video synchronization usage, there is a best practice document for developer to refer **AV Synchronization**.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetAudioTimestampInfo(OH_AudioRenderer* renderer, int64_t* framePosition, int64_t* timestamp)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetAudioTimestampInfo(OH_AudioRenderer* renderer, int64_t* framePosition, int64_t* timestamp)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer() |
| int64_t\* framePosition | Pointer to a variable to receive the position |
| int64_t\* timestamp | Pointer to a variable to receive the timestamp |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of framePosition or timestamp is nullptr; [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.Only running state is legal for getting audio timestamp. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.Crash or blocking occurs in system process. 2.Other unexpected error from internal system. |

### OH_AudioRenderer_OnInterruptCallback()

```c
typedef void (*OH_AudioRenderer_OnInterruptCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)
```

**Description**

Called when an interrupt event occurs in an AudioRenderer instance. This function is similar to OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnInterruptEvent.

<!--Device-typedef void (*OH_AudioRenderer_OnInterruptCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)--><!--Device-typedef void (*OH_AudioRenderer_OnInterruptCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Pointer to the AudioRenderer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetRendererInterruptCallback. |
| [OH_AudioInterrupt_ForceType](capi-native-audiostream-base-h.md#oh_audiointerrupt_forcetype) type | Type of force that causes the interrupt event. |
| [OH_AudioInterrupt_Hint](capi-native-audiostream-base-h.md#oh_audiointerrupt_hint) hint | Hint provided along with the interrupt event. |

**Reference**:

OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnInterruptEvent


### OH_AudioRenderer_OnErrorCallback()

```c
typedef void (*OH_AudioRenderer_OnErrorCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_Result error)
```

**Description**

Called when an error event occurs in an AudioRenderer instance. This function is similar to OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnError.

<!--Device-typedef void (*OH_AudioRenderer_OnErrorCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_Result error)--><!--Device-typedef void (*OH_AudioRenderer_OnErrorCallback)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_Result error)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Pointer to the AudioRenderer instance that triggers the callback. |
| void\* userData | Pointer to the user data passed when setting the callback via OH_AudioStreamBuilder_SetRendererErrorCallback. |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) error | Specific error information. |

**Reference**:

OH_AudioRenderer_Callbacks_Struct.OH_AudioRenderer_OnError


### OH_AudioRenderer_GetFastStatus()

```c
OH_AudioStream_Result OH_AudioRenderer_GetFastStatus(OH_AudioRenderer* renderer, OH_AudioStream_FastStatus* status)
```

**Description**

Gets audio renderer running status, check if it works in fast status.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFastStatus(OH_AudioRenderer* renderer, OH_AudioStream_FastStatus* status)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetFastStatus(OH_AudioRenderer* renderer, OH_AudioStream_FastStatus* status)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Reference created by OH_AudioStreamBuilder_GenerateRenderer. |
| [OH_AudioStream_FastStatus](capi-native-audiostream-base-h.md#oh_audiostream_faststatus)\* status | Pointer to a variable to receive the status. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) if the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) the param of renderer is nullptr. [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) function called in invalid state, only available before release state. |

### OH_AudioRenderer_OnFastStatusChange()

```c
typedef void (*OH_AudioRenderer_OnFastStatusChange)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_FastStatus status)
```

**Description**

Callback function of fast status change event for audio renderer.

<!--Device-typedef void (*OH_AudioRenderer_OnFastStatusChange)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_FastStatus status)--><!--Device-typedef void (*OH_AudioRenderer_OnFastStatusChange)(OH_AudioRenderer* renderer, void* userData, OH_AudioStream_FastStatus status)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | Pointer to an audio renderer instance for which this callback occurs. |
| void\* userData | Userdata which is passed by register. |
| [OH_AudioStream_FastStatus](capi-native-audiostream-base-h.md#oh_audiostream_faststatus) status | Current fast status. |

### OH_AudioRenderer_SetLoudnessGain()

```c
OH_AudioStream_Result OH_AudioRenderer_SetLoudnessGain(OH_AudioRenderer* renderer, float loudnessGain)
```

**Description**

Sets the loudness gain of current renderer. The default loudness gain is 0.0dB. The stream usage of the audio renderer must be [AUDIOSTREAM_USAGE_MUSIC](capi-native-audiostream-base-h.md#oh_audiostream_usage), [AUDIOSTREAM_USAGE_MOVIE](capi-native-audiostream-base-h.md#oh_audiostream_usage) or [AUDIOSTREAM_USAGE_AUDIOBOOK](capi-native-audiostream-base-h.md#oh_audiostream_usage). The latency mode of the audio renderer must be [AUDIOSTREAM_LATENCY_MODE_NORMAL](capi-native-audiostream-base-h.md#oh_audiostream_latencymode). If AudioRenderer is played through the high-resolution pipe, this operation is not supported.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetLoudnessGain(OH_AudioRenderer* renderer, float loudnessGain)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetLoudnessGain(OH_AudioRenderer* renderer, float loudnessGain)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | AudioRender created by OH_AudioStreamBuilder_GenerateRenderer() |
| float loudnessGain | Loudness gain to set which changes from -90.0 to 24.0, expressing in dB. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr or not supported to set gain; 2.The param of loudnessGain is invalid. |

### OH_AudioRenderer_GetLoudnessGain()

```c
OH_AudioStream_Result OH_AudioRenderer_GetLoudnessGain(OH_AudioRenderer* renderer, float* loudnessGain)
```

**Description**

Get the loudness gain of current renderer.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLoudnessGain(OH_AudioRenderer* renderer, float* loudnessGain)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLoudnessGain(OH_AudioRenderer* renderer, float* loudnessGain)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | AudioRender created by OH_AudioStreamBuilder_GenerateRenderer() |
| float\* loudnessGain | Pointer to a variable to receive the loudness gain, unit is dB. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result): 1.The param of renderer is nullptr; 2.The param of loudnessGain is nullptr. |

### OH_AudioRenderer_OnWriteDataCallbackAdvanced()

```c
typedef int32_t (*OH_AudioRenderer_OnWriteDataCallbackAdvanced)(OH_AudioRenderer* renderer, void* userData, void* audioData, int32_t audioDataSize)
```

**Description**

Callback function of write data on Render.<br> Different with OH_AudioRenderer_OnWriteDataCallback, this function allows the caller to write partial data which ranges from 0 to the callback buffer size. If 0 is returned, the callback thread will sleep for a while. Otherwise, the system may callback again immediately.

<!--Device-typedef int32_t (*OH_AudioRenderer_OnWriteDataCallbackAdvanced)(OH_AudioRenderer* renderer, void* userData, void* audioData, int32_t audioDataSize)--><!--Device-typedef int32_t (*OH_AudioRenderer_OnWriteDataCallbackAdvanced)(OH_AudioRenderer* renderer, void* userData, void* audioData, int32_t audioDataSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | AudioRenderer where this callback occurs. |
| void\* userData | User data which is passed by user. |
| void\* audioData | Audio data pointer, where user should fill in audio data. |
| int32_t audioDataSize | Size of audio data that user should fill in, unit is byte. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Length of the valid data that has written into audioData buffer. The return value must be in range of [0, audioDataSize]. If the return value is less than 0, the system changes it to 0. And, if the return value is greater than audioDataSize, the system changes it to audioDataSize. Note that the length of the returned buffer must be an integer multiple of the length of the single sample data. For example, for 2 channels and S16 format audio data, it must be an integer multiple of 4(2*16/8). Otherwise, it may cause noise during playback. |

**Reference**:

[OH_AudioRenderer_OnWriteDataCallback](capi-native-audiostream-base-h.md#oh_audiorenderer_onwritedatacallback)


### OH_AudioRenderer_GetLatency()

```c
OH_AudioStream_Result OH_AudioRenderer_GetLatency(OH_AudioRenderer* renderer, OH_AudioStream_LatencyType type, int32_t* latencyMs)
```

**Description**

Gets the estimated audio latency in milliseconds for current audio route. For wireless connection audio devices cases, the latency result may not be very accurate, system just provides it for reference only. The real-time buffer status is also not taken into consideration, so it is recommended to get it only at the beginning of audio playback, and do not call th function very frequently because it may be blocked by route change. Applications should still use [OH_AudioRenderer_GetAudioTimestampInfo](capi-native-audiorenderer-h.md#oh_audiorenderer_getaudiotimestampinfo) to handle A/V sync after audio data has been output to hardware.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLatency(OH_AudioRenderer* renderer, OH_AudioStream_LatencyType type, int32_t* latencyMs)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_GetLatency(OH_AudioRenderer* renderer, OH_AudioStream_LatencyType type, int32_t* latencyMs)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | AudioRenderer created by OH_AudioStreamBuilder_GenerateRenderer(). |
| [OH_AudioStream_LatencyType](capi-native-audiostream-base-h.md#oh_audiostream_latencytype) type | Type of audio latency to get. |
| int32_t\* latencyMs | Pointer to a variable to receive the latency in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | Function result code: [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) 1.The param of renderer is nullptr. 2.The param of latencyMs is nullptr. 3.The param of type is invalid value. [AUDIOSTREAM_ERROR_SYSTEM](capi-native-audiostream-base-h.md#oh_audiostream_result) System internal error, like audio service error. |

### OH_AudioRenderer_SetIndependentAudioSessionStrategy()

```c
OH_AudioStream_Result OH_AudioRenderer_SetIndependentAudioSessionStrategy(OH_AudioRenderer* renderer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)
```

**Description**

Configure audio session strategy and behavior parameters to adjust the focus preemption policy. Each time you call this interface to set parameters, you need to call the interface [OH_AudioRenderer_Start](capi-native-audiorenderer-h.md#oh_audiorenderer_start) again for the settings to take effect.

<!--Device-OH_AudioStream_Result OH_AudioRenderer_SetIndependentAudioSessionStrategy(OH_AudioRenderer* renderer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_SetIndependentAudioSessionStrategy(OH_AudioRenderer* renderer, const OH_AudioSession_Strategy* strategy, uint32_t behavior)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | AudioRenderer created by OH_AudioStreamBuilder_GenerateRenderer(). |
| [const OH_AudioSession_Strategy](capi-ohaudio-oh-audiosession-strategy.md)\* strategy | pointer to [OH_AudioSession_Strategy](capi-ohaudio-oh-audiosession-strategy.md) which is used to set the audio session strategy. |
| uint32_t behavior | Audio session behavior flag, which can be a single flag or a bitwise OR combination of multiple flags [OH_AudioSession_BehaviorFlags](capi-native-audio-session-base-h.md#oh_audiosession_behaviorflags). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | [AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) If the execution is successful. or [AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) If the parameter is null or out of range. or [AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) Running and released are illegal states. |

### OH_AudioRenderer_Standby()

```c
OH_AudioStream_Result OH_AudioRenderer_Standby(OH_AudioRenderer* renderer, bool on)
```

**Description**

Enters or exits the audio standby state.The standby state is used when there is no data for a short period of time during audio playing.For example, the streaming media is waiting for network download.After the audio channel enters the standby state, the audio channel remains unchanged.The cyclic thread that only requests data from applications pauses and does not receive proactively written data.The data that has been written to the system continues to be played.You can invoke this interface to enter the standby state only when the stream is in AUDIOFLOW_STATE_RUNNINGstate. The interface can be invoked to exit only when the interface is in standby state.In the standby state, you can also directly call [OH_AudioRenderer_Pause](capi-native-audiorenderer-h.md#oh_audiorenderer_pause), [OH_AudioRenderer_Stop](capi-native-audiorenderer-h.md#oh_audiorenderer_stop),[OH_AudioRenderer_Release](capi-native-audiorenderer-h.md#oh_audiorenderer_release) stops playing, but [OH_AudioRenderer_Start](capi-native-audiorenderer-h.md#oh_audiorenderer_start) cannot be called.Note that this interface does not change the state obtained through [OH_AudioRenderer_GetCurrentState](capi-native-audiorenderer-h.md#oh_audiorenderer_getcurrentstate).

<!--Device-OH_AudioStream_Result OH_AudioRenderer_Standby(OH_AudioRenderer* renderer, bool on)--><!--Device-OH_AudioStream_Result OH_AudioRenderer_Standby(OH_AudioRenderer* renderer, bool on)-End-->

**System capability**: SystemCapability.Multimedia.Audio.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioRenderer](capi-ohaudio-oh-audiorendererstruct.md)\* renderer | [in] Point to the audio renderer created by [OH_AudioStreamBuilder_GenerateRenderer](capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_generaterenderer). |
| bool on | [in] Enter or exit the waiting state. The options are as follows: true: enter; false: exit. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_AudioStream_Result](capi-native-audiostream-base-h.md#oh_audiostream_result) | <ul> <li>[AUDIOSTREAM_SUCCESS](capi-native-audiostream-base-h.md#oh_audiostream_result) interface is successfully invoked. </li> <li>[AUDIOSTREAM_ERROR_INVALID_PARAM](capi-native-audiostream-base-h.md#oh_audiostream_result) builder parameter is a null pointer. </li> <li>[AUDIOSTREAM_ERROR_ILLEGAL_STATE](capi-native-audiostream-base-h.md#oh_audiostream_result) 1. is not in the running state. 2. Exit cannot be called in non-standby state. </li> </ul> |


