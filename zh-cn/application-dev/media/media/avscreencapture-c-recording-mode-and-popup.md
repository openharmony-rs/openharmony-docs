---
kits: ["Media Kit / 媒体服务"]
description: "介绍AVScreenCapture的录屏模式（指定屏幕、主屏幕、指定窗口、虚拟扩展屏幕）及弹窗模式的配置方法与行为差异。"
keywords: [屏幕录制, 录屏模式, 弹窗模式, 屏幕捕获Picker, 录制指定屏幕, 录制指定窗口, 虚拟扩展屏幕]
doctype: guide
status: active
---

# AVScreenCapture录屏模式及弹窗模式(C/C++)

<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @chenkun613227-->
<!--Designer: @yxc2-->
<!--Tester: @xdlinc-->
<!--Adviser: @w_Machine_cc-->

从API版本10开始，可以通过[OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode)设置不同的录屏模式。系统提供三种录屏模式，分别为：[录制指定屏幕](#录制指定屏幕)、[录制主屏幕](#录制主屏幕)和[录制指定窗口](#录制指定窗口)。同时系统提供弹窗模式，通过[OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup)控制是否弹出屏幕捕获Picker。推荐优先使用屏幕捕获Picker让用户选择录屏模式，无需开发者手动指定。通过[OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup)设置为true后，启动录屏时系统会弹出选择共享内容弹窗，用户可从列表中选择录制主屏幕、指定屏幕或指定窗口，详细配置见[弹窗模式说明](#弹窗模式说明)。

## 弹窗模式说明

弹窗模式包含两类弹窗：**屏幕捕获Picker**和**隐私保护弹窗**。

可通过[OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup)控制是否弹出屏幕捕获Picker，让用户从已打开的应用窗口列表中选择期望录制的窗口。

从API版本20开始，支持在PC/2in1设备上设置弹出屏幕捕获Picker；从API版本23开始，支持PC/2in1设备、Phone/Tablet设备通过此接口控制是否统一弹出选择共享内容弹窗。

### 弹出屏幕捕获Picker

屏幕捕获Picker是系统提供的录屏源选择界面。录屏启动时，屏幕捕获Picker会列出当前可选的录制内容，用户可在其中选择要录制的屏幕或窗口，系统将根据用户的选择自动配置对应的录屏模式及录制目标，开发者无需在代码中手动指定。屏幕捕获Picker适用于教学演示、在线课程、会议记录等需要精准选择特定窗口的场景。

![capture_specified_window](figures/capture_specified_window.png)

当用户希望弹出屏幕捕获Picker时，可设置OH_AVScreenCapture_StrategyForPickerPopUp()为true。

<!-- @[screenCapture_createCaptureStrategy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 通过弹出屏幕捕获Picker列表方式，选择已打开的应用窗口进行窗口级录屏。
OH_AVScreenCapture_CaptureStrategy *strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(g_avCapture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

当用户不显式调用OH_AVScreenCapture_StrategyForPickerPopUp()接口时，当前支持PC/2in1设备通过设置[OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode)控制是否弹出屏幕捕获Picker。

- 在PC/2in1设备上，根据不同录屏模式有不同弹窗行为。

  - **录制指定屏幕（OH_CAPTURE_SPECIFIED_SCREEN）**：启动录屏后会弹出选择共享内容弹窗，并默认选中displayId参数对应的屏幕。
  - **录制主屏幕（OH_CAPTURE_HOME_SCREEN）**：启动录屏后不会弹出选择共享内容弹窗，仅弹出隐私保护弹窗，displayId参数不生效，默认使用主屏ID。
  - **录制指定窗口（OH_CAPTURE_SPECIFIED_WINDOW）**：传入单个窗口ID时，弹出选择共享内容弹窗并默认选中指定窗口；传入多个窗口ID时，不弹出选择共享内容弹窗，仅弹出隐私保护弹窗。

- 在Phone/Tablet设备上，不同录屏模式下统一不弹出Picker，仅弹出隐私保护弹窗。

> **说明：**
>
> 推荐用户显式调用OH_AVScreenCapture_StrategyForPickerPopUp()控制是否弹出屏幕捕获Picker。
>
> 从API版本26.0.1开始，当录屏模式为[OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode).OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN时，无论OH_AVScreenCapture_StrategyForPickerPopUp设置为任何值，都不会弹出Picker。

### 弹出隐私保护弹窗

当用户不希望弹出屏幕捕获Picker时，可设置OH_AVScreenCapture_StrategyForPickerPopUp()为false，系统仅弹出隐私保护弹窗。

![privacy-pop-up](figures/privacy-pop-up.png)

此时可通过指定窗口ID（missionIDs）配合OH_CAPTURE_SPECIFIED_WINDOW模式录制某个窗口，或通过指定屏幕ID（displayId）配合OH_CAPTURE_SPECIFIED_SCREEN模式录制某个屏幕，详见下方[录制指定窗口](#录制指定窗口)和[录制指定屏幕](#录制指定屏幕)。

<!-- @[screenCapture_withWindow_forID](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 如果期望录制单个窗口，需传入单个窗口ID；如果期望同时录制多个窗口，需传入期望录制的窗口ID列表。
g_missionIds = {g_windowId}; // 指定录制的窗口ID。
config.videoInfo.videoCapInfo.missionIDs = g_missionIds.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds.size());
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW; // 设置录屏模式为录制指定窗口。

// 设置为false，代表录屏启动后不弹出系统Picker，弹出隐私提示弹窗。
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, false);
OH_AVScreenCapture_SetCaptureStrategy(g_avCapture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```


## 录屏模式说明

### 录制指定屏幕

即[OH_CAPTURE_SPECIFIED_SCREEN](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode)模式。

在此模式下，录屏应用指定录制某个屏幕的内容。默认选中videoCapInfo.displayId参数对应的屏幕。如果传入的displayId对应的屏幕不存在，则不做任何选中。

<!-- @[screenCapture_PCSpecifiedScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// 根据设备分辨率在config中配置录屏的宽度（px）、高度（px）。
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// 当不使用Picker时，通过OH_AVScreenCapture_StrategyForPickerPopUp设置为false，
// 开发者可通过设置录屏模式为OH_CAPTURE_SPECIFIED_SCREEN，传入具体屏幕ID来录屏。
config.captureMode = OH_CAPTURE_SPECIFIED_SCREEN;
config.videoInfo.videoCapInfo.displayId = 0;
```




### 录制主屏幕

即[OH_CAPTURE_HOME_SCREEN](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode)模式。

在此模式下，录屏应用录制设备主屏幕的内容。启动录屏后，配置的videoCapInfo.displayId参数不会生效，默认生效主屏的displayId。

<!-- @[screenCapture_PCHomeScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// 根据设备分辨率在config中配置录屏的宽度（px）、高度（px）。
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// 设置录屏模式为OH_CAPTURE_HOME_SCREEN。
config.captureMode = OH_CAPTURE_HOME_SCREEN;
```

### 录制指定窗口

即[OH_CAPTURE_SPECIFIED_WINDOW](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode)模式。适用于教学演示、在线课程、会议记录及特定内容采集等场景，聚焦特定窗口内容，避免全屏干扰。

应用需根据设备分辨率配置录屏的高度和宽度值并传入屏幕ID。

录屏某个指定窗口，需设置指定窗口ID。启动录屏后，系统会默认选中指定的窗口。

<!-- @[SetPCSpecifiedWindowScreenConfigBuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// 根据设备分辨率在config中配置录屏的宽度（px）、高度（px）。
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// 当不使用Picker时，通过OH_AVScreenCapture_StrategyForPickerPopUp设置为false，
// 开发者可通过设置录屏模式为OH_CAPTURE_SPECIFIED_WINDOW，传入具体窗口ID来录屏。
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// （可选）若有期望录制的窗口，可传入单个窗口ID。
g_missionIds = {61}; // 表示弹出的Picker默认选中61号窗口。
config.videoInfo.videoCapInfo.missionIDs = g_missionIds.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds.size());

// 在配置参数结束后执行“g_missionIds.clear()”。
```

若期望同时录制多个窗口，需要传入期望录制的窗口ID列表。

<!-- @[SetPCSpecifiedWindowScreenConfigBuffer2](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
uint64_t displayId = 0;
NativeDisplayManager_ErrorCode ret = OH_NativeDisplayManager_GetDefaultDisplayId(&displayId);

NativeDisplayManager_DisplayInfo* displayInfo = nullptr;
ret = OH_NativeDisplayManager_CreateDisplayById(displayId, &displayInfo);
if (ret != DISPLAY_MANAGER_OK || !displayInfo) {
    return;
}
// 根据设备分辨率在config中配置录屏的宽度（px）、高度（px）。
config.videoInfo.videoCapInfo.videoFrameWidth = displayInfo->width;
config.videoInfo.videoCapInfo.videoFrameHeight = displayInfo->height;
OH_NativeDisplayManager_DestroyDisplay(displayInfo);
displayInfo = nullptr;
// 设置录屏模式为OH_CAPTURE_SPECIFIED_WINDOW，传入屏幕ID。
config.captureMode = OH_CAPTURE_SPECIFIED_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// 传入多个窗口ID。
g_missionIds2 = {60, 61}; // 表示期望同时录制60、61号窗口。
config.videoInfo.videoCapInfo.missionIDs = g_missionIds2.data();
config.videoInfo.videoCapInfo.missionIDsLen = static_cast<int32_t>(g_missionIds2.size());

// 在配置参数结束后执行“g_missionIds2.clear()”。
```

### 录制虚拟扩展屏幕

从API版本26.0.1开始，支持[OH_CaptureMode](../../reference/apis-media-kit/capi-native-avscreen-capture-base-h.md#oh_capturemode).OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN模式，即可以创建虚拟扩展屏幕并对其内容进行录制。

在此模式下，系统会创建一个虚拟扩展屏幕，应用可对其内容进行录制。关于虚拟屏和扩展屏的概念说明请参见[屏幕管理开发术语](../../displaymanager/display-terminology.md)。

<!-- @[screenCapture_virtualExtendedScreen](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 在config中配置录虚拟扩展屏幕的宽度（px）、高度（px）。
int32_t width = 1920;
int32_t height = 1080;
config.videoInfo.videoCapInfo.videoFrameWidth = width;
config.videoInfo.videoCapInfo.videoFrameHeight = height;

// 设置录屏模式为虚拟扩展屏幕录制。
config.captureMode = OH_CAPTURE_VIRTUAL_EXTENDED_SCREEN;
// 创建的虚拟扩展屏幕绑定到displayId为0的屏幕上。
config.videoInfo.videoCapInfo.displayId = 0;
```

> **说明：**
>
> - 无论[OH_AVScreenCapture_StrategyForPickerPopUp()](../../reference/apis-media-kit/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup)设置为任何值，该模式下都不会弹出Picker。
>
> - 录制虚拟扩展屏幕时，扩展屏幕的显示模式受系统限制。针对有内置屏的设备，只能同时存在1个扩展屏幕；针对无内置屏的设备，最多可同时存在2个扩展屏幕。
