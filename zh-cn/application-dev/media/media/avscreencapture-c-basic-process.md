---
kits: ["Media Kit / 媒体服务"]
description: "介绍使用AVScreenCapture的C API进行屏幕录制的基础流程，涵盖实例创建、音视频参数配置、回调设置、录屏启停及资源释放等步骤，适用于屏幕录制、会议共享、直播等场景。"
keywords: [AVScreenCapture, OH_AVScreenCaptureConfig, 屏幕录制, 码流输出, 文件输出]
doctype: guide
status: active
---

# AVScreenCapture录屏基础流程(C/C++)

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @zzs911-->

屏幕录制功能支持开发者获取屏幕数据，适用于屏幕录制、会议共享、直播等场景。开发者可通过调用[AVScreenCapture](media-kit-intro.md#avscreencapture)模块的C API，采集设备内外的音视频数据源。该模块需与[窗口管理](../../windowmanager/Readme-CN.md)、[ArkGraphics 2D（方舟2D图形服务）](../../graphics/Readme-CN.md)等模块协同工作，以完成完整的视频采集流程。

从API version 22开始，在PC/2in1设备上录屏时新增如下能力：
- 支持在熄屏但不锁屏的情况下保持录制：需要申请权限**ohos.permission.TIMEOUT_SCREENOFF_DISABLE_LOCK**。配置方式请参见[声明权限](../../security/AccessToken/declare-permissions.md)。
- 支持在录制屏幕时不再弹出隐私告警弹窗：需要申请权限**ohos.permission.CUSTOM_SCREEN_RECORDING**。配置方式请参见[受限开放权限](../../security/AccessToken/restricted-permissions.md)。

## 流程介绍

基础屏幕录制功能涉及到AVScreenCapture实例创建、音视频参数配置、回调设置、开始与停止、结果处理、资源释放等步骤。

在此基础上，开发者可以根据视频录制、直播等特定场景进行更高级的设置，详情参见[AVScreenCapture录屏自定义场景(C/C++)](avscreencapture-c-custom-scenarios.md)。

基础流程如下图所示：

![basic-process-avscreencapture](figures/basic-process-avscreencapture.png)

录屏采集的内容输出方式如下。

AVScreenCapture提供录屏存文件和录屏取码流两套接口，能够输出文件和原始码流两种不同形式的信息。

- **录屏存文件（OH_CAPTURE_FILE）**：静态的存储容器，结构化存储单元（如：文件头+数据区+文件尾），具有明确的边界，通过文件系统标记起始和结束位置。其存在形式为存储介质中的持久实体，生命周期包括创建、写入、关闭和长期存储。由系统内部完成编码封装并写入文件，适用于文件形式分享屏幕内容的场景。

- **录屏取码流（OH_ORIGINAL_STREAM）**：连续的二进制数据包，无边界标记，不区分数据块。其存在形式为内存/网络传输中的瞬时状态，类似网络传输中的TCP流、摄像头实时视频流。生命周期为实时生成、实时消费、立即销毁。通过回调将音视频原始码流回调给开发者，适用于桌面共享、视频直播等场景。

可以调用[AVScreenCapture](media-kit-intro.md#avscreencapture)模块的C API接口，完成录屏，采集系统、麦克风等的音视频源数据。录屏模块和窗口（Window）、图形（Graphic）等模块协同完成整个视频采集的流程。使用AVScreenCapture录屏涉及到AVScreenCapture实例的创建、音视频采集参数的配置、采集的开始与停止、资源的释放等。如果配置了采集麦克风音频数据，需申请对应麦克风权限ohos.permission.MICROPHONE和长时任务。配置方式请参考[向用户申请权限](../../security/AccessToken/request-user-authorization.md)、[申请长时任务](../../task-management/continuous-task.md)。

两种实现方案的优缺点及适用场景对比，请参考录屏开发概述中的[输出方式](avscreencapture-overview.md#输出方式)部分。

## 约束与限制

- 使用AVScreenCapture时需明确其状态变化。创建实例后，调用方法可进入指定状态。在错误状态下执行方法会导致AVScreenCapture出错。开发者应在状态转换前进行检查以避免异常。

- 在录屏取码流场景中，屏幕录制启动时会弹出隐私保护弹框，包含“屏幕隐私保护”选项。勾选后，隐私信息（如横幅通知、控制中心、通话界面等）将被屏蔽。不同产品上的隐私信息可能有差异，以实际录制结果为准。

- 当显示内容未发生变化时，系统不输出新的视频帧。

- 正在通话中开始录屏或者录屏过程中来电，录屏将自动停止。因通话中断的录屏会上报OH_SCREEN_CAPTURE_STATE_STOPPED_BY_CALL状态。

- 录屏过程中发生系统用户切换事件时，录屏将自动停止。因系统用户切换中断的录屏会上报OH_SCREEN_CAPTURE_STATE_STOPPED_BY_USER_SWITCHES状态。

  隐私保护弹框：

  ![privacy-pop-up](figures/privacy-pop-up.png)

## 录屏存文件

录屏存文件方案需将数据类型配置为OH_CAPTURE_FILE，由系统内部完成编码封装并写入文件，适用于文件形式分享屏幕内容的场景。

### 实现原理

当开始录制时，关键过程如下：

1. 创建AVScreenCapture实例对象（[OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create)）。
2. 配置录屏参数，包括音视频采集参数、录制文件参数（recorderInfo）和数据类型（dataType = OH_CAPTURE_FILE），并设置状态回调和错误回调。
3. 调用[OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init)初始化实例。
4. 调用[OH_AVScreenCapture_StartScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreenrecording)开始屏幕录制，系统内部完成编码封装并写入文件。
5. 录制完成后，通过recorderInfo中配置的文件路径获取录屏文件。

当停止录制时，调用[OH_AVScreenCapture_StopScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreenrecording)停止录制，随后调用[OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release)释放资源。

### 依赖导入

在CMake脚本中链接动态库：

``` C
target_link_libraries(entry PUBLIC libnative_avscreen_capture.so libability_runtime.so libnative_display_manager.so)
```

添加头文件：

<!-- @[screenCapture_import](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/main.h) -->

``` C
#include "hilog/log.h"
#include "napi/native_api.h"
#include <window_manager/oh_display_info.h>
#include <window_manager/oh_display_manager.h>
#include <AbilityKit/ability_runtime/application_context.h>
#include <multimedia/player_framework/native_avscreen_capture.h>
#include <multimedia/player_framework/native_avscreen_capture_base.h>
#include <multimedia/player_framework/native_avscreen_capture_errors.h>
#include <unistd.h>
#include <fcntl.h>
#include <string>
```

### 创建AVScreenCapture实例

实例化对象，通过[OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create)创建[OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md)。

<!-- @[screenCapture_create_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
g_avCapture = OH_AVScreenCapture_Create();
```

### 配置录屏参数

创建AVScreenCapture实例后，可以设置录屏所需要的参数。录屏存文件时需将dataType配置为OH_CAPTURE_FILE，并配置录制文件参数recorderInfo。内录参数必填，麦克风可按需设置，两者同时设置时参数需一致。配置完成后通过[OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init)将配置项设置到[OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md)中。

> **说明：**
>
> - 根据不同的录屏场景，可选择不同的录屏模式，详情请参考[录屏模式说明](avscreencapture-c-recording-mode-and-popup.md#录屏模式说明)。
>
> - 在PC/2in1设备上，不同录屏模式会有不同弹窗表现，详情请参考[弹窗模式说明](avscreencapture-c-recording-mode-and-popup.md#弹窗模式说明)。

<!-- @[screenCapture_config](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
void SetConfig02(OH_AVScreenCaptureConfig &config, OH_RecorderInfo &recorderInfo)
{
    // 录屏时如果要获取麦克风或者内录，内录参数必填。如果内录和麦克风都设置了，两者参数设置需要一致。
    OH_AudioCaptureInfo micCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_MIC};

    OH_AudioCaptureInfo innerCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_ALL_PLAYBACK};
    // 录屏音频输出规格配置。audioBitrate保证输出文件的比特率为设置的预期比特率，和audioSampleRate无强关联。
    // 为保证音频质量，此处音频比特率取值128000bit/s。如果录屏内容以语音为主，不包含音乐、游戏音效等，可以降低为96000bit/s或48000bit/s。
    OH_AudioEncInfo audioEncInfo = {
        .audioBitrate = 128000,
        .audioCodecformat = OH_AAC_LC
    };

    // 获取屏幕信息。
    uint64_t displayId = 0;
    NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

    NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
    ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
    if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
        return;
    }
    int32_t screenWidth = displayInfo->width;
    int32_t screenHeight = displayInfo->height;
    OH_NativeDisplayManager_DestroyDisplay(displayInfo);
    displayInfo = nullptr;
    OH_VideoCaptureInfo videoCapInfo = {
        .videoFrameWidth = screenWidth,
        .videoFrameHeight = screenHeight,
        .videoSource = OH_VIDEO_SOURCE_SURFACE_RGBA
    };

    OH_VideoEncInfo videoEncInfo = {
        .videoCodec = OH_H264,
        .videoBitrate = 2000000,
        .videoFrameRate = 30
    };

    OH_AudioInfo audioInfo = {
        .micCapInfo = micCapInfo,
        .innerCapInfo = innerCapInfo,
        .audioEncInfo = audioEncInfo
    };

    OH_VideoInfo videoInfo = {
        .videoCapInfo = videoCapInfo,
        .videoEncInfo = videoEncInfo
    };

    config = {
        .captureMode = OH_CAPTURE_HOME_SCREEN,
        .dataType = OH_CAPTURE_FILE, // 录屏数据类型，文件。
        .audioInfo = audioInfo,
        .videoInfo = videoInfo,
        .recorderInfo = recorderInfo // 录制文件信息。
    };
    // 设置状态回调函数、错误回调函数和录屏屏幕ID回调函数等。
    SetCallbackFile(g_avCapture);
}
```

### 启动录屏

调用[OH_AVScreenCapture_StartScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreenrecording)开始进行录屏，由系统内部完成编码封装并写入文件。

<!-- @[screenCapture_startScreenRecording_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StartScreenRecording(g_avCapture);
```

### 处理录屏数据

录屏存文件模式下，dataType配置为OH_CAPTURE_FILE，系统内部自动完成音视频编码、封装并写入文件，开发者无需手动处理Buffer数据。录制结果通过状态回调[OH_AVScreenCapture_SetStateCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback)感知录制状态变更，如录制开始、停止、被通话中断等。录制完成后，通过recorderInfo中配置的文件路径即可获取录屏文件，用于播放或分享。

### 停止录屏

调用[OH_AVScreenCapture_StopScreenRecording()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreenrecording)停止录制。

<!-- @[screenCapture_stopScreenRecording](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StopScreenRecording(g_avCapture);
```

### 释放资源

调用[OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release)释放创建的OH_AVScreenCapture实例，需要在停止录屏后释放。

<!-- @[screenCapture_releaseScreenRecording_for_file](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_Release(g_avCapture);
```

## 录屏取码流

录屏取码流方案需将数据类型配置为OH_ORIGINAL_STREAM，通过回调将音视频原始码流回调给开发者，支持Buffer和Surface两种模式，适用于桌面共享、视频直播等场景。

### 实现原理

当开始录制时，关键过程如下：

1. 创建AVScreenCapture实例对象（[OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create)）。
2. 配置录屏参数，包括音视频采集参数、数据类型（dataType = OH_ORIGINAL_STREAM），设置数据回调[OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable)、状态回调[OH_AVScreenCapture_OnStateChange()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onstatechange)、错误回调（[OH_AVScreenCapture_OnError()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onerror)）和屏幕ID回调（[OH_AVScreenCapture_OnDisplaySelected()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_ondisplayselected)）。
3. 调用[OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init)初始化实例。
4. 启动录屏：Buffer模式调用[OH_AVScreenCapture_StartScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapture)。Surface模式需先传入视频编码器输入Surface获取的OHNativeWindow，再调用[OH_AVScreenCapture_StartScreenCaptureWithSurface()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapturewithsurface)。
5. 在OnBufferAvailable回调中获取并处理音视频原始码流数据。Surface模式下视频数据通过Surface直接送入视频编码器，音频仍通过[OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable)回调获取。

当停止录制时，调用[OH_AVScreenCapture_StopScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreencapture)停止录屏，随后调用[OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release)释放资源。

### 依赖导入

在CMake脚本中链接动态库：

```CMake
target_link_libraries(entry PUBLIC libnative_avscreen_capture.so libnative_buffer.so libnative_media_core.so libnative_display_manager.so)
```

添加头文件：

<!-- @[screenCapture_import_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/main.h) -->

``` C
#include "hilog/log.h"
#include "napi/native_api.h"
#include <window_manager/oh_display_info.h>
#include <window_manager/oh_display_manager.h>
#include <multimedia/player_framework/native_avscreen_capture.h>
#include <multimedia/player_framework/native_avscreen_capture_base.h>
#include <multimedia/player_framework/native_avscreen_capture_errors.h>
#include <multimedia/player_framework/native_avbuffer.h>
#include <native_buffer/native_buffer.h>
#include <vector>
```

### 创建AVScreenCapture实例

实例化对象，通过[OH_AVScreenCapture_Create()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_create)创建[OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md)。

<!-- @[screenCapture_create_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
g_avCapture = OH_AVScreenCapture_Create();
```

### 配置录屏参数

创建AVScreenCapture实例后，可以设置录屏所需要的参数。录屏取码流时需将dataType配置为OH_ORIGINAL_STREAM。配置完成后通过[OH_AVScreenCapture_Init()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_init)将配置项设置到[OH_AVScreenCapture](../../reference/apis-media-kit/capi-avscreencapture-oh-avscreencapture.md)中。

> **说明：**
>
> - 根据不同的录屏场景，可选择不同的录屏模式，详情请参考[录屏模式说明](avscreencapture-c-recording-mode-and-popup.md#录屏模式说明)。
>
> - 在PC/2in1设备上，不同录屏模式会有不同弹窗表现，详情请参考[弹窗模式说明](avscreencapture-c-recording-mode-and-popup.md#弹窗模式说明)。

<!-- @[screenCapture_config_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
void SetConfig01(OH_AVScreenCaptureConfig &config)
{
    // 录屏时获取麦克风。
    OH_AudioCaptureInfo micCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_MIC};
    // 录屏时获取内录数据。
    OH_AudioCaptureInfo innerCapInfo = {.audioSampleRate = 48000, .audioChannels = 2, .audioSource = OH_ALL_PLAYBACK};
    // 录屏音频输出规格配置。audioBitrate保证输出文件的比特率为设置的预期比特率，和audioSampleRate无强关联。
    // 为保证音频质量，此处音频比特率取值为128000bit/s。如果录屏内容以语音为主，不包含音乐、游戏音效等，可以降低为96000bit/s或48000bit/s。
    OH_AudioEncInfo audioEncInfo = {
        .audioBitrate = 128000,
        .audioCodecformat = OH_AAC_LC
    };
    OH_AudioInfo audioInfo = {
        .micCapInfo = micCapInfo,
        .innerCapInfo = innerCapInfo,
        .audioEncInfo = audioEncInfo
    };
    // 可以单独设置麦克风开关。
    bool isMic = true;
    OH_AVScreenCapture_SetMicrophoneEnabled(g_avCapture, isMic);
    // 获取屏幕信息。
    uint64_t displayId = 0;
    NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

    NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
    ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
    if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
        return;
    }
    int32_t screenWidth = displayInfo->width;
    int32_t screenHeight = displayInfo->height;
    OH_NativeDisplayManager_DestroyDisplay(displayInfo);
    displayInfo = nullptr;
    // 录屏输入规格配置。
    OH_VideoCaptureInfo videoCapInfo = {
        .videoFrameWidth = screenWidth,
        .videoFrameHeight = screenHeight,
        .videoSource = OH_VIDEO_SOURCE_SURFACE_RGBA
    };
    // 录屏输出规格配置。
    OH_VideoEncInfo videoEncInfo = {
        .videoCodec = OH_H264,
        .videoBitrate = 2000000,
        .videoFrameRate = 30
    };

    OH_VideoInfo videoInfo = {
        .videoCapInfo = videoCapInfo,
        .videoEncInfo = videoEncInfo
    };
    // 初始化录屏，传入配置信息OH_AVScreenCaptureConfig。
    config = {
        .captureMode = OH_CAPTURE_HOME_SCREEN, // 录屏模式设置。
        .dataType = OH_ORIGINAL_STREAM, // 录屏数据类型，原始码流。
        .audioInfo = audioInfo,
        .videoInfo = videoInfo
    };
    // 在StartScreenCapture_01()函数中调用OH_AVScreenCapture_Init方法将配置项设置到OH_AVScreenCapture中。
}
```

回调函数主要用来监听录屏过程中的错误发生、音视频流生成和录屏状态变更等事件，详细内容请参考：错误回调[OH_AVScreenCaptureOnError()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencaptureonerror)、状态回调[OH_AVScreenCapture_SetStateCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setstatecallback)和获取数据回调[OH_AVScreenCapture_SetDataCallback()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_setdatacallback)。

<!-- @[screenCapture_config_buffer_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 设置回调。
// 错误事件发生回调函数OnError()。
void OnError(OH_AVScreenCapture *capture, int32_t errorCode, void *userData)
{
    (void)capture;
    OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnError errorCode is %{public}d", errorCode);
    (void)userData;
}

// 状态变更事件处理函数OnStateChange()。
void OnStateChange(struct OH_AVScreenCapture *capture, OH_AVScreenCaptureStateCode stateCode, void *userData)
{
    if (stateCode == OH_SCREEN_CAPTURE_STATE_STARTED) {
        OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnStateChange started");
        // 处理状态变更。
        // 可选，配置录屏旋转。
        int32_t ret = OH_AVScreenCapture_SetCanvasRotation(capture, true);
        // 可选，修改Canvas分辨率。
        ret = OH_AVScreenCapture_ResizeCanvas(g_avCapture, CANVAS_RESIZE_WIDTH, CANVAS_RESIZE_HEIGHT);
        // 可选，设置是否显示光标。
        ret = OH_AVScreenCapture_ShowCursor(g_avCapture, true);
        // 可选，设置视频最大帧率。
        ret = OH_AVScreenCapture_SetMaxVideoFrameRate(g_avCapture, CAPTURE_VIDEO_FRAME_RATE);
    }
    if (stateCode == OH_SCREEN_CAPTURE_STATE_INTERRUPTED_BY_OTHER) {
        // 处理状态变更。
    }
    (void)userData;
}

// 获取并处理音视频原始码流数据回调函数OnBufferAvailable()。
void HandleVideoBuffer(OH_AVBuffer *buffer)
{
    OH_NativeBuffer *nativebuffer = OH_AVBuffer_GetNativeBuffer(buffer);
    if (nativebuffer == nullptr) {
        return;
    }
    int bufferLen = OH_AVBuffer_GetCapacity(buffer);
    OH_AVCodecBufferAttr info;
    int32_t ret = OH_AVBuffer_GetBufferAttr(buffer, &info);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture size %{public}d", info.size);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture bufferLen %{public}d", bufferLen);

    OH_NativeBuffer_Config config;
    OH_NativeBuffer_GetConfig(nativebuffer, &config);
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture height %{public}d width %{public}d",
        config.height, config.width);
    uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
    if (buf == nullptr) {
        return;
    }
    size_t written = fwrite(buf, 1, bufferLen, g_vFile);
    if (written != bufferLen) {
        OH_LOG_ERROR(LOG_APP, "fwrite failed");
    }
    OH_NativeBuffer_Unreference(nativebuffer);
    buffer = nullptr;
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable Video");
}

void HandleAudioBuffer(OH_AVBuffer *buffer, FILE *file, const char *logMsg)
{
    int bufferLen = OH_AVBuffer_GetCapacity(buffer);
    uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
    if (buf == nullptr) {
        return;
    }
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable inner audio");
    size_t written = fwrite(buf, 1, bufferLen, g_innerFile);
    if (written != bufferLen) {
        OH_LOG_ERROR(LOG_APP, "fwrite failed");
    }
}

void OnBufferAvailable(OH_AVScreenCapture *capture, OH_AVBuffer *buffer, OH_AVScreenCaptureBufferType bufferType,
                       int64_t timestamp, void *userData)
{
    if (!g_isRunning) {
        return;
    }
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable bufferType is %{public}d",
        bufferType);
    if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_VIDEO) {
        // 处理视频Buffer。
        HandleVideoBuffer(buffer);
    } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_INNER) {
        // 处理内录Buffer。
        HandleAudioBuffer(buffer, g_innerFile, "ScreenCapture OnBufferAvailable inner audio");
    } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_MIC) {
        // 处理麦克风Buffer。
        HandleAudioBuffer(buffer, g_micFile, "ScreenCapture OnBufferAvailable mic audio");
    }
    return;
}
// 设置获取录屏屏幕ID的回调函数OnDisplaySelected()。
void OnDisplaySelected(struct OH_AVScreenCapture *capture, uint64_t displayId, void *userData)
{
    (void)capture;
    OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== OnDisplaySelected displayId is %{public}uld", displayId);
    (void)userData;
}

void SetCallback(struct OH_AVScreenCapture *capture)
{
    OH_AVScreenCapture_SetErrorCallback(capture, OnError, nullptr);
    OH_AVScreenCapture_SetStateCallback(capture, OnStateChange, nullptr);
    OH_AVScreenCapture_SetDataCallback(capture, OnBufferAvailable, nullptr);
    OH_AVScreenCapture_SetDisplayCallback(capture, OnDisplaySelected, nullptr);
}
```

### 启动录屏

启动录屏后，开始采集码流。通过回调[OH_AVScreenCapture_OnBufferAvailable()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onbufferavailable)来监听当前是否有码流的产生，通过回调[OH_AVScreenCapture_OnStateChange()](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_avscreencapture_onstatechange)来监听启动状态的变更。

录屏取原始码流支持Buffer和Surface两种模式：

- 录屏取原始码流Buffer模式：

  <!-- @[screenCapture_startScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->
  
  ``` C++
  result = OH_AVScreenCapture_StartScreenCapture(g_avCapture);
  ```

- 录屏取原始码流Surface模式：

  Surface模式下，通过[OH_AVScreenCapture_StartScreenCaptureWithSurface()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_startscreencapturewithsurface)启动录屏，需传入从视频编码器输入Surface获取的OHNativeWindow（通过[OH_VideoEncoder_GetSurface()](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_getsurface)获取）。

  <!-- @[screenCapture_surface_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->
  
  ``` C++
  result = OH_AVScreenCapture_StartScreenCaptureWithSurface(g_avCapture, nativeWindow);
  ```

### 处理录屏数据

根据音视频采集的参数不同，会生成不同数据流，包含视频流、内录的音频流、麦克风录制的音频流，开发者可根据场景进行不同的处理，如将码流流转到其他模块，实现共享桌面、视频直播等。

- 录屏取原始码流Buffer模式：

  <!-- @[screenCapture_config_buffer_OnBufferAvailable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->
  
  ``` C++
  // 获取并处理音视频原始码流数据回调函数OnBufferAvailable()。
  void HandleVideoBuffer(OH_AVBuffer *buffer)
  {
      OH_NativeBuffer *nativebuffer = OH_AVBuffer_GetNativeBuffer(buffer);
      if (nativebuffer == nullptr) {
          return;
      }
      int bufferLen = OH_AVBuffer_GetCapacity(buffer);
      OH_AVCodecBufferAttr info;
      int32_t ret = OH_AVBuffer_GetBufferAttr(buffer, &info);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture size %{public}d", info.size);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture bufferLen %{public}d", bufferLen);
  
      OH_NativeBuffer_Config config;
      OH_NativeBuffer_GetConfig(nativebuffer, &config);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture height %{public}d width %{public}d",
          config.height, config.width);
      uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
      if (buf == nullptr) {
          return;
      }
      size_t written = fwrite(buf, 1, bufferLen, g_vFile);
      if (written != bufferLen) {
          OH_LOG_ERROR(LOG_APP, "fwrite failed");
      }
      OH_NativeBuffer_Unreference(nativebuffer);
      buffer = nullptr;
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable Video");
  }
  
  void HandleAudioBuffer(OH_AVBuffer *buffer, FILE *file, const char *logMsg)
  {
      int bufferLen = OH_AVBuffer_GetCapacity(buffer);
      uint8_t *buf = OH_AVBuffer_GetAddr(buffer);
      if (buf == nullptr) {
          return;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable inner audio");
      size_t written = fwrite(buf, 1, bufferLen, g_innerFile);
      if (written != bufferLen) {
          OH_LOG_ERROR(LOG_APP, "fwrite failed");
      }
  }
  
  void OnBufferAvailable(OH_AVScreenCapture *capture, OH_AVBuffer *buffer, OH_AVScreenCaptureBufferType bufferType,
                         int64_t timestamp, void *userData)
  {
      if (!g_isRunning) {
          return;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture OnBufferAvailable bufferType is %{public}d",
          bufferType);
      if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_VIDEO) {
          // 处理视频Buffer。
          HandleVideoBuffer(buffer);
      } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_INNER) {
          // 处理内录Buffer。
          HandleAudioBuffer(buffer, g_innerFile, "ScreenCapture OnBufferAvailable inner audio");
      } else if (bufferType == OH_SCREEN_CAPTURE_BUFFERTYPE_AUDIO_MIC) {
          // 处理麦克风Buffer。
          HandleAudioBuffer(buffer, g_micFile, "ScreenCapture OnBufferAvailable mic audio");
      }
      return;
  }
  ```

- 录屏取原始码流Surface模式：

  Surface模式下，录屏视频数据通过Surface直接送入视频编码器，应用在编码器输出回调中拿到已编码的码流Buffer并写入封装器。音频仍通过OnBufferAvailable回调获取原始Buffer。

  视频处理的关键步骤如下：

  配置视频编码器参数（宽高、帧率、码率、像素格式等），通过OH_VideoEncoder_Configure()进行配置。

  <!-- @[screenCapture_surface_SetFormat](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->
  
  ``` C++
  int SetFormat()
  {
      OH_AVFormat *format = OH_AVFormat_Create();
      // 配置视频帧速率。
      double frameRate = 30.0;
      // 配置视频YUV值范围标志。
      bool rangeFlag = false;
      // 配置视频原色。
      int32_t primary = static_cast<int32_t>(OH_ColorPrimary::COLOR_PRIMARY_BT709);
      // 配置传输特性。
      int32_t transfer = static_cast<int32_t>(OH_TransferCharacteristic::TRANSFER_CHARACTERISTIC_BT709);
      // 配置最大矩阵系数。
      int32_t matrix = static_cast<int32_t>(OH_MatrixCoefficient::MATRIX_COEFFICIENT_IDENTITY);
      // 配置编码Profile。
      int32_t profile = static_cast<int32_t>(OH_AVCProfile::AVC_PROFILE_BASELINE);
      // 配置编码比特率模式。
      int32_t rateMode = static_cast<int32_t>(OH_VideoEncodeBitrateMode::CBR);
      // 配置关键帧的间隔，单位为毫秒（ms）。
      int32_t iFrameInterval = 23000;
      // 配置所需的编码质量。只有在恒定质量模式下配置的编码器才支持此配置。
      int32_t quality = 0;
      // 配置比特率。
      int64_t bitRate = 2000000;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, DEFAULT_WIDTH);
      g_sampleInfo.videoWidth = DEFAULT_WIDTH;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, DEFAULT_HEIGHT);
      g_sampleInfo.videoHeight = DEFAULT_HEIGHT;
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, DEFAULT_PIXELFORMAT);
      OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, frameRate);
      g_sampleInfo.frameRate = frameRate;
      g_sampleInfo.videoCodecMime = g_sampleInfo.codecMime.data();
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_RANGE_FLAG, rangeFlag);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_COLOR_PRIMARIES, primary);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_TRANSFER_CHARACTERISTICS, transfer);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_MATRIX_COEFFICIENTS, matrix);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_I_FRAME_INTERVAL, iFrameInterval);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_PROFILE, profile);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODE_BITRATE_MODE, rateMode);
      OH_AVFormat_SetLongValue(format, OH_MD_KEY_BITRATE, bitRate);
      OH_AVFormat_SetIntValue(format, OH_MD_KEY_QUALITY, quality);
      int result = OH_VideoEncoder_Configure(g_videoEnc, format);
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== OH_VideoEncoder_Configure ret=%{public}d", result);
      OH_AVFormat_Destroy(format);
      return result;
  }
  ```

  获取编码器输入Surface，注册回调，创建并启动封装器和编码器，最后通过OH_AVScreenCapture_StartScreenCaptureWithSurface启动录屏。

  <!-- @[screenCapture_surface_GetInputSurface](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->
  
  ``` C++
  int GetInputSurface()
  {
      // 获取需要输入的Surface，以进行编码。
      OH_AVCapability *capability = OH_AVCodec_GetCapability(OH_AVCODEC_MIMETYPE_VIDEO_AVC, true);
      const char *name = OH_AVCapability_GetName(capability);
      g_videoEnc = OH_VideoEncoder_CreateByName(name);
      g_muxer = std::make_unique<Muxer>();
      const std::string filePath = "data/storage/el2/base/files/";
      g_surfaceOutputFd = open((filePath + "surface.mp4").c_str(), O_RDWR | O_CREAT,
          FILE_PERMISSION_FULL_ACCESS);
      g_muxer->Create(g_surfaceOutputFd);
      g_encContext = new CodecUserData;
      g_encContext->sampleInfo = &g_sampleInfo;
      // 配置异步回调，调用OH_VideoEncoder_SetCallback接口。
      OH_VideoEncoder_RegisterCallback(g_videoEnc,
                                       {SampleCallback::OnError, SampleCallback::OnStreamChanged,
                                       SampleCallback::OnNeedInputBuffer, SampleCallback::OnNewOutputBuffer},
                                       g_encContext);
      (void)SetFormat();
      // 从视频编码器获取输入Surface。
      OHNativeWindow *nativeWindow;
      int result = OH_VideoEncoder_GetSurface(g_videoEnc, &nativeWindow);
      if (result != AV_ERR_OK) {
          OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started OH_VideoEncoder_GetSurface ret=%{public}d",
              result);
          return result;
      }
      result = OH_VideoEncoder_Prepare(g_videoEnc);
      g_muxer->Config(g_sampleInfo);
      g_muxer->Start();
      // 启动编码器。
      result = OH_VideoEncoder_Start(g_videoEnc);
      g_isStarted.store(true);
      g_scSurfaceIsRunning = true;
      g_lastFrameTimestampPts = 0;
      g_lastFrameEncodePts = 0;
      g_inputVideoThread = std::make_unique<std::thread>(ThreadVideoRunMethod);
      // 指定Surface开始录屏。
      result = OH_AVScreenCapture_StartScreenCaptureWithSurface(g_avCapture, nativeWindow);
      if (result != AV_SCREEN_CAPTURE_ERR_OK) {
          OH_LOG_ERROR(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started failed %{public}d", result);
          OH_AVScreenCapture_Release(g_avCapture);
          g_avCapture = nullptr;
          return result;
      }
      OH_LOG_INFO(LOG_APP, "==ScreenCaptureSample== ScreenCapture Started %{public}d", result);
      return result;
  }
  ```

  音频仍通过OnBufferAvailable回调获取原始Buffer，处理方式与Buffer模式一致，详见上方Buffer模式示例。编码器输出回调中已编码码流的处理逻辑（ThreadVideoRunMethod等）及完整的资源释放代码，请参考[录屏示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample)。

### 停止录屏

调用[OH_AVScreenCapture_StopScreenCapture()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_stopscreencapture)停止录屏。

<!-- @[screenCapture_stopScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_StopScreenCapture(g_avCapture);
```

### 释放资源

调用[OH_AVScreenCapture_Release()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_release)释放创建的OH_AVScreenCapture实例，需要在停止录屏后释放。

<!-- @[screenCapture_releaseScreenCapture](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
result = OH_AVScreenCapture_Release(g_avCapture);
if (result != AV_SCREEN_CAPTURE_ERR_BASE) {
    OH_LOG_ERROR(LOG_APP, "StopScreenCapture OH_AVScreenCapture_Release: %{public}d", result);
}
OH_LOG_INFO(LOG_APP, "OH_AVScreenCapture_Release success");
g_avCapture = nullptr;
```

## 更多资源

- API参考：详细的API描述请见[native_avscreen_capture.h](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md)。

- 示例工程：该示例调用了媒体AVScreenCapture组件提供的接口能力，提供屏幕捕获的功能，详情见[录屏示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample)。
