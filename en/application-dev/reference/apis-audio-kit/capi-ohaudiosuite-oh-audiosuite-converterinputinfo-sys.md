# OH_AudioSuite_ConverterInputInfo
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=8c95ffc324f433a5a8c298b4fc28c44c99dbc1f1 translatedAt=2026-11-30T12:47:21.165Z pushedAt=2026-12-03T08:12:33.291Z nl=1 -->

```c
typedef struct OH_AudioSuite_ConverterInputInfo {...} OH_AudioSuite_ConverterInputInfo
```

## Overview

Defines a struct for the input data of the audio converter.

**System capability:** SystemCapability.Multimedia.Audio.SuiteEngine

**Since:** 26.1.0

**System API**: This is a system API.

**Related module**: [OHAudioSuite](capi-ohaudiosuite.md)

**Header file:** [native_audio_converter.h](capi-native-audio-converter-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| const void *data | Pointer to the input audio data buffer, which points to the raw audio data. The buffer is allocated by the caller, and the specific data type is determined by the sampling format [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat). It must remain valid during the call of [OH_AudioSuite_ConverterDirectProcess](capi-native-audio-converter-h.md#oh_audiosuite_converterdirectprocess). It cannot be null.<br>**Since:** 26.1.0 |
| uint32_t size | Size of the input audio data, that is, the length of the valid data passed. It must be greater than 0 and must be an integer multiple of the minimum input data size.<br>**Since:** 26.1.0 |


