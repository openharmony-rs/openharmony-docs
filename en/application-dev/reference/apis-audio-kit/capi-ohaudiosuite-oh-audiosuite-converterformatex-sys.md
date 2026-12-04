# OH_AudioSuite_ConverterFormatEx
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @xxngwang-->
<!--Designer: @jay-liusong-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=093d5723df92fb3361293bd846ed8651eb57b1ef translatedAt=2026-11-30T12:46:45.303Z pushedAt=2026-12-03T08:11:00.932Z nl=1 -->

```c
typedef struct OH_AudioSuite_ConverterFormatEx {...} OH_AudioSuite_ConverterFormatEx
```

## Overview

Defines a struct for the format information of the extended audio converter. The sampling rate must be an integer multiple of 10 Hz within the range of [8000Hz, 5644800Hz] or 11025 Hz.

**System capability:** SystemCapability.Multimedia.Audio.SuiteEngine

**Since:** 26.1.0

**System API**: This is a system API.

**Related module**: [OHAudioSuite](capi-ohaudiosuite.md)

**Header file:** [native_audio_converter.h](capi-native-audio-converter-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| [OH_Audio_EncodingType](capi-native-audio-suite-base-h.md#oh_audio_encodingtype) encodingType | Audio encoding format. The value is an enum value in **OH_Audio_EncodingType**.<br>**Since:** 26.1.0 |
| int32_t samplingRate | Audio sampling rate, in Hz. The sampling rate must be an integer multiple of 10 Hz within the range of [8000Hz, 5644800Hz] or 11025 Hz.<br>**Since:** 26.1.0 |
| [OH_AudioChannelLayout](../../reference/apis-avcodec-kit/capi-native-audio-channel-layout-h.md#oh_audiochannellayout) channelLayout | Audio channel layout. The options are as follows:<ul><li>**`CH_LAYOUT_MONO`**: 1 channel.</li><li>**`CH_LAYOUT_STEREO`**/**`CH_LAYOUT_STEREO_DOWNMIX`**: 2 channels.</li><li>**`CH_LAYOUT_2POINT1`**/**`CH_LAYOUT_3POINT0`**/**`CH_LAYOUT_SURROUND`**: 3 channels. </li><li>**`CH_LAYOUT_3POINT1`**/**`CH_LAYOUT_4POINT0`**/**`CH_LAYOUT_QUAD`**/**`CH_LAYOUT_QUAD_SIDE`**/**`CH_LAYOUT_2POINT0POINT2`**: 4 channels. </li><li> **`CH_LAYOUT_4POINT1`**/**`CH_LAYOUT_5POINT0`**/**`CH_LAYOUT_5POINT0_BACK`**/**`CH_LAYOUT_2POINT1POINT2`**/**`CH_LAYOUT_3POINT0POINT2`**: 5 channels.</li><li> **`CH_LAYOUT_5POINT1`**/**`CH_LAYOUT_5POINT1_BACK`**/**`CH_LAYOUT_6POINT0`**/**`CH_LAYOUT_3POINT1POINT2`**/**`CH_LAYOUT_6POINT0_FRONT`**/**`CH_LAYOUT_HEXAGONAL`**: 6 channels.</li><li>**`CH_LAYOUT_6POINT1`**/**`CH_LAYOUT_6POINT1_BACK`**/**`CH_LAYOUT_6POINT1_FRONT`**/**`CH_LAYOUT_7POINT0`**/**`CH_LAYOUT_7POINT0_FRONT`**: 7 channels.</li><li>**`CH_LAYOUT_7POINT1`**/**`CH_LAYOUT_OCTAGONAL`**/**`CH_LAYOUT_5POINT1POINT2`**/**`CH_LAYOUT_7POINT1_WIDE`**/**`CH_LAYOUT_7POINT1_WIDE_BACK`**: 8 channels.</li></ul>**Since:** 26.1.0 |
| [OH_Audio_SampleFormat](capi-native-audio-suite-base-h.md#oh_audio_sampleformat) sampleFormat | Audio sample format.<br>**Since:** 26.1.0 |

