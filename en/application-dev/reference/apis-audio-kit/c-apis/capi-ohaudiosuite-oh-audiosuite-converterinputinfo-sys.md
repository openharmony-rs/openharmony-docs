# OH_AudioSuite_ConverterInputInfo(System API)

```c
typedef struct OH_AudioSuite_ConverterInputInfo {...} OH_AudioSuite_ConverterInputInfo
```

## Overview

Defines the input data struct of the audio converter.

<!--Device-struct OH_AudioSuite_ConverterInputInfo {...}--><!--Device-struct OH_AudioSuite_ConverterInputInfo {...}-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.1.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

**Header file**: [native_audio_converter.h(System API)](capi-native-audio-converter-h-sys.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| const void \*data | Pointer to the input audio data buffer, pointing to the original audio data. The buffer is allocated by the caller. The data type is specified by [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat). This pointer must remain valid when [OH_AudioSuite_ConverterDirectProcess](capi-native-audio-converter-h-sys.md#oh_audiosuite_converterdirectprocess) is called. The value cannot be null.<br>**Since**: 26.1.0<br><!--Device-const void *data--><!--Device-const void *data-End--> |
| uint32_t size | Capacity of the input buffer, in bytes. The value must be greater than 0.<br>**Since**: 26.1.0<br><!--Device-uint32_t size--><!--Device-uint32_t size-End--> |


