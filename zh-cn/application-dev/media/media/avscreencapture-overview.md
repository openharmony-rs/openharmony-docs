---
kits: ["Media Kit / 媒体服务"]
description: "录屏开发概述，汇总AVScreenCapture与AVScreenCaptureRecorder的能力总览、权限申请、输入源、输出方式、典型场景、开发流程及约束限制，帮助开发者快速了解屏幕录制开发全貌。"
keywords: [AVScreenCapture, AVScreenCaptureRecorder, 屏幕录制, 录屏概述, 录屏权限, 录屏输入输出]
doctype: guide
status: active
---

# 录屏开发概述
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->

屏幕录制（Screen Capture）是 Media Kit 提供的核心能力之一，用于采集设备屏幕、窗口的图像以及设备内录、麦克风等音频源数据，并将采集到的音视频以**文件**或**原始码流**的形式输出，满足屏幕录制分享、会议共享、直播推流、在线教育等多样化场景需求。

录屏模块与窗口（Window）、图形（Graphic）、显示管理（Display Manager）等模块协同完成整个音视频采集流程。

## 能力总览

Media Kit 提供两套录屏接口，分别面向不同语言与使用诉求：

| 接口形态 | 模块名称 | 适用语言 | 数据输出方式 | 典型用途 |
| --- | --- | --- | --- | --- |
| ArkTS 接口 | AVScreenCaptureRecorder | ArkTS | 文件 | 屏幕录制并生成文件分享 |
| C API | AVScreenCapture（OH_AVScreenCapture） | C/C++ | 文件 + 原始码流 | 屏幕录制、会议共享、直播推流、桌面共享 |

> **说明：**
> - ArkTS 接口（AVScreenCaptureRecorder）当前仅支持录屏写文件，适用于以文件形式流转、分享屏幕内容的场景。
> - C API（AVScreenCapture）能力更完整，除写文件外还支持输出原始码流（Buffer/Surface），便于将码流流转到其他模块做进一步处理（如编码、推流、桌面共享等）。详情可参考 [AVScreenCapture API 参考](../../reference/apis-media-kit/capi-avscreencapture.md)与 [AVScreenCaptureRecorder API 参考](../../reference/apis-media-kit/arkts-apis-media-AVScreenCaptureRecorder.md)。

## 权限申请

开发录屏功能前，开发者应根据实际需求申请相关权限：

- **麦克风权限**：当需要采集麦克风音频时，必须申请 `ohos.permission.MICROPHONE`。申请方式请参考[向用户申请授权](../../security/AccessToken/request-user-authorization.md)。
- **长时任务**：使用麦克风录制时还需申请长时任务，避免设备休眠导致录制中断。申请方式请参考[申请长时任务](../../task-management/continuous-task.md)。
- **熄屏不锁屏保持录制**（API version 22 起，PC/2in1 设备）：申请 `ohos.permission.TIMEOUT_SCREENOFF_DISABLE_LOCK`，可在屏幕熄灭但不锁屏的场景下继续录制。配置方式请参见[声明权限](../../security/AccessToken/declare-permissions.md)。
- **自定义录屏免隐私弹窗**（API version 22 起，PC/2in1 设备）：申请 `ohos.permission.CUSTOM_SCREEN_RECORDING`，录制时不再弹出隐私告警弹窗。配置方式请参见[受限开放权限](../../security/AccessToken/restricted-permissions.md)。
- **媒体文件读写**：
  - 读取图片或视频文件时，优先使用媒体库 [Picker 选择媒体资源](../medialibrary/photoAccessHelper-photoviewpicker.md)。
  - 保存图片或视频文件时，优先使用 [安全控件保存媒体资源](../medialibrary/photoAccessHelper-savebutton.md)。
  - 仅当应用需要克隆、备份或同步公共目录图片、视频文件时，可申请 `ohos.permission.READ_IMAGEVIDEO`、`ohos.permission.WRITE_IMAGEVIDEO`，申请方式请参考[申请受控权限](../../security/AccessToken/declare-permissions-in-acl.md)。

> **说明：**
> 录屏启动时，系统会弹出隐私保护弹框（含“屏幕隐私保护”选项）。勾选后，横幅通知、控制中心、通话界面等隐私信息将被屏蔽。不同产品上的隐私信息可能有差异，以实际录制结果为准。

