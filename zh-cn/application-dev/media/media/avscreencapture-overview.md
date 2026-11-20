---
kits: ["Media Kit / 媒体服务"]
description: "录屏开发概述，汇总AVScreenCapture与AVScreenCaptureRecorder的能力总览、权限申请、输入源、输出方式、典型场景、开发流程及约束限制，帮助开发者快速了解屏幕录制开发全貌。"
keywords: [AVScreenCapture, AVScreenCaptureRecorder, 屏幕录制, 录屏概述, 录屏权限, 录屏输入输出]
doctype: guide
status: active
---

# AVScreenCapture录屏开发概述(C/C++)
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @w_Machine_cc-->

屏幕录制（Screen Capture）是Media Kit提供的核心能力之一，用于采集设备屏幕、窗口的图像以及设备内录、麦克风等音频源数据，并将采集到的音视频以**文件**或**原始码流**的形式输出，满足屏幕录制分享、会议共享、直播推流、在线教育等多样化场景需求。

录屏模块与窗口（Window）、图形（Graphic）、显示管理（Display Manager）等模块协同完成整个音视频采集流程。

## 能力总览

Media Kit提供两套录屏接口，分别面向不同语言与使用诉求：

| 接口形态 | 模块名称 | 适用语言 | 数据输出方式 | 典型用途 |
| --- | --- | --- | --- | --- |
| ArkTS接口 | AVScreenCaptureRecorder | ArkTS | 文件 | 屏幕录制并生成文件分享。 |
| C API | AVScreenCapture（OH_AVScreenCapture） | C/C++ | 文件 + 原始码流 | 屏幕录制、会议共享、直播推流、桌面共享。 |

> **说明：**
>
> - ArkTS接口（AVScreenCaptureRecorder）当前仅支持录屏写文件，适用于以文件形式流转、分享屏幕内容的场景。
>
> - C API（AVScreenCapture）能力更完整，除写文件外还支持输出原始码流（Buffer/Surface），便于将码流流转到其他模块做进一步处理（如编码、推流、桌面共享等）。详情可参考[AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture.md)与[AVScreenCaptureRecorder](../../reference/apis-media-kit/arkts-apis-media-AVScreenCaptureRecorder.md)。

## 权限申请

开发录屏功能前，开发者应根据实际需求申请相关权限：

