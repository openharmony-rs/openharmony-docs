# native_interface_xcomponent.h

## 概述

声明用于访问Native XComponent的API。 Native XComponent提供Surface生命周期管理、触摸事件、鼠标事件、按键事件、帧率控制、图像AI分析及无障碍接入等能力，适用于需要在ArkUI中嵌入自渲染内容（如游戏渲染、媒体播放等）的场景。

**引用文件：** <ace/xcomponent/native_interface_xcomponent.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**相关模块：** [OH_NativeXComponent Native XComponent](capi-arkui-oh-nativexcomponent-native-xcomponent.md)

**相关示例：** [NativeXComponentSample](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/NativeXComponentSample)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_NativeXComponent_HistoricalPoint](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-historicalpoint.md) | OH_NativeXComponent_HistoricalPoint | 历史触摸点。 在触摸事件处理中，系统会记录触摸轨迹中的历史触摸点信息，用于还原高速滑动等场景下的完整触摸轨迹。每个历史触摸点包含该时刻触摸点的坐标、类型、压力、时间戳、倾斜角度等属性，适用于需要分析触摸轨迹、手势识别等场景。 |
| [OH_NativeXComponent_TouchPoint](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-touchpoint.md) | OH_NativeXComponent_TouchPoint | 触摸事件中触摸点的信息。 该结构体由系统在触摸事件回调中填充，开发者可通过回调获取各触摸点的状态数据（包括相对于应用窗口和组件的坐标、触摸类型、接触面积、压力大小、时间戳以及按下状态等信息）。适用于需要精确获取和处理多点触控信息的场景。 |
| [OH_NativeXComponent_TouchEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-touchevent.md) | OH_NativeXComponent_TouchEvent | 触摸事件。 当用户在XComponent组件上进行触摸操作时，通过该结构体可获取触摸点的坐标、触摸类型、接触面积、压力、时间戳等信息，适用于需要在Native层处理XComponent触摸交互的场景。 |
| [OH_NativeXComponent_MouseEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-mouseevent.md) | OH_NativeXComponent_MouseEvent | 鼠标事件。 用于在XComponent的鼠标事件回调中传递鼠标事件信息，包含触点相对于组件和屏幕的坐标、事件时间戳、鼠标动作及按键信息。 |
| [OH_NativeXComponent_Callback](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-callback.md) | OH_NativeXComponent_Callback | OH_NativeXComponent_Callback用于注册XComponent的Surface生命周期（创建、改变、销毁）和触摸事件回调。 适用于需要在Native侧感知Surface状态变化并处理用户触摸交互的场景。 |
| [OH_NativeXComponent_MouseEvent_Callback](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-mouseevent-callback.md) | OH_NativeXComponent_MouseEvent_Callback | 提供了鼠标事件和悬停事件的回调注册能力，开发者可通过该回调结构体监听NativeXComponent上的鼠标和手写笔交互行为，适用于需要在Native侧处理指针输入交互的场景。 其中，DispatchMouseEvent侧重鼠标按键按下、释放、移动等组件内的操作行为，DispatchHoverEvent侧重鼠标或手写笔进入/离开组件的悬停状态变化，两者监听维度不同，可按需同时注册。 |
| [OH_NativeXComponent_ExpectedRateRange](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-expectedraterange.md) | OH_NativeXComponent_ExpectedRateRange | 定义期望帧率范围，用于设置XComponent渲染时的期望帧率区间，适用于需要对动画或渲染帧率进行精确控制的场景，可帮助在画面流畅度与功耗之间取得平衡。 |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md) | OH_NativeXComponent | OH_NativeXComponent是ArkUI提供的XComponent在Native侧的实例封装。 用于在ArkUI页面中嵌入自绘制渲染内容（如EGL/OpenGL ES/Vulkan渲染表面），并支持Native层与ArkUI层之间的触摸事件、尺寸变化等事件交互。适用于游戏、地图、视频渲染等需要在应用内集成高性能自绘制内容的场景。 |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md) | OH_NativeXComponent_KeyEvent | OH_NativeXComponent_KeyEvent用于封装XComponent按键事件的信息，提供按键的键值、动作类型、事件时间戳等关键数据。 适用于Native侧接收和处理ArkUI XComponent按键事件的场景。 |
| [OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md) | OH_NativeXComponent_ExtraMouseEventInfo | 提供扩展鼠标事件信息的封装类型，用于在鼠标事件回调中获取基础鼠标事件之外的额外鼠标事件属性，适用于需要处理更丰富鼠标交互信息的应用场景。 |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md) | OH_ArkUI_SurfaceHolder | OH_ArkUI_SurfaceHolder用于封装和管理Native XComponent的Surface，提供对底层渲染表面的访问与操作能力。 可通过OH_ArkUI_SurfaceHolder_Create接口创建实例，适用于在Native侧需要进行自定义渲染或与图形/媒体组件对接的场景。 |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md) | OH_ArkUI_SurfaceCallback | 定义Surface生命周期回调结构体。 当XComponent的Surface创建、销毁、尺寸发生变化时，会触发对应的回调；当应用窗口前后台切换导致Surface显示、隐藏时，会触发对应的回调（该显示、隐藏回调能力自API version 20起支持）。 开发者可在回调中获取Surface指针并执行自定义渲染（如OpenGL ES渲染、Vulkan渲染或视频解码渲染等场景）。 |
| [NativeWindow](capi-oh-nativexcomponent-native-xcomponent-nativewindow.md) | OHNativeWindow | 提供封装的NativeWindow实例。 |
| [ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md) | ArkUI_XComponentSurfaceConfig | 定义XComponent组件持有的Surface配置，用于设置XComponent组件持有的Surface在渲染时是否被视为不透明。 适用于对XComponent渲染性能有要求的场景，将Surface设置为不透明可以减少渲染合成开销，提升渲染性能。需要注意的是，仅当Surface实际渲染的内容全部为不透明时才应设置为不透明，否则可能导致渲染异常。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [anonymous0](#anonymous0) | - | 枚举API执行结果状态。 |
| [ArkUI_XComponent_ImageAnalyzerState](#arkui_xcomponent_imageanalyzerstate) | ArkUI_XComponent_ImageAnalyzerState | XComponent图像AI分析状态码。 |
| [OH_NativeXComponent_TouchEventType](#oh_nativexcomponent_toucheventtype) | OH_NativeXComponent_TouchEventType | 触摸事件类型。 |
| [OH_NativeXComponent_TouchPointToolType](#oh_nativexcomponent_touchpointtooltype) | OH_NativeXComponent_TouchPointToolType | 触摸点工具类型。 |
| [OH_NativeXComponent_EventSourceType](#oh_nativexcomponent_eventsourcetype) | OH_NativeXComponent_EventSourceType | 事件源类型。 |
| [OH_NativeXComponent_MouseEventAction](#oh_nativexcomponent_mouseeventaction) | OH_NativeXComponent_MouseEventAction | 鼠标事件动作。 |
| [OH_NativeXComponent_MouseEventButton](#oh_nativexcomponent_mouseeventbutton) | OH_NativeXComponent_MouseEventButton | 鼠标事件按键。 |
| [OH_NativeXComponent_TouchEvent_SourceTool](#oh_nativexcomponent_touchevent_sourcetool) | OH_NativeXComponent_TouchEvent_SourceTool | 表示触摸事件的源工具类型。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_NATIVE_XCOMPONENT_OBJ ("\_\_NATIVE_XCOMPONENT_OBJ\_\_") | 代表Native XComponent实例。<br>**起始版本：** 8 |
| OH_NATIVE_XCOMPONENT_MAX_TOUCH_POINTS_NUMBER 10 | 触摸事件中的可识别的触摸点个数最大值。<br>**起始版本：** 8 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [int32_t OH_NativeXComponent_GetXComponentId(OH_NativeXComponent\* component, char\* id, uint64_t\* size)](#oh_nativexcomponent_getxcomponentid) | 获取ArkUI XComponent的id。 |
| [int32_t OH_NativeXComponent_GetXComponentSize(OH_NativeXComponent\* component, const void\* window, uint64_t\* width, uint64_t\* height)](#oh_nativexcomponent_getxcomponentsize) | 获取ArkUI XComponent持有的Surface的大小。 |
| [int32_t OH_NativeXComponent_GetXComponentOffset(OH_NativeXComponent\* component, const void\* window, double\* x, double\* y)](#oh_nativexcomponent_getxcomponentoffset) | 获取ArkUI XComponent持有的Surface相对其父组件左顶点的偏移量。 |
| [int32_t OH_NativeXComponent_GetTouchEvent(OH_NativeXComponent\* component, const void\* window, OH_NativeXComponent_TouchEvent\* touchEvent)](#oh_nativexcomponent_gettouchevent) | 获取ArkUI XComponent调度的触摸事件。 |
| [int32_t OH_NativeXComponent_GetTouchPointToolType(OH_NativeXComponent\* component, uint32_t pointIndex, OH_NativeXComponent_TouchPointToolType\* toolType)](#oh_nativexcomponent_gettouchpointtooltype) | 获取ArkUI XComponent触摸点工具类型。 |
| [int32_t OH_NativeXComponent_GetTouchPointTiltX(OH_NativeXComponent\* component, uint32_t pointIndex, float\* tiltX)](#oh_nativexcomponent_gettouchpointtiltx) | 获取ArkUI XComponent触摸点倾斜与X轴角度。 |
| [int32_t OH_NativeXComponent_GetTouchPointTiltY(OH_NativeXComponent\* component, uint32_t pointIndex, float\* tiltY)](#oh_nativexcomponent_gettouchpointtilty) | 获取ArkUI XComponent触摸点倾斜与Y轴角度。 |
| [int32_t OH_NativeXComponent_GetTouchPointWindowX(OH_NativeXComponent\* component, uint32_t pointIndex, float\* windowX)](#oh_nativexcomponent_gettouchpointwindowx) | 获取ArkUI XComponent触摸点相对于应用窗口左上角的X坐标。 |
| [int32_t OH_NativeXComponent_GetTouchPointWindowY(OH_NativeXComponent\* component, uint32_t pointIndex, float\* windowY)](#oh_nativexcomponent_gettouchpointwindowy) | 获取ArkUI XComponent触摸点相对于应用窗口左上角的Y坐标。 |
| [int32_t OH_NativeXComponent_GetTouchPointDisplayX(OH_NativeXComponent\* component, uint32_t pointIndex, float\* displayX)](#oh_nativexcomponent_gettouchpointdisplayx) | 获取ArkUI XComponent触摸点相对于应用所在屏幕左上角的X坐标。 |
| [int32_t OH_NativeXComponent_GetTouchPointDisplayY(OH_NativeXComponent\* component, uint32_t pointIndex, float\* displayY)](#oh_nativexcomponent_gettouchpointdisplayy) | 获取ArkUI XComponent触摸点相对于应用所在屏幕左上角的Y坐标。 |
| [int32_t OH_NativeXComponent_GetHistoricalPoints(OH_NativeXComponent\* component, const void\* window, int32_t\* size, OH_NativeXComponent_HistoricalPoint\*\* historicalPoints)](#oh_nativexcomponent_gethistoricalpoints) | 获取当前XComponent触摸事件的历史点信息。 由于部分输入设备上报触点的频率非常高（最高可达每1 ms上报一次），而对输入事件的响应通常是为了使UI界面发生变化以响应用户操作。如果按照触点上报的频率将触摸事件高频率上报给应用，大多会造成冗余。 因此，触摸事件在一帧内只会上报一次给应用。在当前帧内上报的触点均作为历史点保存，如果应用需要直接处理这些数据，可调用该接口获取历史点信息。 |
| [int32_t OH_NativeXComponent_GetMouseEvent(OH_NativeXComponent\* component, const void\* window, OH_NativeXComponent_MouseEvent\* mouseEvent)](#oh_nativexcomponent_getmouseevent) | 获取ArkUI XComponent调度的鼠标事件。 |
| [int32_t OH_NativeXComponent_RegisterCallback(OH_NativeXComponent\* component, OH_NativeXComponent_Callback\* callback)](#oh_nativexcomponent_registercallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册回调。 |
| [int32_t OH_NativeXComponent_RegisterMouseEventCallback(OH_NativeXComponent\* component, OH_NativeXComponent_MouseEvent_Callback\* callback)](#oh_nativexcomponent_registermouseeventcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册鼠标事件回调。 |
| [int32_t OH_NativeXComponent_GetExtraMouseEventInfo(OH_NativeXComponent\* component, OH_NativeXComponent_ExtraMouseEventInfo\*\* extraMouseEventInfo)](#oh_nativexcomponent_getextramouseeventinfo) | 从此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例中获取扩展的鼠标事件信息。 此接口需在鼠标事件回调（通过OH_NativeXComponent_RegisterMouseEventCallback注册）执行期间调用。 |
| [int32_t OH_NativeXComponent_GetMouseEventModifierKeyStates(OH_NativeXComponent_ExtraMouseEventInfo\* extraMouseEventInfo, uint64_t\* keys)](#oh_nativexcomponent_getmouseeventmodifierkeystates) | 从[OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md)实例中获取功能键按压状态信息。 |
| [int32_t OH_NativeXComponent_RegisterFocusEventCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registerfocuseventcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册获焦事件回调。 |
| [int32_t OH_NativeXComponent_RegisterKeyEventCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registerkeyeventcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册按键事件回调。 该接口注册的回调无返回值，无法控制按键事件是否继续分发。如需拦截按键事件，请使用OH_NativeXComponent_RegisterKeyEventCallbackWithResult。 |
| [int32_t OH_NativeXComponent_RegisterBlurEventCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registerblureventcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册失焦事件回调。 |
| [int32_t OH_NativeXComponent_GetKeyEvent(OH_NativeXComponent\* component, OH_NativeXComponent_KeyEvent\*\* keyEvent)](#oh_nativexcomponent_getkeyevent) | 获取ArkUI XComponent调度的按键事件。 |
| [int32_t OH_NativeXComponent_GetKeyEventAction(OH_NativeXComponent_KeyEvent\* keyEvent, OH_NativeXComponent_KeyAction\* action)](#oh_nativexcomponent_getkeyeventaction) | 获取传入按键事件的动作。 |
| [int32_t OH_NativeXComponent_GetKeyEventCode(OH_NativeXComponent_KeyEvent\* keyEvent, OH_NativeXComponent_KeyCode\* code)](#oh_nativexcomponent_getkeyeventcode) | 获取传入按键事件的按键码。 |
| [int32_t OH_NativeXComponent_GetKeyEventSourceType(OH_NativeXComponent_KeyEvent\* keyEvent, OH_NativeXComponent_EventSourceType\* sourceType)](#oh_nativexcomponent_getkeyeventsourcetype) | 获取传入按键事件的事件源类型。 |
| [int32_t OH_NativeXComponent_GetKeyEventDeviceId(OH_NativeXComponent_KeyEvent\* keyEvent, int64_t\* deviceId)](#oh_nativexcomponent_getkeyeventdeviceid) | 获取传入按键事件的设备id。 |
| [int32_t OH_NativeXComponent_GetKeyEventTimestamp(OH_NativeXComponent_KeyEvent\* keyEvent, int64_t\* timestamp)](#oh_nativexcomponent_getkeyeventtimestamp) | 获取传入按键事件的时间戳。 |
| [int32_t OH_NativeXComponent_GetKeyEventModifierKeyStates(OH_NativeXComponent_KeyEvent\* keyEvent, uint64_t\* keys)](#oh_nativexcomponent_getkeyeventmodifierkeystates) | 从按键事件中获取功能键按压状态信息。 |
| [int32_t OH_NativeXComponent_GetKeyEventNumLockState(OH_NativeXComponent_KeyEvent\* keyEvent, bool\* isNumLockOn)](#oh_nativexcomponent_getkeyeventnumlockstate) | 从按键事件中获取NumLock（小键盘锁定）键的状态信息。 |
| [int32_t OH_NativeXComponent_GetKeyEventCapsLockState(OH_NativeXComponent_KeyEvent\* keyEvent, bool\* isCapsLockOn)](#oh_nativexcomponent_getkeyeventcapslockstate) | 从按键事件中获取CapsLock（大写锁定）键的状态信息。 |
| [int32_t OH_NativeXComponent_GetKeyEventScrollLockState(OH_NativeXComponent_KeyEvent\* keyEvent, bool\* isScrollLockOn)](#oh_nativexcomponent_getkeyeventscrolllockstate) | 从按键事件中获取ScrollLock（滚动锁定）键的状态信息。 |
| [int32_t OH_NativeXComponent_SetExpectedFrameRateRange(OH_NativeXComponent\* component, OH_NativeXComponent_ExpectedRateRange\* range)](#oh_nativexcomponent_setexpectedframeraterange) | 设置期望帧率范围。 本接口适用于通过OH_NativeXComponent指针操作的场景。若使用NativeNode（ArkUI_NodeHandle）创建的XComponent， 请使用OH_ArkUI_XComponent_SetExpectedFrameRateRange接口。 |
| [int32_t OH_NativeXComponent_RegisterOnFrameCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, uint64_t timestamp, uint64_t targetTimestamp))](#oh_nativexcomponent_registeronframecallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册显示更新回调，并使能每帧回调此函数。 |
| [int32_t OH_NativeXComponent_UnregisterOnFrameCallback(OH_NativeXComponent\* component)](#oh_nativexcomponent_unregisteronframecallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例取消注册回调函数，并关闭每帧回调此函数。 |
| [int32_t OH_NativeXComponent_AttachNativeRootNode(OH_NativeXComponent\* component, ArkUI_NodeHandle root)](#oh_nativexcomponent_attachnativerootnode) | 将通过ArkUI的Native接口创建出来的UI组件挂载到当前XComponent上。 > <b>说明：</b> > > 挂载的组件在不再需要时，必须调用OH_NativeXComponent_DetachNativeRootNode进行卸载，避免内存泄漏。(已废弃) |
| [int32_t OH_NativeXComponent_DetachNativeRootNode(OH_NativeXComponent\* component, ArkUI_NodeHandle root)](#oh_nativexcomponent_detachnativerootnode) | 将ArkUI的Native组件从当前XComponent上卸载。(已废弃) |
| [int32_t OH_NativeXComponent_RegisterUIInputEventCallback(OH_NativeXComponent \*component, void (\*callback)(OH_NativeXComponent \*component, ArkUI_UIInputEvent \*event, ArkUI_UIInputEvent_Type type), ArkUI_UIInputEvent_Type type)](#oh_nativexcomponent_registeruiinputeventcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册UI输入事件回调，并使能收到UI输入事件时回调此函数。 当前仅支持轴事件。 |
| [int32_t OH_NativeXComponent_RegisterOnTouchInterceptCallback(OH_NativeXComponent\* component, HitTestMode (\*callback)(OH_NativeXComponent\* component, ArkUI_UIInputEvent\* event))](#oh_nativexcomponent_registerontouchinterceptcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册自定义事件拦截回调，并使能在做触摸测试时回调此函数。 通过该回调获取到的事件对象不支持UIInput相关信息操作接口，建议切换为通过注册native node上的NODE_ON_TOUCH_INTERCEPT通用事件来支持。 |
| [int32_t OH_NativeXComponent_SetNeedSoftKeyboard(OH_NativeXComponent\* component, bool needSoftKeyboard)](#oh_nativexcomponent_setneedsoftkeyboard) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例设置是否需要软键盘。 |
| [int32_t OH_NativeXComponent_RegisterSurfaceShowCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registersurfaceshowcallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册Surface显示回调，该回调在应用窗口已经从后台回到前台时触发。 对于基于NativeNode（ArkUI_NodeHandle）创建的XComponent，建议使用OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent。 |
| [int32_t OH_NativeXComponent_RegisterSurfaceHideCallback(OH_NativeXComponent\* component, void (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registersurfacehidecallback) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册Surface隐藏回调，该回调在应用窗口已经从前台进入后台时触发。 |
| [int32_t OH_NativeXComponent_GetTouchEventSourceType(OH_NativeXComponent\* component, int32_t pointId, OH_NativeXComponent_EventSourceType\* sourceType)](#oh_nativexcomponent_gettoucheventsourcetype) | 获取ArkUI XComponent触摸事件的输入设备类型。 |
| [OH_NativeXComponent\* OH_NativeXComponent_GetNativeXComponent(ArkUI_NodeHandle node)](#oh_nativexcomponent_getnativexcomponent) | 基于Native接口创建的组件实例获取[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)类型的指针。 |
| [int32_t OH_NativeXComponent_GetNativeAccessibilityProvider(OH_NativeXComponent\* component, ArkUI_AccessibilityProvider\*\* handle)](#oh_nativexcomponent_getnativeaccessibilityprovider) | 获取ArkUI XComponent无障碍接入句柄指针。 |
| [int32_t OH_NativeXComponent_RegisterKeyEventCallbackWithResult(OH_NativeXComponent\* component, bool (\*callback)(OH_NativeXComponent\* component, void\* window))](#oh_nativexcomponent_registerkeyeventcallbackwithresult) | 为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册带有返回值的按键事件回调。 通过此接口注册的按键事件回调都必须返回一个结果，即true或false。当返回值为true时，该事件将不会继续分发；当返回值为false时，该事件将按照事件处理流程继续分发。 |
| [int32_t OH_ArkUI_XComponent_StartImageAnalyzer(ArkUI_NodeHandle node, void\* userData, void (\*callback)(ArkUI_NodeHandle node, ArkUI_XComponent_ImageAnalyzerState statusCode, void\* userData))](#oh_arkui_xcomponent_startimageanalyzer) | 为此XComponent组件实例开始图像AI分析，使用前需先使能图像AI分析能力（例如通过XComponent组件的enableAnalyzer属性开启）。 - <b>前置条件：</b> 调用此方法前，需先通过XComponent组件的enableAnalyzer属性使能图像AI分析能力（具体参见XComponent图像分析相关配置说明）。 - <b>配对调用：</b> 此方法与OH_ArkUI_XComponent_StopImageAnalyzer配对使用，开始分析后应在分析完成或不再需要时调用Stop停止分析。 - <b>状态说明：</b> 可通过回调函数返回的ArkUI_XComponent_ImageAnalyzerState获取分析状态（如ARKUI_XCOMPONENT_AI_ANALYSIS_FINISHED、 ARKUI_XCOMPONENT_AI_ANALYSIS_ONGOING等）。 |
| [int32_t OH_ArkUI_XComponent_StopImageAnalyzer(ArkUI_NodeHandle node)](#oh_arkui_xcomponent_stopimageanalyzer) | 为此XComponent组件实例停止图像AI分析。 使用前需先使能图像AI分析能力。 <b>方法关系（配对调用）：</b> 此方法为OH_ArkUI_XComponent_StartImageAnalyzer的配对方法，需在调用StartImageAnalyzer分析完成或不再需要分析时， 调用此方法停止分析并释放相关资源。 |
| [OH_ArkUI_SurfaceHolder\* OH_ArkUI_SurfaceHolder_Create(ArkUI_NodeHandle node)](#oh_arkui_surfaceholder_create) | 创建XComponent组件的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)对象。 |
| [void OH_ArkUI_SurfaceHolder_Dispose(OH_ArkUI_SurfaceHolder\* surfaceHolder)](#oh_arkui_surfaceholder_dispose) | 销毁[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)对象。 |
| [int32_t OH_ArkUI_SurfaceHolder_SetUserData(OH_ArkUI_SurfaceHolder\* surfaceHolder, void\* userData)](#oh_arkui_surfaceholder_setuserdata) | 向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例存储自定义数据。 |
| [void\* OH_ArkUI_SurfaceHolder_GetUserData(OH_ArkUI_SurfaceHolder\* surfaceHolder)](#oh_arkui_surfaceholder_getuserdata) | 获取[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例存储的自定义数据。 |
| [OH_ArkUI_SurfaceCallback\* OH_ArkUI_SurfaceCallback_Create()](#oh_arkui_surfacecallback_create) | 创建[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象。 |
| [void OH_ArkUI_SurfaceCallback_Dispose(OH_ArkUI_SurfaceCallback\* callback)](#oh_arkui_surfacecallback_dispose) | 销毁[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象。 |
| [void OH_ArkUI_SurfaceCallback_SetSurfaceCreatedEvent(OH_ArkUI_SurfaceCallback\* callback, void (\*onSurfaceCreated)(OH_ArkUI_SurfaceHolder\* surfaceHolder))](#oh_arkui_surfacecallback_setsurfacecreatedevent) | 设置Surface生命周期回调中的创建回调事件。 |
| [void OH_ArkUI_SurfaceCallback_SetSurfaceChangedEvent(OH_ArkUI_SurfaceCallback\* callback, void (\*onSurfaceChanged)(OH_ArkUI_SurfaceHolder\* surfaceHolder, uint64_t width, uint64_t height))](#oh_arkui_surfacecallback_setsurfacechangedevent) | 设置Surface生命周期回调中的大小改变回调事件。 |
| [void OH_ArkUI_SurfaceCallback_SetSurfaceDestroyedEvent(OH_ArkUI_SurfaceCallback\* callback, void (\*onSurfaceDestroyed)(OH_ArkUI_SurfaceHolder\* surfaceHolder))](#oh_arkui_surfacecallback_setsurfacedestroyedevent) | 设置Surface生命周期回调中的销毁回调事件。 |
| [int32_t OH_ArkUI_SurfaceHolder_AddSurfaceCallback(OH_ArkUI_SurfaceHolder\* surfaceHolder, OH_ArkUI_SurfaceCallback\* callback)](#oh_arkui_surfaceholder_addsurfacecallback) | 添加Surface生命周期回调到[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例。 |
| [int32_t OH_ArkUI_SurfaceHolder_RemoveSurfaceCallback(OH_ArkUI_SurfaceHolder\* surfaceHolder, OH_ArkUI_SurfaceCallback\* callback)](#oh_arkui_surfaceholder_removesurfacecallback) | 删除[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例先前添加的Surface生命周期回调。 |
| [OHNativeWindow\* OH_ArkUI_XComponent_GetNativeWindow(OH_ArkUI_SurfaceHolder\* surfaceHolder)](#oh_arkui_xcomponent_getnativewindow) | 获取[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例关联的NativeWindow。 |
| [int32_t OH_ArkUI_XComponent_SetAutoInitialize(ArkUI_NodeHandle node, bool autoInitialize)](#oh_arkui_xcomponent_setautoinitialize) | 设置XComponent组件是否需要自动初始化Surface的标志位。 配置依赖： - 当autoInitialize为true（默认值）时，Surface会在组件挂树/下树时自动初始化和销毁，无需手动调用OH_ArkUI_XComponent_Initialize和OH_ArkUI_XComponent_Final ize。 - 当autoInitialize设置为false时，开发者必须手动调用OH_ArkUI_XComponent_Initialize初始化Surface， 并在不再使用时调用OH_ArkUI_XComponent_Finalize销毁Surface。 |
| [int32_t OH_ArkUI_XComponent_Initialize(ArkUI_NodeHandle node)](#oh_arkui_xcomponent_initialize) | 初始化XComponent组件持有的Surface。 需在调用此接口前，先通过OH_ArkUI_XComponent_SetAutoInitialize()将autoInitialize设置为false，以避免Surface在组件挂树时被自动初始化。 配对调用： - 调用此接口初始化Surface后，必须在Surface不再使用时调用OH_ArkUI_XComponent_Finalize销毁Surface。 - 若Surface已经处于初始化状态，再次调用将返回ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID。 - 可通过OH_ArkUI_XComponent_IsInitialized查询当前初始化状态。 |
| [int32_t OH_ArkUI_XComponent_Finalize(ArkUI_NodeHandle node)](#oh_arkui_xcomponent_finalize) | 销毁XComponent组件持有的Surface。 配对调用： - 此接口用于销毁由OH_ArkUI_XComponent_Initialize初始化的Surface，必须在Initialize之后调用。 - 若Surface尚未初始化或已被销毁，调用将返回ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID。 |
| [int32_t OH_ArkUI_XComponent_IsInitialized(ArkUI_NodeHandle node, bool\* isInitialized)](#oh_arkui_xcomponent_isinitialized) | 获取XComponent组件是否已经初始化的标志位。 |
| [int32_t OH_ArkUI_XComponent_SetExpectedFrameRateRange(ArkUI_NodeHandle node, OH_NativeXComponent_ExpectedRateRange range)](#oh_arkui_xcomponent_setexpectedframeraterange) | 为此XComponent组件实例设置期望帧率范围。 |
| [int32_t OH_ArkUI_XComponent_RegisterOnFrameCallback(ArkUI_NodeHandle node, void (\*callback)(ArkUI_NodeHandle node, uint64_t timestamp, uint64_t targetTimestamp))](#oh_arkui_xcomponent_registeronframecallback) | 为此XComponent组件实例注册帧回调函数，并使能每帧回调此函数。 |
| [int32_t OH_ArkUI_XComponent_UnregisterOnFrameCallback(ArkUI_NodeHandle node)](#oh_arkui_xcomponent_unregisteronframecallback) | 为此XComponent组件实例取消注册帧回调函数，并关闭每帧回调此函数。 |
| [int32_t OH_ArkUI_XComponent_SetNeedSoftKeyboard(ArkUI_NodeHandle node, bool needSoftKeyboard)](#oh_arkui_xcomponent_setneedsoftkeyboard) | 为此XComponent组件实例设置是否需要软键盘。 |
| [ArkUI_AccessibilityProvider\* OH_ArkUI_AccessibilityProvider_Create(ArkUI_NodeHandle node)](#oh_arkui_accessibilityprovider_create) | 基于此XComponent实例创建[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例。 |
| [void OH_ArkUI_AccessibilityProvider_Dispose(ArkUI_AccessibilityProvider\* provider)](#oh_arkui_accessibilityprovider_dispose) | 销毁由Native接口OH_ArkUI_AccessibilityProvider_Create创建的[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例。 |
| [void OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent(OH_ArkUI_SurfaceCallback\* callback, void (\*onSurfaceShow)(OH_ArkUI_SurfaceHolder\* surfaceHolder))](#oh_arkui_surfacecallback_setsurfaceshowevent) | 为此[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例设置Surface显示回调，该回调在应用窗口已经从后台回到前台时触发。 |
| [void OH_ArkUI_SurfaceCallback_SetSurfaceHideEvent(OH_ArkUI_SurfaceCallback\* callback, void (\*onSurfaceHide)(OH_ArkUI_SurfaceHolder\* surfaceHolder))](#oh_arkui_surfacecallback_setsurfacehideevent) | 为此[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例设置Surface隐藏回调，该回调在应用窗口已经从前台进入后台时触发。 |
| [ArkUI_XComponentSurfaceConfig\* OH_ArkUI_XComponentSurfaceConfig_Create()](#oh_arkui_xcomponentsurfaceconfig_create) | 创建XComponent组件的[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象。 |
| [void OH_ArkUI_XComponentSurfaceConfig_Dispose(ArkUI_XComponentSurfaceConfig\* config)](#oh_arkui_xcomponentsurfaceconfig_dispose) | 销毁[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象。 |
| [void OH_ArkUI_XComponentSurfaceConfig_SetIsOpaque(ArkUI_XComponentSurfaceConfig\* config, bool isOpaque)](#oh_arkui_xcomponentsurfaceconfig_setisopaque) | 设置XComponent组件持有的Surface在渲染时是否被视为不透明，无论该Surface是否存在半透明像素。 |
| [int32_t OH_ArkUI_SurfaceHolder_SetSurfaceConfig(OH_ArkUI_SurfaceHolder \*surfaceHolder, ArkUI_XComponentSurfaceConfig \*config)](#oh_arkui_surfaceholder_setsurfaceconfig) | 为[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例设置Surface选项。 |
| [int32_t OH_ArkUI_XComponent_EnableSurfaceVisibilityLifecycle(OH_NativeXComponent \*component, bool isVisibilityLifecycle)](#oh_arkui_xcomponent_enablesurfacevisibilitylifecycle) | 为XComponent启用表面可见性生命周期。 仅支持UI线程调用。 |
| [int32_t OH_ArkUI_XComponent_ReportNodePath(OH_NativeXComponent \*component, const char \*path)](#oh_arkui_xcomponent_reportnodepath) | 上报XComponent组件的组件节点路径信息。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| const uint32_t OH_XCOMPONENT_ID_LEN_MAX = 128 | ArkUI XComponent的id最大长度。<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-const uint32_t OH_XCOMPONENT_ID_LEN_MAX = 128--><!--Device-const uint32_t OH_XCOMPONENT_ID_LEN_MAX = 128-End--> |
| const uint32_t OH_MAX_TOUCH_POINTS_NUMBER = 10 | 触摸事件中的可识别的触摸点个数最大值。<br>**系统能力：** SystemCapability.ArkUI.ArkUI.Full<br><!--Device-const uint32_t OH_MAX_TOUCH_POINTS_NUMBER = 10--><!--Device-const uint32_t OH_MAX_TOUCH_POINTS_NUMBER = 10-End--> |

## 枚举类型说明

### anonymous0

```c
enum anonymous0
```

**描述：**

枚举API执行结果状态。

<!--Device-enum anonymous0--><!--Device-enum anonymous0-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_RESULT_SUCCESS = 0 | 成功结果。<br><!--Device-OH_NATIVEXCOMPONENT_RESULT_SUCCESS = 0--><!--Device-OH_NATIVEXCOMPONENT_RESULT_SUCCESS = 0-End--> |
| OH_NATIVEXCOMPONENT_RESULT_FAILED = -1 | 失败结果。表示接口执行失败，可能由以下原因导致：1. XComponent组件尚未完成初始化；2. Surface已被销毁或释放；3. 系统内部错误。请检查XComponent初始化状态和Surface生命周期后重试。<br><!--Device-OH_NATIVEXCOMPONENT_RESULT_FAILED = -1--><!--Device-OH_NATIVEXCOMPONENT_RESULT_FAILED = -1-End--> |
| OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER = -2 | 无效参数。表示传入的参数为空指针或不符合接口要求，请检查传入参数是否合法。<br><!--Device-OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER = -2--><!--Device-OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER = -2-End--> |

### ArkUI_XComponent_ImageAnalyzerState

```c
enum ArkUI_XComponent_ImageAnalyzerState
```

**描述：**

XComponent图像AI分析状态码。

<!--Device-enum ArkUI_XComponent_ImageAnalyzerState--><!--Device-enum ArkUI_XComponent_ImageAnalyzerState-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_XCOMPONENT_AI_ANALYSIS_FINISHED = 0 | 图像AI分析完成。<br><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_FINISHED = 0--><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_FINISHED = 0-End--> |
| ARKUI_XCOMPONENT_AI_ANALYSIS_DISABLED = 110000 | 图像AI分析已禁用。<br><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_DISABLED = 110000--><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_DISABLED = 110000-End--> |
| ARKUI_XCOMPONENT_AI_ANALYSIS_UNSUPPORTED = 110001 | 设备不支持图像AI分析。<br><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_UNSUPPORTED = 110001--><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_UNSUPPORTED = 110001-End--> |
| ARKUI_XCOMPONENT_AI_ANALYSIS_ONGOING = 110002 | 图像AI分析进行中。<br><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_ONGOING = 110002--><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_ONGOING = 110002-End--> |
| ARKUI_XCOMPONENT_AI_ANALYSIS_STOPPED = 110003 | 图像AI分析停止。<br><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_STOPPED = 110003--><!--Device-ARKUI_XCOMPONENT_AI_ANALYSIS_STOPPED = 110003-End--> |

### OH_NativeXComponent_TouchEventType

```c
enum OH_NativeXComponent_TouchEventType
```

**描述：**

触摸事件类型。

<!--Device-enum OH_NativeXComponent_TouchEventType--><!--Device-enum OH_NativeXComponent_TouchEventType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_DOWN = 0 | 手指按下时触发触摸事件。<br><!--Device-OH_NATIVEXCOMPONENT_DOWN = 0--><!--Device-OH_NATIVEXCOMPONENT_DOWN = 0-End--> |
| OH_NATIVEXCOMPONENT_UP | 手指抬起时触发触摸事件。<br><!--Device-OH_NATIVEXCOMPONENT_UP--><!--Device-OH_NATIVEXCOMPONENT_UP-End--> |
| OH_NATIVEXCOMPONENT_MOVE | 手指按下状态下在屏幕上移动时触发触摸事件。<br><!--Device-OH_NATIVEXCOMPONENT_MOVE--><!--Device-OH_NATIVEXCOMPONENT_MOVE-End--> |
| OH_NATIVEXCOMPONENT_CANCEL | 触摸事件取消时触发事件。<br><!--Device-OH_NATIVEXCOMPONENT_CANCEL--><!--Device-OH_NATIVEXCOMPONENT_CANCEL-End--> |
| OH_NATIVEXCOMPONENT_UNKNOWN | 无效的触摸类型。<br><!--Device-OH_NATIVEXCOMPONENT_UNKNOWN--><!--Device-OH_NATIVEXCOMPONENT_UNKNOWN-End--> |

### OH_NativeXComponent_TouchPointToolType

```c
enum OH_NativeXComponent_TouchPointToolType
```

**描述：**

触摸点工具类型。

<!--Device-enum OH_NativeXComponent_TouchPointToolType--><!--Device-enum OH_NativeXComponent_TouchPointToolType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_UNKNOWN = 0 | 未识别工具类型。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_UNKNOWN = 0--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_UNKNOWN = 0-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_FINGER | 表示用手指。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_FINGER--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_FINGER-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_PEN | 表示用触笔。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_PEN--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_PEN-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_RUBBER | 表示用橡皮。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_RUBBER--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_RUBBER-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_BRUSH | 表示用笔刷。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_BRUSH--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_BRUSH-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_PENCIL | 表示用铅笔。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_PENCIL--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_PENCIL-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_AIRBRUSH | 表示用喷枪。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_AIRBRUSH--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_AIRBRUSH-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_MOUSE | 表示用鼠标。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_MOUSE--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_MOUSE-End--> |
| OH_NATIVEXCOMPONENT_TOOL_TYPE_LENS | 表示用透镜。<br><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_LENS--><!--Device-OH_NATIVEXCOMPONENT_TOOL_TYPE_LENS-End--> |

### OH_NativeXComponent_EventSourceType

```c
enum OH_NativeXComponent_EventSourceType
```

**描述：**

事件源类型。

<!--Device-enum OH_NativeXComponent_EventSourceType--><!--Device-enum OH_NativeXComponent_EventSourceType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_UNKNOWN = 0 | 未知的输入源类型。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_UNKNOWN = 0--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_UNKNOWN = 0-End--> |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_MOUSE | 表示输入源生成鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_MOUSE--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_MOUSE-End--> |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHSCREEN | 表示输入源生成一个触摸屏多点触摸事件。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHSCREEN--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHSCREEN-End--> |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHPAD | 表示输入源生成一个触摸板多点触摸事件。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHPAD--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_TOUCHPAD-End--> |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_JOYSTICK | 表示输入源生成一个操纵杆事件。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_JOYSTICK--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_JOYSTICK-End--> |
| OH_NATIVEXCOMPONENT_SOURCE_TYPE_KEYBOARD | 表示输入源生成一个键盘事件。<br>**起始版本：** 10<br><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_KEYBOARD--><!--Device-OH_NATIVEXCOMPONENT_SOURCE_TYPE_KEYBOARD-End--> |

### OH_NativeXComponent_MouseEventAction

```c
enum OH_NativeXComponent_MouseEventAction
```

**描述：**

鼠标事件动作。

<!--Device-enum OH_NativeXComponent_MouseEventAction--><!--Device-enum OH_NativeXComponent_MouseEventAction-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_MOUSE_NONE = 0 | 无效鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_MOUSE_NONE = 0--><!--Device-OH_NATIVEXCOMPONENT_MOUSE_NONE = 0-End--> |
| OH_NATIVEXCOMPONENT_MOUSE_PRESS | 鼠标按键按下时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_MOUSE_PRESS--><!--Device-OH_NATIVEXCOMPONENT_MOUSE_PRESS-End--> |
| OH_NATIVEXCOMPONENT_MOUSE_RELEASE | 鼠标按键松开时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_MOUSE_RELEASE--><!--Device-OH_NATIVEXCOMPONENT_MOUSE_RELEASE-End--> |
| OH_NATIVEXCOMPONENT_MOUSE_MOVE | 鼠标在屏幕上移动时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_MOUSE_MOVE--><!--Device-OH_NATIVEXCOMPONENT_MOUSE_MOVE-End--> |
| OH_NATIVEXCOMPONENT_MOUSE_CANCEL | 鼠标操作被取消时触发鼠标事件。 <b>起始版本：</b> 18 <b>说明：</b> OH_NATIVEXCOMPONENT_MOUSE_CANCEL表示鼠标事件被取消，通常在以下场景被触发： 1.组件失去焦点：当前持有焦点的XComponent因系统事件（如弹窗打断、应用切换）失去焦点时，会触发该动作。 2.事件中断：鼠标操作过程中发生更高优先级事件（如系统级手势或强制回收事件流），导致当前鼠标操作被强制终止。 3.异常状态退出：如组件销毁、渲染环境异常等场景下，未完成的鼠标事件会被标记为取消。<br>**起始版本：** 18<br><!--Device-OH_NATIVEXCOMPONENT_MOUSE_CANCEL--><!--Device-OH_NATIVEXCOMPONENT_MOUSE_CANCEL-End--> |

### OH_NativeXComponent_MouseEventButton

```c
enum OH_NativeXComponent_MouseEventButton
```

**描述：**

鼠标事件按键。

<!--Device-enum OH_NativeXComponent_MouseEventButton--><!--Device-enum OH_NativeXComponent_MouseEventButton-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_NONE_BUTTON = 0 | 鼠标无按键操作时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_NONE_BUTTON = 0--><!--Device-OH_NATIVEXCOMPONENT_NONE_BUTTON = 0-End--> |
| OH_NATIVEXCOMPONENT_LEFT_BUTTON = 0x01 | 按下鼠标左键时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_LEFT_BUTTON = 0x01--><!--Device-OH_NATIVEXCOMPONENT_LEFT_BUTTON = 0x01-End--> |
| OH_NATIVEXCOMPONENT_RIGHT_BUTTON = 0x02 | 按下鼠标右键时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_RIGHT_BUTTON = 0x02--><!--Device-OH_NATIVEXCOMPONENT_RIGHT_BUTTON = 0x02-End--> |
| OH_NATIVEXCOMPONENT_MIDDLE_BUTTON = 0x04 | 按下鼠标中键时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_MIDDLE_BUTTON = 0x04--><!--Device-OH_NATIVEXCOMPONENT_MIDDLE_BUTTON = 0x04-End--> |
| OH_NATIVEXCOMPONENT_BACK_BUTTON = 0x08 | 按下鼠标左侧后退键时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_BACK_BUTTON = 0x08--><!--Device-OH_NATIVEXCOMPONENT_BACK_BUTTON = 0x08-End--> |
| OH_NATIVEXCOMPONENT_FORWARD_BUTTON = 0x10 | 按下鼠标左侧前进键时触发鼠标事件。<br><!--Device-OH_NATIVEXCOMPONENT_FORWARD_BUTTON = 0x10--><!--Device-OH_NATIVEXCOMPONENT_FORWARD_BUTTON = 0x10-End--> |

### OH_NativeXComponent_TouchEvent_SourceTool

```c
enum OH_NativeXComponent_TouchEvent_SourceTool
```

**描述：**

表示触摸事件的源工具类型。

<!--Device-enum OH_NativeXComponent_TouchEvent_SourceTool--><!--Device-enum OH_NativeXComponent_TouchEvent_SourceTool-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| OH_NATIVEXCOMPONENT_SOURCETOOL_UNKNOWN = 0 | 未知的触摸事件的源工具。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_UNKNOWN = 0--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_UNKNOWN = 0-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_FINGER = 1 | 表示触摸事件的源工具是手指。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_FINGER = 1--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_FINGER = 1-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_PEN = 2 | 表示触摸事件的源工具是触笔。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_PEN = 2--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_PEN = 2-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_RUBBER = 3 | 表示触摸事件的源工具是橡皮擦。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_RUBBER = 3--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_RUBBER = 3-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_BRUSH = 4 | 表示触摸事件的源工具是笔刷。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_BRUSH = 4--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_BRUSH = 4-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_PENCIL = 5 | 表示触摸事件的源工具是铅笔。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_PENCIL = 5--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_PENCIL = 5-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_AIRBRUSH = 6 | 表示触摸事件的源工具是喷枪。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_AIRBRUSH = 6--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_AIRBRUSH = 6-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_MOUSE = 7 | 表示触摸事件的源工具是鼠标。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_MOUSE = 7--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_MOUSE = 7-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_LENS = 8 | 表示触摸事件的源工具是透镜。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_LENS = 8--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_LENS = 8-End--> |
| OH_NATIVEXCOMPONENT_SOURCETOOL_TOUCHPAD = 9 | 表示触摸事件的源工具是触摸板。<br><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_TOUCHPAD = 9--><!--Device-OH_NATIVEXCOMPONENT_SOURCETOOL_TOUCHPAD = 9-End--> |


## 函数说明

### OH_NativeXComponent_GetXComponentId()

```c
int32_t OH_NativeXComponent_GetXComponentId(OH_NativeXComponent* component, char* id, uint64_t* size)
```

**描述：**

获取ArkUI XComponent的id。

<!--Device-int32_t OH_NativeXComponent_GetXComponentId(OH_NativeXComponent* component, char* id, uint64_t* size)--><!--Device-int32_t OH_NativeXComponent_GetXComponentId(OH_NativeXComponent* component, char* id, uint64_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 返回指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针，用于访问和管理XComponent的Native能力。 |
| char\* id | 表示用于保存此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的ID的字符缓冲区。请注意，空终止符将附加到字符缓冲区，因此字符缓冲区的大小应至少比真实id长度大一个单位。 建议字符缓冲区的大小为\[OH_XCOMPONENT_ID_LEN_MAX + 1]。 |
| uint64_t\* size | 表示指向id长度的指针，用于接收id的长度信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetXComponentSize()

```c
int32_t OH_NativeXComponent_GetXComponentSize(OH_NativeXComponent* component, const void* window, uint64_t* width, uint64_t* height)
```

**描述：**

获取ArkUI XComponent持有的Surface的大小。

<!--Device-int32_t OH_NativeXComponent_GetXComponentSize(OH_NativeXComponent* component, const void* window, uint64_t* width, uint64_t* height)--><!--Device-int32_t OH_NativeXComponent_GetXComponentSize(OH_NativeXComponent* component, const void* window, uint64_t* width, uint64_t* height)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| const void\* window | 表示NativeWindow句柄。 |
| uint64_t\* width | 表示指向当前Surface宽度的指针。单位：px。 |
| uint64_t\* height | 表示指向当前Surface高度的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetXComponentOffset()

```c
int32_t OH_NativeXComponent_GetXComponentOffset(OH_NativeXComponent* component, const void* window, double* x, double* y)
```

**描述：**

获取ArkUI XComponent持有的Surface相对其父组件左顶点的偏移量。

<!--Device-int32_t OH_NativeXComponent_GetXComponentOffset(OH_NativeXComponent* component, const void* window, double* x, double* y)--><!--Device-int32_t OH_NativeXComponent_GetXComponentOffset(OH_NativeXComponent* component, const void* window, double* x, double* y)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| const void\* window | 表示NativeWindow句柄。 |
| double\* x | 表示指向当前Surface相对于XComponent父组件左顶点x坐标的指针。单位：px。 |
| double\* y | 表示指向当前Surface相对于XComponent父组件左顶点y坐标的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchEvent()

```c
int32_t OH_NativeXComponent_GetTouchEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_TouchEvent* touchEvent)
```

**描述：**

获取ArkUI XComponent调度的触摸事件。

<!--Device-int32_t OH_NativeXComponent_GetTouchEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_TouchEvent* touchEvent)--><!--Device-int32_t OH_NativeXComponent_GetTouchEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| const void\* window | 表示NativeWindow句柄。 |
| [OH_NativeXComponent_TouchEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-touchevent.md)\* touchEvent | 表示指向当前触摸事件的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchPointToolType()

```c
int32_t OH_NativeXComponent_GetTouchPointToolType(OH_NativeXComponent* component, uint32_t pointIndex, OH_NativeXComponent_TouchPointToolType* toolType)
```

**描述：**

获取ArkUI XComponent触摸点工具类型。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointToolType(OH_NativeXComponent* component, uint32_t pointIndex, OH_NativeXComponent_TouchPointToolType* toolType)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointToolType(OH_NativeXComponent* component, uint32_t pointIndex, OH_NativeXComponent_TouchPointToolType* toolType)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引。取值范围为[0, OH_NATIVE_XCOMPONENT_MAX_TOUCH_POINTS_NUMBER-1]，超出范围将返回参数错误。 |
| [OH_NativeXComponent_TouchPointToolType](capi-native-interface-xcomponent-h.md#oh_nativexcomponent_touchpointtooltype)\* toolType | 表示指向工具类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchPointTiltX()

```c
int32_t OH_NativeXComponent_GetTouchPointTiltX(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltX)
```

**描述：**

获取ArkUI XComponent触摸点倾斜与X轴角度。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointTiltX(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltX)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointTiltX(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引，取值范围[0, 触摸事件中触摸点数量-1]。传入无效索引时返回OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER。 |
| float\* tiltX | 表示指向触摸点沿X轴倾斜角度的指针。取值范围为[-90, 90]，单位：度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchPointTiltY()

```c
int32_t OH_NativeXComponent_GetTouchPointTiltY(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltY)
```

**描述：**

获取ArkUI XComponent触摸点倾斜与Y轴角度。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointTiltY(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltY)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointTiltY(OH_NativeXComponent* component, uint32_t pointIndex, float* tiltY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引，取值范围[0, 触摸事件中触摸点数量-1]。传入无效索引时返回OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER。 |
| float\* tiltY | 表示指向触摸点沿Y轴倾斜角度的指针。取值范围为[-90, 90]，单位：度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchPointWindowX()

```c
int32_t OH_NativeXComponent_GetTouchPointWindowX(OH_NativeXComponent* component, uint32_t pointIndex, float* windowX)
```

**描述：**

获取ArkUI XComponent触摸点相对于应用窗口左上角的X坐标。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointWindowX(OH_NativeXComponent* component, uint32_t pointIndex, float* windowX)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointWindowX(OH_NativeXComponent* component, uint32_t pointIndex, float* windowX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引。取值范围[0, 当前触摸事件中的触摸点数量-1]。传入越界索引时返回OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER。 |
| float\* windowX | 表示指向触摸点相对于应用窗口左上角的X坐标的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS 获取windowX成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER component是空指针、windowX是空指针或者pointIndex不在有效范围内。 |

### OH_NativeXComponent_GetTouchPointWindowY()

```c
int32_t OH_NativeXComponent_GetTouchPointWindowY(OH_NativeXComponent* component, uint32_t pointIndex, float* windowY)
```

**描述：**

获取ArkUI XComponent触摸点相对于应用窗口左上角的Y坐标。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointWindowY(OH_NativeXComponent* component, uint32_t pointIndex, float* windowY)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointWindowY(OH_NativeXComponent* component, uint32_t pointIndex, float* windowY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引。取值范围[0, 当前触摸事件中的触摸点数量-1]。传入越界索引时返回OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER。 |
| float\* windowY | 表示指向触摸点相对于应用窗口左上角的Y坐标的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS 获取windowY成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER component是空指针、windowY是空指针或者pointIndex不在有效范围内。 |

### OH_NativeXComponent_GetTouchPointDisplayX()

```c
int32_t OH_NativeXComponent_GetTouchPointDisplayX(OH_NativeXComponent* component, uint32_t pointIndex, float* displayX)
```

**描述：**

获取ArkUI XComponent触摸点相对于应用所在屏幕左上角的X坐标。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointDisplayX(OH_NativeXComponent* component, uint32_t pointIndex, float* displayX)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointDisplayX(OH_NativeXComponent* component, uint32_t pointIndex, float* displayX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引。 |
| float\* displayX | 表示指向触摸点相对于应用所在屏幕左上角的X坐标的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS 获取displayX成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER component是空指针或displayX是空指针。 |

### OH_NativeXComponent_GetTouchPointDisplayY()

```c
int32_t OH_NativeXComponent_GetTouchPointDisplayY(OH_NativeXComponent* component, uint32_t pointIndex, float* displayY)
```

**描述：**

获取ArkUI XComponent触摸点相对于应用所在屏幕左上角的Y坐标。

<!--Device-int32_t OH_NativeXComponent_GetTouchPointDisplayY(OH_NativeXComponent* component, uint32_t pointIndex, float* displayY)--><!--Device-int32_t OH_NativeXComponent_GetTouchPointDisplayY(OH_NativeXComponent* component, uint32_t pointIndex, float* displayY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| uint32_t pointIndex | 表示触摸点的索引。 |
| float\* displayY | 表示指向触摸点相对于应用所在屏幕左上角的Y坐标的指针。单位：px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS 获取displayY成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER component是空指针或displayY是空指针。 |

### OH_NativeXComponent_GetHistoricalPoints()

```c
int32_t OH_NativeXComponent_GetHistoricalPoints(OH_NativeXComponent* component, const void* window, int32_t* size, OH_NativeXComponent_HistoricalPoint** historicalPoints)
```

**描述：**

获取当前XComponent触摸事件的历史点信息。 由于部分输入设备上报触点的频率非常高（最高可达每1 ms上报一次），而对输入事件的响应通常是为了使UI界面发生变化以响应用户操作。如果按照触点上报的频率将触摸事件高频率上报给应用，大多会造成冗余。 因此，触摸事件在一帧内只会上报一次给应用。在当前帧内上报的触点均作为历史点保存，如果应用需要直接处理这些数据，可调用该接口获取历史点信息。

<!--Device-int32_t OH_NativeXComponent_GetHistoricalPoints(OH_NativeXComponent* component, const void* window, int32_t* size, OH_NativeXComponent_HistoricalPoint** historicalPoints)--><!--Device-int32_t OH_NativeXComponent_GetHistoricalPoints(OH_NativeXComponent* component, const void* window, int32_t* size, OH_NativeXComponent_HistoricalPoint** historicalPoints)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| const void\* window | 表示NativeWindow句柄。 |
| int32_t\* size | 表示当前历史点数组的长度。 |
| [OH_NativeXComponent_HistoricalPoint](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-historicalpoint.md)\*\* historicalPoints | 表示指向当前历史接触点数组的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetMouseEvent()

```c
int32_t OH_NativeXComponent_GetMouseEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_MouseEvent* mouseEvent)
```

**描述：**

获取ArkUI XComponent调度的鼠标事件。

<!--Device-int32_t OH_NativeXComponent_GetMouseEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_MouseEvent* mouseEvent)--><!--Device-int32_t OH_NativeXComponent_GetMouseEvent(OH_NativeXComponent* component, const void* window, OH_NativeXComponent_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| const void\* window | 表示NativeWindow句柄。 |
| [OH_NativeXComponent_MouseEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-mouseevent.md)\* mouseEvent | 表示指向当前鼠标事件的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterCallback()

```c
int32_t OH_NativeXComponent_RegisterCallback(OH_NativeXComponent* component, OH_NativeXComponent_Callback* callback)
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册回调。

<!--Device-int32_t OH_NativeXComponent_RegisterCallback(OH_NativeXComponent* component, OH_NativeXComponent_Callback* callback)--><!--Device-int32_t OH_NativeXComponent_RegisterCallback(OH_NativeXComponent* component, OH_NativeXComponent_Callback* callback)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [OH_NativeXComponent_Callback](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-callback.md)\* callback | 表示指向Surface生命周期和触摸事件回调的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterMouseEventCallback()

```c
int32_t OH_NativeXComponent_RegisterMouseEventCallback(OH_NativeXComponent* component, OH_NativeXComponent_MouseEvent_Callback* callback)
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册鼠标事件回调。

<!--Device-int32_t OH_NativeXComponent_RegisterMouseEventCallback(OH_NativeXComponent* component, OH_NativeXComponent_MouseEvent_Callback* callback)--><!--Device-int32_t OH_NativeXComponent_RegisterMouseEventCallback(OH_NativeXComponent* component, OH_NativeXComponent_MouseEvent_Callback* callback)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [OH_NativeXComponent_MouseEvent_Callback](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-mouseevent-callback.md)\* callback | 表示指向鼠标事件回调的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetExtraMouseEventInfo()

```c
int32_t OH_NativeXComponent_GetExtraMouseEventInfo(OH_NativeXComponent* component, OH_NativeXComponent_ExtraMouseEventInfo** extraMouseEventInfo)
```

**描述：**

从此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例中获取扩展的鼠标事件信息。 此接口需在鼠标事件回调（通过OH_NativeXComponent_RegisterMouseEventCallback注册）执行期间调用。

<!--Device-int32_t OH_NativeXComponent_GetExtraMouseEventInfo(OH_NativeXComponent* component, OH_NativeXComponent_ExtraMouseEventInfo** extraMouseEventInfo)--><!--Device-int32_t OH_NativeXComponent_GetExtraMouseEventInfo(OH_NativeXComponent* component, OH_NativeXComponent_ExtraMouseEventInfo** extraMouseEventInfo)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md)\*\* extraMouseEventInfo | 表示指向[OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md)类型指针的地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_GetMouseEventModifierKeyStates()

```c
int32_t OH_NativeXComponent_GetMouseEventModifierKeyStates(OH_NativeXComponent_ExtraMouseEventInfo* extraMouseEventInfo, uint64_t* keys)
```

**描述：**

从[OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md)实例中获取功能键按压状态信息。

<!--Device-int32_t OH_NativeXComponent_GetMouseEventModifierKeyStates(OH_NativeXComponent_ExtraMouseEventInfo* extraMouseEventInfo, uint64_t* keys)--><!--Device-int32_t OH_NativeXComponent_GetMouseEventModifierKeyStates(OH_NativeXComponent_ExtraMouseEventInfo* extraMouseEventInfo, uint64_t* keys)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_ExtraMouseEventInfo](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-extramouseeventinfo.md)\* extraMouseEventInfo | 表示指向扩展的鼠标事件信息实例的指针。 |
| uint64_t\* keys | 表示用于接收功能键按压状态信息的64位无符号整数的地址。每一位对应一个功能键的按压状态（如某比特为1表示对应键被按下）， 具体比特位与功能键的对应关系请参考[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)中功能键状态位的定义。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_RegisterFocusEventCallback()

```c
int32_t OH_NativeXComponent_RegisterFocusEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册获焦事件回调。

<!--Device-int32_t OH_NativeXComponent_RegisterFocusEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterFocusEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向获焦事件回调的指针。- window：表示NativeWindow句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterKeyEventCallback()

```c
int32_t OH_NativeXComponent_RegisterKeyEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册按键事件回调。 该接口注册的回调无返回值，无法控制按键事件是否继续分发。如需拦截按键事件，请使用OH_NativeXComponent_RegisterKeyEventCallbackWithResult。

<!--Device-int32_t OH_NativeXComponent_RegisterKeyEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterKeyEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向按键事件回调的指针。- window: 表示NativeWindow句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterBlurEventCallback()

```c
int32_t OH_NativeXComponent_RegisterBlurEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册失焦事件回调。

<!--Device-int32_t OH_NativeXComponent_RegisterBlurEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterBlurEventCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向失焦事件回调的指针。- window: 表示NativeWindow句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEvent()

```c
int32_t OH_NativeXComponent_GetKeyEvent(OH_NativeXComponent* component, OH_NativeXComponent_KeyEvent** keyEvent)
```

**描述：**

获取ArkUI XComponent调度的按键事件。

<!--Device-int32_t OH_NativeXComponent_GetKeyEvent(OH_NativeXComponent* component, OH_NativeXComponent_KeyEvent** keyEvent)--><!--Device-int32_t OH_NativeXComponent_GetKeyEvent(OH_NativeXComponent* component, OH_NativeXComponent_KeyEvent** keyEvent)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\*\* keyEvent | 表示指向当前按键事件指针的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventAction()

```c
int32_t OH_NativeXComponent_GetKeyEventAction(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyAction* action)
```

**描述：**

获取传入按键事件的动作。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventAction(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyAction* action)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventAction(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyAction* action)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向[OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)实例的指针。 |
| [OH_NativeXComponent_KeyAction](capi-native-xcomponent-key-event-h.md#oh_nativexcomponent_keyaction)\* action | 表示指向按键事件动作的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventCode()

```c
int32_t OH_NativeXComponent_GetKeyEventCode(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyCode* code)
```

**描述：**

获取传入按键事件的按键码。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventCode(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyCode* code)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventCode(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_KeyCode* code)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向[OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)实例的指针。 |
| [OH_NativeXComponent_KeyCode](capi-native-xcomponent-key-event-h.md#oh_nativexcomponent_keycode)\* code | 表示指向按键事件按键码的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventSourceType()

```c
int32_t OH_NativeXComponent_GetKeyEventSourceType(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_EventSourceType* sourceType)
```

**描述：**

获取传入按键事件的事件源类型。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventSourceType(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_EventSourceType* sourceType)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventSourceType(OH_NativeXComponent_KeyEvent* keyEvent, OH_NativeXComponent_EventSourceType* sourceType)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向[OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)实例的指针。 |
| [OH_NativeXComponent_EventSourceType](capi-native-interface-xcomponent-h.md#oh_nativexcomponent_eventsourcetype)\* sourceType | 表示指向按键事件的事件源类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventDeviceId()

```c
int32_t OH_NativeXComponent_GetKeyEventDeviceId(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* deviceId)
```

**描述：**

获取传入按键事件的设备id。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventDeviceId(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* deviceId)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventDeviceId(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* deviceId)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向[OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)实例的指针。 |
| int64_t\* deviceId | 表示指向按键事件设备id的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventTimestamp()

```c
int32_t OH_NativeXComponent_GetKeyEventTimestamp(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* timestamp)
```

**描述：**

获取传入按键事件的时间戳。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventTimestamp(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* timestamp)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventTimestamp(OH_NativeXComponent_KeyEvent* keyEvent, int64_t* timestamp)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向[OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)实例的指针。 |
| int64_t\* timestamp | 表示指向按键事件时间戳的指针。单位：纳秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventModifierKeyStates()

```c
int32_t OH_NativeXComponent_GetKeyEventModifierKeyStates(OH_NativeXComponent_KeyEvent* keyEvent, uint64_t* keys)
```

**描述：**

从按键事件中获取功能键按压状态信息。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventModifierKeyStates(OH_NativeXComponent_KeyEvent* keyEvent, uint64_t* keys)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventModifierKeyStates(OH_NativeXComponent_KeyEvent* keyEvent, uint64_t* keys)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向按键事件的指针。 |
| uint64_t\* keys | 表示用于接收功能键按压状态信息的64位无符号整数的地址。每个bit位对应一个功能键的按压状态，具体bit位与功能键的映射关系请参考[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)中功能键状态位的定义。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventNumLockState()

```c
int32_t OH_NativeXComponent_GetKeyEventNumLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isNumLockOn)
```

**描述：**

从按键事件中获取NumLock（小键盘锁定）键的状态信息。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventNumLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isNumLockOn)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventNumLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isNumLockOn)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向按键事件的指针。 |
| bool\* isNumLockOn | 表示用于接收NumLock（小键盘锁定）键状态的bool类型变量的地址。true表示小键盘锁定，false表示小键盘解锁。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventCapsLockState()

```c
int32_t OH_NativeXComponent_GetKeyEventCapsLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isCapsLockOn)
```

**描述：**

从按键事件中获取CapsLock（大写锁定）键的状态信息。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventCapsLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isCapsLockOn)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventCapsLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isCapsLockOn)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向按键事件的指针。 |
| bool\* isCapsLockOn | 表示用于接收CapsLock（大写锁定）键状态的bool类型变量的地址。true表示大写处于锁定，false表示大写处于解锁。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_GetKeyEventScrollLockState()

```c
int32_t OH_NativeXComponent_GetKeyEventScrollLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isScrollLockOn)
```

**描述：**

从按键事件中获取ScrollLock（滚动锁定）键的状态信息。

<!--Device-int32_t OH_NativeXComponent_GetKeyEventScrollLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isScrollLockOn)--><!--Device-int32_t OH_NativeXComponent_GetKeyEventScrollLockState(OH_NativeXComponent_KeyEvent* keyEvent, bool* isScrollLockOn)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent_KeyEvent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-keyevent.md)\* keyEvent | 表示指向按键事件的指针。 |
| bool\* isScrollLockOn | 表示用于接收ScrollLock（滚动锁定）键状态的bool类型变量的地址。true表示滚动处于锁定，false表示滚动处于解锁。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_NativeXComponent_SetExpectedFrameRateRange()

```c
int32_t OH_NativeXComponent_SetExpectedFrameRateRange(OH_NativeXComponent* component, OH_NativeXComponent_ExpectedRateRange* range)
```

**描述：**

设置期望帧率范围。 本接口适用于通过OH_NativeXComponent指针操作的场景。若使用NativeNode（ArkUI_NodeHandle）创建的XComponent， 请使用OH_ArkUI_XComponent_SetExpectedFrameRateRange接口。

<!--Device-int32_t OH_NativeXComponent_SetExpectedFrameRateRange(OH_NativeXComponent* component, OH_NativeXComponent_ExpectedRateRange* range)--><!--Device-int32_t OH_NativeXComponent_SetExpectedFrameRateRange(OH_NativeXComponent* component, OH_NativeXComponent_ExpectedRateRange* range)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [OH_NativeXComponent_ExpectedRateRange](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-expectedraterange.md)\* range | 表示指向[OH_NativeXComponent_ExpectedRateRange](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-expectedraterange.md)类型的期望帧率信息对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterOnFrameCallback()

```c
int32_t OH_NativeXComponent_RegisterOnFrameCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, uint64_t timestamp, uint64_t targetTimestamp))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册显示更新回调，并使能每帧回调此函数。

<!--Device-int32_t OH_NativeXComponent_RegisterOnFrameCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, uint64_t timestamp, uint64_t targetTimestamp))--><!--Device-int32_t OH_NativeXComponent_RegisterOnFrameCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, uint64_t timestamp, uint64_t targetTimestamp))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, uint64_t timestamp, uint64_t targetTimestamp) | 表示指向显示更新回调的指针。- timestamp: 当前帧到达的时间（单位：ns）。- targetTimestamp: 下一帧预期到达的时间（单位：ns）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_UnregisterOnFrameCallback()

```c
int32_t OH_NativeXComponent_UnregisterOnFrameCallback(OH_NativeXComponent* component)
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例取消注册回调函数，并关闭每帧回调此函数。

<!--Device-int32_t OH_NativeXComponent_UnregisterOnFrameCallback(OH_NativeXComponent* component)--><!--Device-int32_t OH_NativeXComponent_UnregisterOnFrameCallback(OH_NativeXComponent* component)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_AttachNativeRootNode()

```c
int32_t OH_NativeXComponent_AttachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)
```

**描述：**

将通过ArkUI的Native接口创建出来的UI组件挂载到当前XComponent上。

> <b>说明：</b>
>
> 挂载的组件在不再需要时，必须调用OH_NativeXComponent_DetachNativeRootNode进行卸载，避免内存泄漏。

<!--Device-int32_t OH_NativeXComponent_AttachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)--><!--Device-int32_t OH_NativeXComponent_AttachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**废弃版本：** 20

**替代接口：** OH_ArkUI_NodeContent_AddNode

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| ArkUI_NodeHandle root | 表示指向Native接口创建的组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。返回 OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_DetachNativeRootNode()

```c
int32_t OH_NativeXComponent_DetachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)
```

**描述：**

将ArkUI的Native组件从当前XComponent上卸载。

<!--Device-int32_t OH_NativeXComponent_DetachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)--><!--Device-int32_t OH_NativeXComponent_DetachNativeRootNode(OH_NativeXComponent* component, ArkUI_NodeHandle root)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**废弃版本：** 20

**替代接口：** OH_ArkUI_NodeContent_RemoveNode

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| ArkUI_NodeHandle root | 表示指向Native接口创建的组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 成功。返回 OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 参数异常。 |

### OH_NativeXComponent_RegisterUIInputEventCallback()

```c
int32_t OH_NativeXComponent_RegisterUIInputEventCallback(OH_NativeXComponent *component, void (*callback)(OH_NativeXComponent *component, ArkUI_UIInputEvent *event, ArkUI_UIInputEvent_Type type), ArkUI_UIInputEvent_Type type)
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册UI输入事件回调，并使能收到UI输入事件时回调此函数。 当前仅支持轴事件。

<!--Device-int32_t OH_NativeXComponent_RegisterUIInputEventCallback(OH_NativeXComponent *component, void (*callback)(OH_NativeXComponent *component, ArkUI_UIInputEvent *event, ArkUI_UIInputEvent_Type type), ArkUI_UIInputEvent_Type type)--><!--Device-int32_t OH_NativeXComponent_RegisterUIInputEventCallback(OH_NativeXComponent *component, void (*callback)(OH_NativeXComponent *component, ArkUI_UIInputEvent *event, ArkUI_UIInputEvent_Type type), ArkUI_UIInputEvent_Type type)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md) \*component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent \*component, ArkUI_UIInputEvent \*event, ArkUI_UIInputEvent_Type type) | 表示指向UI输入事件回调的指针。- event: 表示指向UI输入事件的指针。 |
| void (\*callback)(OH_NativeXComponent \*component, ArkUI_UIInputEvent \*event, ArkUI_UIInputEvent_Type type) | 表示需要注册回调的UI输入事件类型，当前仅支持轴事件类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 参数异常。 |

### OH_NativeXComponent_RegisterOnTouchInterceptCallback()

```c
int32_t OH_NativeXComponent_RegisterOnTouchInterceptCallback(OH_NativeXComponent* component, HitTestMode (*callback)(OH_NativeXComponent* component, ArkUI_UIInputEvent* event))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册自定义事件拦截回调，并使能在做触摸测试时回调此函数。 通过该回调获取到的事件对象不支持UIInput相关信息操作接口，建议切换为通过注册native node上的NODE_ON_TOUCH_INTERCEPT通用事件来支持。

<!--Device-int32_t OH_NativeXComponent_RegisterOnTouchInterceptCallback(OH_NativeXComponent* component, HitTestMode (*callback)(OH_NativeXComponent* component, ArkUI_UIInputEvent* event))--><!--Device-int32_t OH_NativeXComponent_RegisterOnTouchInterceptCallback(OH_NativeXComponent* component, HitTestMode (*callback)(OH_NativeXComponent* component, ArkUI_UIInputEvent* event))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| HitTestMode (\*callback)(OH_NativeXComponent\* component, ArkUI_UIInputEvent\* event) | 表示指向自定义事件拦截回调的指针。- event: 表示指向UI输入事件的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 参数异常。 |

### OH_NativeXComponent_SetNeedSoftKeyboard()

```c
int32_t OH_NativeXComponent_SetNeedSoftKeyboard(OH_NativeXComponent* component, bool needSoftKeyboard)
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例设置是否需要软键盘。

<!--Device-int32_t OH_NativeXComponent_SetNeedSoftKeyboard(OH_NativeXComponent* component, bool needSoftKeyboard)--><!--Device-int32_t OH_NativeXComponent_SetNeedSoftKeyboard(OH_NativeXComponent* component, bool needSoftKeyboard)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| bool needSoftKeyboard | 表示此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例是否需要软键盘。需要时为true，不需要时为false，默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterSurfaceShowCallback()

```c
int32_t OH_NativeXComponent_RegisterSurfaceShowCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册Surface显示回调，该回调在应用窗口已经从后台回到前台时触发。 对于基于NativeNode（ArkUI_NodeHandle）创建的XComponent，建议使用OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent。

<!--Device-int32_t OH_NativeXComponent_RegisterSurfaceShowCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterSurfaceShowCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向Surface显示回调的指针。- window: 表示NativeWindow句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_RegisterSurfaceHideCallback()

```c
int32_t OH_NativeXComponent_RegisterSurfaceHideCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册Surface隐藏回调，该回调在应用窗口已经从前台进入后台时触发。

<!--Device-int32_t OH_NativeXComponent_RegisterSurfaceHideCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterSurfaceHideCallback(OH_NativeXComponent* component, void (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向Surface隐藏回调的指针。- window: 表示NativeWindow句柄。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 执行成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_NativeXComponent_GetTouchEventSourceType()

```c
int32_t OH_NativeXComponent_GetTouchEventSourceType(OH_NativeXComponent* component, int32_t pointId, OH_NativeXComponent_EventSourceType* sourceType)
```

**描述：**

获取ArkUI XComponent触摸事件的输入设备类型。

<!--Device-int32_t OH_NativeXComponent_GetTouchEventSourceType(OH_NativeXComponent* component, int32_t pointId, OH_NativeXComponent_EventSourceType* sourceType)--><!--Device-int32_t OH_NativeXComponent_GetTouchEventSourceType(OH_NativeXComponent* component, int32_t pointId, OH_NativeXComponent_EventSourceType* sourceType)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| int32_t pointId | 表示触摸点的id。仅当传入的id为触发该触摸事件的触点id时，可正确返回输入设备类型，否则返回OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER。 |
| [OH_NativeXComponent_EventSourceType](capi-native-interface-xcomponent-h.md#oh_nativexcomponent_eventsourcetype)\* sourceType | 表示指向返回设备类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 参数异常。OH_NATIVEXCOMPONENT_RESULT_FAILED - 其他错误。 |

### OH_NativeXComponent_GetNativeXComponent()

```c
OH_NativeXComponent* OH_NativeXComponent_GetNativeXComponent(ArkUI_NodeHandle node)
```

**描述：**

基于Native接口创建的组件实例获取[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)类型的指针。

<!--Device-OH_NativeXComponent* OH_NativeXComponent_GetNativeXComponent(ArkUI_NodeHandle node)--><!--Device-OH_NativeXComponent* OH_NativeXComponent_GetNativeXComponent(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向Native接口创建的组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeXComponent\*](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md) | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |

### OH_NativeXComponent_GetNativeAccessibilityProvider()

```c
int32_t OH_NativeXComponent_GetNativeAccessibilityProvider(OH_NativeXComponent* component, ArkUI_AccessibilityProvider** handle)
```

**描述：**

获取ArkUI XComponent无障碍接入句柄指针。

<!--Device-int32_t OH_NativeXComponent_GetNativeAccessibilityProvider(OH_NativeXComponent* component, ArkUI_AccessibilityProvider** handle)--><!--Device-int32_t OH_NativeXComponent_GetNativeAccessibilityProvider(OH_NativeXComponent* component, ArkUI_AccessibilityProvider** handle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\*\* handle | 表示指向[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例指针的指针（即用于接收实例指针的地址）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 参数异常。OH_NATIVEXCOMPONENT_RESULT_FAILED - 其他错误。 |

### OH_NativeXComponent_RegisterKeyEventCallbackWithResult()

```c
int32_t OH_NativeXComponent_RegisterKeyEventCallbackWithResult(OH_NativeXComponent* component, bool (*callback)(OH_NativeXComponent* component, void* window))
```

**描述：**

为此[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例注册带有返回值的按键事件回调。 通过此接口注册的按键事件回调都必须返回一个结果，即true或false。当返回值为true时，该事件将不会继续分发；当返回值为false时，该事件将按照事件处理流程继续分发。

<!--Device-int32_t OH_NativeXComponent_RegisterKeyEventCallbackWithResult(OH_NativeXComponent* component, bool (*callback)(OH_NativeXComponent* component, void* window))--><!--Device-int32_t OH_NativeXComponent_RegisterKeyEventCallbackWithResult(OH_NativeXComponent* component, bool (*callback)(OH_NativeXComponent* component, void* window))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| bool (\*callback)(OH_NativeXComponent\* component, void\* window) | 表示指向按键事件回调的指针。- window: 表示NativeWindow句柄。当回调返回值为true时，该事件将不会继续分发；当回调返回值为false时，该事件将按照事件处理流程继续分发。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。OH_NATIVEXCOMPONENT_RESULT_SUCCESS - 回调函数注册成功。OH_NATIVEXCOMPONENT_RESULT_BAD_PARAMETER - 传入参数异常。 |

### OH_ArkUI_XComponent_StartImageAnalyzer()

```c
int32_t OH_ArkUI_XComponent_StartImageAnalyzer(ArkUI_NodeHandle node, void* userData, void (*callback)(ArkUI_NodeHandle node, ArkUI_XComponent_ImageAnalyzerState statusCode, void* userData))
```

**描述：**

为此XComponent组件实例开始图像AI分析，使用前需先使能图像AI分析能力（例如通过XComponent组件的enableAnalyzer属性开启）。

- <b>前置条件：</b> 调用此方法前，需先通过XComponent组件的enableAnalyzer属性使能图像AI分析能力（具体参见XComponent图像分析相关配置说明）。
- <b>配对调用：</b> 此方法与OH_ArkUI_XComponent_StopImageAnalyzer配对使用，开始分析后应在分析完成或不再需要时调用Stop停止分析。
- <b>状态说明：</b> 可通过回调函数返回的ArkUI_XComponent_ImageAnalyzerState获取分析状态（如ARKUI_XCOMPONENT_AI_ANALYSIS_FINISHED、 ARKUI_XCOMPONENT_AI_ANALYSIS_ONGOING等）。

<!--Device-int32_t OH_ArkUI_XComponent_StartImageAnalyzer(ArkUI_NodeHandle node, void* userData, void (*callback)(ArkUI_NodeHandle node, ArkUI_XComponent_ImageAnalyzerState statusCode, void* userData))--><!--Device-int32_t OH_ArkUI_XComponent_StartImageAnalyzer(ArkUI_NodeHandle node, void* userData, void (*callback)(ArkUI_NodeHandle node, ArkUI_XComponent_ImageAnalyzerState statusCode, void* userData))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| void\* userData | 表示开发者需要在回调函数执行时获取的数据的指针。 |
| void (\*callback)(ArkUI_NodeHandle node, ArkUI_XComponent_ImageAnalyzerState statusCode, void\* userData) | 表示图像AI分析状态刷新时触发的回调函数。- statusCode: 回调函数的入参之一，表示当前的图像分析状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_StopImageAnalyzer()

```c
int32_t OH_ArkUI_XComponent_StopImageAnalyzer(ArkUI_NodeHandle node)
```

**描述：**

为此XComponent组件实例停止图像AI分析。 使用前需先使能图像AI分析能力。 <b>方法关系（配对调用）：</b> 此方法为OH_ArkUI_XComponent_StartImageAnalyzer的配对方法，需在调用StartImageAnalyzer分析完成或不再需要分析时， 调用此方法停止分析并释放相关资源。

<!--Device-int32_t OH_ArkUI_XComponent_StopImageAnalyzer(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_XComponent_StopImageAnalyzer(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_SurfaceHolder_Create()

```c
OH_ArkUI_SurfaceHolder* OH_ArkUI_SurfaceHolder_Create(ArkUI_NodeHandle node)
```

**描述：**

创建XComponent组件的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)对象。

<!--Device-OH_ArkUI_SurfaceHolder* OH_ArkUI_SurfaceHolder_Create(ArkUI_NodeHandle node)--><!--Device-OH_ArkUI_SurfaceHolder* OH_ArkUI_SurfaceHolder_Create(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向Native接口创建的XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder\*](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md) | 返回被创建的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)对象的指针。 |

### OH_ArkUI_SurfaceHolder_Dispose()

```c
void OH_ArkUI_SurfaceHolder_Dispose(OH_ArkUI_SurfaceHolder* surfaceHolder)
```

**描述：**

销毁[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)对象。

<!--Device-void OH_ArkUI_SurfaceHolder_Dispose(OH_ArkUI_SurfaceHolder* surfaceHolder)--><!--Device-void OH_ArkUI_SurfaceHolder_Dispose(OH_ArkUI_SurfaceHolder* surfaceHolder)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向需要销毁的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

### OH_ArkUI_SurfaceHolder_SetUserData()

```c
int32_t OH_ArkUI_SurfaceHolder_SetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder, void* userData)
```

**描述：**

向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例存储自定义数据。

<!--Device-int32_t OH_ArkUI_SurfaceHolder_SetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder, void* userData)--><!--Device-int32_t OH_ArkUI_SurfaceHolder_SetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder, void* userData)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向存储自定义数据的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |
| void\* userData | 表示指向要存储的自定义数据的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_SurfaceHolder_GetUserData()

```c
void* OH_ArkUI_SurfaceHolder_GetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder)
```

**描述：**

获取[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例存储的自定义数据。

<!--Device-void* OH_ArkUI_SurfaceHolder_GetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder)--><!--Device-void* OH_ArkUI_SurfaceHolder_GetUserData(OH_ArkUI_SurfaceHolder* surfaceHolder)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向存储自定义数据的[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| void\* | 返回自定义数据。 |

### OH_ArkUI_SurfaceCallback_Create()

```c
OH_ArkUI_SurfaceCallback* OH_ArkUI_SurfaceCallback_Create()
```

**描述：**

创建[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象。

<!--Device-OH_ArkUI_SurfaceCallback* OH_ArkUI_SurfaceCallback_Create()--><!--Device-OH_ArkUI_SurfaceCallback* OH_ArkUI_SurfaceCallback_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback\*](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md) | 返回创建的[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象的指针。 |

### OH_ArkUI_SurfaceCallback_Dispose()

```c
void OH_ArkUI_SurfaceCallback_Dispose(OH_ArkUI_SurfaceCallback* callback)
```

**描述：**

销毁[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象。

<!--Device-void OH_ArkUI_SurfaceCallback_Dispose(OH_ArkUI_SurfaceCallback* callback)--><!--Device-void OH_ArkUI_SurfaceCallback_Dispose(OH_ArkUI_SurfaceCallback* callback)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向需要销毁的[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)对象的指针。 |

### OH_ArkUI_SurfaceCallback_SetSurfaceCreatedEvent()

```c
void OH_ArkUI_SurfaceCallback_SetSurfaceCreatedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceCreated)(OH_ArkUI_SurfaceHolder* surfaceHolder))
```

**描述：**

设置Surface生命周期回调中的创建回调事件。

<!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceCreatedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceCreated)(OH_ArkUI_SurfaceHolder* surfaceHolder))--><!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceCreatedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceCreated)(OH_ArkUI_SurfaceHolder* surfaceHolder))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向Surface生命周期回调的指针。 |
| void (\*onSurfaceCreated)(OH_ArkUI_SurfaceHolder\* surfaceHolder) | 表示声明Surface创建时会触发的回调事件。- surfaceHolder: 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

### OH_ArkUI_SurfaceCallback_SetSurfaceChangedEvent()

```c
void OH_ArkUI_SurfaceCallback_SetSurfaceChangedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceChanged)(OH_ArkUI_SurfaceHolder* surfaceHolder, uint64_t width, uint64_t height))
```

**描述：**

设置Surface生命周期回调中的大小改变回调事件。

<!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceChangedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceChanged)(OH_ArkUI_SurfaceHolder* surfaceHolder, uint64_t width, uint64_t height))--><!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceChangedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceChanged)(OH_ArkUI_SurfaceHolder* surfaceHolder, uint64_t width, uint64_t height))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向Surface生命周期回调的指针。 |
| void (\*onSurfaceChanged)(OH_ArkUI_SurfaceHolder\* surfaceHolder, uint64_t width, uint64_t height) | 表示声明Surface大小改变时会触发的回调事件。- surfaceHolder: 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 - width: 表示Surface大小变化后的宽度。单位：px。- height: 表示Surface大小变化后的高度。单位：px。 |

### OH_ArkUI_SurfaceCallback_SetSurfaceDestroyedEvent()

```c
void OH_ArkUI_SurfaceCallback_SetSurfaceDestroyedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceDestroyed)(OH_ArkUI_SurfaceHolder* surfaceHolder))
```

**描述：**

设置Surface生命周期回调中的销毁回调事件。

<!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceDestroyedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceDestroyed)(OH_ArkUI_SurfaceHolder* surfaceHolder))--><!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceDestroyedEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceDestroyed)(OH_ArkUI_SurfaceHolder* surfaceHolder))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向Surface生命周期回调的指针。 |
| void (\*onSurfaceDestroyed)(OH_ArkUI_SurfaceHolder\* surfaceHolder) | 表示声明Surface销毁时会触发的回调事件。- surfaceHolder: 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

### OH_ArkUI_SurfaceHolder_AddSurfaceCallback()

```c
int32_t OH_ArkUI_SurfaceHolder_AddSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)
```

**描述：**

添加Surface生命周期回调到[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例。

<!--Device-int32_t OH_ArkUI_SurfaceHolder_AddSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)--><!--Device-int32_t OH_ArkUI_SurfaceHolder_AddSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向新回调的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_SurfaceHolder_RemoveSurfaceCallback()

```c
int32_t OH_ArkUI_SurfaceHolder_RemoveSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)
```

**描述：**

删除[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例先前添加的Surface生命周期回调。

<!--Device-int32_t OH_ArkUI_SurfaceHolder_RemoveSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)--><!--Device-int32_t OH_ArkUI_SurfaceHolder_RemoveSurfaceCallback(OH_ArkUI_SurfaceHolder* surfaceHolder, OH_ArkUI_SurfaceCallback* callback)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向需要删除的回调的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_GetNativeWindow()

```c
OHNativeWindow* OH_ArkUI_XComponent_GetNativeWindow(OH_ArkUI_SurfaceHolder* surfaceHolder)
```

**描述：**

获取[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例关联的NativeWindow。

<!--Device-OHNativeWindow* OH_ArkUI_XComponent_GetNativeWindow(OH_ArkUI_SurfaceHolder* surfaceHolder)--><!--Device-OHNativeWindow* OH_ArkUI_XComponent_GetNativeWindow(OH_ArkUI_SurfaceHolder* surfaceHolder)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)\* surfaceHolder | 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OHNativeWindow\*](capi-oh-nativexcomponent-native-xcomponent-nativewindow.md) | 返回[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例关联的OHNativeWindow。 |

### OH_ArkUI_XComponent_SetAutoInitialize()

```c
int32_t OH_ArkUI_XComponent_SetAutoInitialize(ArkUI_NodeHandle node, bool autoInitialize)
```

**描述：**

设置XComponent组件是否需要自动初始化Surface的标志位。 配置依赖：

- 当autoInitialize为true（默认值）时，Surface会在组件挂树/下树时自动初始化和销毁，无需手动调用OH_ArkUI_XComponent_Initialize和OH_ArkUI_XComponent_Final ize。
- 当autoInitialize设置为false时，开发者必须手动调用OH_ArkUI_XComponent_Initialize初始化Surface， 并在不再使用时调用OH_ArkUI_XComponent_Finalize销毁Surface。

<!--Device-int32_t OH_ArkUI_XComponent_SetAutoInitialize(ArkUI_NodeHandle node, bool autoInitialize)--><!--Device-int32_t OH_ArkUI_XComponent_SetAutoInitialize(ArkUI_NodeHandle node, bool autoInitialize)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| bool autoInitialize | 表示XComponent组件是否需要自动初始化Surface。如果autoInitialize值是true，OnSurfaceCreated回调会在组件挂载到组件树时被触发， OnSurfaceDestroyed回调会在组件从组件树卸载时被触发。false表示组件不需要自动初始化Surface。 autoInitialize默认值是true。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_Initialize()

```c
int32_t OH_ArkUI_XComponent_Initialize(ArkUI_NodeHandle node)
```

**描述：**

初始化XComponent组件持有的Surface。 需在调用此接口前，先通过OH_ArkUI_XComponent_SetAutoInitialize()将autoInitialize设置为false，以避免Surface在组件挂树时被自动初始化。 配对调用：

- 调用此接口初始化Surface后，必须在Surface不再使用时调用OH_ArkUI_XComponent_Finalize销毁Surface。
- 若Surface已经处于初始化状态，再次调用将返回ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID。
- 可通过OH_ArkUI_XComponent_IsInitialized查询当前初始化状态。

<!--Device-int32_t OH_ArkUI_XComponent_Initialize(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_XComponent_Initialize(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。返回 ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID - XComponent持有的Surface已经被初始化。 |

### OH_ArkUI_XComponent_Finalize()

```c
int32_t OH_ArkUI_XComponent_Finalize(ArkUI_NodeHandle node)
```

**描述：**

销毁XComponent组件持有的Surface。 配对调用：

- 此接口用于销毁由OH_ArkUI_XComponent_Initialize初始化的Surface，必须在Initialize之后调用。
- 若Surface尚未初始化或已被销毁，调用将返回ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID。

<!--Device-int32_t OH_ArkUI_XComponent_Finalize(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_XComponent_Finalize(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。返回 ARKUI_ERROR_CODE_XCOMPONENT_STATE_INVALID - XComponent持有的Surface尚未初始化或已经被销毁。 |

### OH_ArkUI_XComponent_IsInitialized()

```c
int32_t OH_ArkUI_XComponent_IsInitialized(ArkUI_NodeHandle node, bool* isInitialized)
```

**描述：**

获取XComponent组件是否已经初始化的标志位。

<!--Device-int32_t OH_ArkUI_XComponent_IsInitialized(ArkUI_NodeHandle node, bool* isInitialized)--><!--Device-int32_t OH_ArkUI_XComponent_IsInitialized(ArkUI_NodeHandle node, bool* isInitialized)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| bool\* isInitialized | 表示XComponent组件是否已经初始化Surface。true表示组件已初始化Surface，false表示组件未初始化Surface。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_SetExpectedFrameRateRange()

```c
int32_t OH_ArkUI_XComponent_SetExpectedFrameRateRange(ArkUI_NodeHandle node, OH_NativeXComponent_ExpectedRateRange range)
```

**描述：**

为此XComponent组件实例设置期望帧率范围。

<!--Device-int32_t OH_ArkUI_XComponent_SetExpectedFrameRateRange(ArkUI_NodeHandle node, OH_NativeXComponent_ExpectedRateRange range)--><!--Device-int32_t OH_ArkUI_XComponent_SetExpectedFrameRateRange(ArkUI_NodeHandle node, OH_NativeXComponent_ExpectedRateRange range)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| [OH_NativeXComponent_ExpectedRateRange](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-expectedraterange.md) range | 表示[OH_NativeXComponent_ExpectedRateRange](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent-expectedraterange.md)类型的期望帧率信息对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_RegisterOnFrameCallback()

```c
int32_t OH_ArkUI_XComponent_RegisterOnFrameCallback(ArkUI_NodeHandle node, void (*callback)(ArkUI_NodeHandle node, uint64_t timestamp, uint64_t targetTimestamp))
```

**描述：**

为此XComponent组件实例注册帧回调函数，并使能每帧回调此函数。

<!--Device-int32_t OH_ArkUI_XComponent_RegisterOnFrameCallback(ArkUI_NodeHandle node, void (*callback)(ArkUI_NodeHandle node, uint64_t timestamp, uint64_t targetTimestamp))--><!--Device-int32_t OH_ArkUI_XComponent_RegisterOnFrameCallback(ArkUI_NodeHandle node, void (*callback)(ArkUI_NodeHandle node, uint64_t timestamp, uint64_t targetTimestamp))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| void (\*callback)(ArkUI_NodeHandle node, uint64_t timestamp, uint64_t targetTimestamp) | 表示执行帧回调函数的指针。- timestamp: 当前帧到达的时间，表示系统启动运行至今的纳秒数（单位：纳秒）。 - targetTimestamp: 下一帧预期到达的时间，表示系统启动运行至下一帧预期时刻的纳秒数（单位：纳秒）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_UnregisterOnFrameCallback()

```c
int32_t OH_ArkUI_XComponent_UnregisterOnFrameCallback(ArkUI_NodeHandle node)
```

**描述：**

为此XComponent组件实例取消注册帧回调函数，并关闭每帧回调此函数。

<!--Device-int32_t OH_ArkUI_XComponent_UnregisterOnFrameCallback(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_XComponent_UnregisterOnFrameCallback(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_SetNeedSoftKeyboard()

```c
int32_t OH_ArkUI_XComponent_SetNeedSoftKeyboard(ArkUI_NodeHandle node, bool needSoftKeyboard)
```

**描述：**

为此XComponent组件实例设置是否需要软键盘。

<!--Device-int32_t OH_ArkUI_XComponent_SetNeedSoftKeyboard(ArkUI_NodeHandle node, bool needSoftKeyboard)--><!--Device-int32_t OH_ArkUI_XComponent_SetNeedSoftKeyboard(ArkUI_NodeHandle node, bool needSoftKeyboard)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |
| bool needSoftKeyboard | 表示是否需要软键盘。需要时为true，不需要时为false，默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行的状态代码。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_AccessibilityProvider_Create()

```c
ArkUI_AccessibilityProvider* OH_ArkUI_AccessibilityProvider_Create(ArkUI_NodeHandle node)
```

**描述：**

基于此XComponent实例创建[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例。

<!--Device-ArkUI_AccessibilityProvider* OH_ArkUI_AccessibilityProvider_Create(ArkUI_NodeHandle node)--><!--Device-ArkUI_AccessibilityProvider* OH_ArkUI_AccessibilityProvider_Create(ArkUI_NodeHandle node)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 表示指向XComponent组件实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_AccessibilityProvider\*](capi-arkui-accessibility-arkui-accessibilityprovider.md) | 返回创建的[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)对象的指针，用于无障碍接入。 |

### OH_ArkUI_AccessibilityProvider_Dispose()

```c
void OH_ArkUI_AccessibilityProvider_Dispose(ArkUI_AccessibilityProvider* provider)
```

**描述：**

销毁由Native接口OH_ArkUI_AccessibilityProvider_Create创建的[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例。

<!--Device-void OH_ArkUI_AccessibilityProvider_Dispose(ArkUI_AccessibilityProvider* provider)--><!--Device-void OH_ArkUI_AccessibilityProvider_Dispose(ArkUI_AccessibilityProvider* provider)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)\* provider | 表示由Native接口OH_ArkUI_AccessibilityProvider_Create创建的[ArkUI_AccessibilityProvider](capi-arkui-accessibility-arkui-accessibilityprovider.md)实例。 |

### OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent()

```c
void OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceShow)(OH_ArkUI_SurfaceHolder* surfaceHolder))
```

**描述：**

为此[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例设置Surface显示回调，该回调在应用窗口已经从后台回到前台时触发。

<!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceShow)(OH_ArkUI_SurfaceHolder* surfaceHolder))--><!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceShowEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceShow)(OH_ArkUI_SurfaceHolder* surfaceHolder))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例的指针。 |
| void (\*onSurfaceShow)(OH_ArkUI_SurfaceHolder\* surfaceHolder) | 表示Surface显示回调函数指针。- surfaceHolder: 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

### OH_ArkUI_SurfaceCallback_SetSurfaceHideEvent()

```c
void OH_ArkUI_SurfaceCallback_SetSurfaceHideEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceHide)(OH_ArkUI_SurfaceHolder* surfaceHolder))
```

**描述：**

为此[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例设置Surface隐藏回调，该回调在应用窗口已经从前台进入后台时触发。

<!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceHideEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceHide)(OH_ArkUI_SurfaceHolder* surfaceHolder))--><!--Device-void OH_ArkUI_SurfaceCallback_SetSurfaceHideEvent(OH_ArkUI_SurfaceCallback* callback, void (*onSurfaceHide)(OH_ArkUI_SurfaceHolder* surfaceHolder))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)\* callback | 表示指向[OH_ArkUI_SurfaceCallback](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfacecallback.md)实例的指针。 |
| void (\*onSurfaceHide)(OH_ArkUI_SurfaceHolder\* surfaceHolder) | 表示Surface隐藏回调函数指针。- surfaceHolder: 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |

### OH_ArkUI_XComponentSurfaceConfig_Create()

```c
ArkUI_XComponentSurfaceConfig* OH_ArkUI_XComponentSurfaceConfig_Create()
```

**描述：**

创建XComponent组件的[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象。

<!--Device-ArkUI_XComponentSurfaceConfig* OH_ArkUI_XComponentSurfaceConfig_Create()--><!--Device-ArkUI_XComponentSurfaceConfig* OH_ArkUI_XComponentSurfaceConfig_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_XComponentSurfaceConfig\*](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md) | 返回创建的[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象的指针。 |

### OH_ArkUI_XComponentSurfaceConfig_Dispose()

```c
void OH_ArkUI_XComponentSurfaceConfig_Dispose(ArkUI_XComponentSurfaceConfig* config)
```

**描述：**

销毁[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象。

<!--Device-void OH_ArkUI_XComponentSurfaceConfig_Dispose(ArkUI_XComponentSurfaceConfig* config)--><!--Device-void OH_ArkUI_XComponentSurfaceConfig_Dispose(ArkUI_XComponentSurfaceConfig* config)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)\* config | 表示指向需要销毁的[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)对象的指针。 |

### OH_ArkUI_XComponentSurfaceConfig_SetIsOpaque()

```c
void OH_ArkUI_XComponentSurfaceConfig_SetIsOpaque(ArkUI_XComponentSurfaceConfig* config, bool isOpaque)
```

**描述：**

设置XComponent组件持有的Surface在渲染时是否被视为不透明，无论该Surface是否存在半透明像素。

<!--Device-void OH_ArkUI_XComponentSurfaceConfig_SetIsOpaque(ArkUI_XComponentSurfaceConfig* config, bool isOpaque)--><!--Device-void OH_ArkUI_XComponentSurfaceConfig_SetIsOpaque(ArkUI_XComponentSurfaceConfig* config, bool isOpaque)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)\* config | 表示指向[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)实例的指针。 |
| bool isOpaque | 表示设置XComponent组件持有的Surface在渲染时是否需要被视为不透明。true表示需要被视为不透明，false表示不需要被视为不透明，默认值为false， 即在渲染时会应用Surface中绘制内容像素的透明度。 |

### OH_ArkUI_SurfaceHolder_SetSurfaceConfig()

```c
int32_t OH_ArkUI_SurfaceHolder_SetSurfaceConfig(OH_ArkUI_SurfaceHolder *surfaceHolder, ArkUI_XComponentSurfaceConfig *config)
```

**描述：**

为[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例设置Surface选项。

<!--Device-int32_t OH_ArkUI_SurfaceHolder_SetSurfaceConfig(OH_ArkUI_SurfaceHolder *surfaceHolder, ArkUI_XComponentSurfaceConfig *config)--><!--Device-int32_t OH_ArkUI_SurfaceHolder_SetSurfaceConfig(OH_ArkUI_SurfaceHolder *surfaceHolder, ArkUI_XComponentSurfaceConfig *config)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md) \*surfaceHolder | 表示指向[OH_ArkUI_SurfaceHolder](capi-oh-nativexcomponent-native-xcomponent-oh-arkui-surfaceholder.md)实例的指针。 |
| [ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md) \*config | 表示指向[ArkUI_XComponentSurfaceConfig](capi-oh-nativexcomponent-native-xcomponent-arkui-xcomponentsurfaceconfig.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行结果。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_EnableSurfaceVisibilityLifecycle()

```c
int32_t OH_ArkUI_XComponent_EnableSurfaceVisibilityLifecycle(OH_NativeXComponent *component, bool isVisibilityLifecycle)
```

**描述：**

为XComponent启用表面可见性生命周期。 仅支持UI线程调用。

<!--Device-int32_t OH_ArkUI_XComponent_EnableSurfaceVisibilityLifecycle(OH_NativeXComponent *component, bool isVisibilityLifecycle)--><!--Device-int32_t OH_ArkUI_XComponent_EnableSurfaceVisibilityLifecycle(OH_NativeXComponent *component, bool isVisibilityLifecycle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md) \*component | 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| bool isVisibilityLifecycle | 表示是否启用surface可见性生命周期。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行结果。返回 ARKUI_ERROR_CODE_NO_ERROR - 执行成功。返回 ARKUI_ERROR_CODE_PARAM_INVALID - 传入参数异常。 |

### OH_ArkUI_XComponent_ReportNodePath()

```c
int32_t OH_ArkUI_XComponent_ReportNodePath(OH_NativeXComponent *component, const char *path)
```

**描述：**

上报XComponent组件的组件节点路径信息。

<!--Device-int32_t OH_ArkUI_XComponent_ReportNodePath(OH_NativeXComponent *component, const char *path)--><!--Device-int32_t OH_ArkUI_XComponent_ReportNodePath(OH_NativeXComponent *component, const char *path)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md) \*component | [in] 表示指向[OH_NativeXComponent](capi-oh-nativexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针，不能为NULL。 |
| const char \*path | [in] 表示组件节点路径字符串，不能为NULL或空字符串。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回执行结果。<ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) - 执行成功。</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) - 传入参数异常，component为空指针，或path为空指针或空字符串。</li> <li>[ARKUI_ERROR_CODE_XCOMPONENT_NOT_SUPPORTED](capi-error-code-h.md#arkui_errorcode) - 当前XComponent不支持节点路径上报。</li> </ul> |


