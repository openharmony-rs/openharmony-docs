---
kits: ["Audio Kit / 音频服务"]
description: "介绍OHAudio普通模式与低时延模式的区别，指导开发者通过SetLatencyMode设置音频流时延模式并查询当前模式。"
keywords: [音频时延, 低时延模式, OHAudio, SetLatencyMode, 时延查询]
doctype: guide
status: active
---
# 音频时延管理
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

音频时延指从用户触发点击到声音从设备播放所经过的时间。

从音频数据传输的角度，指从触发回调写入开始，到最终播放出声的耗时，包括数据写入、算法处理、硬件传输延迟，以及在蓝牙场景下的蓝牙传输延迟。

当前OHAudio支持两种模式：普通模式（AUDIOSTREAM_LATENCY_MODE_NORMAL）和低时延模式（AUDIOSTREAM_LATENCY_MODE_FAST）。

开发者通过调用[OH_AudioStreamBuilder_SetLatencyMode()](../../reference/apis-audio-kit/capi-native-audiostreambuilder-h.md#oh_audiostreambuilder_setlatencymode)，设置[OH_AudioStream_LatencyMode](../../reference/apis-audio-kit/capi-native-audiostream-base-h.md#oh_audiostream_latencymode)，来决定音频流使用哪种模式。

低时延模式通过读写数据架构优化，使得该模式下音频播放和录制具有更低的时延。

以下各步骤示例为片段代码，可通过示例代码链接获取[完整示例](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC)。

为使用低时延模式，开发者需要使用OHAudio进行音频开发，可参考[推荐使用OHAudio开发音频播放功能(C/C++)](using-ohaudio-for-playback.md)和[推荐使用OHAudio开发音频录制功能(C/C++)](using-ohaudio-for-recording.md)。设置低时延模式开发示例：

<!-- @[OH_AudioStreamBuilder_SetLatencyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->

``` C++
OH_AudioStream_LatencyMode latencyMode = AUDIOSTREAM_LATENCY_MODE_FAST;
OH_AudioStreamBuilder_SetLatencyMode(builder, latencyMode);
```

应用可以通过[OH_AudioRenderer_GetLatencyMode](../../reference/apis-audio-kit/capi-native-audiorenderer-h.md#oh_audiorenderer_getlatencymode)查询当前时延模式，开发示例：

<!-- @[Render_CheckLatencyMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Audio/AudioRendererSampleC/entry/src/main/cpp/renderer.cpp) -->  

``` C++
OH_AudioRenderer_GetLatencyMode(audioRenderer, &latencyMode);
```

在低时延模式下，应用需要每5ms提供一次数据，如果写入数据不及时会导致杂音等问题。

但在以下场景中，即使设置了低时延模式，系统仍会使用普通模式：

- 当前设备不支持低时延模式。
- 采样率设置为非48K。
- 系统低时延资源已被全部占用。

游戏类应用对时延要求较高，建议使用低时延模式。

## 相关资源

- [低时延音频播放(C/C++)](audio-fast-playback.md)
- [低时延音频录制(C/C++)](audio-fast-recording.md)
- [推荐使用OHAudio开发音频播放功能(C/C++)](using-ohaudio-for-playback.md)