- **麦克风权限**：当需要采集麦克风音频时，必须申请ohos.permission.MICROPHONE。申请方式请参考[向用户申请授权](../../security/AccessToken/request-user-authorization.md)。
- **长时任务**：使用麦克风录制时还需申请[长时任务](../../task-management/continuous-task.md)，避免设备休眠导致录制中断。
- **熄屏不锁屏保持录制**：从API版本22开始，在PC/2in1设备上申请ohos.permission.TIMEOUT_SCREENOFF_DISABLE_LOCK，可在屏幕熄灭但不锁屏的场景下继续录制。配置方式请参见[声明权限](../../security/AccessToken/declare-permissions.md)。
- **自定义录屏免隐私弹窗**：从API版本22开始，在PC/2in1设备上申请ohos.permission.CUSTOM_SCREEN_RECORDING，录制时不再弹出隐私告警弹窗。配置方式请参见[受限开放权限](../../security/AccessToken/restricted-permissions.md)。
- **媒体文件读写**：
  - 读取图片或视频文件时，优先[使用Picker选择媒体库资源](../medialibrary/photoAccessHelper-photoviewpicker.md)。
  - 保存图片或视频文件时，优先[使用安全控件保存媒体库资源](../medialibrary/photoAccessHelper-savebutton.md#使用安全控件保存媒体库资源)。
  - 当应用仅需要克隆、备份或同步公共目录图片、视频文件时，可申请ohos.permission.READ_IMAGEVIDEO、ohos.permission.WRITE_IMAGEVIDEO，申请方式请参考[申请受控权限](../../security/AccessToken/declare-permissions-in-acl.md)。

> **说明：**
>
> 录屏启动时，系统会弹出隐私保护弹框（含“屏幕隐私保护”选项）。勾选后，横幅通知、控制中心、通话界面等隐私信息将被屏蔽。不同产品上的隐私信息可能有差异，以实际录制结果为准。

## 输入源

录屏支持采集[视频输入](#视频输入)和[音频输入](#音频输入)两种输入源。

### 视频输入

通过OH_CaptureMode（C API）或录屏参数配置选择视频采集目标，支持以下模式：

| 录屏模式 | 说明 | 适用设备 |
| --- | --- | --- |
| OH_CAPTURE_HOME_SCREEN | 录制主屏幕，displayId参数不生效，默认使用主屏ID。 | 全部设备 |
| OH_CAPTURE_SPECIFIED_SCREEN | 录制指定屏幕，通过displayId指定。 | 全部设备 |
| OH_CAPTURE_SPECIFIED_WINDOW | 录制指定窗口，可通过窗口ID（missionIDs）指定单个或多个窗口。 | 全部设备 |
| OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN | 从API版本26.0.1开始支持，录制虚拟扩展屏幕。 | 支持扩展屏的设备 |

视频输入参数（OH_VideoCaptureInfo）主要包括：
- videoFrameWidth / videoFrameHeight：录屏宽高，需根据屏幕分辨率设置，宽度建议为64的倍数，并需[设置正确的视频宽高](../avcodec/obtain-supported-codecs.md#设置正确的视频宽高)。
- videoSource：视频源类型，如OH_VIDEO_SOURCE_SURFACE_RGBA。
- displayId：屏幕ID，可通过OH_NativeDisplayManager_GetDefaultDisplayId获取。
- missionIDs：窗口ID列表，可通过getWindowProperties获取。

### 音频输入

录屏支持同时采集两类音频源：

- **内录（Inner Playback）**：设备内部播放的音频（系统音、应用音等）。**内录参数为必填项**。
- **麦克风（MIC）**：外部声音。麦克风可在录制过程中动态开关，开启后可与内录同时工作。

> **说明：**
>
> - 录屏写文件时默认只开启内录。
>
> - 若同时配置内录和麦克风，两者的audioSampleRate、audioChannels参数需保持一致。
>
> - 麦克风和内录共用一套音频输出参数（采样率、通道数、比特率）。

音频输入参数（OH_AudioCaptureInfo）主要包括：
- audioSampleRate：音频采样率，如48000Hz。
- audioChannels：音频通道数，如2。
- audioSource：音频源，OH_MIC（麦克风）或OH_ALL_PLAYBACK（内录）。

音频输出规格（OH_AudioEncInfo）：
- audioBitrate：音频比特率，建议128000；若内容以语音为主（不含音乐、游戏音效）可降低为96000或48000。
- audioCodecformat：音频编码格式，如OH_AAC_LC。

## 输出方式

录屏采集的内容支持[文件输出](#文件输出)和[码流输出](#码流输出仅-c-api)两种输出方式。

### 文件输出

将音视频数据编码封装后写入文件，生成的文件可直接播放或分享。

- **ArkTS接口**：通过AVScreenCaptureRecordConfig.fd传入文件描述符，调用startRecording()开始录制，stopRecording()停止录制。支持的preset格式如SCREEN_RECORD_PRESET_H264_AAC_MP4。
- **C API**：通过OH_AVScreenCaptureConfig.dataType = OH_CAPTURE_FILE并配置recorderInfo，调用OH_AVScreenCapture_StartScreenRecording()启动录制，OH_AVScreenCapture_StopScreenRecording()停止录制。

视频编码输出规格（OH_VideoEncInfo）可配置：
- videoCodec：视频编码格式，如OH_H264。
- videoBitrate：视频比特率，取值范围[1, 30000000] bit/s，超出范围将导致启动失败。
- videoFrameRate：视频帧率，如30fps。

### 码流输出（仅 C API）

将采集到的音视频原始码流通过回调输出，便于流转到其他模块做进一步处理（如自定义编码、推流、桌面共享等）。支持两种模式：

- **Buffer模式**：通过OH_AVScreenCapture_SetDataCallback注册OnBufferAvailable回调，在回调中通过AcquireVideoBuffer / AcquireAudioBuffer获取原始码流buffer。数据类型配置为OH_ORIGINAL_STREAM，调用OH_AVScreenCapture_StartScreenCapture()启动。
- **Surface模式**：通过OH_AVScreenCapture_StartScreenCaptureWithSurface启动，将视频数据直接送入视频编码器输入Surface（通过OH_VideoEncoder_GetSurface获取），应用在编码器输出回调中拿到已编码码流。音频仍通过OnBufferAvailable回调获取。

> **说明：**
> 当显示内容未发生变化时，系统不输出新的视频帧。

两种实现方案对比如下：

| 实现方案 | 优点 | 缺点 | 适用场景 |
|:--|:--|:--|:--|
| **录屏存文件（OH_CAPTURE_FILE）** | 1.开发逻辑简单。<br>2.支持动态音频切换。<br>3.CPU占用率相对较低。 | 1.依赖系统封装器，仅支持MP4视频格式。<br>2.无法获取原始数据码流进行二次处理。 | 对实时性、视频画质有较高要求，且需要动态音频切换的场景，例如游戏高帧率录制、会议录制等。 |
| **录屏取码流（OH_ORIGINAL_STREAM）** | 1.极致性能，实时性强，延迟极低。<br>2.可自由掌控数据，支持自定义编码、多源合成及逐帧处理。<br>3.内存占用率极低。 | 1.开发成本高，需要音视频编码专业知识。<br>2.需自行管理线程和内存安全。 | 对实时性要求极高、需要多源合成及逐帧处理的专业场景，例如游戏直播、远程桌面控制和定制格式输出等。 |

## 场景介绍

录屏能力可服务于以下典型场景：

- **屏幕录制分享**：录制设备屏幕内容生成文件，供用户保存、回放或分享。适用于录屏助手、操作演示录制等。
- **会议共享/投屏**：将屏幕或窗口内容以码流形式实时流转，用于线上会议屏幕共享、会议投屏。典型场景下可同步录制会议内容。
- **短距投屏/屏幕镜像**：采集屏幕原始码流（推荐Surface模式），经视频编码器低时延编码后投递到邻近设备显示，实现有线投屏、无线投屏、屏幕镜像等。通常指10米以内的多个设备间进行屏幕编码投递。编码参数推荐参见[各类场景的视频编码基础参数配置](../avcodec/video-encoding-configuration-typical-scenarios.md)中“低时延短距投屏场景”部分；镜像屏/虚拟屏相关概念参见[屏幕管理开发术语](../../displaymanager/display-terminology.md)。

针对不同场景，开发者可结合以下能力进行精细化配置：
- **窗口级录屏**：通过屏幕捕获Picker或指定窗口ID实现，详见[AVScreenCapture录屏模式及弹窗模式(C/C++)](avscreencapture-c-recording-mode-and-popup.md)。
- **矩形区域录制**（从API版本20开始）：通过OH_AVScreenCapture_SetCaptureArea指定矩形捕获区域。
- **虚拟扩展屏录制**（从API版本26.0.1开始）：创建虚拟扩展屏幕并对其内容进行录制。

## 约束与限制

- **状态检查**：使用AVScreenCapture时需明确状态变化，在错误状态下执行方法会导致出错。开发者应在状态转换前进行检查。
- **实例数量限制**：
  - 客户端应用数量上限4个（如会议屏幕共享、会议投屏、后台听歌识曲、系统录屏同时存在）。
  - 单应用单模式（存为文件或存为码流）可创建实例上限2个。
- **视频码率范围**：录屏写文件模式启动时会对视频编码参数进行规格校验，videoBitrate取值范围为[1, 30000000] bit/s，超出将导致启动失败。
- **隐私保护**：录屏取码流/存文件场景启动时会弹出隐私保护弹框；安全图层不支持录制；不支持跨屏录制。
- **显示内容无变化**：当显示内容未发生变化时，系统不输出新的视频帧。
- **虚拟扩展屏限制**：有内置屏的设备只能同时存在1个扩展屏幕；无内置屏的设备最多可同时存在2个扩展屏幕。

## 相关文档

- [Media Kit简介](media-kit-intro.md)：Media Kit整体能力介绍。
- [AVScreenCapture录屏基础流程(C/C++)](avscreencapture-c-basic-process.md)：录屏存文件和录屏取码流的完整开发流程。
- [AVScreenCapture录屏自定义场景(C/C++)](avscreencapture-c-custom-scenarios.md)：蜂窝通话保持录屏、B帧编码、隐私设置等场景化配置。
- [AVScreenCapture录屏模式及弹窗模式(C/C++)](avscreencapture-c-recording-mode-and-popup.md)：录屏模式（指定屏幕、主屏幕、指定窗口）及屏幕捕获Picker弹窗配置。
- [AVScreenCapture录屏常见问题(C/C++)](avscreencapture-faqs.md)：录屏启动报错、帧率过低、隐私窗口等常见问题解答。
