---
kits: ["Audio Kit / 音频服务"]
description: "按场景分类列出Audio Kit各示例工程的名称、开发语言与实现能力，涵盖ArkTS和C/C++两种语言，供开发者按需检索并跳转到对应示例代码工程。"
keywords: [Audio Kit, 示例工程, 音频示例, 设备路由示例, 音量管理示例, 示例代码, AudioSample, MIDI, 空间音频]
doctype: guide
status: active
---
# Audio Kit指南配套示例代码
<!--Kit: Audio Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @boxwall-->
<!--Designer: @magekkkk-->
<!--Tester: @Filger-->
<!--Adviser: @w_Machine_cc-->

| 场景分类 | Sample名称 | 语言 | 场景介绍 |
| -------- | -------- | -------- | -------- |
| 普通音频播放 | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | 使用AudioRenderer播放PCM音频，涵盖渲染参数配置、渲染器创建、数据写入、状态监听与资源释放的完整播放流程。 |
| 普通音频播放 | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | 使用OHAudio的OH_AudioRenderer播放PCM音频，涵盖音频流构造器创建、回调写入数据、播放状态管理与资源释放。 |
| 低时延音频播放 | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | 查询当前设备是否支持低时延播放，设置AUDIOSTREAM_LATENCY_MODE_FAST低时延模式，并监听和查询实际运行状态。 |
| 超低时延音频播放 | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | 申请超低时延ACL权限，查询设备是否支持超低时延播放，设置AUDIOSTREAM_LATENCY_MODE_ULTRA_FAST模式并查询实际运行状态。 |
| 音振协同播放 | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | 使用AudioHaptic注册音频与振动资源，配置音频时延模式和流类型，创建音振播放器并同步开始、停止音频播放与振动。 |
| 音频工作组 | [AudioRendererSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleC) | C/C++ | 创建音频工作组并将关键线程加入，周期性向系统上报工作组运行信息，工作结束后移除线程并释放工作组。 |
| 低功耗音频播放 | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | 使用AudioRenderer以STREAM_USAGE_MUSIC流类型播放音乐，系统默认启用低功耗渲染器，可基于此示例实践低功耗音频播放。 |
| 空间音频能力查询和状态订阅 | [AudioRendererSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRendererSampleJS) | ArkTS | 演示获取AudioSpatializationManager实例、查询设备空间音频渲染能力与开关状态，以及订阅/取消订阅开关状态变化事件的完整场景。 |
| 音频设备路由与音量管理 | [AudioRoutingAndVolumeSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioRoutingAndVolumeSample) | ArkTS | 音频输入/输出设备管理、路由切换与音量管理的综合示例。 |
| PC/2in1设备输入/输出设备切换 | [AudioEnhanceDeviceSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleJS) | ArkTS | PC/2in1设备输入/输出设备切换示例。 |
| 音频会话 | [AudioSessionSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleJS) | ArkTS | 使用AudioSessionManager进行音频会话管理、焦点持有的示例。 |
| MIDI设备通信 | [Midi](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/Midi) | C/C++ | 演示创建MIDI客户端、枚举并打开USB或蓝牙MIDI设备、管理输入输出端口、以UMP格式收发MIDI消息，并通过虚拟钢琴键盘体验音符收发。 |
| PC/2in1设备输入/输出设备切换 | [AudioEnhanceDeviceSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioEnhanceDeviceSampleC) | C/C++ | PC/2in1设备输入/输出设备切换示例。 |
| 音频编创 | [AudioSuiteSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSuiteSample) | C/C++ | 基于AudioSuite能力，提供了音频编辑、音源分离、混音和实时预览等功能示例。 |
| 音频会话 | [AudioSessionSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioSessionSampleC) | C/C++ | 使用OHAudio进行音频会话管理、焦点持有的示例。 |
| 麦克风录音 | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | 使用AudioCapturer采集PCM数据，并在录音完成后播放录制的音频。 |
| 麦克风录音 | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | 使用OHAudio配置采集参数，通过回调获取PCM数据，并在录音结束后释放采集器。 |
| 录制状态与麦克风静音状态 | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | 查询和监听录制流状态及麦克风静音状态。 |
| 低时延录音 | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | 查询设备是否支持低时延录制，配置低时延模式并监听录制通路状态变化。 |
| 系统音频录制 | [AudioCaptureSampleJS](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCaptureSampleJS) | ArkTS | 使用AudioCapturer配置内录模式，确认用户授权和启动结果后，通过回调获取系统播放的PCM数据。 |
| 系统音频录制 | [AudioCapturerSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioCapturerSampleC) | C/C++ | 使用OHAudio配置内录模式，通过异步回调确认启动结果，并接收系统播放的PCM数据。 |
| 后台录音长时任务 | [AudioVoIPCallSampleC](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/AudioVoIPCallSampleC) | ArkTS | 申请和取消录音类型的长时任务，使前台启动的录音可在退至后台后持续运行。 |
| 音频录制与播放 | [OHAudio](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/Audio/OHAudio) | C/C++ | 使用OHAudio实现音频录制和播放。 |

## 相关资源

- [Audio Kit简介](audio-kit-intro.md)
- [音频播放开发概述](audio-playback-overview.md)
- [音频录制开发概述](audio-recording-overview.md)
- [Audio Kit术语](audio-glossary.md)
