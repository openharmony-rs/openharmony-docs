# oh_window.h

## 概述

定义窗口管理的相关接口，主要用于设置和获取指定窗口的属性，以及设置指定窗口的状态栏样式、导航栏样式。

**库：** libnative_window_manager.so

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**相关模块：** [WindowManager](capi-arkui-windowmanager.md)

## 汇总

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [int32_t OH_WindowManager_SetWindowStatusBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)](#oh_windowmanager_setwindowstatusbarenabled) | - | 设置主窗口是否显示状态栏。 调用生效后返回并不表示状态栏的显示或隐藏已完成。主窗口在非全屏/最大化模式（智慧多窗悬浮窗、分屏等场景）下配置不生效，进入全屏/最大化模式后配置生效。 |
| [int32_t OH_WindowManager_SetWindowStatusBarColor(int32_t windowId, int32_t color)](#oh_windowmanager_setwindowstatusbarcolor) | - | 设置主窗口的状态栏内容颜色。 |
| [int32_t OH_WindowManager_SetWindowNavigationBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)](#oh_windowmanager_setwindownavigationbarenabled) | - | 设置主窗口是否显示导航栏或工具栏。当前工具栏仅Car设备支持。除Car设备以外，此接口仅在导航区域只能表现为三键导航的设备上生效。<!--RP2--><!--RP2End--> |
| [int32_t OH_WindowManager_GetWindowAvoidArea(int32_t windowId, WindowManager_AvoidAreaType type, WindowManager_AvoidArea\* avoidArea)](#oh_windowmanager_getwindowavoidarea) | - | 获取指定窗口的避让区域。 |
| [int32_t OH_WindowManager_IsWindowShown(int32_t windowId, bool\* isShow)](#oh_windowmanager_iswindowshown) | - | 判断指定窗口是否显示。 |
| [int32_t OH_WindowManager_ShowWindow(int32_t windowId)](#oh_windowmanager_showwindow) | - | 显示指定窗口。 |
| [int32_t OH_WindowManager_SetWindowTouchable(int32_t windowId, bool isTouchable)](#oh_windowmanager_setwindowtouchable) | - | 设置指定窗口是否可触。 |
| [int32_t OH_WindowManager_SetWindowFocusable(int32_t windowId, bool isFocusable)](#oh_windowmanager_setwindowfocusable) | - | 设置指定窗口是否可获焦。 |
| [int32_t OH_WindowManager_SetWindowBackgroundColor(int32_t windowId, const char\* color)](#oh_windowmanager_setwindowbackgroundcolor) | - | 设置指定窗口背景颜色。 |
| [int32_t OH_WindowManager_SetWindowBrightness(int32_t windowId, float brightness)](#oh_windowmanager_setwindowbrightness) | - | 指定主窗口设置窗口亮度。当窗口处于前台且获焦时，窗口亮度生效。 |
| [int32_t OH_WindowManager_SetWindowKeepScreenOn(int32_t windowId, bool isKeepScreenOn)](#oh_windowmanager_setwindowkeepscreenon) | - | 设置指定窗口是否开启屏幕常亮。 |
| [int32_t OH_WindowManager_SetWindowPrivacyMode(int32_t windowId, bool isPrivacy)](#oh_windowmanager_setwindowprivacymode) | - | 设置指定窗口是否开启隐私模式。 |
| [int32_t OH_WindowManager_GetWindowProperties(int32_t windowId, WindowManager_WindowProperties\* windowProperties)](#oh_windowmanager_getwindowproperties) | - | 获取指定窗口属性。 |
| [int32_t OH_WindowManager_Snapshot(int32_t windowId, OH_PixelmapNative\* pixelMap)](#oh_windowmanager_snapshot) | - | 获取指定窗口截图。 |
| [int32_t OH_WindowManager_GetAllWindowLayoutInfoList(int64_t displayId, WindowManager_Rect\*\* windowLayoutInfoList, size_t\* windowLayoutInfoSize)](#oh_windowmanager_getallwindowlayoutinfolist) | - | 获取指定屏幕上可见的窗口布局信息数组，按当前窗口层级排列，层级最高的对应数组下标为0。 |
| [void OH_WindowManager_ReleaseAllWindowLayoutInfoList(WindowManager_Rect\* windowLayoutInfoList)](#oh_windowmanager_releaseallwindowlayoutinfolist) | - | 释放窗口布局信息数组占用的内存。 |
| [int32_t OH_WindowManager_InjectTouchEvent(int32_t windowId, Input_TouchEvent\* touchEvent, int32_t windowX, int32_t windowY)](#oh_windowmanager_injecttouchevent) | - | 将多模触摸事件注入给目标窗口，仅支持注入同进程窗口，且该注入不会触发窗口焦点和层级变化，不会触发窗口拖拽，事件会直接发送给ArkUI。该接口需要在指定窗口加载UI之后调用。 |
| [int32_t OH_WindowManager_GetAllMainWindowInfo(WindowManager_MainWindowInfo\*\* infoList, size_t\* mainWindowInfoSize)](#oh_windowmanager_getallmainwindowinfo) | - | 获取全部主窗信息。 |
| [void OH_WindowManager_ReleaseAllMainWindowInfo(WindowManager_MainWindowInfo\* infoList)](#oh_windowmanager_releaseallmainwindowinfo) | - | 释放主窗口信息列表的内存。 |
| [typedef void (\*OH_WindowManager_WindowSnapshotCallback)(const OH_PixelmapNative\*\* snapshotPixelMapList, size_t snapshotListSize)](#oh_windowmanager_windowsnapshotcallback) | OH_WindowManager_WindowSnapshotCallback | 接收主窗口截图列表的回调接口。 |
| [int32_t OH_WindowManager_GetMainWindowSnapshot(int32_t\* windowIdList, size_t windowIdListSize, WindowManager_WindowSnapshotConfig config, OH_WindowManager_WindowSnapshotCallback callback)](#oh_windowmanager_getmainwindowsnapshot) | - | 获取一个或多个指定windowId的主窗口截图。 |
| [void OH_WindowManager_ReleaseMainWindowSnapshot(const OH_PixelmapNative\* snapshotPixelMapList)](#oh_windowmanager_releasemainwindowsnapshot) | - | 释放主窗口截图列表的内存。 |
| [int32_t OH_WindowManager_LockCursor(int32_t windowId, bool isCursorFollowMovement)](#oh_windowmanager_lockcursor) | - | 锁定鼠标光标，控制鼠标光标不超过指定窗口区域，同时可控制光标是否跟随鼠标移动。仅支持获焦窗口调用，失焦之后会自动取消锁定。 |
| [int32_t OH_WindowManager_UnlockCursor(int32_t windowId)](#oh_windowmanager_unlockcursor) | - | 清除窗口设置的鼠标光标指定的模式。 |
| [int32_t OH_WindowManager_FrameMetrics_IsFirstDrawFrame(const OH_WindowManager_FrameMetrics\* metrics, bool\* isFirstDrawFrame)](#oh_windowmanager_framemetrics_isfirstdrawframe) | - | 判断当前帧是否为首帧。 |
| [int32_t OH_WindowManager_FrameMetrics_GetInputHandlingDuration(const OH_WindowManager_FrameMetrics\* metrics, uint64_t\* duration)](#oh_windowmanager_framemetrics_getinputhandlingduration) | - | 获取当前帧中手势处理的耗时。 |
| [int32_t OH_WindowManager_FrameMetrics_GetLayoutMeasureDuration(const OH_WindowManager_FrameMetrics\* metrics, uint64_t\* duration)](#oh_windowmanager_framemetrics_getlayoutmeasureduration) | - | 获取当前帧中布局测量的耗时。 |
| [int32_t OH_WindowManager_FrameMetrics_GetVsyncTimestamp(const OH_WindowManager_FrameMetrics\* metrics, uint64_t\* timestamp)](#oh_windowmanager_framemetrics_getvsynctimestamp) | - | 获取当前帧开始的时间戳。 |
| [int32_t OH_WindowManager_FrameMetrics_GetTotalDuration(const OH_WindowManager_FrameMetrics \*metrics, uint64_t \*duration)](#oh_windowmanager_framemetrics_gettotalduration) | - | 获取当前帧从开始渲染到最终提交显示子系统的总耗时。 |
| [int32_t OH_WindowManager_FrameMetrics_GetAnimationDuration(const OH_WindowManager_FrameMetrics \*metrics, uint64_t \*duration)](#oh_windowmanager_framemetrics_getanimationduration) | - | 获取当前帧执行动画回调的耗时 |
| [int32_t OH_WindowManager_FrameMetrics_GetIntendedVsyncTimestamp(const OH_WindowManager_FrameMetrics \*metrics, uint64_t \*timestamp)](#oh_windowmanager_framemetrics_getintendedvsynctimestamp) | - | 获取当前帧预期的垂直同步（VSync）起始时间戳。 |
| [int32_t OH_WindowManager_RegisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)](#oh_windowmanager_registerframemetricsmeasuredcallback) | - | 订阅窗口帧率指标变更监听事件。 该接口依赖窗口页面内容加载，即需要在ArkTS侧loadContent()接口或setUIContent()接口生效后调用。 应用注册帧率指标变更监听后，仅当客户端UI内容发生重绘（例如页面切换、响应式组件交互、设置背景色和透明度等）时才会触发已注册回调。 如需取消订阅，请使用[OH_WindowManager_UnregisterFrameMetricsMeasuredCallback](capi-oh-window-h.md#oh_windowmanager_unregisterframemetricsmeasuredcallback)接口。 |
| [int32_t OH_WindowManager_UnregisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)](#oh_windowmanager_unregisterframemetricsmeasuredcallback) | - | 取消订阅窗口帧率指标变更监听事件。 该接口依赖窗口页面内容加载，即需要在ArkTS侧loadContent()接口或setUIContent()接口生效后调用。 如需订阅，请使用[OH_WindowManager_RegisterFrameMetricsMeasuredCallback](capi-oh-window-h.md#oh_windowmanager_registerframemetricsmeasuredcallback)接口。 |
| [int32_t OH_WindowManager_DensityInfo_GetDefaultDensity(const OH_WindowManager_DensityInfo\* info, float\* density)](#oh_windowmanager_densityinfo_getdefaultdensity) | - | 获取窗口所在屏幕的系统默认显示大小缩放因子。 |
| [int32_t OH_WindowManager_DensityInfo_GetSystemDensity(const OH_WindowManager_DensityInfo\* info, float\* density)](#oh_windowmanager_densityinfo_getsystemdensity) | - | 获取窗口所在屏幕的系统显示大小缩放因子。 |
| [int32_t OH_WindowManager_DensityInfo_GetCustomDensity(const OH_WindowManager_DensityInfo\* info, float\* density)](#oh_windowmanager_densityinfo_getcustomdensity) | - | 获取窗口的自定义显示大小缩放因子。 |
| [int32_t OH_WindowManager_GetDensityInfoCopy(int32_t windowId, const OH_WindowManager_DensityInfo\*\* info)](#oh_windowmanager_getdensityinfocopy) | - | 获取窗口所在屏幕的系统显示大小缩放系数，窗口所在屏幕的系统默认显示大小缩放系数， 以及当前窗口自定义设置的显示大小缩放系数。 |
| [int32_t OH_WindowManager_RegisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)](#oh_windowmanager_registerdensityinfochangecallback) | - | Listen for changes in the display size scaling factor information of the window. The callback function is triggered when any of the system display size scaling factor, system default display size scaling factor, or custom display size scaling factor of the screen where the window resides changes. |
| [int32_t OH_WindowManager_UnregisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)](#oh_windowmanager_unregisterdensityinfochangecallback) | - | Unlisten for changes in the display size scaling factor information of the window. The callback function is triggered when any of the system display size scaling factor, system default display size scaling factor, or custom display size scaling factor of the screen where the window resides changes. |
| [int32_t OH_WindowManager_DensityInfo_Release(const OH_WindowManager_DensityInfo\* info)](#oh_windowmanager_densityinfo_release) | - | 释放DensityInfo指针指向的内存空间 |

## 函数说明

### OH_WindowManager_SetWindowStatusBarEnabled()

```c
int32_t OH_WindowManager_SetWindowStatusBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)
```

**描述：**

设置主窗口是否显示状态栏。 调用生效后返回并不表示状态栏的显示或隐藏已完成。主窗口在非全屏/最大化模式（智慧多窗悬浮窗、分屏等场景）下配置不生效，进入全屏/最大化模式后配置生效。

<!--Device-int32_t OH_WindowManager_SetWindowStatusBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)--><!--Device-int32_t OH_WindowManager_SetWindowStatusBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 主窗口id。传入非主窗口id时调用无效。不存在对应窗口id时接口返回错误码WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL。 |
| bool enabled | 设置状态栏是否显示。true表示设置状态栏显示，false表示设置状态栏隐藏。 |
| bool enableAnimation | 设置是否开启状态栏的显隐动画。true表示开启状态栏的显隐动画，false表示关闭状态栏的显隐动画。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowStatusBarColor()

```c
int32_t OH_WindowManager_SetWindowStatusBarColor(int32_t windowId, int32_t color)
```

**描述：**

设置主窗口的状态栏内容颜色。

<!--Device-int32_t OH_WindowManager_SetWindowStatusBarColor(int32_t windowId, int32_t color)--><!--Device-int32_t OH_WindowManager_SetWindowStatusBarColor(int32_t windowId, int32_t color)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 主窗口id。传入非主窗口id时调用无效。不存在对应窗口id时接口返回错误码WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL。 |
| int32_t color | 要设置的颜色值，格式为ARGB。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowNavigationBarEnabled()

```c
int32_t OH_WindowManager_SetWindowNavigationBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)
```

**描述：**

设置主窗口是否显示导航栏或工具栏。当前工具栏仅Car设备支持。除Car设备以外，此接口仅在导航区域只能表现为三键导航的设备上生效。<!--RP2--><!--RP2End-->

<!--Device-int32_t OH_WindowManager_SetWindowNavigationBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)--><!--Device-int32_t OH_WindowManager_SetWindowNavigationBarEnabled(int32_t windowId, bool enabled, bool enableAnimation)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 主窗口id。传入非主窗口id时调用无效。不存在对应窗口id时接口返回错误码WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL。 |
| bool enabled | 设置导航栏是否显示。true表示设置导航栏显示，false表示设置导航栏隐藏。 |
| bool enableAnimation | 设置是否开启导航栏的显隐动画。true表示开启导航栏的显隐动画，false表示关闭导航栏的显隐动画。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_GetWindowAvoidArea()

```c
int32_t OH_WindowManager_GetWindowAvoidArea(int32_t windowId, WindowManager_AvoidAreaType type, WindowManager_AvoidArea* avoidArea)
```

**描述：**

获取指定窗口的避让区域。

<!--Device-int32_t OH_WindowManager_GetWindowAvoidArea(int32_t windowId, WindowManager_AvoidAreaType type, WindowManager_AvoidArea* avoidArea)--><!--Device-int32_t OH_WindowManager_GetWindowAvoidArea(int32_t windowId, WindowManager_AvoidAreaType type, WindowManager_AvoidArea* avoidArea)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| [WindowManager_AvoidAreaType](capi-oh-window-comm-h.md#windowmanager_avoidareatype) type | 避让区域的类型。 |
| [WindowManager_AvoidArea](capi-windowmanager-windowmanager-avoidarea.md)\* avoidArea | 返回指向指定窗口的避让区域的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功，返回指向对应窗口id的避让区域的指针。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_IsWindowShown()

```c
int32_t OH_WindowManager_IsWindowShown(int32_t windowId, bool* isShow)
```

**描述：**

判断指定窗口是否显示。

<!--Device-int32_t OH_WindowManager_IsWindowShown(int32_t windowId, bool* isShow)--><!--Device-int32_t OH_WindowManager_IsWindowShown(int32_t windowId, bool* isShow)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| bool\* isShow | 返回指定窗口是否显示的结果。true表示指定窗口显示，false表示指定窗口不显示，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。 |

### OH_WindowManager_ShowWindow()

```c
int32_t OH_WindowManager_ShowWindow(int32_t windowId)
```

**描述：**

显示指定窗口。

<!--Device-int32_t OH_WindowManager_ShowWindow(int32_t windowId)--><!--Device-int32_t OH_WindowManager_ShowWindow(int32_t windowId)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowTouchable()

```c
int32_t OH_WindowManager_SetWindowTouchable(int32_t windowId, bool isTouchable)
```

**描述：**

设置指定窗口是否可触。

<!--Device-int32_t OH_WindowManager_SetWindowTouchable(int32_t windowId, bool isTouchable)--><!--Device-int32_t OH_WindowManager_SetWindowTouchable(int32_t windowId, bool isTouchable)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| bool isTouchable | 窗口是否可触。true表示窗口可触，false表示窗口不可触。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowFocusable()

```c
int32_t OH_WindowManager_SetWindowFocusable(int32_t windowId, bool isFocusable)
```

**描述：**

设置指定窗口是否可获焦。

<!--Device-int32_t OH_WindowManager_SetWindowFocusable(int32_t windowId, bool isFocusable)--><!--Device-int32_t OH_WindowManager_SetWindowFocusable(int32_t windowId, bool isFocusable)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| bool isFocusable | 窗口是否可获焦。true表示窗口可获焦，false表示窗口不可获焦。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowBackgroundColor()

```c
int32_t OH_WindowManager_SetWindowBackgroundColor(int32_t windowId, const char* color)
```

**描述：**

设置指定窗口背景颜色。

<!--Device-int32_t OH_WindowManager_SetWindowBackgroundColor(int32_t windowId, const char* color)--><!--Device-int32_t OH_WindowManager_SetWindowBackgroundColor(int32_t windowId, const char* color)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| const char\* color | 设置窗口的背景色。该参数为字符串类型，格式为十六进制RGB或ARGB颜色。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。 |

### OH_WindowManager_SetWindowBrightness()

```c
int32_t OH_WindowManager_SetWindowBrightness(int32_t windowId, float brightness)
```

**描述：**

指定主窗口设置窗口亮度。当窗口处于前台且获焦时，窗口亮度生效。

<!--Device-int32_t OH_WindowManager_SetWindowBrightness(int32_t windowId, float brightness)--><!--Device-int32_t OH_WindowManager_SetWindowBrightness(int32_t windowId, float brightness)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| float brightness | 指定的屏幕亮度值。该参数为浮点数，取值范围为[0.0, 1.0]或-1.0。1.0表示最亮，-1.0表示恢复成设置窗口亮度前的系统控制中心亮度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowKeepScreenOn()

```c
int32_t OH_WindowManager_SetWindowKeepScreenOn(int32_t windowId, bool isKeepScreenOn)
```

**描述：**

设置指定窗口是否开启屏幕常亮。

<!--Device-int32_t OH_WindowManager_SetWindowKeepScreenOn(int32_t windowId, bool isKeepScreenOn)--><!--Device-int32_t OH_WindowManager_SetWindowKeepScreenOn(int32_t windowId, bool isKeepScreenOn)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| bool isKeepScreenOn | 指定窗口是否开启屏幕常亮。true表示开启屏幕常亮，false表示关闭屏幕常亮。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_SetWindowPrivacyMode()

```c
int32_t OH_WindowManager_SetWindowPrivacyMode(int32_t windowId, bool isPrivacy)
```

**描述：**

设置指定窗口是否开启隐私模式。

<!--Device-int32_t OH_WindowManager_SetWindowPrivacyMode(int32_t windowId, bool isPrivacy)--><!--Device-int32_t OH_WindowManager_SetWindowPrivacyMode(int32_t windowId, bool isPrivacy)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**需要权限：** ohos.permission.PRIVACY_WINDOW

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| bool isPrivacy | 指定窗口是否开启隐私模式。true表示开启隐私模式，false表示关闭隐私模式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。返回WINDOW_MANAGER_ERRORCODE_NO_PERMISSION，权限校验错误。 |

### OH_WindowManager_GetWindowProperties()

```c
int32_t OH_WindowManager_GetWindowProperties(int32_t windowId, WindowManager_WindowProperties* windowProperties)
```

**描述：**

获取指定窗口属性。

<!--Device-int32_t OH_WindowManager_GetWindowProperties(int32_t windowId, WindowManager_WindowProperties* windowProperties)--><!--Device-int32_t OH_WindowManager_GetWindowProperties(int32_t windowId, WindowManager_WindowProperties* windowProperties)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| [WindowManager_WindowProperties](capi-windowmanager-windowmanager-windowproperties.md)\* windowProperties | 返回指向指定窗口的属性的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功，在windowProperties中返回窗口属性的指针。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。 |

### OH_WindowManager_Snapshot()

```c
int32_t OH_WindowManager_Snapshot(int32_t windowId, OH_PixelmapNative* pixelMap)
```

**描述：**

获取指定窗口截图。

<!--Device-int32_t OH_WindowManager_Snapshot(int32_t windowId, OH_PixelmapNative* pixelMap)--><!--Device-int32_t OH_WindowManager_Snapshot(int32_t windowId, OH_PixelmapNative* pixelMap)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 窗口id非法或者窗口已经销毁，不能获取指定窗口截图，需要传入有效的窗口id才能成功获取指定窗口截图。 请通过窗口对象调用getWindowProperties()接口（ArkTS接口）获取有效的窗口id。 |
| [OH_PixelmapNative](../../apis-input-kit/c-apis/capi-input-oh-pixelmapnative.md)\* pixelMap | 返回指向指定窗口的截图的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功，在返回pixelMap中的像素图的指针。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_GetAllWindowLayoutInfoList()

```c
int32_t OH_WindowManager_GetAllWindowLayoutInfoList(int64_t displayId, WindowManager_Rect** windowLayoutInfoList, size_t* windowLayoutInfoSize)
```

**描述：**

获取指定屏幕上可见的窗口布局信息数组，按当前窗口层级排列，层级最高的对应数组下标为0。

<!--Device-int32_t OH_WindowManager_GetAllWindowLayoutInfoList(int64_t displayId, WindowManager_Rect** windowLayoutInfoList, size_t* windowLayoutInfoSize)--><!--Device-int32_t OH_WindowManager_GetAllWindowLayoutInfoList(int64_t displayId, WindowManager_Rect** windowLayoutInfoList, size_t* windowLayoutInfoSize)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int64_t displayId | 指定屏幕的id。请通过窗口对象调用getWindowProperties()接口（ArkTS接口）获取有效的屏幕id。 |
| [WindowManager_Rect](capi-windowmanager-windowmanager-rect.md)\*\* windowLayoutInfoList | 指定屏幕上可见的窗口布局信息数组的数组指针，作为出参使用。 |
| size_t\* windowLayoutInfoSize | 指定屏幕上可见的窗口布局信息数组长度的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功，返回指定屏幕上可见的窗口布局信息数组的数组指针和数组长度的指针。返回WINDOW_MANAGER_ERRORCODE_INVALID_PARAM，表示参数错误。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_ReleaseAllWindowLayoutInfoList()

```c
void OH_WindowManager_ReleaseAllWindowLayoutInfoList(WindowManager_Rect* windowLayoutInfoList)
```

**描述：**

释放窗口布局信息数组占用的内存。

<!--Device-void OH_WindowManager_ReleaseAllWindowLayoutInfoList(WindowManager_Rect* windowLayoutInfoList)--><!--Device-void OH_WindowManager_ReleaseAllWindowLayoutInfoList(WindowManager_Rect* windowLayoutInfoList)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [WindowManager_Rect](capi-windowmanager-windowmanager-rect.md)\* windowLayoutInfoList | 指定屏幕上可见的窗口布局信息数组的数组指针，可通过[OH_WindowManager_GetAllWindowLayoutInfoList](capi-oh-window-h.md#oh_windowmanager_getallwindowlayoutinfolist)接口获取。 |

### OH_WindowManager_InjectTouchEvent()

```c
int32_t OH_WindowManager_InjectTouchEvent(int32_t windowId, Input_TouchEvent* touchEvent, int32_t windowX, int32_t windowY)
```

**描述：**

将多模触摸事件注入给目标窗口，仅支持注入同进程窗口，且该注入不会触发窗口焦点和层级变化，不会触发窗口拖拽，事件会直接发送给ArkUI。该接口需要在指定窗口加载UI之后调用。

<!--Device-int32_t OH_WindowManager_InjectTouchEvent(int32_t windowId, Input_TouchEvent* touchEvent, int32_t windowX, int32_t windowY)--><!--Device-int32_t OH_WindowManager_InjectTouchEvent(int32_t windowId, Input_TouchEvent* touchEvent, int32_t windowX, int32_t windowY)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口id。默认值为0。该参数为整数。 |
| [Input_TouchEvent](../../apis-input-kit/c-apis/capi-input-input-touchevent.md)\* touchEvent | 多模触摸事件，具体可见[Input_TouchEvent](../../apis-input-kit/c-apis/capi-input-input-touchevent.md)，事件定义在oh_input_manager.h中。该参数包含的部分字段有参数限制，其中， action应为大于等于0且小于等于3的整数；id、displayX、displayY和actionTime应为不小于0的整数。 以上参数不符合限制条件会返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示：窗口管理器服务异常。 |
| int32_t windowX | 注入事件相对于注入窗口的落点横坐标。该参数为整数。 |
| int32_t windowY | 注入事件相对于注入窗口的落点纵坐标。该参数为整数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_GetAllMainWindowInfo()

```c
int32_t OH_WindowManager_GetAllMainWindowInfo(WindowManager_MainWindowInfo** infoList, size_t* mainWindowInfoSize)
```

**描述：**

获取全部主窗信息。

<!--Device-int32_t OH_WindowManager_GetAllMainWindowInfo(WindowManager_MainWindowInfo** infoList, size_t* mainWindowInfoSize)--><!--Device-int32_t OH_WindowManager_GetAllMainWindowInfo(WindowManager_MainWindowInfo** infoList, size_t* mainWindowInfoSize)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**需要权限：** ohos.permission.CUSTOM_SCREEN_CAPTURE

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [WindowManager_MainWindowInfo](capi-windowmanager-windowmanager-mainwindowinfo.md)\*\* infoList | 指向主窗口信息列表的指针，作为出参使用。 |
| size_t\* mainWindowInfoSize | 指向主窗口信息数组长度的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_NO_PERMISSION，权限校验错误。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_ReleaseAllMainWindowInfo()

```c
void OH_WindowManager_ReleaseAllMainWindowInfo(WindowManager_MainWindowInfo* infoList)
```

**描述：**

释放主窗口信息列表的内存。

<!--Device-void OH_WindowManager_ReleaseAllMainWindowInfo(WindowManager_MainWindowInfo* infoList)--><!--Device-void OH_WindowManager_ReleaseAllMainWindowInfo(WindowManager_MainWindowInfo* infoList)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [WindowManager_MainWindowInfo](capi-windowmanager-windowmanager-mainwindowinfo.md)\* infoList | 主窗信息列表。 |

### OH_WindowManager_WindowSnapshotCallback()

```c
typedef void (*OH_WindowManager_WindowSnapshotCallback)(const OH_PixelmapNative** snapshotPixelMapList, size_t snapshotListSize)
```

**描述：**

接收主窗口截图列表的回调接口。

<!--Device-typedef void (*OH_WindowManager_WindowSnapshotCallback)(const OH_PixelmapNative** snapshotPixelMapList, size_t snapshotListSize)--><!--Device-typedef void (*OH_WindowManager_WindowSnapshotCallback)(const OH_PixelmapNative** snapshotPixelMapList, size_t snapshotListSize)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PixelmapNative](../../apis-input-kit/c-apis/capi-input-oh-pixelmapnative.md)\*\* snapshotPixelMapList | 窗口截图列表。 |
| size_t snapshotListSize | 窗口截图列表的大小。 |

### OH_WindowManager_GetMainWindowSnapshot()

```c
int32_t OH_WindowManager_GetMainWindowSnapshot(int32_t* windowIdList, size_t windowIdListSize, WindowManager_WindowSnapshotConfig config, OH_WindowManager_WindowSnapshotCallback callback)
```

**描述：**

获取一个或多个指定windowId的主窗口截图。

<!--Device-int32_t OH_WindowManager_GetMainWindowSnapshot(int32_t* windowIdList, size_t windowIdListSize, WindowManager_WindowSnapshotConfig config, OH_WindowManager_WindowSnapshotCallback callback)--><!--Device-int32_t OH_WindowManager_GetMainWindowSnapshot(int32_t* windowIdList, size_t windowIdListSize, WindowManager_WindowSnapshotConfig config, OH_WindowManager_WindowSnapshotCallback callback)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**需要权限：** ohos.permission.CUSTOM_SCREEN_CAPTURE

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t\* windowIdList | 需要获取截图的主窗口ID列表。 |
| size_t windowIdListSize | 主窗口ID列表的长度。 |
| [WindowManager_WindowSnapshotConfig](capi-windowmanager-windowmanager-windowsnapshotconfig.md) config | 获取窗口截图时的配置信息。 |
| [OH_WindowManager_WindowSnapshotCallback](capi-oh-window-h.md#oh_windowmanager_windowsnapshotcallback) callback | 获取窗口截图的回调对象。用于返回窗口截图列表，并按照指定的窗口ID列表顺序排列。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_NO_PERMISSION，权限校验错误。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持功能。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_ReleaseMainWindowSnapshot()

```c
void OH_WindowManager_ReleaseMainWindowSnapshot(const OH_PixelmapNative* snapshotPixelMapList)
```

**描述：**

释放主窗口截图列表的内存。

<!--Device-void OH_WindowManager_ReleaseMainWindowSnapshot(const OH_PixelmapNative* snapshotPixelMapList)--><!--Device-void OH_WindowManager_ReleaseMainWindowSnapshot(const OH_PixelmapNative* snapshotPixelMapList)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PixelmapNative](../../apis-input-kit/c-apis/capi-input-oh-pixelmapnative.md)\* snapshotPixelMapList | 窗口截图列表。 |

### OH_WindowManager_LockCursor()

```c
int32_t OH_WindowManager_LockCursor(int32_t windowId, bool isCursorFollowMovement)
```

**描述：**

锁定鼠标光标，控制鼠标光标不超过指定窗口区域，同时可控制光标是否跟随鼠标移动。仅支持获焦窗口调用，失焦之后会自动取消锁定。

<!--Device-int32_t OH_WindowManager_LockCursor(int32_t windowId, bool isCursorFollowMovement)--><!--Device-int32_t OH_WindowManager_LockCursor(int32_t windowId, bool isCursorFollowMovement)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**需要权限：** ohos.permission.LOCK_WINDOW_CURSOR

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口ID。该参数为整数。 |
| bool isCursorFollowMovement | 设置鼠标光标的锁定模式，若为true，则光标会跟随鼠标移动；若为false，则光标不会跟随鼠标移动。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_NO_PERMISSION，表示没有权限调用该接口。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持该设备。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_UnlockCursor()

```c
int32_t OH_WindowManager_UnlockCursor(int32_t windowId)
```

**描述：**

清除窗口设置的鼠标光标指定的模式。

<!--Device-int32_t OH_WindowManager_UnlockCursor(int32_t windowId)--><!--Device-int32_t OH_WindowManager_UnlockCursor(int32_t windowId)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**需要权限：** ohos.permission.LOCK_WINDOW_CURSOR

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口ID。该参数为整数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_NO_PERMISSION，表示没有权限调用该接口。返回WINDOW_MANAGER_ERRORCODE_DEVICE_NOT_SUPPORTED，表示不支持该设备。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_SYSTEM_ABNORMAL，表示窗口管理器服务异常。 |

### OH_WindowManager_FrameMetrics_IsFirstDrawFrame()

```c
int32_t OH_WindowManager_FrameMetrics_IsFirstDrawFrame(const OH_WindowManager_FrameMetrics* metrics, bool* isFirstDrawFrame)
```

**描述：**

判断当前帧是否为首帧。

<!--Device-int32_t OH_WindowManager_FrameMetrics_IsFirstDrawFrame(const OH_WindowManager_FrameMetrics* metrics, bool* isFirstDrawFrame)--><!--Device-int32_t OH_WindowManager_FrameMetrics_IsFirstDrawFrame(const OH_WindowManager_FrameMetrics* metrics, bool* isFirstDrawFrame)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md)\* metrics | 帧率指标数据对象。 |
| bool\* isFirstDrawFrame | 作为出参使用，表示当前帧是否为首帧，true表示是首帧，false表示不是首帧。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetInputHandlingDuration()

```c
int32_t OH_WindowManager_FrameMetrics_GetInputHandlingDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)
```

**描述：**

获取当前帧中手势处理的耗时。

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetInputHandlingDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetInputHandlingDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md)\* metrics | 帧率指标数据对象。 |
| uint64_t\* duration | 作为出参使用，表示当前帧中手势处理的耗时，单位为纳秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetLayoutMeasureDuration()

```c
int32_t OH_WindowManager_FrameMetrics_GetLayoutMeasureDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)
```

**描述：**

获取当前帧中布局测量的耗时。

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetLayoutMeasureDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetLayoutMeasureDuration(const OH_WindowManager_FrameMetrics* metrics, uint64_t* duration)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md)\* metrics | 帧率指标数据对象。 |
| uint64_t\* duration | 作为出参使用，表示当前帧中布局测量的耗时，单位为纳秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetVsyncTimestamp()

```c
int32_t OH_WindowManager_FrameMetrics_GetVsyncTimestamp(const OH_WindowManager_FrameMetrics* metrics, uint64_t* timestamp)
```

**描述：**

获取当前帧开始的时间戳。

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetVsyncTimestamp(const OH_WindowManager_FrameMetrics* metrics, uint64_t* timestamp)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetVsyncTimestamp(const OH_WindowManager_FrameMetrics* metrics, uint64_t* timestamp)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md)\* metrics | 帧率指标数据对象。 |
| uint64_t\* timestamp | 作为出参使用，表示当前帧开始的时间戳，单位为纳秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetTotalDuration()

```c
int32_t OH_WindowManager_FrameMetrics_GetTotalDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)
```

**描述：**

获取当前帧从开始渲染到最终提交显示子系统的总耗时。

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetTotalDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetTotalDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md) \*metrics | 入参，帧率指标数据对象，不能为空。 |
| uint64_t \*duration | 作为出参使用，表示当前帧从开始渲染到最终提交显示子系统的总耗时，单位为纳秒，不能为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。<ul> <li>返回OK，表示函数调用成功。</li> <li>返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。</li> </ul>具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetAnimationDuration()

```c
int32_t OH_WindowManager_FrameMetrics_GetAnimationDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)
```

**描述：**

获取当前帧执行动画回调的耗时

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetAnimationDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetAnimationDuration(const OH_WindowManager_FrameMetrics *metrics, uint64_t *duration)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md) \*metrics | 入参，帧率指标数据对象，不能为空。 |
| uint64_t \*duration | 作为出参使用，表示当前帧执行动画回调的耗时，单位为纳秒，不能为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。<ul> <li>返回OK，表示函数调用成功。</li> <li>返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。</li> </ul>具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_FrameMetrics_GetIntendedVsyncTimestamp()

```c
int32_t OH_WindowManager_FrameMetrics_GetIntendedVsyncTimestamp(const OH_WindowManager_FrameMetrics *metrics, uint64_t *timestamp)
```

**描述：**

获取当前帧预期的垂直同步（VSync）起始时间戳。

<!--Device-int32_t OH_WindowManager_FrameMetrics_GetIntendedVsyncTimestamp(const OH_WindowManager_FrameMetrics *metrics, uint64_t *timestamp)--><!--Device-int32_t OH_WindowManager_FrameMetrics_GetIntendedVsyncTimestamp(const OH_WindowManager_FrameMetrics *metrics, uint64_t *timestamp)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_FrameMetrics](capi-windowmanager-oh-windowmanager-framemetrics.md) \*metrics | 入参，帧率指标数据对象，不能为空。 |
| uint64_t \*timestamp | 作为出参使用，表示当前帧预期的垂直同步（VSync）起始时间戳，单位为纳秒，不能为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。<ul> <li>返回OK，表示函数调用成功。</li> <li>返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。</li> </ul>具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_RegisterFrameMetricsMeasuredCallback()

```c
int32_t OH_WindowManager_RegisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)
```

**描述：**

订阅窗口帧率指标变更监听事件。 该接口依赖窗口页面内容加载，即需要在ArkTS侧loadContent()接口或setUIContent()接口生效后调用。 应用注册帧率指标变更监听后，仅当客户端UI内容发生重绘（例如页面切换、响应式组件交互、设置背景色和透明度等）时才会触发已注册回调。 如需取消订阅，请使用[OH_WindowManager_UnregisterFrameMetricsMeasuredCallback](capi-oh-window-h.md#oh_windowmanager_unregisterframemetricsmeasuredcallback)接口。

<!--Device-int32_t OH_WindowManager_RegisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)--><!--Device-int32_t OH_WindowManager_RegisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口ID。 |
| [OH_WindowManager_FrameMetricsMeasuredCallback](capi-oh-window-comm-h.md#oh_windowmanager_framemetricsmeasuredcallback) callback | 用于返回帧率指标结果的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。可能原因：1. 窗口未创建或已销毁；2. 窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_UnregisterFrameMetricsMeasuredCallback()

```c
int32_t OH_WindowManager_UnregisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)
```

**描述：**

取消订阅窗口帧率指标变更监听事件。 该接口依赖窗口页面内容加载，即需要在ArkTS侧loadContent()接口或setUIContent()接口生效后调用。 如需订阅，请使用[OH_WindowManager_RegisterFrameMetricsMeasuredCallback](capi-oh-window-h.md#oh_windowmanager_registerframemetricsmeasuredcallback)接口。

<!--Device-int32_t OH_WindowManager_UnregisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)--><!--Device-int32_t OH_WindowManager_UnregisterFrameMetricsMeasuredCallback(int32_t windowId, OH_WindowManager_FrameMetricsMeasuredCallback callback)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建窗口时的窗口ID。 |
| [OH_WindowManager_FrameMetricsMeasuredCallback](capi-oh-window-comm-h.md#oh_windowmanager_framemetricsmeasuredcallback) callback | 用于返回帧率指标结果的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回结果代码。返回OK，表示函数调用成功。返回WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL，表示窗口状态异常。可能原因：1. 窗口未创建或已销毁；2. 窗口状态异常。返回WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM，表示参数错误，对应参数取值范围不合理。具体可见[WindowManager_ErrorCode](capi-oh-window-comm-h.md#windowmanager_errorcode)。 |

### OH_WindowManager_DensityInfo_GetDefaultDensity()

```c
int32_t OH_WindowManager_DensityInfo_GetDefaultDensity(const OH_WindowManager_DensityInfo* info, float* density)
```

**描述：**

获取窗口所在屏幕的系统默认显示大小缩放因子。

<!--Device-int32_t OH_WindowManager_DensityInfo_GetDefaultDensity(const OH_WindowManager_DensityInfo* info, float* density)--><!--Device-int32_t OH_WindowManager_DensityInfo_GetDefaultDensity(const OH_WindowManager_DensityInfo* info, float* density)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_DensityInfo](capi-windowmanager-oh-windowmanager-densityinfo.md)\* info | 显示当前窗口的大小缩放因子信息。 |
| float\* density | 系统默认显示尺寸比例因子 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。WS_OK函数调用成功。WINDOWS_MANAGER_ERRORCODE_INCORRECT_PARAM参数错误。可能原因：1.参数范围非法。 |

### OH_WindowManager_DensityInfo_GetSystemDensity()

```c
int32_t OH_WindowManager_DensityInfo_GetSystemDensity(const OH_WindowManager_DensityInfo* info, float* density)
```

**描述：**

获取窗口所在屏幕的系统显示大小缩放因子。

<!--Device-int32_t OH_WindowManager_DensityInfo_GetSystemDensity(const OH_WindowManager_DensityInfo* info, float* density)--><!--Device-int32_t OH_WindowManager_DensityInfo_GetSystemDensity(const OH_WindowManager_DensityInfo* info, float* density)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_DensityInfo](capi-windowmanager-oh-windowmanager-densityinfo.md)\* info | 显示当前窗口的大小缩放因子信息。 |
| float\* density | 系统显示尺寸比例因子 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。WS_OK函数调用成功。WINDOWS_MANAGER_ERRORCODE_INCORRECT_PARAM参数错误。可能原因：1.参数范围非法。 |

### OH_WindowManager_DensityInfo_GetCustomDensity()

```c
int32_t OH_WindowManager_DensityInfo_GetCustomDensity(const OH_WindowManager_DensityInfo* info, float* density)
```

**描述：**

获取窗口的自定义显示大小缩放因子。

<!--Device-int32_t OH_WindowManager_DensityInfo_GetCustomDensity(const OH_WindowManager_DensityInfo* info, float* density)--><!--Device-int32_t OH_WindowManager_DensityInfo_GetCustomDensity(const OH_WindowManager_DensityInfo* info, float* density)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_DensityInfo](capi-windowmanager-oh-windowmanager-densityinfo.md)\* info | 当前窗口所在屏幕的显示大小缩放因子信息。 |
| float\* density | 窗口的自定义显示大小缩放因子。返回值-1表示没有自定义 已设置显示大小缩放因子，或已重置。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。WS_OK函数调用成功。WINDOWS_MANAGER_ERRORCODE_INCORRECT_PARAM参数错误。可能原因：1.参数范围非法。 |

### OH_WindowManager_GetDensityInfoCopy()

```c
int32_t OH_WindowManager_GetDensityInfoCopy(int32_t windowId, const OH_WindowManager_DensityInfo** info)
```

**描述：**

获取窗口所在屏幕的系统显示大小缩放系数，窗口所在屏幕的系统默认显示大小缩放系数， 以及当前窗口自定义设置的显示大小缩放系数。

<!--Device-int32_t OH_WindowManager_GetDensityInfoCopy(int32_t windowId, const OH_WindowManager_DensityInfo** info)--><!--Device-int32_t OH_WindowManager_GetDensityInfoCopy(int32_t windowId, const OH_WindowManager_DensityInfo** info)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | 创建window时的WindowId。 |
| [const OH_WindowManager_DensityInfo](capi-windowmanager-oh-windowmanager-densityinfo.md)\*\* info | 显示当前窗口的显示密度信息。 返回值NULL表示当前设备不支持此接口。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。WS_OK函数调用成功。WINDOWS_MANAGER_ERRORCODE_STATE_ABNORMAL此窗口状态不正常。可能原因：1.窗口不被创建或销毁；2.该窗口状态不正常。WINDOWS_MANAGER_ERRORCODE_INCORRECT_PARAM参数错误。可能原因：1.参数范围非法。 |

### OH_WindowManager_RegisterDensityInfoChangeCallback()

```c
int32_t OH_WindowManager_RegisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)
```

**描述：**

Listen for changes in the display size scaling factor information of the window. The callback function is triggered when any of the system display size scaling factor, system default display size scaling factor, or custom display size scaling factor of the screen where the window resides changes.

<!--Device-int32_t OH_WindowManager_RegisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)--><!--Device-int32_t OH_WindowManager_RegisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | WindowId when window is created. |
| [OH_WindowManager_DensityInfoCallback](capi-oh-window-comm-h.md#oh_windowmanager_densityinfocallback) callback | Callback used to return the result of density information. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | Returns the status code of the execution. WS_OK the function call is successful. [WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL](capi-oh-window-comm-h.md#windowmanager_errorcode) this window state is abnormal. Possible cause: 1. The window is not created or destroyed; 2. This window state is abnormal. [WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM](capi-oh-window-comm-h.md#windowmanager_errorcode) Parameter error. Possible cause: 1. Invalid parameter range. |

### OH_WindowManager_UnregisterDensityInfoChangeCallback()

```c
int32_t OH_WindowManager_UnregisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)
```

**描述：**

Unlisten for changes in the display size scaling factor information of the window. The callback function is triggered when any of the system display size scaling factor, system default display size scaling factor, or custom display size scaling factor of the screen where the window resides changes.

<!--Device-int32_t OH_WindowManager_UnregisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)--><!--Device-int32_t OH_WindowManager_UnregisterDensityInfoChangeCallback(int32_t windowId, OH_WindowManager_DensityInfoCallback callback)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | WindowId when window is created. |
| [OH_WindowManager_DensityInfoCallback](capi-oh-window-comm-h.md#oh_windowmanager_densityinfocallback) callback | Callback used to return the result of density information. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | Returns the status code of the execution. WS_OK the function call is successful. [WINDOW_MANAGER_ERRORCODE_STATE_ABNORMAL](capi-oh-window-comm-h.md#windowmanager_errorcode) this window state is abnormal. Possible cause: 1. The window is not created or destroyed; 2. This window state is abnormal. [WINDOW_MANAGER_ERRORCODE_INCORRECT_PARAM](capi-oh-window-comm-h.md#windowmanager_errorcode) Parameter error. Possible cause: 1. Invalid parameter range. |

### OH_WindowManager_DensityInfo_Release()

```c
int32_t OH_WindowManager_DensityInfo_Release(const OH_WindowManager_DensityInfo* info)
```

**描述：**

释放DensityInfo指针指向的内存空间

<!--Device-int32_t OH_WindowManager_DensityInfo_Release(const OH_WindowManager_DensityInfo* info)--><!--Device-int32_t OH_WindowManager_DensityInfo_Release(const OH_WindowManager_DensityInfo* info)-End-->

**系统能力：** SystemCapability.Window.SessionManager

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_WindowManager_DensityInfo](capi-windowmanager-oh-windowmanager-densityinfo.md)\* info | 显示当前窗口的DensityInfo。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。WS_OK函数调用成功。WINDOWS_MANAGER_ERRORCODE_INCORRECT_PARAM参数错误。可能原因：1.参数范围非法。 |


