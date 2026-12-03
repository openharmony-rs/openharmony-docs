# OH_AudioSuite_ConverterOutputInfo
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=a4469329818dc944bb60d08510034de1ec51630d translatedAt=2026-11-30T12:47:41.346Z pushedAt=2026-12-03T08:17:42.478Z nl=1 -->

```c
typedef struct OH_AudioSuite_ConverterOutputInfo {...} OH_AudioSuite_ConverterOutputInfo
```

## Overview

Defines a struct for the output data of the audio converter. This struct is used to receive audio data converted in direct processing mode. Direct processing mode indicates that conversion is performed by directly passing input data (non-callback mode).

**System capability:** SystemCapability.Multimedia.Audio.SuiteEngine

**Since:** 26.1.0

**System API**: This is a system API.

**Related module**: [OHAudioSuite](capi-ohaudiosuite.md)

**Header file:** [native_audio_converter.h](capi-native-audio-converter-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| void *data | Pointer to the output audio data buffer, which is allocated by the caller. The conversion result is written to this buffer. The specific data type is determined by the sample format [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat). It must remain valid during the call of [OH_AudioSuite_ConverterDirectProcess](capi-native-audio-converter-h.md#oh_audiosuite_converterdirectprocess). It cannot be null.<br>**Since:** 26.1.0 |
| uint32_t size | Output buffer capacity, in bytes, which must be greater than 0.<br>**Since:** 26.1.0 |
| uint32_t writeSize | [put] Size of data actually written to the output buffer. It does not need to be initialized before the call. No content is written when the call fails.<br>**Since:** 26.1.0 |


