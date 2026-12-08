# oh_input_manager.h

## 概述

提供输入事件注入、按键状态查询、设备热插拔监听、事件拦截、快捷键管理、鼠标光标管理、输入设备信息查询、注入权限管理等功能。

**引用文件：** <multimodalinput/oh_input_manager.h>

**库：** libohinput.so

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**相关模块：** [input](capi-input-kit-input.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Input_InterceptorEventCallback](capi-input-input-interceptoreventcallback.md) | Input_InterceptorEventCallback | 拦截回调事件结构体，用于定义输入事件拦截所需的回调函数类型，支持拦截鼠标事件、触屏输入事件和轴事件。 |
| [Input_DeviceListener](capi-input-input-devicelistener.md) | Input_DeviceListener | 定义一个结构体用于监听设备热插拔，该功能适用于需要实时响应输入设备连接和断开场景的应用程序，如游戏、音乐播放器等。 通过监听设备热插拔事件，应用程序可以及时更新输入状态，提升用户体验，避免因设备断开导致的异常情况。 |
| [Input_KeyState](capi-input-input-keystate.md) | Input_KeyState | 定义按键信息，用于标识按键行为。例如，“Ctrl”按键信息包含键值和键状态。适用于快捷键处理、输入事件状态管理、按键状态检测等场景。 |
| [Input_KeyEvent](capi-input-input-keyevent.md) | Input_KeyEvent | 按键事件对象，用于表示用户按键操作产生的输入事件，包含按键码、按键状态等信息，可用于处理键盘输入和实现按键响应功能。 |
| [Input_MouseEvent](capi-input-input-mouseevent.md) | Input_MouseEvent | 鼠标事件对象，用于表示用户鼠标操作产生的输入事件，包含点击信息、坐标、点击动作事件等信息，可用于处理鼠标事件输入和实现鼠标事件响应的功能。 |
| [Input_TouchEvent](capi-input-input-touchevent.md) | Input_TouchEvent | 触屏输入事件对象，用于表示触屏输入的详细信息，包括触摸点位置、触摸状态、时间戳等。 |
| [Input_AxisEvent](capi-input-input-axisevent.md) | Input_AxisEvent | 轴事件对象。用于表示输入设备的轴事件数据，如游戏手柄的摇杆移动、鼠标滚轮滚动等场景。开发者可以通过轴事件获取输入设备的轴值变化，实现精细的输入控制，提升用户交互体验。 |
| [Input_Hotkey](capi-input-input-hotkey.md) | Input_Hotkey | 定义快捷键结构体，用于描述快捷键的按键组合、触发条件和回调处理等设计逻辑，支持应用注册和管理自定义快捷键。 |
| [Input_CursorInfo](capi-input-input-cursorinfo.md) | Input_CursorInfo | 定义鼠标光标信息，用于在输入系统中描述鼠标光标的显示行为和外观属性。包括光标显示状态、光标样式、光标大小档位、光标颜色。 |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) | Input_DeviceInfo | 输入设备信息，用于描述输入设备的基本信息和能力特征，包括设备类型、设备ID等属性。开发者可以通过此结构体获取和管理输入设备的详细信息，便于设备识别和配置管理。 |
| [Input_CustomCursor](capi-input-input-customcursor.md) | Input_CustomCursor | 自定义鼠标光标像素图资源。 |
| [Input_CursorConfig](capi-input-input-cursorconfig.md) | Input_CursorConfig | 自定义鼠标光标配置，用于定义和管理应用程序中鼠标光标的显示样式和交互行为。支持设置不同类型的光标样式（如默认、手形、文本输入等），为用户提供更直观的操作反馈，提升用户体验。 |
| [Input_InterceptorOptions](capi-input-input-interceptoroptions.md) | Input_InterceptorOptions | 事件拦截选项，用于配置输入事件拦截的参数和规则，支持按键事件、鼠标事件、触屏事件和轴事件的拦截控制。 |
| [OH_PixelmapNative](capi-input-oh-pixelmapnative.md) | OH_PixelmapNative | 像素图，用于表示和操作像素图像数据，支持图像的创建、读取、修改和渲染等操作。 |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md) | OH_Input_EventHandler | 定义输入事件处理的handler。 |
| [OH_Input_Event](capi-input-oh-input-event.md) | OH_Input_Event | 定义handler接收的统一输入事件对象。 该对象在当前版本为只读。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Input_KeyStateAction](#input_keystateaction) | Input_KeyStateAction | 按键状态的枚举值。 |
| [Input_KeyEventAction](#input_keyeventaction) | Input_KeyEventAction | 按键事件类型的枚举值。 |
| [Input_MouseEventAction](#input_mouseeventaction) | Input_MouseEventAction | 鼠标动作的枚举值。 |
| [InputEvent_MouseAxis](#inputevent_mouseaxis) | InputEvent_MouseAxis | 鼠标轴事件类型。 |
| [Input_MouseEventButton](#input_mouseeventbutton) | Input_MouseEventButton | 鼠标按键的枚举值。 |
| [Input_TouchEventAction](#input_toucheventaction) | Input_TouchEventAction | 触屏动作的枚举值。 |
| [Input_KeyboardType](#input_keyboardtype) | Input_KeyboardType | 输入设备的键盘类型。 |
| [Input_InjectionStatus](#input_injectionstatus) | Input_InjectionStatus | 注入权限状态枚举值。 |
| [InputEvent_SourceType](#inputevent_sourcetype) | InputEvent_SourceType | 输入事件源类型。 |
| [Input_Result](#input_result) | Input_Result | 返回值枚举值。 |
| [Input_TouchEventToolType](#input_toucheventtooltype) | Input_TouchEventToolType | 输入设备的触屏事件工具类型。 |
| [OH_Input_EventType](#oh_input_eventtype) | OH_Input_EventType | 处理handler接收的输入事件类型。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| OH_INPUT_EVENT_TYPE_MASK_KEY   (1ULL << OH_INPUT_EVENT_KEY) | 按键事件的位掩码。<br>**起始版本：** 26.1.0 |
| OH_INPUT_EVENT_TYPE_MASK_MOUSE (1ULL << OH_INPUT_EVENT_MOUSE) | 鼠标事件的位掩码。<br>**起始版本：** 26.1.0 |
| OH_INPUT_EVENT_TYPE_MASK_TOUCH (1ULL << OH_INPUT_EVENT_TOUCH) | 触摸事件的位掩码。<br>**起始版本：** 26.1.0 |
| OH_INPUT_EVENT_TYPE_MASK_AXIS  (1ULL << OH_INPUT_EVENT_AXIS) | 轴事件的位掩码。<br>**起始版本：** 26.1.0 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*Input_HotkeyCallback)(Input_Hotkey\* hotkey)](#input_hotkeycallback) | Input_HotkeyCallback | 回调函数，用于回调快捷键事件。 |
| [typedef void (\*Input_KeyEventCallback)(const Input_KeyEvent\* keyEvent)](#input_keyeventcallback) | Input_KeyEventCallback | 按键事件的回调函数，keyEvent的生命周期为回调函数内。 |
| [typedef void (\*Input_MouseEventCallback)(const Input_MouseEvent\* mouseEvent)](#input_mouseeventcallback) | Input_MouseEventCallback | 鼠标事件的回调函数，mouseEvent的生命周期为回调函数内。 |
| [typedef void (\*Input_TouchEventCallback)(const Input_TouchEvent\* touchEvent)](#input_toucheventcallback) | Input_TouchEventCallback | 触屏输入事件的回调函数，touchEvent的生命周期为回调函数内。 |
| [typedef void (\*Input_AxisEventCallback)(const Input_AxisEvent\* axisEvent)](#input_axiseventcallback) | Input_AxisEventCallback | 轴事件的回调函数，axisEvent的生命周期为回调函数内。 |
| [typedef void (\*Input_DeviceAddedCallback)(int32_t deviceId)](#input_deviceaddedcallback) | Input_DeviceAddedCallback | 回调函数，用于接收输入设备的热插事件。 |
| [typedef void (\*Input_DeviceRemovedCallback)(int32_t deviceId)](#input_deviceremovedcallback) | Input_DeviceRemovedCallback | 回调函数，用于接收输入设备的热拔事件。 |
| [typedef void (\*Input_InjectAuthorizeCallback)(Input_InjectionStatus authorizedStatus)](#input_injectauthorizecallback) | Input_InjectAuthorizeCallback | 回调函数，用于获取注入权限状态。 |
| [Input_Result OH_Input_GetKeyState(struct Input_KeyState\* keyState)](#oh_input_getkeystate) | - | 查询按键状态的结构体对象。 |
| [struct Input_KeyState\* OH_Input_CreateKeyState()](#oh_input_createkeystate) | - | 创建按键状态的结构体对象。通过调用[OH_Input_DestroyKeyState](capi-oh-input-manager-h.md#oh_input_destroykeystate)销毁按键状态的结构体对象。 |
| [void OH_Input_DestroyKeyState(struct Input_KeyState\*\* keyState)](#oh_input_destroykeystate) | - | 销毁按键状态的结构体对象。 |
| [void OH_Input_SetKeyCode(struct Input_KeyState\* keyState, int32_t keyCode)](#oh_input_setkeycode) | - | 设置按键状态对象的键值。 |
| [int32_t OH_Input_GetKeyCode(const struct Input_KeyState\* keyState)](#oh_input_getkeycode) | - | 获取按键状态对象的键值。 |
| [void OH_Input_SetKeyPressed(struct Input_KeyState\* keyState, int32_t keyAction)](#oh_input_setkeypressed) | - | 设置按键状态对象的按键是否按下。 |
| [int32_t OH_Input_GetKeyPressed(const struct Input_KeyState\* keyState)](#oh_input_getkeypressed) | - | 获取按键状态对象的按键是否按下。 |
| [void OH_Input_SetKeySwitch(struct Input_KeyState\* keyState, int32_t keySwitch)](#oh_input_setkeyswitch) | - | 设置按键状态对象的按键开关。 |
| [int32_t OH_Input_InjectKeyEvent(const struct Input_KeyEvent\* keyEvent)](#oh_input_injectkeyevent) | - | 注入按键事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API version 22开始，如果注入了修饰键（KEYCODE_META_LEFT、KEYCODE_META_RIGHT、KEYCODE_CTRL_LEFT、 KEYCODE_CTRL_RIGHT、KEYCODE_ALT_LEFT、KEYCODE_ALT_RIGHT、KEYCODE_SHIFT_LEFT、KEYCODE_SHIFT_RIGHT、 KEYCODE_CAPS_LOCK、KEYCODE_SCROLL_LOCK、KEYCODE_NUM_LOCK）的按压事件（KEY_ACTION_DOWN）时，请及时注入该按键的抬起事件 （KEY_ACTION_UP），以避免该按键长时间处于按压状态。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。 |
| [int32_t OH_Input_GetKeySwitch(const struct Input_KeyState\* keyState)](#oh_input_getkeyswitch) | - | 获取按键状态对象的按键开关。 |
| [struct Input_KeyEvent\* OH_Input_CreateKeyEvent()](#oh_input_createkeyevent) | - | 创建按键事件对象。通过调用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)销毁按键事件对象。 |
| [void OH_Input_DestroyKeyEvent(struct Input_KeyEvent\*\* keyEvent)](#oh_input_destroykeyevent) | - | 销毁按键事件对象。 |
| [void OH_Input_SetKeyEventAction(struct Input_KeyEvent\* keyEvent, int32_t action)](#oh_input_setkeyeventaction) | - | 设置按键事件类型。 |
| [int32_t OH_Input_GetKeyEventAction(const struct Input_KeyEvent\* keyEvent)](#oh_input_getkeyeventaction) | - | 获取按键事件类型。 |
| [void OH_Input_SetKeyEventKeyCode(struct Input_KeyEvent\* keyEvent, int32_t keyCode)](#oh_input_setkeyeventkeycode) | - | 设置按键事件的键值。 |
| [int32_t OH_Input_GetKeyEventKeyCode(const struct Input_KeyEvent\* keyEvent)](#oh_input_getkeyeventkeycode) | - | 获取按键事件的键值。 |
| [void OH_Input_SetKeyEventActionTime(struct Input_KeyEvent\* keyEvent, int64_t actionTime)](#oh_input_setkeyeventactiontime) | - | 设置按键事件发生的时间。 |
| [int64_t OH_Input_GetKeyEventActionTime(const struct Input_KeyEvent\* keyEvent)](#oh_input_getkeyeventactiontime) | - | 获取按键事件发生的时间。 |
| [void OH_Input_SetKeyEventWindowId(struct Input_KeyEvent\* keyEvent, int32_t windowId)](#oh_input_setkeyeventwindowid) | - | 设置按键事件的窗口ID。 |
| [int32_t OH_Input_GetKeyEventWindowId(const struct Input_KeyEvent\* keyEvent)](#oh_input_getkeyeventwindowid) | - | 获取按键事件的窗口ID。 |
| [void OH_Input_SetKeyEventDisplayId(struct Input_KeyEvent\* keyEvent, int32_t displayId)](#oh_input_setkeyeventdisplayid) | - | 设置按键事件的屏幕ID。 |
| [int32_t OH_Input_GetKeyEventDisplayId(const struct Input_KeyEvent\* keyEvent)](#oh_input_getkeyeventdisplayid) | - | 获取按键事件的屏幕ID。 |
| [Input_Result OH_Input_GetKeyEventId(const struct Input_KeyEvent\* keyEvent, int32_t\* eventId)](#oh_input_getkeyeventid) | - | 获取按键事件的ID。 |
| [Input_Result OH_Input_AddKeyEventHook(Input_KeyEventCallback callback)](#oh_input_addkeyeventhook) | - | 添加一个按键事件拦截钩子函数。 <br>添加后可以通过[OH_Input_RemoveKeyEventHook](capi-oh-input-manager-h.md#oh_input_removekeyeventhook)接口移除。一个进程仅支持设置一个钩子，一个应用支持多个钩子函数，后添加的生效优先级更高。 |
| [Input_Result OH_Input_RemoveKeyEventHook(Input_KeyEventCallback callback)](#oh_input_removekeyeventhook) | - | 移除按键事件拦截钩子函数。 <br>通常与[OH_Input_AddKeyEventHook](capi-oh-input-manager-h.md#oh_input_addkeyeventhook)接口配合使用。 |
| [Input_Result OH_Input_DispatchToNextHandler(int32_t eventId)](#oh_input_dispatchtonexthandler) | - | 重新分发按键事件。 <br>只有被钩子拦截的按键事件才能被重新分发，重新分发的事件必须保持原有优先级顺序。 <br>调用该接口后，按键事件可在3秒内重新分发。如果超过3秒，将返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 <br>重新分发的事件需要保证配对关系。如果重新分发了一个或多个按键按下事件[KEY_ACTION_DOWN](capi-oh-input-manager-h.md#input_keyeventaction)，再重新分发按键抬起事件[KEY_ACTION_UP](capi-oh-input-manager-h.md#input_keyeventaction)或按键动作取消事件 [KEY_ACTION_CANCEL](capi-oh-input-manager-h.md#input_keyeventaction)可以成功。 <br>如果仅分发[KEY_ACTION_UP](capi-oh-input-manager-h.md#input_keyeventaction)或[KEY_ACTION_CANCEL](capi-oh-input-manager-h.md#input_keyeventaction)按键事件，接口可以调用成功，但不会执行实际的分发动作。 <br>如果分发的事件未被钩子拦截，函数调用会成功，但不会执行实际的分发动作。 |
| [int32_t OH_Input_InjectMouseEvent(const struct Input_MouseEvent\* mouseEvent)](#oh_input_injectmouseevent) | - | 使用以指定屏幕左上角为原点的相对坐标系的坐标注入鼠标事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。 |
| [int32_t OH_Input_InjectMouseEventGlobal(const struct Input_MouseEvent\* mouseEvent)](#oh_input_injectmouseeventglobal) | - | 使用以主屏左上角为原点的全局坐标系的坐标注入鼠标事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。 |
| [struct Input_MouseEvent\* OH_Input_CreateMouseEvent()](#oh_input_createmouseevent) | - | 创建鼠标事件对象。通过调用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)销毁鼠标事件对象。 |
| [void OH_Input_DestroyMouseEvent(struct Input_MouseEvent\*\* mouseEvent)](#oh_input_destroymouseevent) | - | 销毁鼠标事件对象。 |
| [void OH_Input_SetMouseEventAction(struct Input_MouseEvent\* mouseEvent, int32_t action)](#oh_input_setmouseeventaction) | - | 设置鼠标事件的动作。 |
| [int32_t OH_Input_GetMouseEventAction(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventaction) | - | 获取鼠标事件的动作。 |
| [void OH_Input_SetMouseEventDisplayX(struct Input_MouseEvent\* mouseEvent, int32_t displayX)](#oh_input_setmouseeventdisplayx) | - | 设置鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [int32_t OH_Input_GetMouseEventDisplayX(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventdisplayx) | - | 获取鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [void OH_Input_SetMouseEventDisplayY(struct Input_MouseEvent\* mouseEvent, int32_t displayY)](#oh_input_setmouseeventdisplayy) | - | 设置鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [int32_t OH_Input_GetMouseEventDisplayY(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventdisplayy) | - | 获取鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [void OH_Input_SetMouseEventButton(struct Input_MouseEvent\* mouseEvent, int32_t button)](#oh_input_setmouseeventbutton) | - | 设置鼠标事件的按键。 |
| [int32_t OH_Input_GetMouseEventButton(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventbutton) | - | 获取鼠标事件的按键。 |
| [void OH_Input_SetMouseEventAxisType(struct Input_MouseEvent\* mouseEvent, int32_t axisType)](#oh_input_setmouseeventaxistype) | - | 设置鼠标轴事件的类型。 |
| [int32_t OH_Input_GetMouseEventAxisType(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventaxistype) | - | 获取鼠标轴事件的类型。 |
| [void OH_Input_SetMouseEventAxisValue(struct Input_MouseEvent\* mouseEvent, float axisValue)](#oh_input_setmouseeventaxisvalue) | - | 设置鼠标轴事件的值。 |
| [float OH_Input_GetMouseEventAxisValue(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventaxisvalue) | - | 获取鼠标轴事件的值。 |
| [void OH_Input_SetMouseEventActionTime(struct Input_MouseEvent\* mouseEvent, int64_t actionTime)](#oh_input_setmouseeventactiontime) | - | 设置鼠标事件发生的时间。 |
| [int64_t OH_Input_GetMouseEventActionTime(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventactiontime) | - | 获取鼠标事件发生的时间。 |
| [void OH_Input_SetMouseEventWindowId(struct Input_MouseEvent\* mouseEvent, int32_t windowId)](#oh_input_setmouseeventwindowid) | - | 设置鼠标事件的窗口ID。 |
| [int32_t OH_Input_GetMouseEventWindowId(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventwindowid) | - | 获取鼠标事件的窗口ID。 |
| [void OH_Input_SetMouseEventDisplayId(struct Input_MouseEvent\* mouseEvent, int32_t displayId)](#oh_input_setmouseeventdisplayid) | - | 设置鼠标事件的屏幕ID。 |
| [int32_t OH_Input_GetMouseEventDisplayId(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventdisplayid) | - | 获取鼠标事件的屏幕ID。 |
| [void OH_Input_SetMouseEventGlobalX(struct Input_MouseEvent\* mouseEvent, int32_t globalX)](#oh_input_setmouseeventglobalx) | - | 设置鼠标事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [int32_t OH_Input_GetMouseEventGlobalX(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventglobalx) | - | 获取鼠标事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [void OH_Input_SetMouseEventGlobalY(struct Input_MouseEvent\* mouseEvent, int32_t globalY)](#oh_input_setmouseeventglobaly) | - | 设置鼠标事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [int32_t OH_Input_GetMouseEventGlobalY(const struct Input_MouseEvent\* mouseEvent)](#oh_input_getmouseeventglobaly) | - | 获取鼠标事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [int32_t OH_Input_InjectTouchEvent(const struct Input_TouchEvent\* touchEvent)](#oh_input_injecttouchevent) | - | 使用以指定屏幕左上角为原点的相对坐标系的坐标注入触屏输入事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。 |
| [int32_t OH_Input_InjectTouchEventGlobal(const struct Input_TouchEvent\* touchEvent)](#oh_input_injecttoucheventglobal) | - | 使用以主屏左上角为原点的全局坐标系的坐标注入触屏输入事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。 |
| [struct Input_TouchEvent\* OH_Input_CreateTouchEvent()](#oh_input_createtouchevent) | - | 创建触屏输入事件对象。通过调用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)销毁触屏输入事件对象。 |
| [void OH_Input_DestroyTouchEvent(struct Input_TouchEvent\*\* touchEvent)](#oh_input_destroytouchevent) | - | 销毁触屏输入事件对象。 |
| [void OH_Input_SetTouchEventAction(struct Input_TouchEvent\* touchEvent, int32_t action)](#oh_input_settoucheventaction) | - | 设置触屏输入事件的动作。 |
| [int32_t OH_Input_GetTouchEventAction(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventaction) | - | 获取触屏输入事件的动作。 |
| [void OH_Input_SetTouchEventFingerId(struct Input_TouchEvent\* touchEvent, int32_t id)](#oh_input_settoucheventfingerid) | - | 设置触屏输入事件的手指ID。 |
| [int32_t OH_Input_GetTouchEventFingerId(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventfingerid) | - | 获取触屏输入事件的手指ID。 |
| [void OH_Input_SetTouchEventDisplayX(struct Input_TouchEvent\* touchEvent, int32_t displayX)](#oh_input_settoucheventdisplayx) | - | 设置触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [int32_t OH_Input_GetTouchEventDisplayX(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventdisplayx) | - | 获取触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [void OH_Input_SetTouchEventDisplayY(struct Input_TouchEvent\* touchEvent, int32_t displayY)](#oh_input_settoucheventdisplayy) | - | 设置触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [int32_t OH_Input_GetTouchEventDisplayY(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventdisplayy) | - | 获取触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [void OH_Input_SetTouchEventActionTime(struct Input_TouchEvent\* touchEvent, int64_t actionTime)](#oh_input_settoucheventactiontime) | - | 设置触屏输入事件发生的时间。 |
| [int64_t OH_Input_GetTouchEventActionTime(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventactiontime) | - | 获取触屏输入事件发生的时间。 |
| [void OH_Input_SetTouchEventWindowId(struct Input_TouchEvent\* touchEvent, int32_t windowId)](#oh_input_settoucheventwindowid) | - | 设置触屏输入事件的窗口ID。 |
| [int32_t OH_Input_GetTouchEventWindowId(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventwindowid) | - | 获取触屏输入事件的窗口ID。 |
| [void OH_Input_SetTouchEventDisplayId(struct Input_TouchEvent\* touchEvent, int32_t displayId)](#oh_input_settoucheventdisplayid) | - | 设置触屏输入事件的屏幕ID。 |
| [int32_t OH_Input_GetTouchEventDisplayId(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventdisplayid) | - | 获取触屏输入事件的屏幕ID。 |
| [void OH_Input_SetTouchEventGlobalX(struct Input_TouchEvent\* touchEvent, int32_t globalX)](#oh_input_settoucheventglobalx) | - | 设置触屏输入事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [int32_t OH_Input_GetTouchEventGlobalX(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventglobalx) | - | 获取触屏输入事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [void OH_Input_SetTouchEventGlobalY(struct Input_TouchEvent\* touchEvent, int32_t globalY)](#oh_input_settoucheventglobaly) | - | 设置触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [int32_t OH_Input_GetTouchEventGlobalY(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventglobaly) | - | 获取触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [Input_Result OH_Input_SetTouchEventPressure(struct Input_TouchEvent\* touchEvent, double pressure)](#oh_input_settoucheventpressure) | - | 设置触屏输入事件的压力。如果未设置压力值，或设置的值不在[0.0, 1.0]范围内，默认值是0.0。 |
| [double OH_Input_GetTouchEventPressure(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventpressure) | - | 获取触屏输入事件的压力。 |
| [void OH_Input_SetTouchEventWindowX(struct Input_TouchEvent\* touchEvent, int32_t windowX)](#oh_input_settoucheventwindowx) | - | 设置触屏输入事件以指定窗口左上角为原点的相对坐标系的X坐标。如果未设置，默认值是0。 |
| [int32_t OH_Input_GetTouchEventWindowX(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventwindowx) | - | 获取触屏输入事件以指定窗口左上角为原点的相对坐标系的X坐标。 |
| [void OH_Input_SetTouchEventWindowY(struct Input_TouchEvent\* touchEvent, int32_t windowY)](#oh_input_settoucheventwindowy) | - | 设置触屏输入事件以指定窗口左上角为原点的相对坐标系的Y坐标。如果未设置，默认值是0。 |
| [int32_t OH_Input_GetTouchEventWindowY(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventwindowy) | - | 获取触屏输入事件以指定窗口左上角为原点的相对坐标系的Y坐标。 |
| [void OH_Input_SetTouchEventDownTime(struct Input_TouchEvent\* touchEvent, int64_t downTime)](#oh_input_settoucheventdowntime) | - | 设置当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间。如果未设置，默认值是0。 |
| [int64_t OH_Input_GetTouchEventDownTime(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventdowntime) | - | 获取当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间。 |
| [Input_Result OH_Input_SetTouchEventToolType(struct Input_TouchEvent\* touchEvent, Input_TouchEventToolType toolType)](#oh_input_settoucheventtooltype) | - | 设置触屏输入事件的工具类型。如果未设置toolType，默认值是Input_TouchEventToolType.TOOL_TYPE_FINGER。 |
| [Input_TouchEventToolType OH_Input_GetTouchEventToolType(const struct Input_TouchEvent\* touchEvent)](#oh_input_gettoucheventtooltype) | - | 获取触屏输入事件的工具类型。 |
| [Input_Result OH_Input_RequestInjection(Input_InjectAuthorizeCallback callback)](#oh_input_requestinjection) | - | 当前应用申请注入权限，包括申请注入按键事件[OH_Input_InjectKeyEvent](capi-oh-input-manager-h.md#oh_input_injectkeyevent)、注入触屏输入事件[OH_Input_InjectTouchEvent](capi-oh-input-manager-h.md#oh_input_injecttouchevent)、注入鼠标事件 [OH_Input_InjectMouseEvent](capi-oh-input-manager-h.md#oh_input_injectmouseevent)等注入操作的权限。 <br>从API版本26.0.0开始，在已授予ohos.permission.CONTROL_DEVICE权限的情况下，无需再申请注入授权。本接口的行为与ohos.permission.CONTROL_DEVICE权限无关。 <br>从API版本26.1.0开始，在已授予ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的情况下，无需再申请注入授权。本接口的行为与上述权限无关。 |
| [void OH_Input_CancelInjection()](#oh_input_cancelinjection) | - | 取消事件注入并撤销授权。 |
| [Input_Result OH_Input_QueryAuthorizedStatus(Input_InjectionStatus\* status)](#oh_input_queryauthorizedstatus) | - | 查询当前应用注入的权限状态。 <br>从API版本26.0.0开始，本接口仅返回弹窗授权状态，不表示调用方是否因持有ohos.permission.CONTROL_DEVICE权限而具备注入能力。 <br>从API版本26.1.0开始，本接口仅返回弹窗授权状态，不表示调用方是否因持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限而具备注入能力。 |
| [Input_AxisEvent\* OH_Input_CreateAxisEvent(void)](#oh_input_createaxisevent) | - | 创建轴事件对象。通过调用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)销毁轴事件对象。 |
| [Input_Result OH_Input_DestroyAxisEvent(Input_AxisEvent\*\* axisEvent)](#oh_input_destroyaxisevent) | - | 销毁轴事件对象。 |
| [Input_Result OH_Input_SetAxisEventAction(Input_AxisEvent\* axisEvent, InputEvent_AxisAction action)](#oh_input_setaxiseventaction) | - | 设置轴事件的动作。 |
| [Input_Result OH_Input_GetAxisEventAction(const Input_AxisEvent\* axisEvent, InputEvent_AxisAction \*action)](#oh_input_getaxiseventaction) | - | 获取轴事件的动作。 |
| [Input_Result OH_Input_SetAxisEventDisplayX(Input_AxisEvent\* axisEvent, float displayX)](#oh_input_setaxiseventdisplayx) | - | 设置轴事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [Input_Result OH_Input_GetAxisEventDisplayX(const Input_AxisEvent\* axisEvent, float\* displayX)](#oh_input_getaxiseventdisplayx) | - | 获取轴事件以指定屏幕左上角为原点的相对坐标系的X坐标。 |
| [Input_Result OH_Input_SetAxisEventDisplayY(Input_AxisEvent\* axisEvent, float displayY)](#oh_input_setaxiseventdisplayy) | - | 设置轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [Input_Result OH_Input_GetAxisEventDisplayY(const Input_AxisEvent\* axisEvent, float\* displayY)](#oh_input_getaxiseventdisplayy) | - | 获取轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标。 |
| [Input_Result OH_Input_SetAxisEventAxisValue(Input_AxisEvent\* axisEvent, InputEvent_AxisType axisType, double axisValue)](#oh_input_setaxiseventaxisvalue) | - | 设置轴事件指定轴类型的轴值。 |
| [Input_Result OH_Input_GetAxisEventAxisValue(const Input_AxisEvent\* axisEvent, InputEvent_AxisType axisType, double\* axisValue)](#oh_input_getaxiseventaxisvalue) | - | 获取轴事件指定轴类型的轴值。 |
| [Input_Result OH_Input_SetAxisEventActionTime(Input_AxisEvent\* axisEvent, int64_t actionTime)](#oh_input_setaxiseventactiontime) | - | 设置轴事件发生的时间。 |
| [Input_Result OH_Input_GetAxisEventActionTime(const Input_AxisEvent\* axisEvent, int64_t\* actionTime)](#oh_input_getaxiseventactiontime) | - | 获取轴事件发生的时间。 |
| [Input_Result OH_Input_SetAxisEventType(Input_AxisEvent\* axisEvent, InputEvent_AxisEventType axisEventType)](#oh_input_setaxiseventtype) | - | 设置轴事件类型。 |
| [Input_Result OH_Input_GetAxisEventType(const Input_AxisEvent\* axisEvent, InputEvent_AxisEventType\* axisEventType)](#oh_input_getaxiseventtype) | - | 获取轴事件类型。 |
| [Input_Result OH_Input_SetAxisEventSourceType(Input_AxisEvent\* axisEvent, InputEvent_SourceType sourceType)](#oh_input_setaxiseventsourcetype) | - | 设置轴事件源类型。 |
| [Input_Result OH_Input_GetAxisEventSourceType(const Input_AxisEvent\* axisEvent, InputEvent_SourceType\* sourceType)](#oh_input_getaxiseventsourcetype) | - | 获取轴事件源类型。 |
| [Input_Result OH_Input_SetAxisEventWindowId(Input_AxisEvent\* axisEvent, int32_t windowId)](#oh_input_setaxiseventwindowid) | - | 设置轴事件的窗口ID。 |
| [Input_Result OH_Input_GetAxisEventWindowId(const Input_AxisEvent\* axisEvent, int32_t\* windowId)](#oh_input_getaxiseventwindowid) | - | 获取轴事件的窗口ID。 |
| [Input_Result OH_Input_SetAxisEventDisplayId(Input_AxisEvent\* axisEvent, int32_t displayId)](#oh_input_setaxiseventdisplayid) | - | 设置轴事件的屏幕ID。 |
| [Input_Result OH_Input_GetAxisEventDisplayId(const Input_AxisEvent\* axisEvent, int32_t\* displayId)](#oh_input_getaxiseventdisplayid) | - | 获取轴事件的屏幕ID。 |
| [Input_Result OH_Input_SetAxisEventGlobalX(struct Input_AxisEvent\* axisEvent, int32_t globalX)](#oh_input_setaxiseventglobalx) | - | 设置轴事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [Input_Result OH_Input_GetAxisEventGlobalX(const Input_AxisEvent\* axisEvent, int32_t\* globalX)](#oh_input_getaxiseventglobalx) | - | 获取轴事件以主屏左上角为原点的全局坐标系的X坐标。 |
| [Input_Result OH_Input_SetAxisEventGlobalY(struct Input_AxisEvent\* axisEvent, int32_t globalY)](#oh_input_setaxiseventglobaly) | - | 设置轴事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [Input_Result OH_Input_GetAxisEventGlobalY(const Input_AxisEvent\* axisEvent, int32_t\* globalY)](#oh_input_getaxiseventglobaly) | - | 获取轴事件以主屏左上角为原点的全局坐标系的Y坐标。 |
| [Input_Result OH_Input_AddKeyEventMonitor(Input_KeyEventCallback callback)](#oh_input_addkeyeventmonitor) | - | 添加按键事件监听。重复添加只有第一次生效，后续添加请求将被忽略。 |
| [Input_Result OH_Input_AddMouseEventMonitor(Input_MouseEventCallback callback)](#oh_input_addmouseeventmonitor) | - | 添加鼠标事件监听，包含鼠标点击，移动，不包含滚轮事件，滚轮事件归属于轴事件。 <br>应用处于录屏场景时才允许调用该接口，否则调用不生效。 |
| [Input_Result OH_Input_AddTouchEventMonitor(Input_TouchEventCallback callback)](#oh_input_addtoucheventmonitor) | - | 添加触屏输入事件监听。 |
| [Input_Result OH_Input_AddAxisEventMonitorForAll(Input_AxisEventCallback callback)](#oh_input_addaxiseventmonitorforall) | - | 添加所有类型轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。 |
| [Input_Result OH_Input_AddAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)](#oh_input_addaxiseventmonitor) | - | 添加指定类型的轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。 |
| [Input_Result OH_Input_RemoveKeyEventMonitor(Input_KeyEventCallback callback)](#oh_input_removekeyeventmonitor) | - | 移除按键事件监听。 |
| [Input_Result OH_Input_RemoveMouseEventMonitor(Input_MouseEventCallback callback)](#oh_input_removemouseeventmonitor) | - | 移除鼠标事件监听。 |
| [Input_Result OH_Input_RemoveTouchEventMonitor(Input_TouchEventCallback callback)](#oh_input_removetoucheventmonitor) | - | 移除触屏输入事件监听。 |
| [Input_Result OH_Input_RemoveAxisEventMonitorForAll(Input_AxisEventCallback callback)](#oh_input_removeaxiseventmonitorforall) | - | 移除所有类型轴事件监听。 |
| [Input_Result OH_Input_RemoveAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)](#oh_input_removeaxiseventmonitor) | - | 移除指定类型轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。 |
| [Input_Result OH_Input_AddKeyEventInterceptor(Input_KeyEventCallback callback, Input_InterceptorOptions \*option)](#oh_input_addkeyeventinterceptor) | - | 添加按键事件的拦截，重复添加只有第一次生效，后续添加请求返回错误码[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。仅在应用获焦时拦截按键事件。 |
| [Input_Result OH_Input_AddInputEventInterceptor(Input_InterceptorEventCallback \*callback, Input_InterceptorOptions \*option)](#oh_input_addinputeventinterceptor) | - | 添加输入事件拦截，包括鼠标、触屏和轴事件。重复添加只有第一次生效，后续添加请求返回错误码[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。仅命中应用窗口时拦截输入事件。 |
| [Input_Result OH_Input_RemoveKeyEventInterceptor(void)](#oh_input_removekeyeventinterceptor) | - | 移除按键事件拦截。 |
| [Input_Result OH_Input_RemoveInputEventInterceptor(void)](#oh_input_removeinputeventinterceptor) | - | 移除输入事件拦截，包括鼠标、触屏和轴事件。 |
| [Input_Result OH_Input_GetIntervalSinceLastInput(int64_t \*timeInterval)](#oh_input_getintervalsincelastinput) | - | 获取距离上次系统输入事件的时间间隔。 |
| [Input_Hotkey \*OH_Input_CreateHotkey(void)](#oh_input_createhotkey) | - | 创建快捷键对象。通过调用[OH_Input_DestroyHotkey](capi-oh-input-manager-h.md#oh_input_destroyhotkey)销毁快捷键对象。 |
| [void OH_Input_DestroyHotkey(Input_Hotkey \*\*hotkey)](#oh_input_destroyhotkey) | - | 销毁快捷键对象。 |
| [void OH_Input_SetPreKeys(Input_Hotkey \*hotkey, int32_t \*preKeys, int32_t size)](#oh_input_setprekeys) | - | 设置修饰键。 |
| [Input_Result OH_Input_GetPreKeys(const Input_Hotkey \*hotkey, int32_t \*\*preKeys, int32_t \*preKeyCount)](#oh_input_getprekeys) | - | 获取修饰键。 |
| [void OH_Input_SetFinalKey(Input_Hotkey \*hotkey, int32_t finalKey)](#oh_input_setfinalkey) | - | 设置被修饰键。 |
| [Input_Result OH_Input_GetFinalKey(const Input_Hotkey \*hotkey, int32_t \*finalKeyCode)](#oh_input_getfinalkey) | - | 获取被修饰键。 |
| [Input_Hotkey \*\*OH_Input_CreateAllSystemHotkeys(int32_t count)](#oh_input_createallsystemhotkeys) | - | 创建[Input_Hotkey](capi-input-input-hotkey.md)类型实例的数组。通过调用[OH_Input_GetAllSystemHotkeys](capi-oh-input-manager-h.md#oh_input_getallsystemhotkeys)获取有效的count参数。通过调用 [OH_Input_DestroyAllSystemHotkeys](capi-oh-input-manager-h.md#oh_input_destroyallsystemhotkeys)销毁[Input_Hotkey](capi-input-input-hotkey.md)实例数组并回收内存。 |
| [void OH_Input_DestroyAllSystemHotkeys(Input_Hotkey \*\*hotkeys, int32_t count)](#oh_input_destroyallsystemhotkeys) | - | 销毁[Input_Hotkey](capi-input-input-hotkey.md)实例数组并回收内存。 |
| [Input_Result OH_Input_GetAllSystemHotkeys(Input_Hotkey \*\*hotkey, int32_t \*count)](#oh_input_getallsystemhotkeys) | - | 获取设置的所有快捷键。 |
| [void OH_Input_SetRepeat(Input_Hotkey\* hotkey, bool isRepeat)](#oh_input_setrepeat) | - | 设置是否上报重复key事件。 |
| [Input_Result OH_Input_GetRepeat(const Input_Hotkey\* hotkey, bool \*isRepeat)](#oh_input_getrepeat) | - | 获取是否上报重复key事件。 |
| [Input_Result OH_Input_AddHotkeyMonitor(const Input_Hotkey\* hotkey, Input_HotkeyCallback callback)](#oh_input_addhotkeymonitor) | - | 订阅快捷键事件。 <br>**说明：**<br><br>订阅快捷键事件时，对于preKeys和finalKey有以下约束： <br>1. preKeys：修饰键（包括 Ctrl、Shift 和 Alt）集合，数量范围[1, 4]，无顺序要求。例如，Ctrl+Shift+Esc中，Ctrl+Shift称为修饰键。 <br>2. finalKey：被修饰键，除修饰键和Meta键以外的按键，详细按键介绍请参见[Input_KeyCode](capi-oh-key-code-h.md#input_keycode)。例如，Ctrl+Shift+Esc中，Esc称为被修饰键。 |
| [Input_Result OH_Input_RemoveHotkeyMonitor(const Input_Hotkey\* hotkey, Input_HotkeyCallback callback)](#oh_input_removehotkeymonitor) | - | 取消订阅快捷键。 |
| [Input_Result OH_Input_GetDeviceIds(int32_t \*deviceIds, int32_t inSize, int32_t \*outSize)](#oh_input_getdeviceids) | - | 获取所有输入设备的ID列表。 |
| [Input_Result OH_Input_GetDevice(int32_t deviceId, Input_DeviceInfo \*\*deviceInfo)](#oh_input_getdevice) | - | 获取输入设备信息。 |
| [Input_DeviceInfo\* OH_Input_CreateDeviceInfo(void)](#oh_input_createdeviceinfo) | - | 创建输入设备信息的对象。通过调用[OH_Input_DestroyDeviceInfo](capi-oh-input-manager-h.md#oh_input_destroydeviceinfo)销毁输入设备信息的对象。 |
| [void OH_Input_DestroyDeviceInfo(Input_DeviceInfo \*\*deviceInfo)](#oh_input_destroydeviceinfo) | - | 销毁输入设备信息的对象。 |
| [Input_Result OH_Input_GetKeyboardType(int32_t deviceId, int32_t \*keyboardType)](#oh_input_getkeyboardtype) | - | 获取输入设备的键盘类型。 |
| [Input_Result OH_Input_GetDeviceId(Input_DeviceInfo \*deviceInfo, int32_t \*id)](#oh_input_getdeviceid) | - | 获取输入设备的ID。 |
| [Input_Result OH_Input_GetDeviceName(Input_DeviceInfo \*deviceInfo, char \*\*name)](#oh_input_getdevicename) | - | 获取输入设备的名称。 |
| [Input_Result OH_Input_GetCapabilities(Input_DeviceInfo \*deviceInfo, int32_t \*capabilities)](#oh_input_getcapabilities) | - | 获取有关输入设备能力信息，比如设备是触摸屏、触控板、键盘等。 |
| [Input_Result OH_Input_GetDeviceVersion(Input_DeviceInfo \*deviceInfo, int32_t \*version)](#oh_input_getdeviceversion) | - | 获取输入设备的版本信息。 |
| [Input_Result OH_Input_GetDeviceProduct(Input_DeviceInfo \*deviceInfo, int32_t \*product)](#oh_input_getdeviceproduct) | - | 获取输入设备的产品信息。 |
| [Input_Result OH_Input_GetDeviceVendor(Input_DeviceInfo \*deviceInfo, int32_t \*vendor)](#oh_input_getdevicevendor) | - | 获取输入设备的厂商信息。 |
| [Input_Result OH_Input_GetDeviceAddress(Input_DeviceInfo \*deviceInfo, char \*\*address)](#oh_input_getdeviceaddress) | - | 获取输入设备的物理地址。 |
| [Input_Result OH_Input_RegisterDeviceListener(Input_DeviceListener\* listener)](#oh_input_registerdevicelistener) | - | 注册设备热插拔的监听器。 |
| [Input_Result OH_Input_UnregisterDeviceListener(Input_DeviceListener\* listener)](#oh_input_unregisterdevicelistener) | - | 取消注册设备热插拔的监听。 |
| [Input_Result OH_Input_UnregisterDeviceListeners()](#oh_input_unregisterdevicelisteners) | - | 取消注册所有的设备热插拔的监听。 |
| [Input_Result OH_Input_GetFunctionKeyState(int32_t keyCode, int32_t \*state)](#oh_input_getfunctionkeystate) | - | 获取功能键状态。 |
| [Input_Result OH_Input_QueryMaxTouchPoints(int32_t \*count)](#oh_input_querymaxtouchpoints) | - | 查询设备支持的最大触屏报点数。 |
| [Input_Result OH_Input_GetPointerLocation(int32_t \*displayId, double \*displayX, double \*displayY)](#oh_input_getpointerlocation) | - | 获取当前屏幕上鼠标的坐标点。 <br>从API版本26.0.0开始，非焦点应用持有ohos.permission.INPUT_DEVICE_CONFIGURATOR权限，可调用该接口。 <br>从API版本26.1.0开始，在PC设备上，应用不再有焦点或权限要求。 |
| [struct Input_CursorInfo\* OH_Input_CursorInfo_Create()](#oh_input_cursorinfo_create) | - | 创建鼠标光标信息对象。通过调用[OH_Input_CursorInfo_Destroy](capi-oh-input-manager-h.md#oh_input_cursorinfo_destroy)销毁鼠标光标信息对象。 |
| [void OH_Input_CursorInfo_Destroy(Input_CursorInfo\*\* cursorInfo)](#oh_input_cursorinfo_destroy) | - | 销毁鼠标光标信息对象。 |
| [Input_Result OH_Input_CursorInfo_IsVisible(Input_CursorInfo\* cursorInfo, bool\* visible)](#oh_input_cursorinfo_isvisible) | - | 获取指定鼠标光标信息对象对应的光标显示状态。 |
| [Input_Result OH_Input_CursorInfo_GetStyle(Input_CursorInfo\* cursorInfo, Input_PointerStyle\* style)](#oh_input_cursorinfo_getstyle) | - | 获取指定鼠标光标信息对象对应的光标样式。 |
| [Input_Result OH_Input_CursorInfo_GetSizeLevel(Input_CursorInfo\* cursorInfo, int32_t\* sizeLevel)](#oh_input_cursorinfo_getsizelevel) | - | 获取指定鼠标光标信息对象对应的光标大小档位。 |
| [Input_Result OH_Input_CursorInfo_GetColor(Input_CursorInfo\* cursorInfo, uint32_t\* color)](#oh_input_cursorinfo_getcolor) | - | 获取指定鼠标光标信息对象对应的光标颜色，使用32位ARGB整数表示。 |
| [Input_Result OH_Input_GetMouseEventCursorInfo(const struct Input_MouseEvent\* mouseEvent, Input_CursorInfo\* cursorInfo)](#oh_input_getmouseeventcursorinfo) | - | 获取鼠标事件的鼠标光标信息，包括光标显示状态、光标样式、光标大小档位、光标颜色。 |
| [Input_Result OH_Input_GetCursorInfo(Input_CursorInfo\* cursorInfo, OH_PixelmapNative\*\* pixelmap)](#oh_input_getcursorinfo) | - | 查询当前鼠标光标信息，包括光标显示状态、光标样式、光标大小档位、光标颜色。如果pixelmap参数非空，且光标样式为[DEVELOPER_DEFINED_ICON](capi-oh-pointer-style-h.md#input_pointerstyle)， 则会同时返回光标的PixelMap位图对象。 |
| [Input_Result OH_Input_SetPointerVisible(bool visible)](#oh_input_setpointervisible) | - | 设置当前窗口的鼠标光标的显示或隐藏状态。 |
| [Input_Result OH_Input_GetPointerStyle(int32_t windowId, int32_t \*pointerStyle)](#oh_input_getpointerstyle) | - | 获取指定窗口的鼠标光标样式。此接口仅支持获取本应用进程内窗口的鼠标光标样式。 |
| [Input_Result OH_Input_SetPointerStyle(int32_t windowId, int32_t pointerStyle)](#oh_input_setpointerstyle) | - | 设置指定窗口的鼠标光标样式。此接口仅支持设置本应用进程内窗口的鼠标光标样式。 |
| [Input_CustomCursor\* OH_Input_CustomCursor_Create(OH_PixelmapNative\* pixelMap, int32_t anchorX, int32_t anchorY)](#oh_input_customcursor_create) | - | 创建自定义鼠标光标资源对象。通过调用[OH_Input_CustomCursor_Destroy](capi-oh-input-manager-h.md#oh_input_customcursor_destroy)销毁自定义鼠标光标资源对象。 |
| [void OH_Input_CustomCursor_Destroy(Input_CustomCursor\*\* customCursor)](#oh_input_customcursor_destroy) | - | 销毁自定义鼠标光标资源对象。 |
| [Input_Result OH_Input_CustomCursor_GetPixelMap(Input_CustomCursor\* customCursor, OH_PixelmapNative\*\* pixelMap)](#oh_input_customcursor_getpixelmap) | - | 获取指定自定义鼠标光标资源的自定义鼠标光标像素图。 |
| [Input_Result OH_Input_CustomCursor_GetAnchor(Input_CustomCursor\* customCursor, int32_t\* anchorX, int32_t\* anchorY)](#oh_input_customcursor_getanchor) | - | 获取指定自定义鼠标光标资源的焦点坐标。 |
| [Input_CursorConfig\* OH_Input_CursorConfig_Create(bool followSystem)](#oh_input_cursorconfig_create) | - | 创建自定义鼠标光标配置对象。通过调用[OH_Input_CursorConfig_Destroy](capi-oh-input-manager-h.md#oh_input_cursorconfig_destroy)销毁自定义鼠标光标配置对象。 |
| [void OH_Input_CursorConfig_Destroy(Input_CursorConfig\*\* cursorConfig)](#oh_input_cursorconfig_destroy) | - | 销毁自定义鼠标光标配置对象。 |
| [Input_Result OH_Input_CursorConfig_IsFollowSystem(Input_CursorConfig \*cursorConfig, bool \*followSystem)](#oh_input_cursorconfig_isfollowsystem) | - | 查询自定义鼠标光标配置是否跟随系统设置调整光标大小。 |
| [Input_Result OH_Input_SetCustomCursor(int32_t windowId, Input_CustomCursor\* customCursor, Input_CursorConfig\* cursorConfig)](#oh_input_setcustomcursor) | - | 设置自定义鼠标光标样式。 <br>应用窗口布局改变、热区切换、页面跳转、光标移出再回到窗口、光标在窗口不同区域移动，以上场景可能导致光标切换回系统样式，需要开发者重新设置光标样式。此接口仅支持设置本应用进程内窗口的自定义鼠标光标样式。 |
| [Input_Result OH_Input_BindInputDeviceToDisplay(int32_t inputDeviceId, int32_t displayId)](#oh_input_bindinputdevicetodisplay) | - | 绑定指定输入设备到指定屏幕。 |
| [typedef const OH_Input_Event\* (\*OH_Input_EventHandler_OnEventFunc)(OH_Input_EventHandler\* handler, const OH_Input_Event\* event)](#oh_input_eventhandler_oneventfunc) | OH_Input_EventHandler_OnEventFunc | 定义handler接收到输入事件时调用的函数。 |
| [typedef void (\*OH_Input_EventHandler_OnDisabledFunc)(OH_Input_EventHandler\* handler)](#oh_input_eventhandler_ondisabledfunc) | OH_Input_EventHandler_OnDisabledFunc | 定义handler禁用时调用的函数。当调用此函数时， handler已经被禁用，输入事件不再被拦截。 |
| [Input_Result OH_Input_EventHandler_Create(OH_Input_EventTypeMask mask, OH_Input_EventHandler_OnEventFunc onEventFunc, OH_Input_EventHandler_OnDisabledFunc onDisabledFunc, OH_Input_EventHandler\*\* handler)](#oh_input_eventhandler_create) | - | 创建输入事件handler。 |
| [void OH_Input_EventHandler_Destroy(OH_Input_EventHandler\* handler)](#oh_input_eventhandler_destroy) | - | 销毁输入事件的handler并释放资源。 |
| [Input_Result OH_Input_EventHandler_Enable(OH_Input_EventHandler\* handler, bool enable)](#oh_input_eventhandler_enable) | - | 启用或禁用输入事件handler。每个进程只允许启用一个handler。 |
| [Input_Result OH_Input_EventHandler_IsEnabled(const OH_Input_EventHandler\* handler, bool\* enabled)](#oh_input_eventhandler_isenabled) | - | 查询是否启用了handler。 |
| [Input_Result OH_Input_EventHandler_GetMask(const OH_Input_EventHandler\* handler, OH_Input_EventTypeMask\* mask)](#oh_input_eventhandler_getmask) | - | 查询输入事件handler的事件类型掩码。 |
| [Input_Result OH_Input_Event_GetType(const OH_Input_Event\* event, OH_Input_EventType\* type)](#oh_input_event_gettype) | - | 获取输入事件的类型。 |
| [Input_Result OH_Input_Event_AsKeyEvent(const OH_Input_Event\* event, const Input_KeyEvent\*\* keyEvent)](#oh_input_event_askeyevent) | - | 从输入事件中获取只读的[Input_KeyEvent](capi-input-input-keyevent.md)。 仅在事件类型为[OH_INPUT_EVENT_KEY](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetKeyEventKeyCode](capi-oh-input-manager-h.md#oh_input_getkeyeventkeycode)）读取按键事件字段。 |
| [Input_Result OH_Input_Event_AsMouseEvent(const OH_Input_Event\* event, const Input_MouseEvent\*\* mouseEvent)](#oh_input_event_asmouseevent) | - | 从输入事件中获取只读的[Input_MouseEvent](capi-input-input-mouseevent.md)。 仅在事件类型为[OH_INPUT_EVENT_MOUSE](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetMouseEventAction](capi-oh-input-manager-h.md#oh_input_getmouseeventaction)）读取鼠标事件字段。 |
| [Input_Result OH_Input_Event_AsTouchEvent(const OH_Input_Event\* event, const Input_TouchEvent\*\* touchEvent)](#oh_input_event_astouchevent) | - | 从输入事件中获取只读的[Input_TouchEvent](capi-input-input-touchevent.md)。 仅在事件类型为[OH_INPUT_EVENT_TOUCH](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetTouchEventAction](capi-oh-input-manager-h.md#oh_input_gettoucheventaction)）读取触摸事件字段。 |
| [Input_Result OH_Input_Event_AsAxisEvent(const OH_Input_Event\* event, const Input_AxisEvent\*\* axisEvent)](#oh_input_event_asaxisevent) | - | 从输入事件中获取只读的[Input_AxisEvent](capi-input-input-axisevent.md)。 仅在事件类型为[OH_INPUT_EVENT_AXIS](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetAxisEventAction](capi-oh-input-manager-h.md#oh_input_getaxiseventaction)）读取轴事件字段。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| uint64_t OH_Input_EventTypeMask | 定义位掩码，用于指定handler要处理的输入事件类型集。<br>**起始版本：** 26.1.0<br>**系统能力：** SystemCapability.MultimodalInput.Input.Core<br><!--Device-uint64_t OH_Input_EventTypeMask--><!--Device-uint64_t OH_Input_EventTypeMask-End--> |

## 枚举类型说明

### Input_KeyStateAction

```c
enum Input_KeyStateAction
```

**描述：**

按键状态的枚举值。

<!--Device-enum Input_KeyStateAction--><!--Device-enum Input_KeyStateAction-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| KEY_DEFAULT = -1 | 默认状态。<br><!--Device-KEY_DEFAULT = -1--><!--Device-KEY_DEFAULT = -1-End--> |
| KEY_PRESSED = 0 | 按键按下。<br><!--Device-KEY_PRESSED = 0--><!--Device-KEY_PRESSED = 0-End--> |
| KEY_RELEASED = 1 | 按键抬起。<br><!--Device-KEY_RELEASED = 1--><!--Device-KEY_RELEASED = 1-End--> |
| KEY_SWITCH_ON = 2 | 按键开关使能。<br><!--Device-KEY_SWITCH_ON = 2--><!--Device-KEY_SWITCH_ON = 2-End--> |
| KEY_SWITCH_OFF = 3 | 按键开关去使能。<br><!--Device-KEY_SWITCH_OFF = 3--><!--Device-KEY_SWITCH_OFF = 3-End--> |

### Input_KeyEventAction

```c
enum Input_KeyEventAction
```

**描述：**

按键事件类型的枚举值。

<!--Device-enum Input_KeyEventAction--><!--Device-enum Input_KeyEventAction-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| KEY_ACTION_CANCEL = 0 | 按键动作取消。<br>**起始版本：** 12<br><!--Device-KEY_ACTION_CANCEL = 0--><!--Device-KEY_ACTION_CANCEL = 0-End--> |
| KEY_ACTION_DOWN = 1 | 按键按下。<br>**起始版本：** 12<br><!--Device-KEY_ACTION_DOWN = 1--><!--Device-KEY_ACTION_DOWN = 1-End--> |
| KEY_ACTION_UP = 2 | 按键抬起。<br>**起始版本：** 12<br><!--Device-KEY_ACTION_UP = 2--><!--Device-KEY_ACTION_UP = 2-End--> |

### Input_MouseEventAction

```c
enum Input_MouseEventAction
```

**描述：**

鼠标动作的枚举值。

<!--Device-enum Input_MouseEventAction--><!--Device-enum Input_MouseEventAction-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MOUSE_ACTION_CANCEL = 0 | 取消鼠标动作。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_CANCEL = 0--><!--Device-MOUSE_ACTION_CANCEL = 0-End--> |
| MOUSE_ACTION_MOVE = 1 | 移动鼠标。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_MOVE = 1--><!--Device-MOUSE_ACTION_MOVE = 1-End--> |
| MOUSE_ACTION_BUTTON_DOWN = 2 | 按下鼠标。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_BUTTON_DOWN = 2--><!--Device-MOUSE_ACTION_BUTTON_DOWN = 2-End--> |
| MOUSE_ACTION_BUTTON_UP = 3 | 抬起鼠标按键。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_BUTTON_UP = 3--><!--Device-MOUSE_ACTION_BUTTON_UP = 3-End--> |
| MOUSE_ACTION_AXIS_BEGIN = 4 | 鼠标轴事件开始。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_AXIS_BEGIN = 4--><!--Device-MOUSE_ACTION_AXIS_BEGIN = 4-End--> |
| MOUSE_ACTION_AXIS_UPDATE = 5 | 更新鼠标轴事件。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_AXIS_UPDATE = 5--><!--Device-MOUSE_ACTION_AXIS_UPDATE = 5-End--> |
| MOUSE_ACTION_AXIS_END = 6 | 鼠标轴事件结束。<br>**起始版本：** 12<br><!--Device-MOUSE_ACTION_AXIS_END = 6--><!--Device-MOUSE_ACTION_AXIS_END = 6-End--> |

### InputEvent_MouseAxis

```c
enum InputEvent_MouseAxis
```

**描述：**

鼠标轴事件类型。

<!--Device-enum InputEvent_MouseAxis--><!--Device-enum InputEvent_MouseAxis-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MOUSE_AXIS_SCROLL_VERTICAL = 0 | 垂直滚动轴。<br><!--Device-MOUSE_AXIS_SCROLL_VERTICAL = 0--><!--Device-MOUSE_AXIS_SCROLL_VERTICAL = 0-End--> |
| MOUSE_AXIS_SCROLL_HORIZONTAL = 1 | 水平滚动轴。<br><!--Device-MOUSE_AXIS_SCROLL_HORIZONTAL = 1--><!--Device-MOUSE_AXIS_SCROLL_HORIZONTAL = 1-End--> |

### Input_MouseEventButton

```c
enum Input_MouseEventButton
```

**描述：**

鼠标按键的枚举值。

<!--Device-enum Input_MouseEventButton--><!--Device-enum Input_MouseEventButton-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| MOUSE_BUTTON_NONE = -1 | 无效按键。<br><!--Device-MOUSE_BUTTON_NONE = -1--><!--Device-MOUSE_BUTTON_NONE = -1-End--> |
| MOUSE_BUTTON_LEFT = 0 | 鼠标左键。<br><!--Device-MOUSE_BUTTON_LEFT = 0--><!--Device-MOUSE_BUTTON_LEFT = 0-End--> |
| MOUSE_BUTTON_MIDDLE = 1 | 鼠标中间键。<br><!--Device-MOUSE_BUTTON_MIDDLE = 1--><!--Device-MOUSE_BUTTON_MIDDLE = 1-End--> |
| MOUSE_BUTTON_RIGHT = 2 | 鼠标右键。<br><!--Device-MOUSE_BUTTON_RIGHT = 2--><!--Device-MOUSE_BUTTON_RIGHT = 2-End--> |
| MOUSE_BUTTON_FORWARD = 3 | 鼠标前进键。<br><!--Device-MOUSE_BUTTON_FORWARD = 3--><!--Device-MOUSE_BUTTON_FORWARD = 3-End--> |
| MOUSE_BUTTON_BACK = 4 | 鼠标返回键。<br><!--Device-MOUSE_BUTTON_BACK = 4--><!--Device-MOUSE_BUTTON_BACK = 4-End--> |

### Input_TouchEventAction

```c
enum Input_TouchEventAction
```

**描述：**

触屏动作的枚举值。

<!--Device-enum Input_TouchEventAction--><!--Device-enum Input_TouchEventAction-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| TOUCH_ACTION_CANCEL = 0 | 触屏取消。<br><!--Device-TOUCH_ACTION_CANCEL = 0--><!--Device-TOUCH_ACTION_CANCEL = 0-End--> |
| TOUCH_ACTION_DOWN = 1 | 触屏按下。<br><!--Device-TOUCH_ACTION_DOWN = 1--><!--Device-TOUCH_ACTION_DOWN = 1-End--> |
| TOUCH_ACTION_MOVE = 2 | 触屏移动。<br><!--Device-TOUCH_ACTION_MOVE = 2--><!--Device-TOUCH_ACTION_MOVE = 2-End--> |
| TOUCH_ACTION_UP = 3 | 触屏抬起。<br><!--Device-TOUCH_ACTION_UP = 3--><!--Device-TOUCH_ACTION_UP = 3-End--> |

### Input_KeyboardType

```c
enum Input_KeyboardType
```

**描述：**

输入设备的键盘类型。

<!--Device-enum Input_KeyboardType--><!--Device-enum Input_KeyboardType-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| KEYBOARD_TYPE_NONE = 0 | 表示无按键设备。<br>**起始版本：** 13<br><!--Device-KEYBOARD_TYPE_NONE = 0--><!--Device-KEYBOARD_TYPE_NONE = 0-End--> |
| KEYBOARD_TYPE_UNKNOWN = 1 | 表示未知按键设备。<br>**起始版本：** 13<br><!--Device-KEYBOARD_TYPE_UNKNOWN = 1--><!--Device-KEYBOARD_TYPE_UNKNOWN = 1-End--> |
| KEYBOARD_TYPE_ALPHABETIC = 2 | 表示全键盘设备。<br><!--Device-KEYBOARD_TYPE_ALPHABETIC = 2--><!--Device-KEYBOARD_TYPE_ALPHABETIC = 2-End--> |
| KEYBOARD_TYPE_DIGITAL = 3 | 表示数字键盘设备。<br><!--Device-KEYBOARD_TYPE_DIGITAL = 3--><!--Device-KEYBOARD_TYPE_DIGITAL = 3-End--> |
| KEYBOARD_TYPE_STYLUS = 4 | 表示手写笔设备。<br><!--Device-KEYBOARD_TYPE_STYLUS = 4--><!--Device-KEYBOARD_TYPE_STYLUS = 4-End--> |
| KEYBOARD_TYPE_REMOTE_CONTROL = 5 | 表示遥控器设备。<br><!--Device-KEYBOARD_TYPE_REMOTE_CONTROL = 5--><!--Device-KEYBOARD_TYPE_REMOTE_CONTROL = 5-End--> |

### Input_InjectionStatus

```c
enum Input_InjectionStatus
```

**描述：**

注入权限状态枚举值。

<!--Device-enum Input_InjectionStatus--><!--Device-enum Input_InjectionStatus-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

| 枚举项 | 描述 |
| -- | -- |
| UNAUTHORIZED = 0 | 未授权。<br>**起始版本：** 20<br><!--Device-UNAUTHORIZED = 0--><!--Device-UNAUTHORIZED = 0-End--> |
| AUTHORIZING = 1 | 授权中。<br>**起始版本：** 20<br><!--Device-AUTHORIZING = 1--><!--Device-AUTHORIZING = 1-End--> |
| AUTHORIZED = 2 | 已授权。<br>**起始版本：** 20<br><!--Device-AUTHORIZED = 2--><!--Device-AUTHORIZED = 2-End--> |

### InputEvent_SourceType

```c
enum InputEvent_SourceType
```

**描述：**

输入事件源类型。

<!--Device-enum InputEvent_SourceType--><!--Device-enum InputEvent_SourceType-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| SOURCE_TYPE_MOUSE = 1 | 表示输入源生成鼠标光标移动、按键按下和释放以及滚轮滚动的事件。<br>**起始版本：** 12<br><!--Device-SOURCE_TYPE_MOUSE = 1--><!--Device-SOURCE_TYPE_MOUSE = 1-End--> |
| SOURCE_TYPE_TOUCHSCREEN = 2 | 表示输入源产生触摸屏多点触屏输入事件。<br>**起始版本：** 12<br><!--Device-SOURCE_TYPE_TOUCHSCREEN = 2--><!--Device-SOURCE_TYPE_TOUCHSCREEN = 2-End--> |
| SOURCE_TYPE_TOUCHPAD = 3 | 表示输入源产生触控板多点触屏输入事件。<br>**起始版本：** 12<br><!--Device-SOURCE_TYPE_TOUCHPAD = 3--><!--Device-SOURCE_TYPE_TOUCHPAD = 3-End--> |

### Input_Result

```c
enum Input_Result
```

**描述：**

返回值枚举值。

<!--Device-enum Input_Result--><!--Device-enum Input_Result-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| INPUT_SUCCESS = 0 | 操作成功。<br><!--Device-INPUT_SUCCESS = 0--><!--Device-INPUT_SUCCESS = 0-End--> |
| INPUT_PERMISSION_DENIED = 201 | 权限验证失败。<br><!--Device-INPUT_PERMISSION_DENIED = 201--><!--Device-INPUT_PERMISSION_DENIED = 201-End--> |
| INPUT_NOT_SYSTEM_APPLICATION = 202 | 非系统应用。<br><!--Device-INPUT_NOT_SYSTEM_APPLICATION = 202--><!--Device-INPUT_NOT_SYSTEM_APPLICATION = 202-End--> |
| INPUT_PARAMETER_ERROR = 401 | 参数检查失败。<br><!--Device-INPUT_PARAMETER_ERROR = 401--><!--Device-INPUT_PARAMETER_ERROR = 401-End--> |
| INPUT_DEVICE_NOT_SUPPORTED = 801 | 表示不支持该功能。<br><!--Device-INPUT_DEVICE_NOT_SUPPORTED = 801--><!--Device-INPUT_DEVICE_NOT_SUPPORTED = 801-End--> |
| INPUT_SERVICE_EXCEPTION = 3800001 | 服务异常。<br><!--Device-INPUT_SERVICE_EXCEPTION = 3800001--><!--Device-INPUT_SERVICE_EXCEPTION = 3800001-End--> |
| INPUT_REPEAT_HANDLER = 3800002 | 此进程中已存在handler。<br>**起始版本：** 26.1.0<br><!--Device-INPUT_REPEAT_HANDLER = 3800002--><!--Device-INPUT_REPEAT_HANDLER = 3800002-End--> |
| INPUT_REPEAT_INTERCEPTOR = 4200001 | 应用创建拦截后，再次执行创建拦截的操作。<br><!--Device-INPUT_REPEAT_INTERCEPTOR = 4200001--><!--Device-INPUT_REPEAT_INTERCEPTOR = 4200001-End--> |
| INPUT_OCCUPIED_BY_SYSTEM = 4200002 | 已经被系统应用占用。<br>**起始版本：** 14<br><!--Device-INPUT_OCCUPIED_BY_SYSTEM = 4200002--><!--Device-INPUT_OCCUPIED_BY_SYSTEM = 4200002-End--> |
| INPUT_OCCUPIED_BY_OTHER = 4200003 | 已经被其他应用占用。<br>**起始版本：** 14<br><!--Device-INPUT_OCCUPIED_BY_OTHER = 4200003--><!--Device-INPUT_OCCUPIED_BY_OTHER = 4200003-End--> |
| INPUT_KEYBOARD_DEVICE_NOT_EXIST = 3900002 | 未连接键盘设备。<br>**起始版本：** 15<br><!--Device-INPUT_KEYBOARD_DEVICE_NOT_EXIST = 3900002--><!--Device-INPUT_KEYBOARD_DEVICE_NOT_EXIST = 3900002-End--> |
| INPUT_INJECTION_AUTHORIZING = 3900005 | 正在授权中。<br>**起始版本：** 20<br><!--Device-INPUT_INJECTION_AUTHORIZING = 3900005--><!--Device-INPUT_INJECTION_AUTHORIZING = 3900005-End--> |
| INPUT_INJECTION_OPERATION_FREQUENT = 3900006 | 重复请求。<br>**起始版本：** 20<br><!--Device-INPUT_INJECTION_OPERATION_FREQUENT = 3900006--><!--Device-INPUT_INJECTION_OPERATION_FREQUENT = 3900006-End--> |
| INPUT_INJECTION_AUTHORIZED = 3900007 | 当前应用已经授权。<br>**起始版本：** 20<br><!--Device-INPUT_INJECTION_AUTHORIZED = 3900007--><!--Device-INPUT_INJECTION_AUTHORIZED = 3900007-End--> |
| INPUT_INJECTION_AUTHORIZED_OTHERS = 3900008 | 其他应用已经授权。<br>**起始版本：** 20<br><!--Device-INPUT_INJECTION_AUTHORIZED_OTHERS = 3900008--><!--Device-INPUT_INJECTION_AUTHORIZED_OTHERS = 3900008-End--> |
| INPUT_APP_NOT_FOCUSED = 3900009 | 当前应用不是焦点应用。<br>**起始版本：** 20<br><!--Device-INPUT_APP_NOT_FOCUSED = 3900009--><!--Device-INPUT_APP_NOT_FOCUSED = 3900009-End--> |
| INPUT_DEVICE_NO_POINTER = 3900010 | 无鼠标类输入外设。<br>**起始版本：** 20<br><!--Device-INPUT_DEVICE_NO_POINTER = 3900010--><!--Device-INPUT_DEVICE_NO_POINTER = 3900010-End--> |
| INPUT_INVALID_WINDOWID = 26500001 | 无效的窗口ID。<br>**起始版本：** 22<br><!--Device-INPUT_INVALID_WINDOWID = 26500001--><!--Device-INPUT_INVALID_WINDOWID = 26500001-End--> |

### Input_TouchEventToolType

```c
enum Input_TouchEventToolType
```

**描述：**

输入设备的触屏事件工具类型。

<!--Device-enum Input_TouchEventToolType--><!--Device-enum Input_TouchEventToolType-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| TOOL_TYPE_FINGER = 0 | 表示手指。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_FINGER = 0--><!--Device-TOOL_TYPE_FINGER = 0-End--> |
| TOOL_TYPE_PEN = 1 | 表示手写笔设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_PEN = 1--><!--Device-TOOL_TYPE_PEN = 1-End--> |
| TOOL_TYPE_RUBBER = 2 | 表示橡皮擦类设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_RUBBER = 2--><!--Device-TOOL_TYPE_RUBBER = 2-End--> |
| TOOL_TYPE_BRUSH = 3 | 表示画笔类设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_BRUSH = 3--><!--Device-TOOL_TYPE_BRUSH = 3-End--> |
| TOOL_TYPE_PENCIL = 4 | 表示铅笔类设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_PENCIL = 4--><!--Device-TOOL_TYPE_PENCIL = 4-End--> |
| TOOL_TYPE_AIRBRUSH = 5 | 表示喷枪类设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_AIRBRUSH = 5--><!--Device-TOOL_TYPE_AIRBRUSH = 5-End--> |
| TOOL_TYPE_MOUSE = 6 | 表示鼠标设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_MOUSE = 6--><!--Device-TOOL_TYPE_MOUSE = 6-End--> |
| TOOL_TYPE_LENS = 7 | 表示透镜类设备。<br>**起始版本：** 24<br><!--Device-TOOL_TYPE_LENS = 7--><!--Device-TOOL_TYPE_LENS = 7-End--> |

### OH_Input_EventType

```c
enum OH_Input_EventType
```

**描述：**

处理handler接收的输入事件类型。

<!--Device-enum OH_Input_EventType--><!--Device-enum OH_Input_EventType-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_INPUT_EVENT_KEY = 0 | 按键事件。<br>**起始版本：** 26.1.0<br><!--Device-OH_INPUT_EVENT_KEY = 0--><!--Device-OH_INPUT_EVENT_KEY = 0-End--> |
| OH_INPUT_EVENT_MOUSE = 1 | 鼠标事件。<br>**起始版本：** 26.1.0<br><!--Device-OH_INPUT_EVENT_MOUSE = 1--><!--Device-OH_INPUT_EVENT_MOUSE = 1-End--> |
| OH_INPUT_EVENT_TOUCH = 2 | 触摸事件。<br>**起始版本：** 26.1.0<br><!--Device-OH_INPUT_EVENT_TOUCH = 2--><!--Device-OH_INPUT_EVENT_TOUCH = 2-End--> |
| OH_INPUT_EVENT_AXIS = 3 | 轴事件。<br>**起始版本：** 26.1.0<br><!--Device-OH_INPUT_EVENT_AXIS = 3--><!--Device-OH_INPUT_EVENT_AXIS = 3-End--> |


## 函数说明

### Input_HotkeyCallback()

```c
typedef void (*Input_HotkeyCallback)(Input_Hotkey* hotkey)
```

**描述：**

回调函数，用于回调快捷键事件。

<!--Device-typedef void (*Input_HotkeyCallback)(Input_Hotkey* hotkey)--><!--Device-typedef void (*Input_HotkeyCallback)(Input_Hotkey* hotkey)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md)\* hotkey | [in] hotkey 快捷键对象的实例。 |

### Input_KeyEventCallback()

```c
typedef void (*Input_KeyEventCallback)(const Input_KeyEvent* keyEvent)
```

**描述：**

按键事件的回调函数，keyEvent的生命周期为回调函数内。

<!--Device-typedef void (*Input_KeyEventCallback)(const Input_KeyEvent* keyEvent)--><!--Device-typedef void (*Input_KeyEventCallback)(const Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

### Input_MouseEventCallback()

```c
typedef void (*Input_MouseEventCallback)(const Input_MouseEvent* mouseEvent)
```

**描述：**

鼠标事件的回调函数，mouseEvent的生命周期为回调函数内。

<!--Device-typedef void (*Input_MouseEventCallback)(const Input_MouseEvent* mouseEvent)--><!--Device-typedef void (*Input_MouseEventCallback)(const Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

### Input_TouchEventCallback()

```c
typedef void (*Input_TouchEventCallback)(const Input_TouchEvent* touchEvent)
```

**描述：**

触屏输入事件的回调函数，touchEvent的生命周期为回调函数内。

<!--Device-typedef void (*Input_TouchEventCallback)(const Input_TouchEvent* touchEvent)--><!--Device-typedef void (*Input_TouchEventCallback)(const Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

### Input_AxisEventCallback()

```c
typedef void (*Input_AxisEventCallback)(const Input_AxisEvent* axisEvent)
```

**描述：**

轴事件的回调函数，axisEvent的生命周期为回调函数内。

<!--Device-typedef void (*Input_AxisEventCallback)(const Input_AxisEvent* axisEvent)--><!--Device-typedef void (*Input_AxisEventCallback)(const Input_AxisEvent* axisEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |

### Input_DeviceAddedCallback()

```c
typedef void (*Input_DeviceAddedCallback)(int32_t deviceId)
```

**描述：**

回调函数，用于接收输入设备的热插事件。

<!--Device-typedef void (*Input_DeviceAddedCallback)(int32_t deviceId)--><!--Device-typedef void (*Input_DeviceAddedCallback)(int32_t deviceId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t deviceId | [in] 输入设备的唯一标识，同一个物理设备反复插拔或重启，设备ID可能会发生变化。 |

### Input_DeviceRemovedCallback()

```c
typedef void (*Input_DeviceRemovedCallback)(int32_t deviceId)
```

**描述：**

回调函数，用于接收输入设备的热拔事件。

<!--Device-typedef void (*Input_DeviceRemovedCallback)(int32_t deviceId)--><!--Device-typedef void (*Input_DeviceRemovedCallback)(int32_t deviceId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t deviceId | [in] 输入设备的唯一标识，同一个物理设备反复插拔或重启，设备ID可能会发生变化。 |

### Input_InjectAuthorizeCallback()

```c
typedef void (*Input_InjectAuthorizeCallback)(Input_InjectionStatus authorizedStatus)
```

**描述：**

回调函数，用于获取注入权限状态。

<!--Device-typedef void (*Input_InjectAuthorizeCallback)(Input_InjectionStatus authorizedStatus)--><!--Device-typedef void (*Input_InjectAuthorizeCallback)(Input_InjectionStatus authorizedStatus)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_InjectionStatus](capi-oh-input-manager-h.md#input_injectionstatus) authorizedStatus | [in] 注入权限状态。 |

### OH_Input_GetKeyState()

```c
Input_Result OH_Input_GetKeyState(struct Input_KeyState* keyState)
```

**描述：**

查询按键状态的结构体对象。

<!--Device-Input_Result OH_Input_GetKeyState(struct Input_KeyState* keyState)--><!--Device-Input_Result OH_Input_GetKeyState(struct Input_KeyState* keyState)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in,out] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 操作成功返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；参数校验失败返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_CreateKeyState()

```c
struct Input_KeyState* OH_Input_CreateKeyState()
```

**描述：**

创建按键状态的结构体对象。通过调用[OH_Input_DestroyKeyState](capi-oh-input-manager-h.md#oh_input_destroykeystate)销毁按键状态的结构体对象。

<!--Device-struct Input_KeyState* OH_Input_CreateKeyState()--><!--Device-struct Input_KeyState* OH_Input_CreateKeyState()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**资源释放：** [OH_Input_DestroyKeyState](#oh_input_destroykeystate)

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct Input_KeyState\*](capi-input-input-keystate.md) | 操作成功返回一个[Input_KeyState](capi-input-input-keystate.md)指针对象；否则返回空指针。 |

### OH_Input_DestroyKeyState()

```c
void OH_Input_DestroyKeyState(struct Input_KeyState** keyState)
```

**描述：**

销毁按键状态的结构体对象。

<!--Device-void OH_Input_DestroyKeyState(struct Input_KeyState** keyState)--><!--Device-void OH_Input_DestroyKeyState(struct Input_KeyState** keyState)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyState](capi-input-input-keystate.md)\*\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

### OH_Input_SetKeyCode()

```c
void OH_Input_SetKeyCode(struct Input_KeyState* keyState, int32_t keyCode)
```

**描述：**

设置按键状态对象的键值。

<!--Device-void OH_Input_SetKeyCode(struct Input_KeyState* keyState, int32_t keyCode)--><!--Device-void OH_Input_SetKeyCode(struct Input_KeyState* keyState, int32_t keyCode)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |
| int32_t keyCode | [in] 按键键值，具体请参考[Input_KeyCode](capi-oh-key-code-h.md#input_keycode)。 |

### OH_Input_GetKeyCode()

```c
int32_t OH_Input_GetKeyCode(const struct Input_KeyState* keyState)
```

**描述：**

获取按键状态对象的键值。

<!--Device-int32_t OH_Input_GetKeyCode(const struct Input_KeyState* keyState)--><!--Device-int32_t OH_Input_GetKeyCode(const struct Input_KeyState* keyState)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回按键状态对象的键值。相关取值可参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

### OH_Input_SetKeyPressed()

```c
void OH_Input_SetKeyPressed(struct Input_KeyState* keyState, int32_t keyAction)
```

**描述：**

设置按键状态对象的按键是否按下。

<!--Device-void OH_Input_SetKeyPressed(struct Input_KeyState* keyState, int32_t keyAction)--><!--Device-void OH_Input_SetKeyPressed(struct Input_KeyState* keyState, int32_t keyAction)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |
| int32_t keyAction | [in] 按键是否按下，具体请参考[Input_KeyEventAction](capi-oh-input-manager-h.md#input_keyeventaction)。 |

### OH_Input_GetKeyPressed()

```c
int32_t OH_Input_GetKeyPressed(const struct Input_KeyState* keyState)
```

**描述：**

获取按键状态对象的按键是否按下。

<!--Device-int32_t OH_Input_GetKeyPressed(const struct Input_KeyState* keyState)--><!--Device-int32_t OH_Input_GetKeyPressed(const struct Input_KeyState* keyState)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回按键状态对象的按键按下状态。相关取值可参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

### OH_Input_SetKeySwitch()

```c
void OH_Input_SetKeySwitch(struct Input_KeyState* keyState, int32_t keySwitch)
```

**描述：**

设置按键状态对象的按键开关。

<!--Device-void OH_Input_SetKeySwitch(struct Input_KeyState* keyState, int32_t keySwitch)--><!--Device-void OH_Input_SetKeySwitch(struct Input_KeyState* keyState, int32_t keySwitch)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |
| int32_t keySwitch | [in] 按键开关。 |

### OH_Input_InjectKeyEvent()

```c
int32_t OH_Input_InjectKeyEvent(const struct Input_KeyEvent* keyEvent)
```

**描述：**

注入按键事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API version 22开始，如果注入了修饰键（KEYCODE_META_LEFT、KEYCODE_META_RIGHT、KEYCODE_CTRL_LEFT、 KEYCODE_CTRL_RIGHT、KEYCODE_ALT_LEFT、KEYCODE_ALT_RIGHT、KEYCODE_SHIFT_LEFT、KEYCODE_SHIFT_RIGHT、 KEYCODE_CAPS_LOCK、KEYCODE_SCROLL_LOCK、KEYCODE_NUM_LOCK）的按压事件（KEY_ACTION_DOWN）时，请及时注入该按键的抬起事件 （KEY_ACTION_UP），以避免该按键长时间处于按压状态。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。

<!--Device-int32_t OH_Input_InjectKeyEvent(const struct Input_KeyEvent* keyEvent)--><!--Device-int32_t OH_Input_InjectKeyEvent(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.CONTROL_DEVICE or ohos.permission.ENTERPRISE_CONTROL_DEVICE [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。并通过[OH_Input_SetKeyEventKeyCode](capi-oh-input-manager-h.md#oh_input_setkeyeventkeycode)、 [OH_Input_SetKeyEventAction](capi-oh-input-manager-h.md#oh_input_setkeyeventaction)接口可以设置按键事件的键值和按键事件的类型。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_Input_InjectKeyEvent 函数返回值。<br>若注入成功，返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；<br>若缺少权限，返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若参数错误，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetKeySwitch()

```c
int32_t OH_Input_GetKeySwitch(const struct Input_KeyState* keyState)
```

**描述：**

获取按键状态对象的按键开关。

<!--Device-int32_t OH_Input_GetKeySwitch(const struct Input_KeyState* keyState)--><!--Device-int32_t OH_Input_GetKeySwitch(const struct Input_KeyState* keyState)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyState](capi-input-input-keystate.md)\* keyState | [in] 按键状态的结构体对象，具体请参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回按键状态对象的按键开关。相关取值可参考[Input_KeyStateAction](capi-oh-input-manager-h.md#input_keystateaction)。 |

### OH_Input_CreateKeyEvent()

```c
struct Input_KeyEvent* OH_Input_CreateKeyEvent()
```

**描述：**

创建按键事件对象。通过调用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)销毁按键事件对象。

<!--Device-struct Input_KeyEvent* OH_Input_CreateKeyEvent()--><!--Device-struct Input_KeyEvent* OH_Input_CreateKeyEvent()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct Input_KeyEvent\*](capi-input-input-keyevent.md) | 如果操作成功返回一个[Input_KeyEvent](capi-input-input-keyevent.md)指针对象，否则返回空指针。 |

### OH_Input_DestroyKeyEvent()

```c
void OH_Input_DestroyKeyEvent(struct Input_KeyEvent** keyEvent)
```

**描述：**

销毁按键事件对象。

<!--Device-void OH_Input_DestroyKeyEvent(struct Input_KeyEvent** keyEvent)--><!--Device-void OH_Input_DestroyKeyEvent(struct Input_KeyEvent** keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\*\* keyEvent | [in] 按键事件对象。 |

### OH_Input_SetKeyEventAction()

```c
void OH_Input_SetKeyEventAction(struct Input_KeyEvent* keyEvent, int32_t action)
```

**描述：**

设置按键事件类型。

<!--Device-void OH_Input_SetKeyEventAction(struct Input_KeyEvent* keyEvent, int32_t action)--><!--Device-void OH_Input_SetKeyEventAction(struct Input_KeyEvent* keyEvent, int32_t action)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int32_t action | [in] 按键事件类型。相关取值可参考[Input_KeyEventAction](capi-oh-input-manager-h.md#input_keyeventaction)。 |

### OH_Input_GetKeyEventAction()

```c
int32_t OH_Input_GetKeyEventAction(const struct Input_KeyEvent* keyEvent)
```

**描述：**

获取按键事件类型。

<!--Device-int32_t OH_Input_GetKeyEventAction(const struct Input_KeyEvent* keyEvent)--><!--Device-int32_t OH_Input_GetKeyEventAction(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回按键事件类型。相关取值可参考[Input_KeyEventAction](capi-oh-input-manager-h.md#input_keyeventaction)。 |

### OH_Input_SetKeyEventKeyCode()

```c
void OH_Input_SetKeyEventKeyCode(struct Input_KeyEvent* keyEvent, int32_t keyCode)
```

**描述：**

设置按键事件的键值。

<!--Device-void OH_Input_SetKeyEventKeyCode(struct Input_KeyEvent* keyEvent, int32_t keyCode)--><!--Device-void OH_Input_SetKeyEventKeyCode(struct Input_KeyEvent* keyEvent, int32_t keyCode)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int32_t keyCode | [in] 按键键值，具体请参考[Input_KeyCode](capi-oh-key-code-h.md#input_keycode)。 |

### OH_Input_GetKeyEventKeyCode()

```c
int32_t OH_Input_GetKeyEventKeyCode(const struct Input_KeyEvent* keyEvent)
```

**描述：**

获取按键事件的键值。

<!--Device-int32_t OH_Input_GetKeyEventKeyCode(const struct Input_KeyEvent* keyEvent)--><!--Device-int32_t OH_Input_GetKeyEventKeyCode(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回按键事件的键值。相关取值可参考[Input_KeyCode](capi-oh-key-code-h.md#input_keycode)。 |

### OH_Input_SetKeyEventActionTime()

```c
void OH_Input_SetKeyEventActionTime(struct Input_KeyEvent* keyEvent, int64_t actionTime)
```

**描述：**

设置按键事件发生的时间。

<!--Device-void OH_Input_SetKeyEventActionTime(struct Input_KeyEvent* keyEvent, int64_t actionTime)--><!--Device-void OH_Input_SetKeyEventActionTime(struct Input_KeyEvent* keyEvent, int64_t actionTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int64_t actionTime | [in] 按键事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_GetKeyEventActionTime()

```c
int64_t OH_Input_GetKeyEventActionTime(const struct Input_KeyEvent* keyEvent)
```

**描述：**

获取按键事件发生的时间。

<!--Device-int64_t OH_Input_GetKeyEventActionTime(const struct Input_KeyEvent* keyEvent)--><!--Device-int64_t OH_Input_GetKeyEventActionTime(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 返回按键事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_SetKeyEventWindowId()

```c
void OH_Input_SetKeyEventWindowId(struct Input_KeyEvent* keyEvent, int32_t windowId)
```

**描述：**

设置按键事件的窗口ID。

<!--Device-void OH_Input_SetKeyEventWindowId(struct Input_KeyEvent* keyEvent, int32_t windowId)--><!--Device-void OH_Input_SetKeyEventWindowId(struct Input_KeyEvent* keyEvent, int32_t windowId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int32_t windowId | [in] 按键事件对应的窗口ID。 |

### OH_Input_GetKeyEventWindowId()

```c
int32_t OH_Input_GetKeyEventWindowId(const struct Input_KeyEvent* keyEvent)
```

**描述：**

获取按键事件的窗口ID。

<!--Device-int32_t OH_Input_GetKeyEventWindowId(const struct Input_KeyEvent* keyEvent)--><!--Device-int32_t OH_Input_GetKeyEventWindowId(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 按键事件的窗口ID。 |

### OH_Input_SetKeyEventDisplayId()

```c
void OH_Input_SetKeyEventDisplayId(struct Input_KeyEvent* keyEvent, int32_t displayId)
```

**描述：**

设置按键事件的屏幕ID。

<!--Device-void OH_Input_SetKeyEventDisplayId(struct Input_KeyEvent* keyEvent, int32_t displayId)--><!--Device-void OH_Input_SetKeyEventDisplayId(struct Input_KeyEvent* keyEvent, int32_t displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int32_t displayId | [in] 按键事件对应的屏幕ID。 |

### OH_Input_GetKeyEventDisplayId()

```c
int32_t OH_Input_GetKeyEventDisplayId(const struct Input_KeyEvent* keyEvent)
```

**描述：**

获取按键事件的屏幕ID。

<!--Device-int32_t OH_Input_GetKeyEventDisplayId(const struct Input_KeyEvent* keyEvent)--><!--Device-int32_t OH_Input_GetKeyEventDisplayId(const struct Input_KeyEvent* keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 按键事件的屏幕ID。 |

### OH_Input_GetKeyEventId()

```c
Input_Result OH_Input_GetKeyEventId(const struct Input_KeyEvent* keyEvent, int32_t* eventId)
```

**描述：**

获取按键事件的ID。

<!--Device-Input_Result OH_Input_GetKeyEventId(const struct Input_KeyEvent* keyEvent, int32_t* eventId)--><!--Device-Input_Result OH_Input_GetKeyEventId(const struct Input_KeyEvent* keyEvent, int32_t* eventId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_KeyEvent](capi-input-input-keyevent.md)\* keyEvent | [in] 按键事件对象，通过[OH_Input_CreateKeyEvent](capi-oh-input-manager-h.md#oh_input_createkeyevent)接口可以创建按键事件对象。 <br>使用完需使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)接口销毁按键事件对象。 |
| int32_t\* eventId | [out] 按键事件的ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetKeyEventId 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_AddKeyEventHook()

```c
Input_Result OH_Input_AddKeyEventHook(Input_KeyEventCallback callback)
```

**描述：**

添加一个按键事件拦截钩子函数。 <br>添加后可以通过[OH_Input_RemoveKeyEventHook](capi-oh-input-manager-h.md#oh_input_removekeyeventhook)接口移除。一个进程仅支持设置一个钩子，一个应用支持多个钩子函数，后添加的生效优先级更高。

<!--Device-Input_Result OH_Input_AddKeyEventHook(Input_KeyEventCallback callback)--><!--Device-Input_Result OH_Input_AddKeyEventHook(Input_KeyEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.HOOK_KEY_EVENT

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_KeyEventCallback](capi-oh-input-manager-h.md#input_keyeventcallback) callback | [in] 钩子函数，用于拦截待分发的所有按键事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_AddKeyEventHook 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_DEVICE_NOT_SUPPORTED](capi-oh-input-manager-h.md#input_result) 表示不支持该功能。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 表示权限验证失败。<br>[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result) 表示重复设置钩子。一个进程仅支持设置一个钩子。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_RemoveKeyEventHook()

```c
Input_Result OH_Input_RemoveKeyEventHook(Input_KeyEventCallback callback)
```

**描述：**

移除按键事件拦截钩子函数。 <br>通常与[OH_Input_AddKeyEventHook](capi-oh-input-manager-h.md#oh_input_addkeyeventhook)接口配合使用。

<!--Device-Input_Result OH_Input_RemoveKeyEventHook(Input_KeyEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveKeyEventHook(Input_KeyEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_KeyEventCallback](capi-oh-input-manager-h.md#input_keyeventcallback) callback | [in] 钩子函数，用于拦截待分发的所有按键事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_RemoveKeyEventHook 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。如果之前没有添加对应钩子，移除时也会返回成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_DispatchToNextHandler()

```c
Input_Result OH_Input_DispatchToNextHandler(int32_t eventId)
```

**描述：**

重新分发按键事件。 <br>只有被钩子拦截的按键事件才能被重新分发，重新分发的事件必须保持原有优先级顺序。 <br>调用该接口后，按键事件可在3秒内重新分发。如果超过3秒，将返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 <br>重新分发的事件需要保证配对关系。如果重新分发了一个或多个按键按下事件[KEY_ACTION_DOWN](capi-oh-input-manager-h.md#input_keyeventaction)，再重新分发按键抬起事件[KEY_ACTION_UP](capi-oh-input-manager-h.md#input_keyeventaction)或按键动作取消事件 [KEY_ACTION_CANCEL](capi-oh-input-manager-h.md#input_keyeventaction)可以成功。 <br>如果仅分发[KEY_ACTION_UP](capi-oh-input-manager-h.md#input_keyeventaction)或[KEY_ACTION_CANCEL](capi-oh-input-manager-h.md#input_keyeventaction)按键事件，接口可以调用成功，但不会执行实际的分发动作。 <br>如果分发的事件未被钩子拦截，函数调用会成功，但不会执行实际的分发动作。

<!--Device-Input_Result OH_Input_DispatchToNextHandler(int32_t eventId)--><!--Device-Input_Result OH_Input_DispatchToNextHandler(int32_t eventId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t eventId | [in] 按键事件的ID。可以通过[OH_Input_GetKeyEventId](capi-oh-input-manager-h.md#oh_input_getkeyeventid)接口获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_DispatchToNextHandler 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。可通过[OH_Input_GetKeyEventId](capi-oh-input-manager-h.md#oh_input_getkeyeventid)查看传入的eventId是否准确。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_InjectMouseEvent()

```c
int32_t OH_Input_InjectMouseEvent(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

使用以指定屏幕左上角为原点的相对坐标系的坐标注入鼠标事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。

<!--Device-int32_t OH_Input_InjectMouseEvent(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_InjectMouseEvent(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.CONTROL_DEVICE or ohos.permission.ENTERPRISE_CONTROL_DEVICE [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_Input_InjectMouseEvent 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示注入成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 表示缺少权限。 |

### OH_Input_InjectMouseEventGlobal()

```c
int32_t OH_Input_InjectMouseEventGlobal(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

使用以主屏左上角为原点的全局坐标系的坐标注入鼠标事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。

<!--Device-int32_t OH_Input_InjectMouseEventGlobal(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_InjectMouseEventGlobal(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.CONTROL_DEVICE or ohos.permission.ENTERPRISE_CONTROL_DEVICE [since 26.1.0]

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_Input_InjectMouseEventGlobal 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示注入成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 表示缺少权限。 |

### OH_Input_CreateMouseEvent()

```c
struct Input_MouseEvent* OH_Input_CreateMouseEvent()
```

**描述：**

创建鼠标事件对象。通过调用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)销毁鼠标事件对象。

<!--Device-struct Input_MouseEvent* OH_Input_CreateMouseEvent()--><!--Device-struct Input_MouseEvent* OH_Input_CreateMouseEvent()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct Input_MouseEvent\*](capi-input-input-mouseevent.md) | 如果操作成功返回一个[Input_MouseEvent](capi-input-input-mouseevent.md)指针对象，否则返回空指针。 |

### OH_Input_DestroyMouseEvent()

```c
void OH_Input_DestroyMouseEvent(struct Input_MouseEvent** mouseEvent)
```

**描述：**

销毁鼠标事件对象。

<!--Device-void OH_Input_DestroyMouseEvent(struct Input_MouseEvent** mouseEvent)--><!--Device-void OH_Input_DestroyMouseEvent(struct Input_MouseEvent** mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\*\* mouseEvent | [in] 鼠标事件对象。 |

### OH_Input_SetMouseEventAction()

```c
void OH_Input_SetMouseEventAction(struct Input_MouseEvent* mouseEvent, int32_t action)
```

**描述：**

设置鼠标事件的动作。

<!--Device-void OH_Input_SetMouseEventAction(struct Input_MouseEvent* mouseEvent, int32_t action)--><!--Device-void OH_Input_SetMouseEventAction(struct Input_MouseEvent* mouseEvent, int32_t action)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t action | [in] 鼠标的动作。相关取值可参考[Input_MouseEventAction](capi-oh-input-manager-h.md#input_mouseeventaction)。 |

### OH_Input_GetMouseEventAction()

```c
int32_t OH_Input_GetMouseEventAction(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件的动作。

<!--Device-int32_t OH_Input_GetMouseEventAction(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventAction(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标的动作。相关取值可参考[Input_MouseEventAction](capi-oh-input-manager-h.md#input_mouseeventaction)。 |

### OH_Input_SetMouseEventDisplayX()

```c
void OH_Input_SetMouseEventDisplayX(struct Input_MouseEvent* mouseEvent, int32_t displayX)
```

**描述：**

设置鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-void OH_Input_SetMouseEventDisplayX(struct Input_MouseEvent* mouseEvent, int32_t displayX)--><!--Device-void OH_Input_SetMouseEventDisplayX(struct Input_MouseEvent* mouseEvent, int32_t displayX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t displayX | [in] 鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_GetMouseEventDisplayX()

```c
int32_t OH_Input_GetMouseEventDisplayX(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-int32_t OH_Input_GetMouseEventDisplayX(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventDisplayX(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_SetMouseEventDisplayY()

```c
void OH_Input_SetMouseEventDisplayY(struct Input_MouseEvent* mouseEvent, int32_t displayY)
```

**描述：**

设置鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-void OH_Input_SetMouseEventDisplayY(struct Input_MouseEvent* mouseEvent, int32_t displayY)--><!--Device-void OH_Input_SetMouseEventDisplayY(struct Input_MouseEvent* mouseEvent, int32_t displayY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t displayY | [in] 鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_GetMouseEventDisplayY()

```c
int32_t OH_Input_GetMouseEventDisplayY(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-int32_t OH_Input_GetMouseEventDisplayY(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventDisplayY(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_SetMouseEventButton()

```c
void OH_Input_SetMouseEventButton(struct Input_MouseEvent* mouseEvent, int32_t button)
```

**描述：**

设置鼠标事件的按键。

<!--Device-void OH_Input_SetMouseEventButton(struct Input_MouseEvent* mouseEvent, int32_t button)--><!--Device-void OH_Input_SetMouseEventButton(struct Input_MouseEvent* mouseEvent, int32_t button)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t button | [in] 鼠标按键。相关取值可参考[Input_MouseEventButton](capi-oh-input-manager-h.md#input_mouseeventbutton)。 |

### OH_Input_GetMouseEventButton()

```c
int32_t OH_Input_GetMouseEventButton(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件的按键。

<!--Device-int32_t OH_Input_GetMouseEventButton(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventButton(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标按键。相关取值可参考[Input_MouseEventButton](capi-oh-input-manager-h.md#input_mouseeventbutton)。 |

### OH_Input_SetMouseEventAxisType()

```c
void OH_Input_SetMouseEventAxisType(struct Input_MouseEvent* mouseEvent, int32_t axisType)
```

**描述：**

设置鼠标轴事件的类型。

<!--Device-void OH_Input_SetMouseEventAxisType(struct Input_MouseEvent* mouseEvent, int32_t axisType)--><!--Device-void OH_Input_SetMouseEventAxisType(struct Input_MouseEvent* mouseEvent, int32_t axisType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t axisType | [in] 鼠标轴类型，比如垂直轴、水平轴。相关取值可参考[InputEvent_MouseAxis](capi-oh-input-manager-h.md#inputevent_mouseaxis)。 |

### OH_Input_GetMouseEventAxisType()

```c
int32_t OH_Input_GetMouseEventAxisType(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标轴事件的类型。

<!--Device-int32_t OH_Input_GetMouseEventAxisType(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventAxisType(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标轴类型。相关取值可参考[InputEvent_MouseAxis](capi-oh-input-manager-h.md#inputevent_mouseaxis)。 |

### OH_Input_SetMouseEventAxisValue()

```c
void OH_Input_SetMouseEventAxisValue(struct Input_MouseEvent* mouseEvent, float axisValue)
```

**描述：**

设置鼠标轴事件的值。

<!--Device-void OH_Input_SetMouseEventAxisValue(struct Input_MouseEvent* mouseEvent, float axisValue)--><!--Device-void OH_Input_SetMouseEventAxisValue(struct Input_MouseEvent* mouseEvent, float axisValue)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| float axisValue | [in] 轴事件的值，正数向前滚动（例如，1.0表示向前滚动一个单位），负数向后滚动（例如，-1.0表示向后滚动一个单位），零表示没有滚动。 |

### OH_Input_GetMouseEventAxisValue()

```c
float OH_Input_GetMouseEventAxisValue(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标轴事件的值。

<!--Device-float OH_Input_GetMouseEventAxisValue(const struct Input_MouseEvent* mouseEvent)--><!--Device-float OH_Input_GetMouseEventAxisValue(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 轴事件的值。 |

### OH_Input_SetMouseEventActionTime()

```c
void OH_Input_SetMouseEventActionTime(struct Input_MouseEvent* mouseEvent, int64_t actionTime)
```

**描述：**

设置鼠标事件发生的时间。

<!--Device-void OH_Input_SetMouseEventActionTime(struct Input_MouseEvent* mouseEvent, int64_t actionTime)--><!--Device-void OH_Input_SetMouseEventActionTime(struct Input_MouseEvent* mouseEvent, int64_t actionTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int64_t actionTime | [in] 鼠标事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_GetMouseEventActionTime()

```c
int64_t OH_Input_GetMouseEventActionTime(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件发生的时间。

<!--Device-int64_t OH_Input_GetMouseEventActionTime(const struct Input_MouseEvent* mouseEvent)--><!--Device-int64_t OH_Input_GetMouseEventActionTime(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 返回鼠标事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_SetMouseEventWindowId()

```c
void OH_Input_SetMouseEventWindowId(struct Input_MouseEvent* mouseEvent, int32_t windowId)
```

**描述：**

设置鼠标事件的窗口ID。

<!--Device-void OH_Input_SetMouseEventWindowId(struct Input_MouseEvent* mouseEvent, int32_t windowId)--><!--Device-void OH_Input_SetMouseEventWindowId(struct Input_MouseEvent* mouseEvent, int32_t windowId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t windowId | [in] 鼠标事件的窗口ID。 |

### OH_Input_GetMouseEventWindowId()

```c
int32_t OH_Input_GetMouseEventWindowId(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件的窗口ID。

<!--Device-int32_t OH_Input_GetMouseEventWindowId(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventWindowId(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标事件的窗口ID。 |

### OH_Input_SetMouseEventDisplayId()

```c
void OH_Input_SetMouseEventDisplayId(struct Input_MouseEvent* mouseEvent, int32_t displayId)
```

**描述：**

设置鼠标事件的屏幕ID。

<!--Device-void OH_Input_SetMouseEventDisplayId(struct Input_MouseEvent* mouseEvent, int32_t displayId)--><!--Device-void OH_Input_SetMouseEventDisplayId(struct Input_MouseEvent* mouseEvent, int32_t displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t displayId | [in] 鼠标事件的屏幕ID。 |

### OH_Input_GetMouseEventDisplayId()

```c
int32_t OH_Input_GetMouseEventDisplayId(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件的屏幕ID。

<!--Device-int32_t OH_Input_GetMouseEventDisplayId(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventDisplayId(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 若获取鼠标事件的屏幕ID成功，则返回鼠标事件的屏幕ID；若mouseEvent为NULL，则返回-1。 |

### OH_Input_SetMouseEventGlobalX()

```c
void OH_Input_SetMouseEventGlobalX(struct Input_MouseEvent* mouseEvent, int32_t globalX)
```

**描述：**

设置鼠标事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-void OH_Input_SetMouseEventGlobalX(struct Input_MouseEvent* mouseEvent, int32_t globalX)--><!--Device-void OH_Input_SetMouseEventGlobalX(struct Input_MouseEvent* mouseEvent, int32_t globalX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t globalX | [in] 鼠标事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

### OH_Input_GetMouseEventGlobalX()

```c
int32_t OH_Input_GetMouseEventGlobalX(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-int32_t OH_Input_GetMouseEventGlobalX(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventGlobalX(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

### OH_Input_SetMouseEventGlobalY()

```c
void OH_Input_SetMouseEventGlobalY(struct Input_MouseEvent* mouseEvent, int32_t globalY)
```

**描述：**

设置鼠标事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-void OH_Input_SetMouseEventGlobalY(struct Input_MouseEvent* mouseEvent, int32_t globalY)--><!--Device-void OH_Input_SetMouseEventGlobalY(struct Input_MouseEvent* mouseEvent, int32_t globalY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |
| int32_t globalY | [in] 鼠标事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_GetMouseEventGlobalY()

```c
int32_t OH_Input_GetMouseEventGlobalY(const struct Input_MouseEvent* mouseEvent)
```

**描述：**

获取鼠标事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-int32_t OH_Input_GetMouseEventGlobalY(const struct Input_MouseEvent* mouseEvent)--><!--Device-int32_t OH_Input_GetMouseEventGlobalY(const struct Input_MouseEvent* mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象，通过[OH_Input_CreateMouseEvent](capi-oh-input-manager-h.md#oh_input_createmouseevent)接口可以创建鼠标事件对象。 <br>使用完需使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)接口销毁鼠标事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 鼠标事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_InjectTouchEvent()

```c
int32_t OH_Input_InjectTouchEvent(const struct Input_TouchEvent* touchEvent)
```

**描述：**

使用以指定屏幕左上角为原点的相对坐标系的坐标注入触屏输入事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。

<!--Device-int32_t OH_Input_InjectTouchEvent(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_InjectTouchEvent(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.CONTROL_DEVICE or ohos.permission.ENTERPRISE_CONTROL_DEVICE [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_Input_InjectTouchEvent 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示注入成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。 |

### OH_Input_InjectTouchEventGlobal()

```c
int32_t OH_Input_InjectTouchEventGlobal(const struct Input_TouchEvent* touchEvent)
```

**描述：**

使用以主屏左上角为原点的全局坐标系的坐标注入触屏输入事件。 <br>如果当前处于用户未授权状态，且调用方未持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限，调用该接口注入事件不生效。 <br>从API version 20开始，建议先使用[OH_Input_RequestInjection](capi-oh-input-manager-h.md#oh_input_requestinjection)请求授权。然后通过[OH_Input_QueryAuthorizedStatus](capi-oh-input-manager-h.md#oh_input_queryauthorizedstatus)查询授权状态， 当授权状态为[AUTHORIZED](capi-oh-input-manager-h.md#input_injectionstatus)时，再使用该接口。 <br>从API版本26.0.0开始，持有ohos.permission.CONTROL_DEVICE权限的调用方也可以直接使用本接口。 <br>从API版本26.1.0开始，持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的调用方可以直接使用本接口。

<!--Device-int32_t OH_Input_InjectTouchEventGlobal(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_InjectTouchEventGlobal(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.CONTROL_DEVICE or ohos.permission.ENTERPRISE_CONTROL_DEVICE [since 26.1.0]

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | OH_Input_InjectTouchEventGlobal 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示注入成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 表示缺少权限。 |

### OH_Input_CreateTouchEvent()

```c
struct Input_TouchEvent* OH_Input_CreateTouchEvent()
```

**描述：**

创建触屏输入事件对象。通过调用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)销毁触屏输入事件对象。

<!--Device-struct Input_TouchEvent* OH_Input_CreateTouchEvent()--><!--Device-struct Input_TouchEvent* OH_Input_CreateTouchEvent()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct Input_TouchEvent\*](capi-input-input-touchevent.md) | 如果操作成功返回一个[Input_TouchEvent](capi-input-input-touchevent.md)指针对象，否则返回空指针。 |

### OH_Input_DestroyTouchEvent()

```c
void OH_Input_DestroyTouchEvent(struct Input_TouchEvent** touchEvent)
```

**描述：**

销毁触屏输入事件对象。

<!--Device-void OH_Input_DestroyTouchEvent(struct Input_TouchEvent** touchEvent)--><!--Device-void OH_Input_DestroyTouchEvent(struct Input_TouchEvent** touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\*\* touchEvent | [in] 触屏输入事件对象。 |

### OH_Input_SetTouchEventAction()

```c
void OH_Input_SetTouchEventAction(struct Input_TouchEvent* touchEvent, int32_t action)
```

**描述：**

设置触屏输入事件的动作。

<!--Device-void OH_Input_SetTouchEventAction(struct Input_TouchEvent* touchEvent, int32_t action)--><!--Device-void OH_Input_SetTouchEventAction(struct Input_TouchEvent* touchEvent, int32_t action)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t action | [in] 触屏的动作。相关取值可参考[Input_TouchEventAction](capi-oh-input-manager-h.md#input_toucheventaction)。 |

### OH_Input_GetTouchEventAction()

```c
int32_t OH_Input_GetTouchEventAction(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的动作。

<!--Device-int32_t OH_Input_GetTouchEventAction(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventAction(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏的动作。相关取值可参考[Input_TouchEventAction](capi-oh-input-manager-h.md#input_toucheventaction)。 |

### OH_Input_SetTouchEventFingerId()

```c
void OH_Input_SetTouchEventFingerId(struct Input_TouchEvent* touchEvent, int32_t id)
```

**描述：**

设置触屏输入事件的手指ID。

<!--Device-void OH_Input_SetTouchEventFingerId(struct Input_TouchEvent* touchEvent, int32_t id)--><!--Device-void OH_Input_SetTouchEventFingerId(struct Input_TouchEvent* touchEvent, int32_t id)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t id | [in] 触屏的手指ID。第一个手指碰到屏幕，ID就是0，第二个手指碰到屏幕，ID就是1，依次累加。 |

### OH_Input_GetTouchEventFingerId()

```c
int32_t OH_Input_GetTouchEventFingerId(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的手指ID。

<!--Device-int32_t OH_Input_GetTouchEventFingerId(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventFingerId(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏的手指ID。第一个手指碰到屏幕，ID就是0，第二个手指碰到屏幕，ID就是1，依次累加。 |

### OH_Input_SetTouchEventDisplayX()

```c
void OH_Input_SetTouchEventDisplayX(struct Input_TouchEvent* touchEvent, int32_t displayX)
```

**描述：**

设置触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-void OH_Input_SetTouchEventDisplayX(struct Input_TouchEvent* touchEvent, int32_t displayX)--><!--Device-void OH_Input_SetTouchEventDisplayX(struct Input_TouchEvent* touchEvent, int32_t displayX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t displayX | [in] 触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventDisplayX()

```c
int32_t OH_Input_GetTouchEventDisplayX(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-int32_t OH_Input_GetTouchEventDisplayX(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventDisplayX(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventDisplayY()

```c
void OH_Input_SetTouchEventDisplayY(struct Input_TouchEvent* touchEvent, int32_t displayY)
```

**描述：**

设置触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-void OH_Input_SetTouchEventDisplayY(struct Input_TouchEvent* touchEvent, int32_t displayY)--><!--Device-void OH_Input_SetTouchEventDisplayY(struct Input_TouchEvent* touchEvent, int32_t displayY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t displayY | [in] 触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventDisplayY()

```c
int32_t OH_Input_GetTouchEventDisplayY(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-int32_t OH_Input_GetTouchEventDisplayY(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventDisplayY(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventActionTime()

```c
void OH_Input_SetTouchEventActionTime(struct Input_TouchEvent* touchEvent, int64_t actionTime)
```

**描述：**

设置触屏输入事件发生的时间。

<!--Device-void OH_Input_SetTouchEventActionTime(struct Input_TouchEvent* touchEvent, int64_t actionTime)--><!--Device-void OH_Input_SetTouchEventActionTime(struct Input_TouchEvent* touchEvent, int64_t actionTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int64_t actionTime | [in] 触屏输入事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_GetTouchEventActionTime()

```c
int64_t OH_Input_GetTouchEventActionTime(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件发生的时间。

<!--Device-int64_t OH_Input_GetTouchEventActionTime(const struct Input_TouchEvent* touchEvent)--><!--Device-int64_t OH_Input_GetTouchEventActionTime(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 返回触屏输入事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_SetTouchEventWindowId()

```c
void OH_Input_SetTouchEventWindowId(struct Input_TouchEvent* touchEvent, int32_t windowId)
```

**描述：**

设置触屏输入事件的窗口ID。

<!--Device-void OH_Input_SetTouchEventWindowId(struct Input_TouchEvent* touchEvent, int32_t windowId)--><!--Device-void OH_Input_SetTouchEventWindowId(struct Input_TouchEvent* touchEvent, int32_t windowId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t windowId | [in] 触屏输入事件的窗口ID。 |

### OH_Input_GetTouchEventWindowId()

```c
int32_t OH_Input_GetTouchEventWindowId(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的窗口ID。

<!--Device-int32_t OH_Input_GetTouchEventWindowId(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventWindowId(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件的窗口ID。 |

### OH_Input_SetTouchEventDisplayId()

```c
void OH_Input_SetTouchEventDisplayId(struct Input_TouchEvent* touchEvent, int32_t displayId)
```

**描述：**

设置触屏输入事件的屏幕ID。

<!--Device-void OH_Input_SetTouchEventDisplayId(struct Input_TouchEvent* touchEvent, int32_t displayId)--><!--Device-void OH_Input_SetTouchEventDisplayId(struct Input_TouchEvent* touchEvent, int32_t displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t displayId | [in] 触屏输入事件的屏幕ID。 |

### OH_Input_GetTouchEventDisplayId()

```c
int32_t OH_Input_GetTouchEventDisplayId(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的屏幕ID。

<!--Device-int32_t OH_Input_GetTouchEventDisplayId(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventDisplayId(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件的屏幕ID。 |

### OH_Input_SetTouchEventGlobalX()

```c
void OH_Input_SetTouchEventGlobalX(struct Input_TouchEvent* touchEvent, int32_t globalX)
```

**描述：**

设置触屏输入事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-void OH_Input_SetTouchEventGlobalX(struct Input_TouchEvent* touchEvent, int32_t globalX)--><!--Device-void OH_Input_SetTouchEventGlobalX(struct Input_TouchEvent* touchEvent, int32_t globalX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t globalX | [in] 触屏输入事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventGlobalX()

```c
int32_t OH_Input_GetTouchEventGlobalX(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-int32_t OH_Input_GetTouchEventGlobalX(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventGlobalX(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventGlobalY()

```c
void OH_Input_SetTouchEventGlobalY(struct Input_TouchEvent* touchEvent, int32_t globalY)
```

**描述：**

设置触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-void OH_Input_SetTouchEventGlobalY(struct Input_TouchEvent* touchEvent, int32_t globalY)--><!--Device-void OH_Input_SetTouchEventGlobalY(struct Input_TouchEvent* touchEvent, int32_t globalY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t globalY | [in] 触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventGlobalY()

```c
int32_t OH_Input_GetTouchEventGlobalY(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-int32_t OH_Input_GetTouchEventGlobalY(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventGlobalY(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 触屏输入事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventPressure()

```c
Input_Result OH_Input_SetTouchEventPressure(struct Input_TouchEvent* touchEvent, double pressure)
```

**描述：**

设置触屏输入事件的压力。如果未设置压力值，或设置的值不在[0.0, 1.0]范围内，默认值是0.0。

<!--Device-Input_Result OH_Input_SetTouchEventPressure(struct Input_TouchEvent* touchEvent, double pressure)--><!--Device-Input_Result OH_Input_SetTouchEventPressure(struct Input_TouchEvent* touchEvent, double pressure)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| double pressure | [in] 压力值，范围[0.0, 1.0]，当前触屏可感知的最小压力程度为0.0，最大压力程度为1.0，无单位。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_SetTouchEventPressure 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_GetTouchEventPressure()

```c
double OH_Input_GetTouchEventPressure(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的压力。

<!--Device-double OH_Input_GetTouchEventPressure(const struct Input_TouchEvent* touchEvent)--><!--Device-double OH_Input_GetTouchEventPressure(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| double | 压力值，无单位。 |

### OH_Input_SetTouchEventWindowX()

```c
void OH_Input_SetTouchEventWindowX(struct Input_TouchEvent* touchEvent, int32_t windowX)
```

**描述：**

设置触屏输入事件以指定窗口左上角为原点的相对坐标系的X坐标。如果未设置，默认值是0。

<!--Device-void OH_Input_SetTouchEventWindowX(struct Input_TouchEvent* touchEvent, int32_t windowX)--><!--Device-void OH_Input_SetTouchEventWindowX(struct Input_TouchEvent* touchEvent, int32_t windowX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t windowX | [in] 指定窗口左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventWindowX()

```c
int32_t OH_Input_GetTouchEventWindowX(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以指定窗口左上角为原点的相对坐标系的X坐标。

<!--Device-int32_t OH_Input_GetTouchEventWindowX(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventWindowX(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 指定窗口左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventWindowY()

```c
void OH_Input_SetTouchEventWindowY(struct Input_TouchEvent* touchEvent, int32_t windowY)
```

**描述：**

设置触屏输入事件以指定窗口左上角为原点的相对坐标系的Y坐标。如果未设置，默认值是0。

<!--Device-void OH_Input_SetTouchEventWindowY(struct Input_TouchEvent* touchEvent, int32_t windowY)--><!--Device-void OH_Input_SetTouchEventWindowY(struct Input_TouchEvent* touchEvent, int32_t windowY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int32_t windowY | [in] 指定窗口左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_GetTouchEventWindowY()

```c
int32_t OH_Input_GetTouchEventWindowY(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件以指定窗口左上角为原点的相对坐标系的Y坐标。

<!--Device-int32_t OH_Input_GetTouchEventWindowY(const struct Input_TouchEvent* touchEvent)--><!--Device-int32_t OH_Input_GetTouchEventWindowY(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 指定窗口左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

### OH_Input_SetTouchEventDownTime()

```c
void OH_Input_SetTouchEventDownTime(struct Input_TouchEvent* touchEvent, int64_t downTime)
```

**描述：**

设置当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间。如果未设置，默认值是0。

<!--Device-void OH_Input_SetTouchEventDownTime(struct Input_TouchEvent* touchEvent, int64_t downTime)--><!--Device-void OH_Input_SetTouchEventDownTime(struct Input_TouchEvent* touchEvent, int64_t downTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| int64_t downTime | [in] 当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_GetTouchEventDownTime()

```c
int64_t OH_Input_GetTouchEventDownTime(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间。

<!--Device-int64_t OH_Input_GetTouchEventDownTime(const struct Input_TouchEvent* touchEvent)--><!--Device-int64_t OH_Input_GetTouchEventDownTime(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 当前触屏事件对应手指/其他触屏外设最近一次按下事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

### OH_Input_SetTouchEventToolType()

```c
Input_Result OH_Input_SetTouchEventToolType(struct Input_TouchEvent* touchEvent, Input_TouchEventToolType toolType)
```

**描述：**

设置触屏输入事件的工具类型。如果未设置toolType，默认值是Input_TouchEventToolType.TOOL_TYPE_FINGER。

<!--Device-Input_Result OH_Input_SetTouchEventToolType(struct Input_TouchEvent* touchEvent, Input_TouchEventToolType toolType)--><!--Device-Input_Result OH_Input_SetTouchEventToolType(struct Input_TouchEvent* touchEvent, Input_TouchEventToolType toolType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |
| [Input_TouchEventToolType](capi-oh-input-manager-h.md#input_toucheventtooltype) toolType | [in] 工具类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_SetTouchEventToolType 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_GetTouchEventToolType()

```c
Input_TouchEventToolType OH_Input_GetTouchEventToolType(const struct Input_TouchEvent* touchEvent)
```

**描述：**

获取触屏输入事件的工具类型。

<!--Device-Input_TouchEventToolType OH_Input_GetTouchEventToolType(const struct Input_TouchEvent* touchEvent)--><!--Device-Input_TouchEventToolType OH_Input_GetTouchEventToolType(const struct Input_TouchEvent* touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_TouchEvent](capi-input-input-touchevent.md)\* touchEvent | [in] 触屏输入事件对象，通过[OH_Input_CreateTouchEvent](capi-oh-input-manager-h.md#oh_input_createtouchevent)接口可以创建触屏输入事件对象。 <br>使用完需使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)接口销毁触屏输入事件对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_TouchEventToolType](capi-oh-input-manager-h.md#input_toucheventtooltype) | 工具类型。 |

### OH_Input_RequestInjection()

```c
Input_Result OH_Input_RequestInjection(Input_InjectAuthorizeCallback callback)
```

**描述：**

当前应用申请注入权限，包括申请注入按键事件[OH_Input_InjectKeyEvent](capi-oh-input-manager-h.md#oh_input_injectkeyevent)、注入触屏输入事件[OH_Input_InjectTouchEvent](capi-oh-input-manager-h.md#oh_input_injecttouchevent)、注入鼠标事件 [OH_Input_InjectMouseEvent](capi-oh-input-manager-h.md#oh_input_injectmouseevent)等注入操作的权限。 <br>从API版本26.0.0开始，在已授予ohos.permission.CONTROL_DEVICE权限的情况下，无需再申请注入授权。本接口的行为与ohos.permission.CONTROL_DEVICE权限无关。 <br>从API版本26.1.0开始，在已授予ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限的情况下，无需再申请注入授权。本接口的行为与上述权限无关。

<!--Device-Input_Result OH_Input_RequestInjection(Input_InjectAuthorizeCallback callback)--><!--Device-Input_Result OH_Input_RequestInjection(Input_InjectAuthorizeCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_InjectAuthorizeCallback](capi-oh-input-manager-h.md#input_injectauthorizecallback) callback | [in] 授权状态回调，具体请参考[Input_InjectAuthorizeCallback](capi-oh-input-manager-h.md#input_injectauthorizecallback)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 函数返回值，参见[Input_Result](capi-oh-input-manager-h.md#input_result)。<br>INPUT_SUCCESS = 0 申请授权成功，等待用户授权结果并回调授权状态。<br>INPUT_PARAMETER_ERROR = 401 参数错误，参数callback为空。<br>INPUT_DEVICE_NOT_SUPPORTED = 801 表示不支持该功能。<br>INPUT_SERVICE_EXCEPTION = 3800001 服务异常。<br>INPUT_INJECTION_AUTHORIZING = 3900005 正在授权中。<br>INPUT_INJECTION_OPERATION_FREQUENT = 3900006 重复请求（当前应用连续申请授权弹窗成功，间隔时间不超过3秒）。<br>INPUT_INJECTION_AUTHORIZED = 3900007 当前应用已经授权。<br>INPUT_INJECTION_AUTHORIZED_OTHERS = 3900008 其他应用已经授权。 |

### OH_Input_CancelInjection()

```c
void OH_Input_CancelInjection()
```

**描述：**

取消事件注入并撤销授权。

<!--Device-void OH_Input_CancelInjection()--><!--Device-void OH_Input_CancelInjection()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

### OH_Input_QueryAuthorizedStatus()

```c
Input_Result OH_Input_QueryAuthorizedStatus(Input_InjectionStatus* status)
```

**描述：**

查询当前应用注入的权限状态。 <br>从API版本26.0.0开始，本接口仅返回弹窗授权状态，不表示调用方是否因持有ohos.permission.CONTROL_DEVICE权限而具备注入能力。 <br>从API版本26.1.0开始，本接口仅返回弹窗授权状态，不表示调用方是否因持有ohos.permission.CONTROL_DEVICE或ohos.permission.ENTERPRISE_CONTROL_DEVICE权限而具备注入能力。

<!--Device-Input_Result OH_Input_QueryAuthorizedStatus(Input_InjectionStatus* status)--><!--Device-Input_Result OH_Input_QueryAuthorizedStatus(Input_InjectionStatus* status)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_InjectionStatus](capi-oh-input-manager-h.md#input_injectionstatus)\* status | [out] 当前应用注入权限状态。参见[Input_InjectionStatus](capi-oh-input-manager-h.md#input_injectionstatus)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 函数返回值，参见[Input_Result](capi-oh-input-manager-h.md#input_result)。<br>INPUT_SUCCESS = 0 查询成功。<br>INPUT_PARAMETER_ERROR = 401 参数错误，参数status为空。<br>INPUT_SERVICE_EXCEPTION = 3800001 服务异常。 |

### OH_Input_CreateAxisEvent()

```c
Input_AxisEvent* OH_Input_CreateAxisEvent(void)
```

**描述：**

创建轴事件对象。通过调用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)销毁轴事件对象。

<!--Device-Input_AxisEvent* OH_Input_CreateAxisEvent(void)--><!--Device-Input_AxisEvent* OH_Input_CreateAxisEvent(void)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_AxisEvent\*](capi-input-input-axisevent.md) | 成功返回[Input_AxisEvent](capi-input-input-axisevent.md)对象实例，失败则返回null。 |

### OH_Input_DestroyAxisEvent()

```c
Input_Result OH_Input_DestroyAxisEvent(Input_AxisEvent** axisEvent)
```

**描述：**

销毁轴事件对象。

<!--Device-Input_Result OH_Input_DestroyAxisEvent(Input_AxisEvent** axisEvent)--><!--Device-Input_Result OH_Input_DestroyAxisEvent(Input_AxisEvent** axisEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\*\* axisEvent | [in] 轴事件对象实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若销毁成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetAxisEventAction()

```c
Input_Result OH_Input_SetAxisEventAction(Input_AxisEvent* axisEvent, InputEvent_AxisAction action)
```

**描述：**

设置轴事件的动作。

<!--Device-Input_Result OH_Input_SetAxisEventAction(Input_AxisEvent* axisEvent, InputEvent_AxisAction action)--><!--Device-Input_Result OH_Input_SetAxisEventAction(Input_AxisEvent* axisEvent, InputEvent_AxisAction action)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisAction](capi-oh-axis-type-h.md#inputevent_axisaction) action | [in] 轴事件动作，具体请参考[InputEvent_AxisAction](capi-oh-axis-type-h.md#inputevent_axisaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若设置轴事件的动作成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_GetAxisEventAction()

```c
Input_Result OH_Input_GetAxisEventAction(const Input_AxisEvent* axisEvent, InputEvent_AxisAction *action)
```

**描述：**

获取轴事件的动作。

<!--Device-Input_Result OH_Input_GetAxisEventAction(const Input_AxisEvent* axisEvent, InputEvent_AxisAction *action)--><!--Device-Input_Result OH_Input_GetAxisEventAction(const Input_AxisEvent* axisEvent, InputEvent_AxisAction *action)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisAction](capi-oh-axis-type-h.md#inputevent_axisaction) \*action | [out] 出参，返回轴事件动作，具体请参考[InputEvent_AxisAction](capi-oh-axis-type-h.md#inputevent_axisaction)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件的动作成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent或者action为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventDisplayX()

```c
Input_Result OH_Input_SetAxisEventDisplayX(Input_AxisEvent* axisEvent, float displayX)
```

**描述：**

设置轴事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-Input_Result OH_Input_SetAxisEventDisplayX(Input_AxisEvent* axisEvent, float displayX)--><!--Device-Input_Result OH_Input_SetAxisEventDisplayX(Input_AxisEvent* axisEvent, float displayX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| float displayX | [in] 轴事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若设置轴事件的X坐标成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_GetAxisEventDisplayX()

```c
Input_Result OH_Input_GetAxisEventDisplayX(const Input_AxisEvent* axisEvent, float* displayX)
```

**描述：**

获取轴事件以指定屏幕左上角为原点的相对坐标系的X坐标。

<!--Device-Input_Result OH_Input_GetAxisEventDisplayX(const Input_AxisEvent* axisEvent, float* displayX)--><!--Device-Input_Result OH_Input_GetAxisEventDisplayX(const Input_AxisEvent* axisEvent, float* displayX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| float\* displayX | [out] 出参，返回轴事件以指定屏幕左上角为原点的相对坐标系的X坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件的X坐标成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；</li> <li>若axisEvent或者displayX为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventDisplayY()

```c
Input_Result OH_Input_SetAxisEventDisplayY(Input_AxisEvent* axisEvent, float displayY)
```

**描述：**

设置轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-Input_Result OH_Input_SetAxisEventDisplayY(Input_AxisEvent* axisEvent, float displayY)--><!--Device-Input_Result OH_Input_SetAxisEventDisplayY(Input_AxisEvent* axisEvent, float displayY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| float displayY | [in] 轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若设置轴事件的Y坐标成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_GetAxisEventDisplayY()

```c
Input_Result OH_Input_GetAxisEventDisplayY(const Input_AxisEvent* axisEvent, float* displayY)
```

**描述：**

获取轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标。

<!--Device-Input_Result OH_Input_GetAxisEventDisplayY(const Input_AxisEvent* axisEvent, float* displayY)--><!--Device-Input_Result OH_Input_GetAxisEventDisplayY(const Input_AxisEvent* axisEvent, float* displayY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| float\* displayY | [out] 出参，返回轴事件以指定屏幕左上角为原点的相对坐标系的Y坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件的Y坐标成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent或者displayY为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventAxisValue()

```c
Input_Result OH_Input_SetAxisEventAxisValue(Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double axisValue)
```

**描述：**

设置轴事件指定轴类型的轴值。

<!--Device-Input_Result OH_Input_SetAxisEventAxisValue(Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double axisValue)--><!--Device-Input_Result OH_Input_SetAxisEventAxisValue(Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double axisValue)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisType](capi-oh-axis-type-h.md#inputevent_axistype) axisType | [in] 轴类型，具体请参考[InputEvent_AxisType](capi-oh-axis-type-h.md#inputevent_axistype)。 |
| double axisValue | [in] 轴事件的值，正数向前滚动（例如，1.0表示向前滚动一个单位），负数向后滚动（例如，-1.0表示向后滚动一个单位），零表示没有滚动。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若设置轴事件指定轴类型的轴值成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_GetAxisEventAxisValue()

```c
Input_Result OH_Input_GetAxisEventAxisValue(const Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double* axisValue)
```

**描述：**

获取轴事件指定轴类型的轴值。

<!--Device-Input_Result OH_Input_GetAxisEventAxisValue(const Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double* axisValue)--><!--Device-Input_Result OH_Input_GetAxisEventAxisValue(const Input_AxisEvent* axisEvent, InputEvent_AxisType axisType, double* axisValue)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisType](capi-oh-axis-type-h.md#inputevent_axistype) axisType | [in] 轴类型，具体请参考[InputEvent_AxisType](capi-oh-axis-type-h.md#inputevent_axistype)。 |
| double\* axisValue | [out] 出参，返回轴事件的值，正数向前滚动（例如，1.0表示向前滚动一个单位），负数向后滚动（例如，-1.0表示向后滚动一个单位），零表示没有滚动。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件指定轴类型的轴值成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent或者axisValue为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventActionTime()

```c
Input_Result OH_Input_SetAxisEventActionTime(Input_AxisEvent* axisEvent, int64_t actionTime)
```

**描述：**

设置轴事件发生的时间。

<!--Device-Input_Result OH_Input_SetAxisEventActionTime(Input_AxisEvent* axisEvent, int64_t actionTime)--><!--Device-Input_Result OH_Input_SetAxisEventActionTime(Input_AxisEvent* axisEvent, int64_t actionTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int64_t actionTime | [in] 轴事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若设置轴事件发生的时间成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetAxisEventActionTime()

```c
Input_Result OH_Input_GetAxisEventActionTime(const Input_AxisEvent* axisEvent, int64_t* actionTime)
```

**描述：**

获取轴事件发生的时间。

<!--Device-Input_Result OH_Input_GetAxisEventActionTime(const Input_AxisEvent* axisEvent, int64_t* actionTime)--><!--Device-Input_Result OH_Input_GetAxisEventActionTime(const Input_AxisEvent* axisEvent, int64_t* actionTime)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int64_t\* actionTime | [out] 出参，返回轴事件发生的时间，表示系统启动运行至今逝去的微秒数，单位为微秒（μs）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若获取轴事件发生的时间成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent或者actionTime为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetAxisEventType()

```c
Input_Result OH_Input_SetAxisEventType(Input_AxisEvent* axisEvent, InputEvent_AxisEventType axisEventType)
```

**描述：**

设置轴事件类型。

<!--Device-Input_Result OH_Input_SetAxisEventType(Input_AxisEvent* axisEvent, InputEvent_AxisEventType axisEventType)--><!--Device-Input_Result OH_Input_SetAxisEventType(Input_AxisEvent* axisEvent, InputEvent_AxisEventType axisEventType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype) axisEventType | [in] 轴事件类型，具体请参考[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若设置轴事件类型成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_GetAxisEventType()

```c
Input_Result OH_Input_GetAxisEventType(const Input_AxisEvent* axisEvent, InputEvent_AxisEventType* axisEventType)
```

**描述：**

获取轴事件类型。

<!--Device-Input_Result OH_Input_GetAxisEventType(const Input_AxisEvent* axisEvent, InputEvent_AxisEventType* axisEventType)--><!--Device-Input_Result OH_Input_GetAxisEventType(const Input_AxisEvent* axisEvent, InputEvent_AxisEventType* axisEventType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)\* axisEventType | [out] 出参，返回轴事件类型，具体请参考[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件类型成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent或者axisEventType为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventSourceType()

```c
Input_Result OH_Input_SetAxisEventSourceType(Input_AxisEvent* axisEvent, InputEvent_SourceType sourceType)
```

**描述：**

设置轴事件源类型。

<!--Device-Input_Result OH_Input_SetAxisEventSourceType(Input_AxisEvent* axisEvent, InputEvent_SourceType sourceType)--><!--Device-Input_Result OH_Input_SetAxisEventSourceType(Input_AxisEvent* axisEvent, InputEvent_SourceType sourceType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_SourceType](capi-oh-input-manager-h.md#inputevent_sourcetype) sourceType | [in] 轴事件源类型，具体请参考[InputEvent_SourceType](capi-oh-input-manager-h.md#inputevent_sourcetype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若设置轴事件源类型成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetAxisEventSourceType()

```c
Input_Result OH_Input_GetAxisEventSourceType(const Input_AxisEvent* axisEvent, InputEvent_SourceType* sourceType)
```

**描述：**

获取轴事件源类型。

<!--Device-Input_Result OH_Input_GetAxisEventSourceType(const Input_AxisEvent* axisEvent, InputEvent_SourceType* sourceType)--><!--Device-Input_Result OH_Input_GetAxisEventSourceType(const Input_AxisEvent* axisEvent, InputEvent_SourceType* sourceType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| [InputEvent_SourceType](capi-oh-input-manager-h.md#inputevent_sourcetype)\* sourceType | [out] 出参，返回轴事件源类型，具体请参考[InputEvent_SourceType](capi-oh-input-manager-h.md#inputevent_sourcetype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若获取轴事件源类型成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent或者sourceType为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetAxisEventWindowId()

```c
Input_Result OH_Input_SetAxisEventWindowId(Input_AxisEvent* axisEvent, int32_t windowId)
```

**描述：**

设置轴事件的窗口ID。

<!--Device-Input_Result OH_Input_SetAxisEventWindowId(Input_AxisEvent* axisEvent, int32_t windowId)--><!--Device-Input_Result OH_Input_SetAxisEventWindowId(Input_AxisEvent* axisEvent, int32_t windowId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t windowId | [in] 轴事件窗口ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若设置轴事件的窗口ID成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetAxisEventWindowId()

```c
Input_Result OH_Input_GetAxisEventWindowId(const Input_AxisEvent* axisEvent, int32_t* windowId)
```

**描述：**

获取轴事件的窗口ID。

<!--Device-Input_Result OH_Input_GetAxisEventWindowId(const Input_AxisEvent* axisEvent, int32_t* windowId)--><!--Device-Input_Result OH_Input_GetAxisEventWindowId(const Input_AxisEvent* axisEvent, int32_t* windowId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t\* windowId | [out] 出参，返回轴事件窗口ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若获取轴事件的窗口ID成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若axisEvent或者windowId为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_SetAxisEventDisplayId()

```c
Input_Result OH_Input_SetAxisEventDisplayId(Input_AxisEvent* axisEvent, int32_t displayId)
```

**描述：**

设置轴事件的屏幕ID。

<!--Device-Input_Result OH_Input_SetAxisEventDisplayId(Input_AxisEvent* axisEvent, int32_t displayId)--><!--Device-Input_Result OH_Input_SetAxisEventDisplayId(Input_AxisEvent* axisEvent, int32_t displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t displayId | [in] 轴事件屏幕ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若设置轴事件的屏幕ID成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetAxisEventDisplayId()

```c
Input_Result OH_Input_GetAxisEventDisplayId(const Input_AxisEvent* axisEvent, int32_t* displayId)
```

**描述：**

获取轴事件的屏幕ID。

<!--Device-Input_Result OH_Input_GetAxisEventDisplayId(const Input_AxisEvent* axisEvent, int32_t* displayId)--><!--Device-Input_Result OH_Input_GetAxisEventDisplayId(const Input_AxisEvent* axisEvent, int32_t* displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t\* displayId | [out] 出参，返回轴事件屏幕ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若获取轴事件的屏幕ID成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若axisEvent或者displayId为NULL，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetAxisEventGlobalX()

```c
Input_Result OH_Input_SetAxisEventGlobalX(struct Input_AxisEvent* axisEvent, int32_t globalX)
```

**描述：**

设置轴事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-Input_Result OH_Input_SetAxisEventGlobalX(struct Input_AxisEvent* axisEvent, int32_t globalX)--><!--Device-Input_Result OH_Input_SetAxisEventGlobalX(struct Input_AxisEvent* axisEvent, int32_t globalX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t globalX | [in] 轴事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示axisEvent是空指针。 |

### OH_Input_GetAxisEventGlobalX()

```c
Input_Result OH_Input_GetAxisEventGlobalX(const Input_AxisEvent* axisEvent, int32_t* globalX)
```

**描述：**

获取轴事件以主屏左上角为原点的全局坐标系的X坐标。

<!--Device-Input_Result OH_Input_GetAxisEventGlobalX(const Input_AxisEvent* axisEvent, int32_t* globalX)--><!--Device-Input_Result OH_Input_GetAxisEventGlobalX(const Input_AxisEvent* axisEvent, int32_t* globalX)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t\* globalX | [out] 轴事件以主屏左上角为原点的全局坐标系的X坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示axisEvent或者globalX是空指针。 |

### OH_Input_SetAxisEventGlobalY()

```c
Input_Result OH_Input_SetAxisEventGlobalY(struct Input_AxisEvent* axisEvent, int32_t globalY)
```

**描述：**

设置轴事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-Input_Result OH_Input_SetAxisEventGlobalY(struct Input_AxisEvent* axisEvent, int32_t globalY)--><!--Device-Input_Result OH_Input_SetAxisEventGlobalY(struct Input_AxisEvent* axisEvent, int32_t globalY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t globalY | [in] 轴事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示axisEvent是空指针。 |

### OH_Input_GetAxisEventGlobalY()

```c
Input_Result OH_Input_GetAxisEventGlobalY(const Input_AxisEvent* axisEvent, int32_t* globalY)
```

**描述：**

获取轴事件以主屏左上角为原点的全局坐标系的Y坐标。

<!--Device-Input_Result OH_Input_GetAxisEventGlobalY(const Input_AxisEvent* axisEvent, int32_t* globalY)--><!--Device-Input_Result OH_Input_GetAxisEventGlobalY(const Input_AxisEvent* axisEvent, int32_t* globalY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\* axisEvent | [in] 轴事件对象，通过[OH_Input_CreateAxisEvent](capi-oh-input-manager-h.md#oh_input_createaxisevent)接口可以创建轴事件对象。 <br>使用完需使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)接口销毁轴事件对象。 |
| int32_t\* globalY | [out] 轴事件以主屏左上角为原点的全局坐标系的Y坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示axisEvent或者globalY是空指针。 |

### OH_Input_AddKeyEventMonitor()

```c
Input_Result OH_Input_AddKeyEventMonitor(Input_KeyEventCallback callback)
```

**描述：**

添加按键事件监听。重复添加只有第一次生效，后续添加请求将被忽略。

<!--Device-Input_Result OH_Input_AddKeyEventMonitor(Input_KeyEventCallback callback)--><!--Device-Input_Result OH_Input_AddKeyEventMonitor(Input_KeyEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING or ohos.permission.INPUT_RECORDING [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_KeyEventCallback](capi-oh-input-manager-h.md#input_keyeventcallback) callback | [in] 回调函数，用于接收按键事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若添加按键事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddMouseEventMonitor()

```c
Input_Result OH_Input_AddMouseEventMonitor(Input_MouseEventCallback callback)
```

**描述：**

添加鼠标事件监听，包含鼠标点击，移动，不包含滚轮事件，滚轮事件归属于轴事件。 <br>应用处于录屏场景时才允许调用该接口，否则调用不生效。

<!--Device-Input_Result OH_Input_AddMouseEventMonitor(Input_MouseEventCallback callback)--><!--Device-Input_Result OH_Input_AddMouseEventMonitor(Input_MouseEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING or ohos.permission.INPUT_RECORDING [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_MouseEventCallback](capi-oh-input-manager-h.md#input_mouseeventcallback) callback | [in] 回调函数，用于接收鼠标事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若添加鼠标事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddTouchEventMonitor()

```c
Input_Result OH_Input_AddTouchEventMonitor(Input_TouchEventCallback callback)
```

**描述：**

添加触屏输入事件监听。

<!--Device-Input_Result OH_Input_AddTouchEventMonitor(Input_TouchEventCallback callback)--><!--Device-Input_Result OH_Input_AddTouchEventMonitor(Input_TouchEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING or ohos.permission.INPUT_RECORDING [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_TouchEventCallback](capi-oh-input-manager-h.md#input_toucheventcallback) callback | [in] 回调函数，用于接收触屏输入事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若添加触屏输入事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddAxisEventMonitorForAll()

```c
Input_Result OH_Input_AddAxisEventMonitorForAll(Input_AxisEventCallback callback)
```

**描述：**

添加所有类型轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。

<!--Device-Input_Result OH_Input_AddAxisEventMonitorForAll(Input_AxisEventCallback callback)--><!--Device-Input_Result OH_Input_AddAxisEventMonitorForAll(Input_AxisEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING or ohos.permission.INPUT_RECORDING [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEventCallback](capi-oh-input-manager-h.md#input_axiseventcallback) callback | [in] 回调函数，用于接收轴事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若添加轴事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddAxisEventMonitor()

```c
Input_Result OH_Input_AddAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)
```

**描述：**

添加指定类型的轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。

<!--Device-Input_Result OH_Input_AddAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)--><!--Device-Input_Result OH_Input_AddAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING or ohos.permission.INPUT_RECORDING [since 26.1.0]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype) axisEventType | [in] 要监听的轴事件类型，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。 |
| [Input_AxisEventCallback](capi-oh-input-manager-h.md#input_axiseventcallback) callback | [in] 回调函数，用于接收指定类型的轴事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若添加轴事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveKeyEventMonitor()

```c
Input_Result OH_Input_RemoveKeyEventMonitor(Input_KeyEventCallback callback)
```

**描述：**

移除按键事件监听。

<!--Device-Input_Result OH_Input_RemoveKeyEventMonitor(Input_KeyEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveKeyEventMonitor(Input_KeyEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING [since 12 - 26.0.1]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_KeyEventCallback](capi-oh-input-manager-h.md#input_keyeventcallback) callback | [in] 指定要被移除的用于按键事件监听的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除按键事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空或者没有被添加监听，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveMouseEventMonitor()

```c
Input_Result OH_Input_RemoveMouseEventMonitor(Input_MouseEventCallback callback)
```

**描述：**

移除鼠标事件监听。

<!--Device-Input_Result OH_Input_RemoveMouseEventMonitor(Input_MouseEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveMouseEventMonitor(Input_MouseEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING [since 12 - 26.0.1]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_MouseEventCallback](capi-oh-input-manager-h.md#input_mouseeventcallback) callback | [in] 指定要被移除的用于鼠标事件监听的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除鼠标事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空或者没有被添加监听，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveTouchEventMonitor()

```c
Input_Result OH_Input_RemoveTouchEventMonitor(Input_TouchEventCallback callback)
```

**描述：**

移除触屏输入事件监听。

<!--Device-Input_Result OH_Input_RemoveTouchEventMonitor(Input_TouchEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveTouchEventMonitor(Input_TouchEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING [since 12 - 26.0.1]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_TouchEventCallback](capi-oh-input-manager-h.md#input_toucheventcallback) callback | [in] 指定要被移除的用于触屏输入事件监听的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除触屏输入事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空或者没有被添加监听，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveAxisEventMonitorForAll()

```c
Input_Result OH_Input_RemoveAxisEventMonitorForAll(Input_AxisEventCallback callback)
```

**描述：**

移除所有类型轴事件监听。

<!--Device-Input_Result OH_Input_RemoveAxisEventMonitorForAll(Input_AxisEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveAxisEventMonitorForAll(Input_AxisEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING [since 12 - 26.0.1]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_AxisEventCallback](capi-oh-input-manager-h.md#input_axiseventcallback) callback | [in] 指定要被移除的用于所有类型轴事件监听的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除轴事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空或者没有被添加监听，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveAxisEventMonitor()

```c
Input_Result OH_Input_RemoveAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)
```

**描述：**

移除指定类型轴事件监听，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。

<!--Device-Input_Result OH_Input_RemoveAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)--><!--Device-Input_Result OH_Input_RemoveAxisEventMonitor(InputEvent_AxisEventType axisEventType, Input_AxisEventCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_MONITORING [since 12 - 26.0.1]

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype) axisEventType | [in] 指定要移除监听的轴事件类型，轴事件类型定义在[InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype)中。 |
| [Input_AxisEventCallback](capi-oh-input-manager-h.md#input_axiseventcallback) callback | [in] 指定要被移除的用于指定类型轴事件监听的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除轴事件监听成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若callback为空或者没有被添加监听，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)；若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddKeyEventInterceptor()

```c
Input_Result OH_Input_AddKeyEventInterceptor(Input_KeyEventCallback callback, Input_InterceptorOptions *option)
```

**描述：**

添加按键事件的拦截，重复添加只有第一次生效，后续添加请求返回错误码[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。仅在应用获焦时拦截按键事件。

<!--Device-Input_Result OH_Input_AddKeyEventInterceptor(Input_KeyEventCallback callback, Input_InterceptorOptions *option)--><!--Device-Input_Result OH_Input_AddKeyEventInterceptor(Input_KeyEventCallback callback, Input_InterceptorOptions *option)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INTERCEPT_INPUT_EVENT

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_KeyEventCallback](capi-oh-input-manager-h.md#input_keyeventcallback) callback | [in] 回调函数，用于接收按键事件。 |
| [Input_InterceptorOptions](capi-input-input-interceptoroptions.md) \*option | [in] option 输入事件拦截的可选项，传null则使用默认值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若添加按键事件的拦截成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)。</li> <li>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> <li>若重复添加拦截器，则返回[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。</li> <li>若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_AddInputEventInterceptor()

```c
Input_Result OH_Input_AddInputEventInterceptor(Input_InterceptorEventCallback *callback, Input_InterceptorOptions *option)
```

**描述：**

添加输入事件拦截，包括鼠标、触屏和轴事件。重复添加只有第一次生效，后续添加请求返回错误码[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。仅命中应用窗口时拦截输入事件。

<!--Device-Input_Result OH_Input_AddInputEventInterceptor(Input_InterceptorEventCallback *callback, Input_InterceptorOptions *option)--><!--Device-Input_Result OH_Input_AddInputEventInterceptor(Input_InterceptorEventCallback *callback, Input_InterceptorOptions *option)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INTERCEPT_INPUT_EVENT

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_InterceptorEventCallback](capi-input-input-interceptoreventcallback.md) \*callback | [in] callback 用于回调输入事件的结构体指针，请参考定义[Input_InterceptorEventCallback](capi-input-input-interceptoreventcallback.md)。 |
| [Input_InterceptorOptions](capi-input-input-interceptoroptions.md) \*option | [in] option 输入事件拦截的可选项，传null则使用默认值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | <ul> <li>若添加输入事件的拦截成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)。</li> <li>若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)。</li> <li>若callback为空，则返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。</li> <li>若重复添加拦截器，则返回[INPUT_REPEAT_INTERCEPTOR](capi-oh-input-manager-h.md#input_result)。</li> <li>若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。</li> </ul> |

### OH_Input_RemoveKeyEventInterceptor()

```c
Input_Result OH_Input_RemoveKeyEventInterceptor(void)
```

**描述：**

移除按键事件拦截。

<!--Device-Input_Result OH_Input_RemoveKeyEventInterceptor(void)--><!--Device-Input_Result OH_Input_RemoveKeyEventInterceptor(void)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INTERCEPT_INPUT_EVENT

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除按键事件拦截成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_RemoveInputEventInterceptor()

```c
Input_Result OH_Input_RemoveInputEventInterceptor(void)
```

**描述：**

移除输入事件拦截，包括鼠标、触屏和轴事件。

<!--Device-Input_Result OH_Input_RemoveInputEventInterceptor(void)--><!--Device-Input_Result OH_Input_RemoveInputEventInterceptor(void)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INTERCEPT_INPUT_EVENT

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | 若移除输入事件拦截成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若权限校验失败，则返回[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)；<br>若服务异常，则返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_GetIntervalSinceLastInput()

```c
Input_Result OH_Input_GetIntervalSinceLastInput(int64_t *timeInterval)
```

**描述：**

获取距离上次系统输入事件的时间间隔。

<!--Device-Input_Result OH_Input_GetIntervalSinceLastInput(int64_t *timeInterval)--><!--Device-Input_Result OH_Input_GetIntervalSinceLastInput(int64_t *timeInterval)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int64_t \*timeInterval | [out] timeInterval 时间间隔，单位为微秒（μs）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetIntervalSinceLastInput 函数返回值。<br>若获取时间间隔成功，则返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若服务异常，返回[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)；若参数错误，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_CreateHotkey()

```c
Input_Hotkey *OH_Input_CreateHotkey(void)
```

**描述：**

创建快捷键对象。通过调用[OH_Input_DestroyHotkey](capi-oh-input-manager-h.md#oh_input_destroyhotkey)销毁快捷键对象。

<!--Device-Input_Hotkey *OH_Input_CreateHotkey(void)--><!--Device-Input_Hotkey *OH_Input_CreateHotkey(void)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Hotkey \*](capi-input-input-hotkey.md) | 如果操作成功，则返回一个[Input_Hotkey](capi-input-input-hotkey.md)指针对象。否则，返回一个空指针，可能的原因是内存分配失败。 |

### OH_Input_DestroyHotkey()

```c
void OH_Input_DestroyHotkey(Input_Hotkey **hotkey)
```

**描述：**

销毁快捷键对象。

<!--Device-void OH_Input_DestroyHotkey(Input_Hotkey **hotkey)--><!--Device-void OH_Input_DestroyHotkey(Input_Hotkey **hotkey)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md) \*\*hotkey | [in] hotkey 快捷键对象的实例。 |

### OH_Input_SetPreKeys()

```c
void OH_Input_SetPreKeys(Input_Hotkey *hotkey, int32_t *preKeys, int32_t size)
```

**描述：**

设置修饰键。

<!--Device-void OH_Input_SetPreKeys(Input_Hotkey *hotkey, int32_t *preKeys, int32_t size)--><!--Device-void OH_Input_SetPreKeys(Input_Hotkey *hotkey, int32_t *preKeys, int32_t size)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md) \*hotkey | [in] hotkey 快捷键对象的实例。 |
| int32_t \*preKeys | [in] preKeys 修饰键列表。 |
| int32_t size | [in] 修饰键个数，取值范围[1, 4]。 |

### OH_Input_GetPreKeys()

```c
Input_Result OH_Input_GetPreKeys(const Input_Hotkey *hotkey, int32_t **preKeys, int32_t *preKeyCount)
```

**描述：**

获取修饰键。

<!--Device-Input_Result OH_Input_GetPreKeys(const Input_Hotkey *hotkey, int32_t **preKeys, int32_t *preKeyCount)--><!--Device-Input_Result OH_Input_GetPreKeys(const Input_Hotkey *hotkey, int32_t **preKeys, int32_t *preKeyCount)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_Hotkey](capi-input-input-hotkey.md) \*hotkey | [in] hotkey 快捷键对象的实例。 |
| int32_t \*\*preKeys | [out] preKeys 返回修饰键列表。 |
| int32_t \*preKeyCount | [out] preKeyCount 返回修饰键个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetPreKeys 函数返回值。<br>若获取成功，返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；若获取失败，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetFinalKey()

```c
void OH_Input_SetFinalKey(Input_Hotkey *hotkey, int32_t finalKey)
```

**描述：**

设置被修饰键。

<!--Device-void OH_Input_SetFinalKey(Input_Hotkey *hotkey, int32_t finalKey)--><!--Device-void OH_Input_SetFinalKey(Input_Hotkey *hotkey, int32_t finalKey)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md) \*hotkey | [in] 快捷键对象的实例。 |
| int32_t finalKey | [in] 被修饰键值，被修饰键值只能是1个。 |

### OH_Input_GetFinalKey()

```c
Input_Result OH_Input_GetFinalKey(const Input_Hotkey *hotkey, int32_t *finalKeyCode)
```

**描述：**

获取被修饰键。

<!--Device-Input_Result OH_Input_GetFinalKey(const Input_Hotkey *hotkey, int32_t *finalKeyCode)--><!--Device-Input_Result OH_Input_GetFinalKey(const Input_Hotkey *hotkey, int32_t *finalKeyCode)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_Hotkey](capi-input-input-hotkey.md) \*hotkey | [in] 快捷键对象的实例。 |
| int32_t \*finalKeyCode | [out] finalKeyCode 返回被修饰键键值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetFinalKey 函数返回值。<br>若获取成功，返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；<br>若获取失败，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_CreateAllSystemHotkeys()

```c
Input_Hotkey **OH_Input_CreateAllSystemHotkeys(int32_t count)
```

**描述：**

创建[Input_Hotkey](capi-input-input-hotkey.md)类型实例的数组。通过调用[OH_Input_GetAllSystemHotkeys](capi-oh-input-manager-h.md#oh_input_getallsystemhotkeys)获取有效的count参数。通过调用 [OH_Input_DestroyAllSystemHotkeys](capi-oh-input-manager-h.md#oh_input_destroyallsystemhotkeys)销毁[Input_Hotkey](capi-input-input-hotkey.md)实例数组并回收内存。

<!--Device-Input_Hotkey **OH_Input_CreateAllSystemHotkeys(int32_t count)--><!--Device-Input_Hotkey **OH_Input_CreateAllSystemHotkeys(int32_t count)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**资源释放：** [OH_Input_DestroyAllSystemHotkeys](#oh_input_destroyallsystemhotkeys)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t count | [in] 创建[Input_Hotkey](capi-input-input-hotkey.md)实例的数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Hotkey \*\*](capi-input-input-hotkey.md) | 如果操作成功，返回创建的[Input_Hotkey](capi-input-input-hotkey.md)实例数组的指针；否则返回空指针，可能的原因是内存分配失败。 |

### OH_Input_DestroyAllSystemHotkeys()

```c
void OH_Input_DestroyAllSystemHotkeys(Input_Hotkey **hotkeys, int32_t count)
```

**描述：**

销毁[Input_Hotkey](capi-input-input-hotkey.md)实例数组并回收内存。

<!--Device-void OH_Input_DestroyAllSystemHotkeys(Input_Hotkey **hotkeys, int32_t count)--><!--Device-void OH_Input_DestroyAllSystemHotkeys(Input_Hotkey **hotkeys, int32_t count)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md) \*\*hotkeys | [in] hotkeys 指向[Input_Hotkey](capi-input-input-hotkey.md)实例数组的双指针。 |
| int32_t count | [in] 销毁[Input_Hotkey](capi-input-input-hotkey.md)实例的数量。 |

### OH_Input_GetAllSystemHotkeys()

```c
Input_Result OH_Input_GetAllSystemHotkeys(Input_Hotkey **hotkey, int32_t *count)
```

**描述：**

获取设置的所有快捷键。

<!--Device-Input_Result OH_Input_GetAllSystemHotkeys(Input_Hotkey **hotkey, int32_t *count)--><!--Device-Input_Result OH_Input_GetAllSystemHotkeys(Input_Hotkey **hotkey, int32_t *count)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md) \*\*hotkey | [out] hotkey 返回[Input_Hotkey](capi-input-input-hotkey.md) 类型实例数组。首次调用可传入NULL，可获取数组长度。 |
| int32_t \*count | [out] count 返回支持快捷键的个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetAllSystemHotkeys 函数返回值。<br>若获取成功，返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；<br>若获取失败，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_SetRepeat()

```c
void OH_Input_SetRepeat(Input_Hotkey* hotkey, bool isRepeat)
```

**描述：**

设置是否上报重复key事件。

<!--Device-void OH_Input_SetRepeat(Input_Hotkey* hotkey, bool isRepeat)--><!--Device-void OH_Input_SetRepeat(Input_Hotkey* hotkey, bool isRepeat)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_Hotkey](capi-input-input-hotkey.md)\* hotkey | [in] 快捷键对象的实例。 |
| bool isRepeat | [in] 是否上报重复key事件。true表示上报，false表示不上报。 |

### OH_Input_GetRepeat()

```c
Input_Result OH_Input_GetRepeat(const Input_Hotkey* hotkey, bool *isRepeat)
```

**描述：**

获取是否上报重复key事件。

<!--Device-Input_Result OH_Input_GetRepeat(const Input_Hotkey* hotkey, bool *isRepeat)--><!--Device-Input_Result OH_Input_GetRepeat(const Input_Hotkey* hotkey, bool *isRepeat)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_Hotkey](capi-input-input-hotkey.md)\* hotkey | [in] 快捷键对象的实例。 |
| bool \*isRepeat | [out] isRepeat 返回Key事件是否重复。true表示重复，false表示不重复。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetRepeat 函数返回值。<br>若获取成功，返回[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)；<br>若获取失败，返回[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)。 |

### OH_Input_AddHotkeyMonitor()

```c
Input_Result OH_Input_AddHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)
```

**描述：**

订阅快捷键事件。 <br>**说明：**<br><br>订阅快捷键事件时，对于preKeys和finalKey有以下约束： <br>1. preKeys：修饰键（包括 Ctrl、Shift 和 Alt）集合，数量范围[1, 4]，无顺序要求。例如，Ctrl+Shift+Esc中，Ctrl+Shift称为修饰键。 <br>2. finalKey：被修饰键，除修饰键和Meta键以外的按键，详细按键介绍请参见[Input_KeyCode](capi-oh-key-code-h.md#input_keycode)。例如，Ctrl+Shift+Esc中，Esc称为被修饰键。

<!--Device-Input_Result OH_Input_AddHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)--><!--Device-Input_Result OH_Input_AddHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_Hotkey](capi-input-input-hotkey.md)\* hotkey | [in] 指定要订阅的快捷键对象。 |
| [Input_HotkeyCallback](capi-oh-input-manager-h.md#input_hotkeycallback) callback | [in] 回调函数，用于回调快捷键事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_AddHotkeyMonitor 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示订阅组合按键成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。<br>[INPUT_OCCUPIED_BY_SYSTEM](capi-oh-input-manager-h.md#input_result) 该快捷键已被系统占用，可以通过接口[OH_Input_GetAllSystemHotkeys](capi-oh-input-manager-h.md#oh_input_getallsystemhotkeys)查询所有的系统快捷键。<br>[INPUT_OCCUPIED_BY_OTHER](capi-oh-input-manager-h.md#input_result) 已被抢占订阅。<br>[INPUT_DEVICE_NOT_SUPPORTED](capi-oh-input-manager-h.md#input_result) 表示不支持该功能。 |

### OH_Input_RemoveHotkeyMonitor()

```c
Input_Result OH_Input_RemoveHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)
```

**描述：**

取消订阅快捷键。

<!--Device-Input_Result OH_Input_RemoveHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)--><!--Device-Input_Result OH_Input_RemoveHotkeyMonitor(const Input_Hotkey* hotkey, Input_HotkeyCallback callback)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Input_Hotkey](capi-input-input-hotkey.md)\* hotkey | [in] 指定要取消订阅的快捷键对象。 |
| [Input_HotkeyCallback](capi-oh-input-manager-h.md#input_hotkeycallback) callback | [in] 回调函数，用于回调快捷键事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_RemoveHotkeyMonitor 函数返回值。<ul> <li>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示取消订阅组合按键成功。</li> <li>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。</li> </ul> |

### OH_Input_GetDeviceIds()

```c
Input_Result OH_Input_GetDeviceIds(int32_t *deviceIds, int32_t inSize, int32_t *outSize)
```

**描述：**

获取所有输入设备的ID列表。

<!--Device-Input_Result OH_Input_GetDeviceIds(int32_t *deviceIds, int32_t inSize, int32_t *outSize)--><!--Device-Input_Result OH_Input_GetDeviceIds(int32_t *deviceIds, int32_t inSize, int32_t *outSize)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t \*deviceIds | [out] deviceIds 保存输入设备ID的列表。 |
| int32_t inSize | [in] 保存输入设备ID列表的大小。 |
| int32_t \*outSize | [out] outSize 输出输入设备ID列表的长度，值小于等于inSize长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceIds或outSize为空指针或inSize小于0。 |

### OH_Input_GetDevice()

```c
Input_Result OH_Input_GetDevice(int32_t deviceId, Input_DeviceInfo **deviceInfo)
```

**描述：**

获取输入设备信息。

<!--Device-Input_Result OH_Input_GetDevice(int32_t deviceId, Input_DeviceInfo **deviceInfo)--><!--Device-Input_Result OH_Input_GetDevice(int32_t deviceId, Input_DeviceInfo **deviceInfo)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t deviceId | [in] 输入设备的唯一标识，同一个物理设备反复插拔或重启，设备ID可能会发生变化。可以通过 [OH_Input_GetDeviceIds](capi-oh-input-manager-h.md#oh_input_getdeviceids)接口查询系统支持的设备ID。 |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*\*deviceInfo | [out] deviceInfo 指向输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo为空指针或deviceId无效。 |

### OH_Input_CreateDeviceInfo()

```c
Input_DeviceInfo* OH_Input_CreateDeviceInfo(void)
```

**描述：**

创建输入设备信息的对象。通过调用[OH_Input_DestroyDeviceInfo](capi-oh-input-manager-h.md#oh_input_destroydeviceinfo)销毁输入设备信息的对象。

<!--Device-Input_DeviceInfo* OH_Input_CreateDeviceInfo(void)--><!--Device-Input_DeviceInfo* OH_Input_CreateDeviceInfo(void)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_DeviceInfo\*](capi-input-input-deviceinfo.md) | 如果操作成功，返回设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)实例的指针。否则返回空指针，可能的原因是分配内存失败。 |

### OH_Input_DestroyDeviceInfo()

```c
void OH_Input_DestroyDeviceInfo(Input_DeviceInfo **deviceInfo)
```

**描述：**

销毁输入设备信息的对象。

<!--Device-void OH_Input_DestroyDeviceInfo(Input_DeviceInfo **deviceInfo)--><!--Device-void OH_Input_DestroyDeviceInfo(Input_DeviceInfo **deviceInfo)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*\*deviceInfo | [in] deviceInfo 设备信息的对象。 |

### OH_Input_GetKeyboardType()

```c
Input_Result OH_Input_GetKeyboardType(int32_t deviceId, int32_t *keyboardType)
```

**描述：**

获取输入设备的键盘类型。

<!--Device-Input_Result OH_Input_GetKeyboardType(int32_t deviceId, int32_t *keyboardType)--><!--Device-Input_Result OH_Input_GetKeyboardType(int32_t deviceId, int32_t *keyboardType)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t deviceId | [in] 输入设备的唯一标识，同一个物理设备反复插拔或重启，设备ID可能会发生变化。 |
| int32_t \*keyboardType | [out] keyboardType 指向输入设备的键盘类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示设备ID为无效值或者keyboardType是空指针。 |

### OH_Input_GetDeviceId()

```c
Input_Result OH_Input_GetDeviceId(Input_DeviceInfo *deviceInfo, int32_t *id)
```

**描述：**

获取输入设备的ID。

<!--Device-Input_Result OH_Input_GetDeviceId(Input_DeviceInfo *deviceInfo, int32_t *id)--><!--Device-Input_Result OH_Input_GetDeviceId(Input_DeviceInfo *deviceInfo, int32_t *id)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| int32_t \*id | [out] id 指向输入设备ID的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者ID是空指针。 |

### OH_Input_GetDeviceName()

```c
Input_Result OH_Input_GetDeviceName(Input_DeviceInfo *deviceInfo, char **name)
```

**描述：**

获取输入设备的名称。

<!--Device-Input_Result OH_Input_GetDeviceName(Input_DeviceInfo *deviceInfo, char **name)--><!--Device-Input_Result OH_Input_GetDeviceName(Input_DeviceInfo *deviceInfo, char **name)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| char \*\*name | [out] name 指向输入设备名称的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者name是空指针。 |

### OH_Input_GetCapabilities()

```c
Input_Result OH_Input_GetCapabilities(Input_DeviceInfo *deviceInfo, int32_t *capabilities)
```

**描述：**

获取有关输入设备能力信息，比如设备是触摸屏、触控板、键盘等。

<!--Device-Input_Result OH_Input_GetCapabilities(Input_DeviceInfo *deviceInfo, int32_t *capabilities)--><!--Device-Input_Result OH_Input_GetCapabilities(Input_DeviceInfo *deviceInfo, int32_t *capabilities)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| int32_t \*capabilities | [out] capabilities 指向输入设备能力信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者capabilities是空指针。 |

### OH_Input_GetDeviceVersion()

```c
Input_Result OH_Input_GetDeviceVersion(Input_DeviceInfo *deviceInfo, int32_t *version)
```

**描述：**

获取输入设备的版本信息。

<!--Device-Input_Result OH_Input_GetDeviceVersion(Input_DeviceInfo *deviceInfo, int32_t *version)--><!--Device-Input_Result OH_Input_GetDeviceVersion(Input_DeviceInfo *deviceInfo, int32_t *version)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| int32_t \*version | [out] version 指向输入设备版本信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者version是空指针。 |

### OH_Input_GetDeviceProduct()

```c
Input_Result OH_Input_GetDeviceProduct(Input_DeviceInfo *deviceInfo, int32_t *product)
```

**描述：**

获取输入设备的产品信息。

<!--Device-Input_Result OH_Input_GetDeviceProduct(Input_DeviceInfo *deviceInfo, int32_t *product)--><!--Device-Input_Result OH_Input_GetDeviceProduct(Input_DeviceInfo *deviceInfo, int32_t *product)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| int32_t \*product | [out] product 指向输入设备产品信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者product是空指针。 |

### OH_Input_GetDeviceVendor()

```c
Input_Result OH_Input_GetDeviceVendor(Input_DeviceInfo *deviceInfo, int32_t *vendor)
```

**描述：**

获取输入设备的厂商信息。

<!--Device-Input_Result OH_Input_GetDeviceVendor(Input_DeviceInfo *deviceInfo, int32_t *vendor)--><!--Device-Input_Result OH_Input_GetDeviceVendor(Input_DeviceInfo *deviceInfo, int32_t *vendor)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| int32_t \*vendor | [out] vendor 指向输入设备厂商信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者vendor是空指针。 |

### OH_Input_GetDeviceAddress()

```c
Input_Result OH_Input_GetDeviceAddress(Input_DeviceInfo *deviceInfo, char **address)
```

**描述：**

获取输入设备的物理地址。

<!--Device-Input_Result OH_Input_GetDeviceAddress(Input_DeviceInfo *deviceInfo, char **address)--><!--Device-Input_Result OH_Input_GetDeviceAddress(Input_DeviceInfo *deviceInfo, char **address)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceInfo](capi-input-input-deviceinfo.md) \*deviceInfo | [in] deviceInfo 输入设备信息[Input_DeviceInfo](capi-input-input-deviceinfo.md)。 |
| char \*\*address | [out] address 指向输入设备物理地址的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | [INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示deviceInfo或者address是空指针。 |

### OH_Input_RegisterDeviceListener()

```c
Input_Result OH_Input_RegisterDeviceListener(Input_DeviceListener* listener)
```

**描述：**

注册设备热插拔的监听器。

<!--Device-Input_Result OH_Input_RegisterDeviceListener(Input_DeviceListener* listener)--><!--Device-Input_Result OH_Input_RegisterDeviceListener(Input_DeviceListener* listener)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceListener](capi-input-input-devicelistener.md)\* listener | [in] 指向设备热插拔监听器[Input_DeviceListener](capi-input-input-devicelistener.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_RegisterDeviceListener 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示注册成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示listener 为NULL。 |

### OH_Input_UnregisterDeviceListener()

```c
Input_Result OH_Input_UnregisterDeviceListener(Input_DeviceListener* listener)
```

**描述：**

取消注册设备热插拔的监听。

<!--Device-Input_Result OH_Input_UnregisterDeviceListener(Input_DeviceListener* listener)--><!--Device-Input_Result OH_Input_UnregisterDeviceListener(Input_DeviceListener* listener)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_DeviceListener](capi-input-input-devicelistener.md)\* listener | [in] 指向设备热插拔监听器[Input_DeviceListener](capi-input-input-devicelistener.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_UnregisterDeviceListener 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示取消注册成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示listener 为 NULL 或者 listener 未被注册。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示由于服务异常调用失败。 |

### OH_Input_UnregisterDeviceListeners()

```c
Input_Result OH_Input_UnregisterDeviceListeners()
```

**描述：**

取消注册所有的设备热插拔的监听。

<!--Device-Input_Result OH_Input_UnregisterDeviceListeners()--><!--Device-Input_Result OH_Input_UnregisterDeviceListeners()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 13

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_UnregisterDeviceListeners 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示调用成功。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示由于服务异常调用失败。 |

### OH_Input_GetFunctionKeyState()

```c
Input_Result OH_Input_GetFunctionKeyState(int32_t keyCode, int32_t *state)
```

**描述：**

获取功能键状态。

<!--Device-Input_Result OH_Input_GetFunctionKeyState(int32_t keyCode, int32_t *state)--><!--Device-Input_Result OH_Input_GetFunctionKeyState(int32_t keyCode, int32_t *state)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t keyCode | [in] 功能键值。目前仅支持CapsLock键，键值为1。 |
| int32_t \*state | [out] state 功能键状态。0表示功能键关闭，1表示功能键打开。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetFunctionKeyState 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示获取状态成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。<br>[INPUT_KEYBOARD_DEVICE_NOT_EXIST](capi-oh-input-manager-h.md#input_result) 表示键盘设备不存在。 |

### OH_Input_QueryMaxTouchPoints()

```c
Input_Result OH_Input_QueryMaxTouchPoints(int32_t *count)
```

**描述：**

查询设备支持的最大触屏报点数。

<!--Device-Input_Result OH_Input_QueryMaxTouchPoints(int32_t *count)--><!--Device-Input_Result OH_Input_QueryMaxTouchPoints(int32_t *count)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t \*count | [out] 设备支持的最大触屏报点数，count取值范围为[0, 10]，-1表示未知数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_QueryMaxTouchPoints 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示查询成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。 |

### OH_Input_GetPointerLocation()

```c
Input_Result OH_Input_GetPointerLocation(int32_t *displayId, double *displayX, double *displayY)
```

**描述：**

获取当前屏幕上鼠标的坐标点。 <br>从API版本26.0.0开始，非焦点应用持有ohos.permission.INPUT_DEVICE_CONFIGURATOR权限，可调用该接口。 <br>从API版本26.1.0开始，在PC设备上，应用不再有焦点或权限要求。

<!--Device-Input_Result OH_Input_GetPointerLocation(int32_t *displayId, double *displayX, double *displayY)--><!--Device-Input_Result OH_Input_GetPointerLocation(int32_t *displayId, double *displayX, double *displayY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t \*displayId | [out] 当前屏幕的屏幕ID。 |
| double \*displayX | [out] 鼠标在当前屏幕的X坐标，单位为像素（px）。 |
| double \*displayY | [out] 鼠标在当前屏幕的Y坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetPointerLocation 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示查询成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数错误。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常。<br>[INPUT_APP_NOT_FOCUSED](capi-oh-input-manager-h.md#input_result) 表示当前应用不是焦点应用。<br>[INPUT_DEVICE_NO_POINTER](capi-oh-input-manager-h.md#input_result) 表示无鼠标类输入外设。 |

### OH_Input_CursorInfo_Create()

```c
struct Input_CursorInfo* OH_Input_CursorInfo_Create()
```

**描述：**

创建鼠标光标信息对象。通过调用[OH_Input_CursorInfo_Destroy](capi-oh-input-manager-h.md#oh_input_cursorinfo_destroy)销毁鼠标光标信息对象。

<!--Device-struct Input_CursorInfo* OH_Input_CursorInfo_Create()--><!--Device-struct Input_CursorInfo* OH_Input_CursorInfo_Create()-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct Input_CursorInfo\*](capi-input-input-cursorinfo.md) | 创建成功返回一个[Input_CursorInfo](capi-input-input-cursorinfo.md)对象，否则返回空指针，可能原因是内存分配失败。 |

### OH_Input_CursorInfo_Destroy()

```c
void OH_Input_CursorInfo_Destroy(Input_CursorInfo** cursorInfo)
```

**描述：**

销毁鼠标光标信息对象。

<!--Device-void OH_Input_CursorInfo_Destroy(Input_CursorInfo** cursorInfo)--><!--Device-void OH_Input_CursorInfo_Destroy(Input_CursorInfo** cursorInfo)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\*\* cursorInfo | [in] 鼠标光标信息对象。 |

### OH_Input_CursorInfo_IsVisible()

```c
Input_Result OH_Input_CursorInfo_IsVisible(Input_CursorInfo* cursorInfo, bool* visible)
```

**描述：**

获取指定鼠标光标信息对象对应的光标显示状态。

<!--Device-Input_Result OH_Input_CursorInfo_IsVisible(Input_CursorInfo* cursorInfo, bool* visible)--><!--Device-Input_Result OH_Input_CursorInfo_IsVisible(Input_CursorInfo* cursorInfo, bool* visible)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [in] 指定鼠标光标信息对象。可以通过[OH_Input_GetMouseEventCursorInfo](capi-oh-input-manager-h.md#oh_input_getmouseeventcursorinfo)查询指定鼠标事件的鼠标光标信息、或通过 [OH_Input_GetCursorInfo](capi-oh-input-manager-h.md#oh_input_getcursorinfo)接口查询当前的鼠标光标信息。 |
| bool\* visible | [in] 鼠标光标显示或隐藏状态。true代表显示状态，false代表隐藏状态。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CursorInfo_IsVisible 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_CursorInfo_GetStyle()

```c
Input_Result OH_Input_CursorInfo_GetStyle(Input_CursorInfo* cursorInfo, Input_PointerStyle* style)
```

**描述：**

获取指定鼠标光标信息对象对应的光标样式。

<!--Device-Input_Result OH_Input_CursorInfo_GetStyle(Input_CursorInfo* cursorInfo, Input_PointerStyle* style)--><!--Device-Input_Result OH_Input_CursorInfo_GetStyle(Input_CursorInfo* cursorInfo, Input_PointerStyle* style)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [in] 指定鼠标光标信息对象。可以通过[OH_Input_GetMouseEventCursorInfo](capi-oh-input-manager-h.md#oh_input_getmouseeventcursorinfo)查询指定鼠标事件的鼠标光标信息、或通过 [OH_Input_GetCursorInfo](capi-oh-input-manager-h.md#oh_input_getcursorinfo)接口查询当前的鼠标光标信息。 |
| [Input_PointerStyle](capi-oh-pointer-style-h.md#input_pointerstyle)\* style | [in] 鼠标光标信息的光标样式枚举，具体请参考[Input_PointerStyle](capi-oh-pointer-style-h.md#input_pointerstyle)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CursorInfo_GetStyle 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败或者光标不可见。 |

### OH_Input_CursorInfo_GetSizeLevel()

```c
Input_Result OH_Input_CursorInfo_GetSizeLevel(Input_CursorInfo* cursorInfo, int32_t* sizeLevel)
```

**描述：**

获取指定鼠标光标信息对象对应的光标大小档位。

<!--Device-Input_Result OH_Input_CursorInfo_GetSizeLevel(Input_CursorInfo* cursorInfo, int32_t* sizeLevel)--><!--Device-Input_Result OH_Input_CursorInfo_GetSizeLevel(Input_CursorInfo* cursorInfo, int32_t* sizeLevel)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [in] 指定鼠标光标信息对象。可以通过[OH_Input_GetMouseEventCursorInfo](capi-oh-input-manager-h.md#oh_input_getmouseeventcursorinfo)查询指定鼠标事件的鼠标光标信息、或通过 [OH_Input_GetCursorInfo](capi-oh-input-manager-h.md#oh_input_getcursorinfo)接口查询当前的鼠标光标信息。 |
| int32_t\* sizeLevel | [in] 鼠标光标信息的光标大小档位。取值范围为整数[1, 7]，数值越大则光标越大。应用自定义光标 [DEVELOPER_DEFINED_ICON](capi-oh-pointer-style-h.md#input_pointerstyle)请以实际位图大小为准。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CursorInfo_GetSizeLevel 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败或者光标不可见。 |

### OH_Input_CursorInfo_GetColor()

```c
Input_Result OH_Input_CursorInfo_GetColor(Input_CursorInfo* cursorInfo, uint32_t* color)
```

**描述：**

获取指定鼠标光标信息对象对应的光标颜色，使用32位ARGB整数表示。

<!--Device-Input_Result OH_Input_CursorInfo_GetColor(Input_CursorInfo* cursorInfo, uint32_t* color)--><!--Device-Input_Result OH_Input_CursorInfo_GetColor(Input_CursorInfo* cursorInfo, uint32_t* color)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [in] 指定鼠标光标信息对象。可以通过[OH_Input_GetMouseEventCursorInfo](capi-oh-input-manager-h.md#oh_input_getmouseeventcursorinfo)查询指定鼠标事件的鼠标光标信息、或通过 [OH_Input_GetCursorInfo](capi-oh-input-manager-h.md#oh_input_getcursorinfo)接口查询当前的鼠标光标信息。 |
| uint32_t\* color | [in] 鼠标光标信息的光标颜色，使用32位ARGB整数表示。应用自定义光标[DEVELOPER_DEFINED_ICON](capi-oh-pointer-style-h.md#input_pointerstyle)请以实际位图颜色为准。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CursorInfo_GetColor 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败或者光标不可见。 |

### OH_Input_GetMouseEventCursorInfo()

```c
Input_Result OH_Input_GetMouseEventCursorInfo(const struct Input_MouseEvent* mouseEvent, Input_CursorInfo* cursorInfo)
```

**描述：**

获取鼠标事件的鼠标光标信息，包括光标显示状态、光标样式、光标大小档位、光标颜色。

<!--Device-Input_Result OH_Input_GetMouseEventCursorInfo(const struct Input_MouseEvent* mouseEvent, Input_CursorInfo* cursorInfo)--><!--Device-Input_Result OH_Input_GetMouseEventCursorInfo(const struct Input_MouseEvent* mouseEvent, Input_CursorInfo* cursorInfo)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const struct Input_MouseEvent](capi-input-input-mouseevent.md)\* mouseEvent | [in] 鼠标事件对象。可以通过[OH_Input_AddMouseEventMonitor](capi-oh-input-manager-h.md#oh_input_addmouseeventmonitor)或者 [OH_Input_AddInputEventInterceptor](capi-oh-input-manager-h.md#oh_input_addinputeventinterceptor)接口的回调函数中获取鼠标事件对象。 |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [out] 鼠标光标信息对象，可以通过[OH_Input_CursorInfo_Create](capi-oh-input-manager-h.md#oh_input_cursorinfo_create)接口创建鼠标光标信息对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetMouseEventCursorInfo 函数返回值：<ul> <li>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。</li> <li>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。</li> </ul> |

### OH_Input_GetCursorInfo()

```c
Input_Result OH_Input_GetCursorInfo(Input_CursorInfo* cursorInfo, OH_PixelmapNative** pixelmap)
```

**描述：**

查询当前鼠标光标信息，包括光标显示状态、光标样式、光标大小档位、光标颜色。如果pixelmap参数非空，且光标样式为[DEVELOPER_DEFINED_ICON](capi-oh-pointer-style-h.md#input_pointerstyle)， 则会同时返回光标的PixelMap位图对象。

<!--Device-Input_Result OH_Input_GetCursorInfo(Input_CursorInfo* cursorInfo, OH_PixelmapNative** pixelmap)--><!--Device-Input_Result OH_Input_GetCursorInfo(Input_CursorInfo* cursorInfo, OH_PixelmapNative** pixelmap)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorInfo](capi-input-input-cursorinfo.md)\* cursorInfo | [out] 鼠标光标信息对象，可以通过[OH_Input_CursorInfo_Create](capi-oh-input-manager-h.md#oh_input_cursorinfo_create)接口创建鼠标光标信息对象。 |
| [OH_PixelmapNative](capi-input-oh-pixelmapnative.md)\*\* pixelmap | [out] PixelMap位图对象，如果该参数非空且光标为应用自定义，则会返回光标的PixelMap位图对象，否则不返回PixelMap位图对象。首先通过 [OH_PixelmapInitializationOptions_Create](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapinitializationoptions_create)接口创建OH_PixelmapInitializationOptions对象，然后调用 [OH_PixelmapInitializationOptions_SetWidth](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapinitializationoptions_setwidth)接口设置大于0的宽度，调用 [OH_PixelmapInitializationOptions_SetHeight](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapinitializationoptions_setheight)接口设置大于0的高度，最后以该 OH_PixelmapInitializationOptions对象作为入参调用 [OH_PixelmapNative_CreateEmptyPixelmap](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapnative_createemptypixelmap) 接口创建PixelMap位图对象。 <br>使用完需要先调用[OH_PixelmapNative_Release](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapnative_release)接口释放PixelMap位图对象，然后调用 [OH_PixelmapNative_Destroy](../../apis-image-kit/c-apis/capi-pixelmap-native-h.md#oh_pixelmapnative_destroy) 接口销毁PixelMap位图对象。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetCursorInfo 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_SetPointerVisible()

```c
Input_Result OH_Input_SetPointerVisible(bool visible)
```

**描述：**

设置当前窗口的鼠标光标的显示或隐藏状态。

<!--Device-Input_Result OH_Input_SetPointerVisible(bool visible)--><!--Device-Input_Result OH_Input_SetPointerVisible(bool visible)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool visible | [in] 鼠标光标是否显示。true表示显示，false表示不显示。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_SetPointerVisible 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_DEVICE_NOT_SUPPORTED](capi-oh-input-manager-h.md#input_result) 表示设备不支持。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_GetPointerStyle()

```c
Input_Result OH_Input_GetPointerStyle(int32_t windowId, int32_t *pointerStyle)
```

**描述：**

获取指定窗口的鼠标光标样式。此接口仅支持获取本应用进程内窗口的鼠标光标样式。

<!--Device-Input_Result OH_Input_GetPointerStyle(int32_t windowId, int32_t *pointerStyle)--><!--Device-Input_Result OH_Input_GetPointerStyle(int32_t windowId, int32_t *pointerStyle)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | [in] 窗口ID。取值范围为大于等于-1的整数，取值为-1时表示全局窗口。 <br>仅支持传入当前窗口和全局窗口的ID，传入其他ID返回全局窗口的默认光标样式。 |
| int32_t \*pointerStyle | [out] 鼠标光标样式，取值为[Input_PointerStyle](capi-oh-pointer-style-h.md#input_pointerstyle)的枚举值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_GetPointerStyle 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_SetPointerStyle()

```c
Input_Result OH_Input_SetPointerStyle(int32_t windowId, int32_t pointerStyle)
```

**描述：**

设置指定窗口的鼠标光标样式。此接口仅支持设置本应用进程内窗口的鼠标光标样式。

<!--Device-Input_Result OH_Input_SetPointerStyle(int32_t windowId, int32_t pointerStyle)--><!--Device-Input_Result OH_Input_SetPointerStyle(int32_t windowId, int32_t pointerStyle)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | [in] 窗口ID。取值范围为大于等于0的整数。 <br>仅支持传入当前窗口的光标样式，传入其他窗口ID本接口可以运行成功但设置不生效。 |
| int32_t pointerStyle | [in] 鼠标光标样式，取值为[Input_PointerStyle](capi-oh-pointer-style-h.md#input_pointerstyle)的枚举值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_SetPointerStyle 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_CustomCursor_Create()

```c
Input_CustomCursor* OH_Input_CustomCursor_Create(OH_PixelmapNative* pixelMap, int32_t anchorX, int32_t anchorY)
```

**描述：**

创建自定义鼠标光标资源对象。通过调用[OH_Input_CustomCursor_Destroy](capi-oh-input-manager-h.md#oh_input_customcursor_destroy)销毁自定义鼠标光标资源对象。

<!--Device-Input_CustomCursor* OH_Input_CustomCursor_Create(OH_PixelmapNative* pixelMap, int32_t anchorX, int32_t anchorY)--><!--Device-Input_CustomCursor* OH_Input_CustomCursor_Create(OH_PixelmapNative* pixelMap, int32_t anchorX, int32_t anchorY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**资源释放：** [OH_Input_CustomCursor_Destroy](#oh_input_customcursor_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PixelmapNative](capi-input-oh-pixelmapnative.md)\* pixelMap | [in] [OH_PixelmapNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-pixelmapnative.md)自定义鼠标光标像素图。最小限制为资源图本身的最小限制。最大限制为256 x 256px。 |
| int32_t anchorX | [in] 自定义鼠标光标焦点的水平坐标。该坐标受自定义鼠标光标大小的限制。最小值为0，最大值为资源图的宽度最大值，单位为像素（px）。 |
| int32_t anchorY | [in] 自定义鼠标光标焦点的垂直坐标。该坐标受自定义鼠标光标大小的限制。最小值为0，最大值为资源图的高度最大值，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_CustomCursor\*](capi-input-input-customcursor.md) | [Input_CustomCursor](capi-input-input-customcursor.md)对象。操作成功时返回自定义鼠标光标资源对象的指针。异常时返回空指针。 |

### OH_Input_CustomCursor_Destroy()

```c
void OH_Input_CustomCursor_Destroy(Input_CustomCursor** customCursor)
```

**描述：**

销毁自定义鼠标光标资源对象。

<!--Device-void OH_Input_CustomCursor_Destroy(Input_CustomCursor** customCursor)--><!--Device-void OH_Input_CustomCursor_Destroy(Input_CustomCursor** customCursor)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CustomCursor](capi-input-input-customcursor.md)\*\* customCursor | [in] 自定义鼠标光标资源[Input_CustomCursor](capi-input-input-customcursor.md)。 |

### OH_Input_CustomCursor_GetPixelMap()

```c
Input_Result OH_Input_CustomCursor_GetPixelMap(Input_CustomCursor* customCursor, OH_PixelmapNative** pixelMap)
```

**描述：**

获取指定自定义鼠标光标资源的自定义鼠标光标像素图。

<!--Device-Input_Result OH_Input_CustomCursor_GetPixelMap(Input_CustomCursor* customCursor, OH_PixelmapNative** pixelMap)--><!--Device-Input_Result OH_Input_CustomCursor_GetPixelMap(Input_CustomCursor* customCursor, OH_PixelmapNative** pixelMap)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CustomCursor](capi-input-input-customcursor.md)\* customCursor | [in] 自定义鼠标光标资源[Input_CustomCursor](capi-input-input-customcursor.md)。 |
| [OH_PixelmapNative](capi-input-oh-pixelmapnative.md)\*\* pixelMap | [in] [OH_PixelmapNative](../../apis-image-kit/c-apis/capi-image-nativemodule-oh-pixelmapnative.md)自定义鼠标光标像素图。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CustomCursor_GetPixelMap 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_CustomCursor_GetAnchor()

```c
Input_Result OH_Input_CustomCursor_GetAnchor(Input_CustomCursor* customCursor, int32_t* anchorX, int32_t* anchorY)
```

**描述：**

获取指定自定义鼠标光标资源的焦点坐标。

<!--Device-Input_Result OH_Input_CustomCursor_GetAnchor(Input_CustomCursor* customCursor, int32_t* anchorX, int32_t* anchorY)--><!--Device-Input_Result OH_Input_CustomCursor_GetAnchor(Input_CustomCursor* customCursor, int32_t* anchorX, int32_t* anchorY)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CustomCursor](capi-input-input-customcursor.md)\* customCursor | [in] 自定义鼠标光标资源[Input_CustomCursor](capi-input-input-customcursor.md)。 |
| int32_t\* anchorX | [in] 自定义鼠标光标资源的焦点水平坐标，单位为像素（px）。 |
| int32_t\* anchorY | [in] 自定义鼠标光标资源的焦点垂直坐标，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CustomCursor_GetAnchor 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_CursorConfig_Create()

```c
Input_CursorConfig* OH_Input_CursorConfig_Create(bool followSystem)
```

**描述：**

创建自定义鼠标光标配置对象。通过调用[OH_Input_CursorConfig_Destroy](capi-oh-input-manager-h.md#oh_input_cursorconfig_destroy)销毁自定义鼠标光标配置对象。

<!--Device-Input_CursorConfig* OH_Input_CursorConfig_Create(bool followSystem)--><!--Device-Input_CursorConfig* OH_Input_CursorConfig_Create(bool followSystem)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**资源释放：** [OH_Input_CursorConfig_Destroy](#oh_input_cursorconfig_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool followSystem | [in] 是否根据系统设置调整鼠标光标大小。false表示使用自定义鼠标光标样式大小，true表示根据系统设置调整鼠标光标大小，可调整范围为：[光标资源图大小, 256×256]，单位为像素（px）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_CursorConfig\*](capi-input-input-cursorconfig.md) | 自定义鼠标光标配置[Input_CursorConfig](capi-input-input-cursorconfig.md)对象。 |

### OH_Input_CursorConfig_Destroy()

```c
void OH_Input_CursorConfig_Destroy(Input_CursorConfig** cursorConfig)
```

**描述：**

销毁自定义鼠标光标配置对象。

<!--Device-void OH_Input_CursorConfig_Destroy(Input_CursorConfig** cursorConfig)--><!--Device-void OH_Input_CursorConfig_Destroy(Input_CursorConfig** cursorConfig)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorConfig](capi-input-input-cursorconfig.md)\*\* cursorConfig | [in] 自定义鼠标光标配置[Input_CursorConfig](capi-input-input-cursorconfig.md)对象。 |

### OH_Input_CursorConfig_IsFollowSystem()

```c
Input_Result OH_Input_CursorConfig_IsFollowSystem(Input_CursorConfig *cursorConfig, bool *followSystem)
```

**描述：**

查询自定义鼠标光标配置是否跟随系统设置调整光标大小。

<!--Device-Input_Result OH_Input_CursorConfig_IsFollowSystem(Input_CursorConfig *cursorConfig, bool *followSystem)--><!--Device-Input_Result OH_Input_CursorConfig_IsFollowSystem(Input_CursorConfig *cursorConfig, bool *followSystem)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Input_CursorConfig](capi-input-input-cursorconfig.md) \*cursorConfig | [in] 自定义鼠标光标配置[Input_CursorConfig](capi-input-input-cursorconfig.md)。 |
| bool \*followSystem | [in] 是否根据系统设置调整光标大小，取值为true表示根据系统设置调整鼠标光标大小，取值为false表示使用自定义鼠标光标样式大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_CursorConfig_IsFollowSystem 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。 |

### OH_Input_SetCustomCursor()

```c
Input_Result OH_Input_SetCustomCursor(int32_t windowId, Input_CustomCursor* customCursor, Input_CursorConfig* cursorConfig)
```

**描述：**

设置自定义鼠标光标样式。 <br>应用窗口布局改变、热区切换、页面跳转、光标移出再回到窗口、光标在窗口不同区域移动，以上场景可能导致光标切换回系统样式，需要开发者重新设置光标样式。此接口仅支持设置本应用进程内窗口的自定义鼠标光标样式。

<!--Device-Input_Result OH_Input_SetCustomCursor(int32_t windowId, Input_CustomCursor* customCursor, Input_CursorConfig* cursorConfig)--><!--Device-Input_Result OH_Input_SetCustomCursor(int32_t windowId, Input_CustomCursor* customCursor, Input_CursorConfig* cursorConfig)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t windowId | [in] 窗口ID。取值范围为大于等于0的整数，仅支持传入当前窗口的光标样式。 |
| [Input_CustomCursor](capi-input-input-customcursor.md)\* customCursor | [in] 自定义鼠标光标资源[Input_CustomCursor](capi-input-input-customcursor.md)。 |
| [Input_CursorConfig](capi-input-input-cursorconfig.md)\* cursorConfig | [in] 自定义鼠标光标配置[Input_CursorConfig](capi-input-input-cursorconfig.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_SetCustomCursor 函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 表示操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 表示参数检查失败。<br>[INPUT_INVALID_WINDOWID](capi-oh-input-manager-h.md#input_result) 表示窗口ID无效。<br>[INPUT_DEVICE_NOT_SUPPORTED](capi-oh-input-manager-h.md#input_result) 表示设备不支持。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 表示服务异常，请重试。 |

### OH_Input_BindInputDeviceToDisplay()

```c
Input_Result OH_Input_BindInputDeviceToDisplay(int32_t inputDeviceId, int32_t displayId)
```

**描述：**

绑定指定输入设备到指定屏幕。

<!--Device-Input_Result OH_Input_BindInputDeviceToDisplay(int32_t inputDeviceId, int32_t displayId)--><!--Device-Input_Result OH_Input_BindInputDeviceToDisplay(int32_t inputDeviceId, int32_t displayId)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.INPUT_DEVICE_CONFIGURATOR

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t inputDeviceId | [in] 指定输入设备的设备ID。 |
| int32_t displayId | [in] 指定屏幕的屏幕ID。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_BindInputDeviceToDisplay函数返回值：<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result)表示操作成功。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result)表示权限校验失败。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result)表示参数检查失败（输入设备不存在，显示屏设备不存在，或者输入设备不是手写笔设备）。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result)表示服务异常，请重试。 |

### OH_Input_EventHandler_OnEventFunc()

```c
typedef const OH_Input_Event* (*OH_Input_EventHandler_OnEventFunc)(OH_Input_EventHandler* handler, const OH_Input_Event* event)
```

**描述：**

定义handler接收到输入事件时调用的函数。

<!--Device-typedef const OH_Input_Event* (*OH_Input_EventHandler_OnEventFunc)(OH_Input_EventHandler* handler, const OH_Input_Event* event)--><!--Device-typedef const OH_Input_Event* (*OH_Input_EventHandler_OnEventFunc)(OH_Input_EventHandler* handler, const OH_Input_Event* event)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] 接收事件的handler对象。 |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] 传入的事件，始终为非NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [const OH_Input_Event\*](capi-input-oh-input-event.md) | 返回该事件表示将其传递给后续处理，返回NULL表示拦截该事件。 |

### OH_Input_EventHandler_OnDisabledFunc()

```c
typedef void (*OH_Input_EventHandler_OnDisabledFunc)(OH_Input_EventHandler* handler)
```

**描述：**

定义handler禁用时调用的函数。当调用此函数时， handler已经被禁用，输入事件不再被拦截。

<!--Device-typedef void (*OH_Input_EventHandler_OnDisabledFunc)(OH_Input_EventHandler* handler)--><!--Device-typedef void (*OH_Input_EventHandler_OnDisabledFunc)(OH_Input_EventHandler* handler)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] 禁用的handler。 |

### OH_Input_EventHandler_Create()

```c
Input_Result OH_Input_EventHandler_Create(OH_Input_EventTypeMask mask, OH_Input_EventHandler_OnEventFunc onEventFunc, OH_Input_EventHandler_OnDisabledFunc onDisabledFunc, OH_Input_EventHandler** handler)
```

**描述：**

创建输入事件handler。

<!--Device-Input_Result OH_Input_EventHandler_Create(OH_Input_EventTypeMask mask, OH_Input_EventHandler_OnEventFunc onEventFunc, OH_Input_EventHandler_OnDisabledFunc onDisabledFunc, OH_Input_EventHandler** handler)--><!--Device-Input_Result OH_Input_EventHandler_Create(OH_Input_EventTypeMask mask, OH_Input_EventHandler_OnEventFunc onEventFunc, OH_Input_EventHandler_OnDisabledFunc onDisabledFunc, OH_Input_EventHandler** handler)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.HOOK_INPUT_EVENT

**起始版本：** 26.1.0

**资源释放：** [OH_Input_EventHandler_Destroy](#oh_input_eventhandler_destroy)

**参数：**

| 参数项 | 描述 |
| -- | -- |
| OH_Input_EventTypeMask mask | [in] 指定要观测的输入事件类型的位掩码。 请参见OH_Input_EventTypeMask。 |
| [OH_Input_EventHandler_OnEventFunc](capi-oh-input-manager-h.md#oh_input_eventhandler_oneventfunc) onEventFunc | [in] 接收到观测事件时调用的函数。 请参见[OH_Input_EventHandler_OnEventFunc](capi-oh-input-manager-h.md#oh_input_eventhandler_oneventfunc)。 |
| [OH_Input_EventHandler_OnDisabledFunc](capi-oh-input-manager-h.md#oh_input_eventhandler_ondisabledfunc) onDisabledFunc | [in] 当handler因超时而被禁用时调用的函数， 请参见[OH_Input_EventHandler_OnDisabledFunc](capi-oh-input-manager-h.md#oh_input_eventhandler_ondisabledfunc)。 |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\*\* handler | [out] 指向[OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)对象的指针。成功时， handler指向新创建的handler。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_EventHandler_Create 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 创建handler成功。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 权限校验失败。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：mask为0、onEventFunc为NULL、onDisabledFunc为NULL、handler为NULL，或mask包含不支持的位。<br>[INPUT_DEVICE_NOT_SUPPORTED](capi-oh-input-manager-h.md#input_result) 功能不支持。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 输入服务异常，请重试。 |

### OH_Input_EventHandler_Destroy()

```c
void OH_Input_EventHandler_Destroy(OH_Input_EventHandler* handler)
```

**描述：**

销毁输入事件的handler并释放资源。

<!--Device-void OH_Input_EventHandler_Destroy(OH_Input_EventHandler* handler)--><!--Device-void OH_Input_EventHandler_Destroy(OH_Input_EventHandler* handler)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] 要销毁的[OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)对象。 传入NULL时不执行任何操作。 |

### OH_Input_EventHandler_Enable()

```c
Input_Result OH_Input_EventHandler_Enable(OH_Input_EventHandler* handler, bool enable)
```

**描述：**

启用或禁用输入事件handler。每个进程只允许启用一个handler。

<!--Device-Input_Result OH_Input_EventHandler_Enable(OH_Input_EventHandler* handler, bool enable)--><!--Device-Input_Result OH_Input_EventHandler_Enable(OH_Input_EventHandler* handler, bool enable)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**需要权限：** ohos.permission.HOOK_INPUT_EVENT

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)对象。 |
| bool enable | [in] 是否启用handler。true表示启用handler， false表示禁用handler。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_EventHandler_Enable 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：handler为NULL。<br>[INPUT_PERMISSION_DENIED](capi-oh-input-manager-h.md#input_result) 权限校验失败。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 输入服务异常，请重试。<br>[INPUT_REPEAT_HANDLER](capi-oh-input-manager-h.md#input_result) 该进程内已存在handler。 |

### OH_Input_EventHandler_IsEnabled()

```c
Input_Result OH_Input_EventHandler_IsEnabled(const OH_Input_EventHandler* handler, bool* enabled)
```

**描述：**

查询是否启用了handler。

<!--Device-Input_Result OH_Input_EventHandler_IsEnabled(const OH_Input_EventHandler* handler, bool* enabled)--><!--Device-Input_Result OH_Input_EventHandler_IsEnabled(const OH_Input_EventHandler* handler, bool* enabled)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)对象。 |
| bool\* enabled | [out] 指针类型，指向启用状态。true表示handler已启用， false表示handler已禁用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_EventHandler_IsEnabled 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：handler为NULL或enabled为NULL。<br>[INPUT_SERVICE_EXCEPTION](capi-oh-input-manager-h.md#input_result) 输入服务异常，请重试。 |

### OH_Input_EventHandler_GetMask()

```c
Input_Result OH_Input_EventHandler_GetMask(const OH_Input_EventHandler* handler, OH_Input_EventTypeMask* mask)
```

**描述：**

查询输入事件handler的事件类型掩码。

<!--Device-Input_Result OH_Input_EventHandler_GetMask(const OH_Input_EventHandler* handler, OH_Input_EventTypeMask* mask)--><!--Device-Input_Result OH_Input_EventHandler_GetMask(const OH_Input_EventHandler* handler, OH_Input_EventTypeMask* mask)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)\* handler | [in] [OH_Input_EventHandler](capi-input-oh-input-eventhandler.md)对象。 |
| OH_Input_EventTypeMask\* mask | [out] 指向事件类型掩码的指针。成功时，其值为传入 [OH_Input_EventHandler_Create](capi-oh-input-manager-h.md#oh_input_eventhandler_create)的值，参考OH_Input_EventTypeMask。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_EventHandler_GetMask 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：handler为NULL或mask为NULL。 |

### OH_Input_Event_GetType()

```c
Input_Result OH_Input_Event_GetType(const OH_Input_Event* event, OH_Input_EventType* type)
```

**描述：**

获取输入事件的类型。

<!--Device-Input_Result OH_Input_Event_GetType(const OH_Input_Event* event, OH_Input_EventType* type)--><!--Device-Input_Result OH_Input_Event_GetType(const OH_Input_Event* event, OH_Input_EventType* type)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] [OH_Input_Event](capi-input-oh-input-event.md)对象。 |
| [OH_Input_EventType](capi-oh-input-manager-h.md#oh_input_eventtype)\* type | [out] 指向事件类型的指针，参考[OH_Input_EventType](capi-oh-input-manager-h.md#oh_input_eventtype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_Event_GetType 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：event为NULL或type为NULL。 |

### OH_Input_Event_AsKeyEvent()

```c
Input_Result OH_Input_Event_AsKeyEvent(const OH_Input_Event* event, const Input_KeyEvent** keyEvent)
```

**描述：**

从输入事件中获取只读的[Input_KeyEvent](capi-input-input-keyevent.md)。 仅在事件类型为[OH_INPUT_EVENT_KEY](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyKeyEvent](capi-oh-input-manager-h.md#oh_input_destroykeyevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetKeyEventKeyCode](capi-oh-input-manager-h.md#oh_input_getkeyeventkeycode)）读取按键事件字段。

<!--Device-Input_Result OH_Input_Event_AsKeyEvent(const OH_Input_Event* event, const Input_KeyEvent** keyEvent)--><!--Device-Input_Result OH_Input_Event_AsKeyEvent(const OH_Input_Event* event, const Input_KeyEvent** keyEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] 在handler函数中获取的[OH_Input_Event](capi-input-oh-input-event.md)对象。 |
| [const Input_KeyEvent](capi-input-input-keyevent.md)\*\* keyEvent | [out] 指向[Input_KeyEvent](capi-input-input-keyevent.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_Event_AsKeyEvent 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：event为NULL、keyEvent为NULL，或事件类型不是[OH_INPUT_EVENT_KEY](capi-oh-input-manager-h.md#oh_input_eventtype)。 |

### OH_Input_Event_AsMouseEvent()

```c
Input_Result OH_Input_Event_AsMouseEvent(const OH_Input_Event* event, const Input_MouseEvent** mouseEvent)
```

**描述：**

从输入事件中获取只读的[Input_MouseEvent](capi-input-input-mouseevent.md)。 仅在事件类型为[OH_INPUT_EVENT_MOUSE](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyMouseEvent](capi-oh-input-manager-h.md#oh_input_destroymouseevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetMouseEventAction](capi-oh-input-manager-h.md#oh_input_getmouseeventaction)）读取鼠标事件字段。

<!--Device-Input_Result OH_Input_Event_AsMouseEvent(const OH_Input_Event* event, const Input_MouseEvent** mouseEvent)--><!--Device-Input_Result OH_Input_Event_AsMouseEvent(const OH_Input_Event* event, const Input_MouseEvent** mouseEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] 在handler函数中获取的[OH_Input_Event](capi-input-oh-input-event.md)对象。 |
| [const Input_MouseEvent](capi-input-input-mouseevent.md)\*\* mouseEvent | [out] 指向[Input_MouseEvent](capi-input-input-mouseevent.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_Event_AsMouseEvent 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：event为NULL、mouseEvent为NULL，或事件类型不是[OH_INPUT_EVENT_MOUSE](capi-oh-input-manager-h.md#oh_input_eventtype)。 |

### OH_Input_Event_AsTouchEvent()

```c
Input_Result OH_Input_Event_AsTouchEvent(const OH_Input_Event* event, const Input_TouchEvent** touchEvent)
```

**描述：**

从输入事件中获取只读的[Input_TouchEvent](capi-input-input-touchevent.md)。 仅在事件类型为[OH_INPUT_EVENT_TOUCH](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyTouchEvent](capi-oh-input-manager-h.md#oh_input_destroytouchevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetTouchEventAction](capi-oh-input-manager-h.md#oh_input_gettoucheventaction)）读取触摸事件字段。

<!--Device-Input_Result OH_Input_Event_AsTouchEvent(const OH_Input_Event* event, const Input_TouchEvent** touchEvent)--><!--Device-Input_Result OH_Input_Event_AsTouchEvent(const OH_Input_Event* event, const Input_TouchEvent** touchEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] 在handler函数中获取的[OH_Input_Event](capi-input-oh-input-event.md)对象。 |
| [const Input_TouchEvent](capi-input-input-touchevent.md)\*\* touchEvent | [out] 指向[Input_TouchEvent](capi-input-input-touchevent.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_Event_AsTouchEvent 函数返回值。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：event为NULL、touchEvent为NULL，或事件类型不是[OH_INPUT_EVENT_TOUCH](capi-oh-input-manager-h.md#oh_input_eventtype)。 |

### OH_Input_Event_AsAxisEvent()

```c
Input_Result OH_Input_Event_AsAxisEvent(const OH_Input_Event* event, const Input_AxisEvent** axisEvent)
```

**描述：**

从输入事件中获取只读的[Input_AxisEvent](capi-input-input-axisevent.md)。 仅在事件类型为[OH_INPUT_EVENT_AXIS](capi-oh-input-manager-h.md#oh_input_eventtype)时有效。 返回的指针是一个不拥有所有权的只读指针，其生命周期依附于 event。 仅在当前调用期间（即 event有效期间）有效。 请勿使用[OH_Input_DestroyAxisEvent](capi-oh-input-manager-h.md#oh_input_destroyaxisevent)释放该指针，请勿对其调用 Set* 类函数。 请使用现有的Get*访问器（例如[OH_Input_GetAxisEventAction](capi-oh-input-manager-h.md#oh_input_getaxiseventaction)）读取轴事件字段。

<!--Device-Input_Result OH_Input_Event_AsAxisEvent(const OH_Input_Event* event, const Input_AxisEvent** axisEvent)--><!--Device-Input_Result OH_Input_Event_AsAxisEvent(const OH_Input_Event* event, const Input_AxisEvent** axisEvent)-End-->

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Input_Event](capi-input-oh-input-event.md)\* event | [in] 在handler函数中获取的[OH_Input_Event](capi-input-oh-input-event.md)对象。 |
| [const Input_AxisEvent](capi-input-input-axisevent.md)\*\* axisEvent | [out] 指向[Input_AxisEvent](capi-input-input-axisevent.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Input_Result](capi-oh-input-manager-h.md#input_result) | OH_Input_Event_AsAxisEvent 函数错误码。<br>[INPUT_SUCCESS](capi-oh-input-manager-h.md#input_result) 操作成功。<br>[INPUT_PARAMETER_ERROR](capi-oh-input-manager-h.md#input_result) 参数检查失败。原因：event为NULL、axisEvent为NULL，或者事件类型不是[OH_INPUT_EVENT_AXIS](capi-oh-input-manager-h.md#oh_input_eventtype)。 |