## 输入源

录屏支持采集以下输入源：

### 视频输入

通过 `OH_CaptureMode`（C API）或录屏参数配置选择视频采集目标，支持以下模式：

| 录屏模式 | 说明 | 适用设备 |
| --- | --- | --- |
| OH_CAPTURE_HOME_SCREEN | 录制主屏幕，displayId 参数不生效，默认使用主屏 ID | 全部设备 |
| OH_CAPTURE_SPECIFIED_SCREEN | 录制指定屏幕，通过 displayId 指定 | 全部设备 |
| OH_CAPTURE_SPECIFIED_WINDOW | 录制指定窗口，可通过窗口 ID（missionIDs）指定单个或多个窗口 | 全部设备 |
| OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN | 录制虚拟扩展屏幕（API version 26.0.1 起） | 支持扩展屏的设备 |

视频输入参数（OH_VideoCaptureInfo）主要包括：
- `videoFrameWidth` / `videoFrameHeight`：录屏宽高，需根据屏幕分辨率设置，宽度建议为 64 的倍数，并需[设置正确的视频宽高](../avcodec/obtain-supported-codecs.md#设置正确的视频宽高)。
- `videoSource`：视频源类型，如 `OH_VIDEO_SOURCE_SURFACE_RGBA`。
- `displayId`：屏幕 ID，可通过 `OH_NativeDisplayManager_GetDefaultDisplayId` 获取。
- `missionIDs`：窗口 ID 列表，可通过 `getWindowProperties` 获取。

### 音频输入

录屏支持同时采集两类音频源：

- **内录（Inner Playback）**：设备内部播放的音频（系统音、应用音等）。**内录参数为必填项**。
- **麦克风（MIC）**：外部声音。麦克风可在录制过程中动态开关，开启后可与内录同时工作。

> **说明：**
> - 录屏写文件时默认只开启内录。
> - 若同时配置内录和麦克风，两者的 `audioSampleRate`、`audioChannels` 参数需保持一致。
> - 麦克风和内录共用一套音频输出参数（采样率、通道数、比特率）。

音频输入参数（OH_AudioCaptureInfo）主要包括：
- `audioSampleRate`：音频采样率，默认 48000。
- `audioChannels`：音频通道数，默认 2。
- `audioSource`：音频源，`OH_MIC`（麦克风）或 `OH_ALL_PLAYBACK`（内录）。

音频输出规格（OH_AudioEncInfo）：
- `audioBitrate`：音频比特率，建议 128000；若内容以语音为主（不含音乐、游戏音效）可降低为 96000 或 48000。
- `audioCodecformat`：音频编码格式，如 `OH_AAC_LC`。

## 输出方式

录屏采集的内容支持两种输出方式：

### 文件输出

将音视频数据编码封装后写入文件，生成的文件可直接播放或分享。

- **ArkTS 接口**：通过 `AVScreenCaptureRecordConfig.fd` 传入文件描述符，调用 `startRecording()` 开始录制，`stopRecording()` 停止录制。支持的 preset 格式如 `SCREEN_RECORD_PRESET_H264_AAC_MP4`。
- **C API**：通过 `OH_AVScreenCaptureConfig.dataType = OH_CAPTURE_FILE` 并配置 `recorderInfo`，调用 `OH_AVScreenCapture_StartScreenRecording()` 启动录制，`OH_AVScreenCapture_StopScreenRecording()` 停止录制。

视频编码输出规格（OH_VideoEncInfo）可配置：
- `videoCodec`：视频编码格式，如 `OH_H264`。
- `videoBitrate`：视频比特率，取值范围 [1, 30000000] bit/s，超出范围将导致启动失败。
- `videoFrameRate`：视频帧率，如 30。

### 码流输出（仅 C API）

将采集到的音视频原始码流通过回调输出，便于流转到其他模块做进一步处理（如自定义编码、推流、桌面共享等）。支持两种模式：

- **Buffer 模式**：通过 `OH_AVScreenCapture_SetDataCallback` 注册 `OnBufferAvailable` 回调，在回调中通过 `OH_AVScreenCapture_AcquireVideoBuffer` / `OH_AVScreenCapture_AcquireAudioBuffer` 获取原始码流 buffer。数据类型配置为 `OH_ORIGINAL_STREAM`，调用 `OH_AVScreenCapture_StartScreenCapture()` 启动。
- **Surface 模式**：通过 `OH_AVScreenCapture_StartScreenCaptureWithSurface` 启动，将视频数据直接送入视频编码器输入 Surface（通过 `OH_VideoEncoder_GetSurface` 获取），应用在编码器输出回调中拿到已编码码流。音频仍通过 `OnBufferAvailable` 回调获取。

> **说明：**
> 当显示内容未发生变化时，系统不输出新的视频帧。

## 场景介绍

录屏能力可服务于以下典型场景：

- **屏幕录制分享**：录制设备屏幕内容生成文件，供用户保存、回放或分享。适用于录屏助手、操作演示录制等。
- **会议共享/投屏**：将屏幕或窗口内容以码流形式实时流转，用于线上会议屏幕共享、会议投屏。典型场景下可同步录制会议内容。
- **短距投屏/屏幕镜像**：采集屏幕原始码流（推荐 Surface 模式），经视频编码器低时延编码后投递到邻近设备显示，实现有线投屏、无线投屏、屏幕镜像等。通常指 10 米以内的多个设备间进行屏幕编码投递。编码参数推荐参见[各类场景的视频编码基础参数配置](../avcodec/video-encoding-configuration-typical-scenarios.md)中"低时延短距投屏场景"部分；镜像屏/虚拟屏相关概念参见[屏幕管理开发术语](../../displaymanager/display-terminology.md)。
- **直播推流**：采集屏幕原始码流，经过编码后推送到直播服务器，实现游戏直播、桌面直播等。
- **在线教育/课程录制**：教师讲解时选择性录制特定窗口或矩形区域，减少干扰、聚焦教学内容。
- **游戏录制/直播**：仅录制游戏窗口，让观众专注于游戏本身。
- **教学演示/在线课程/会议记录**：通过窗口级录屏精准捕获特定窗口内容，避免全屏干扰。

针对不同场景，开发者可结合以下能力进行精细化配置：
- **窗口级录屏**：通过屏幕捕获 Picker 或指定窗口 ID 实现，详见[使用AVScreenCapture实现窗口级录屏](using-avscreencapture-for-file-with-window.md)。
- **矩形区域录制**（API version 20 起）：通过 `OH_AVScreenCapture_SetCaptureArea` 指定矩形捕获区域，详见[屏幕录制支持矩形区域录制](video-supports-rectangular-area-recording.md)。
- **虚拟扩展屏录制**（API version 26.0.1 起）：创建虚拟扩展屏幕并对其内容进行录制。

## 约束与限制

- **状态检查**：使用 AVScreenCapture 时需明确状态变化，在错误状态下执行方法会导致出错。开发者应在状态转换前进行检查。
- **实例数量限制**：
  - 客户端应用数量上限 4 个（如会议屏幕共享、会议投屏、后台听歌识曲、系统录屏同时存在）。
  - 单应用单模式（存为文件或存为码流）可创建实例上限 2 个。
- **视频码率范围**：录屏写文件模式启动时会对视频编码参数进行规格校验，`videoBitrate` 取值范围为 [1, 30000000] bit/s，超出将导致启动失败。
- **隐私保护**：录屏取码流场景启动时会弹出隐私保护弹框；安全图层不支持录制；不支持跨屏录制。
- **显示内容无变化**：当显示内容未发生变化时，系统不输出新的视频帧。
- **虚拟扩展屏限制**：有内置屏的设备只能同时存在 1 个扩展屏幕；无内置屏的设备最多可同时存在 2 个扩展屏幕。

## 相关文档

- [Media Kit简介](media-kit-intro.md)
- [使用AVScreenCaptureRecorder录屏写文件(ArkTS)](using-avscreencapture-ArkTs.md)
- [AVScreenCapture录屏基础流程](avscreencapture-c-basic-process.md)
- [使用AVScreenCapture录屏写文件(C/C++)](using-avscreencapture-for-file.md)
- [使用AVScreenCapture实现窗口级录屏(C/C++)](using-avscreencapture-for-file-with-window.md)
- [AVScreenCapture录屏自定义场景](avscreencapture-c-custom-scenarios.md)
- [屏幕录制支持矩形区域录制](video-supports-rectangular-area-recording.md)
- [录屏常见问题](avscreencapture-faqs.md)
- [录屏示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample)
