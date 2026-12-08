# OH_Audio_NoiseReductionModeChangeInfo

<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @zyy0412-->
<!--Designer: @weixin_41398971-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

```c
typedef struct OH_Audio_NoiseReductionModeChangeInfo {...} OH_Audio_NoiseReductionModeChangeInfo
```

## 概述

描述录音流降噪模式变更信息。作为[OH_AudioCapturer_OnNoiseReductionModeChangeCallback](capi-native-audiocapturer-h.md#oh_audiocapturer_onnoisereductionmodechangecallback)的参数使用，携带变更后的降噪模式与变更原因。

该结构体作为回调参数由系统构造并传递给应用，系统会将structSize字段设置为sizeof(OH_Audio_NoiseReductionModeChangeInfo)，应用可通过该字段判断系统返回的结构体版本。

**起始版本：** 26.1.0

**相关模块：** [OHAudio](capi-ohaudio.md)

**所在头文件：** [native_audiocapturer.h](capi-native-audiocapturer-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t structSize | 结构体大小，单位为字节。系统将该字段设置为sizeof(OH_Audio_NoiseReductionModeChangeInfo)，应用可通过该字段判断系统返回的结构体版本。 |
| [OH_AudioNoiseReductionMode](capi-native-audio-common-h.md#oh_audionoisereductionmode) noiseReductionMode | 当前降噪模式，默认值为AUDIO_NOISE_REDUCTION_MODE_FIDELITY。 |
| [OH_Audio_NoiseReductionModeChangeReason](capi-native-audio-common-h.md#oh_audio_noisereductionmodechangereason) reason | 降噪模式变更原因。 |
