# native_key_event.h
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

提供NativeKeyEvent相关接口定义，用于获取按键事件的类型、键码、键值、输入设备类型、按键对应的意图和Unicode码值。支持控制按键事件冒泡或消费、分发按键事件，以及查询NumLock、CapsLock、ScrollLock状态，适用于原生侧需要精细化处理按键输入事件的场景，使开发者能够获取按键事件详细信息并灵活控制事件传播与消费行为。

**引用文件：** <arkui/native_key_event.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 14

**相关模块：** [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**相关示例：** <!--RP1-->[NdkKeyEvent](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/NdkKeyEvent)<!--RP1End-->

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_KeyCode](#arkui_keycode) | ArkUI_KeyCode | 按键事件的键码。 |
| [ArkUI_KeyEventType](#arkui_keyeventtype) | ArkUI_KeyEventType | 按键的类型。 |
| [ArkUI_KeySourceType](#arkui_keysourcetype) | ArkUI_KeySourceType | 触发当前按键的输入设备类型。 |
| [ArkUI_KeyIntension](#arkui_keyintension) | ArkUI_KeyIntension | 按键对应的意图。 |
| [OH_ArkUI_KeyboardShortcutModifierKey](#oh_arkui_keyboardshortcutmodifierkey) | OH_ArkUI_KeyboardShortcutModifierKey | 键盘快捷键支持的修饰键。位标志，可通过按位或运算组合。 |
| [OH_ArkUI_KeyboardShortcutFunctionKey](#oh_arkui_keyboardshortcutfunctionkey) | OH_ArkUI_KeyboardShortcutFunctionKey | 键盘快捷键支持的功能键。 |
| [OH_ArkUI_KeyboardShortcutKeyType](#oh_arkui_keyboardshortcutkeytype) | OH_ArkUI_KeyboardShortcutKeyType | 键盘快捷键支持的按键类型。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| ArkUI_KeyIntension OH_ArkUI_KeyIntention | 按键事件意图类型的别名。<br> 原类型名[ArkUI_KeyIntension](#arkui_keyintension)将保留以兼容已有接口。<br>**起始版本：** 26.1.0 |

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey) | OH_ArkUI_KeyboardShortcutKey | 定义键盘快捷键按键结构体，描述快捷键的按键类型和按键值。 |
| [OH_ArkUI_ApplicationShortcutCallbackInfo](#oh_arkui_applicationshortcutcallbackinfo) | OH_ArkUI_ApplicationShortcutCallbackInfo | 定义应用级键盘快捷键触发时的回调信息。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_KeyEventType OH_ArkUI_KeyEvent_GetType(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_gettype) | 获取按键的类型。 |
| [int32_t OH_ArkUI_KeyEvent_GetKeyCode(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_getkeycode) | 获取按键的键码。 |
| [const char \*OH_ArkUI_KeyEvent_GetKeyText(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_getkeytext) | 获取按键的键值。 |
| [ArkUI_KeySourceType OH_ArkUI_KeyEvent_GetKeySource(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_getkeysource) | 获取当前按键的输入设备类型。 |
| [void OH_ArkUI_KeyEvent_StopPropagation(const ArkUI_UIInputEvent* event, bool stopPropagation)](#oh_arkui_keyevent_stoppropagation) | 在按键事件回调中，阻止事件冒泡传递，适用于嵌套组件结构中子组件已处理按键事件且不希望父组件再次响应同一按键的场景，如自定义快捷键处理时阻止事件向上冒泡。与OH_ArkUI_KeyEvent_SetConsumed不同，该接口控制事件的冒泡传递，而OH_ArkUI_KeyEvent_SetConsumed设置事件是否被回调消费，两者可同时使用且互不影响。建议根据是否需要阻止冒泡或标记消费选择对应接口。 |
| [ArkUI_KeyIntension OH_ArkUI_KeyEvent_GetKeyIntensionCode(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_getkeyintensioncode) | 获取按键对应的意图。 |
| [uint32_t OH_ArkUI_KeyEvent_GetUnicode(const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_getunicode) | 获取按键的Unicode码值。支持范围为非空格的基本拉丁字符：0x0021-0x007E，不在支持范围内的字符，返回值为0。组合键场景下，返回当前按键事件对应按键的Unicode码值。 |
| [void OH_ArkUI_KeyEvent_SetConsumed(const ArkUI_UIInputEvent* event, bool isConsumed)](#oh_arkui_keyevent_setconsumed) | 在按键事件回调中，设置事件是否被该回调消费，适用于快捷键处理、组件自定义按键响应等需要标记事件已处理并避免重复处理的场景。与OH_ArkUI_KeyEvent_StopPropagation不同，本接口用于标记事件是否被当前回调消费，而非控制事件冒泡传递；若需阻止事件向上冒泡，请使用OH_ArkUI_KeyEvent_StopPropagation。 |
| [void OH_ArkUI_KeyEvent_Dispatch(ArkUI_NodeHandle node, const ArkUI_UIInputEvent* event)](#oh_arkui_keyevent_dispatch) | 将按键事件分发到指定组件节点。调用该接口后，按键事件将触发目标节点注册的按键事件回调。该接口可在按键事件回调中使用，用于将当前按键事件转发到指定组件节点进行二次处理；与StopPropagation和SetConsumed不同，Dispatch不影响当前事件的处理状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsNumLockOn(const ArkUI_UIInputEvent* event, bool* state)](#oh_arkui_keyevent_isnumlockon) | 获取按键事件发生时NumLock的状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsCapsLockOn(const ArkUI_UIInputEvent* event, bool* state)](#oh_arkui_keyevent_iscapslockon) | 获取按键事件发生时CapsLock的状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsScrollLockOn(const ArkUI_UIInputEvent* event, bool* state)](#oh_arkui_keyevent_isscrolllockon) | 获取按键事件发生时ScrollLock的状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_Create(ArkUI_UIInputEvent** event)](#oh_arkui_keyevent_create) | 创建可通过[OH_ArkUI_KeyEvent_Dispatch](#oh_arkui_keyevent_dispatch)分发的按键事件。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_Destroy(ArkUI_UIInputEvent** event)](#oh_arkui_keyevent_destroy) | 销毁通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件，并将事件指针置空。当event不为空且event指向的事件指针为空时，函数执行成功。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetType(ArkUI_UIInputEvent* event, ArkUI_KeyEventType type)](#oh_arkui_keyevent_settype) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件类型。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyCode(ArkUI_UIInputEvent* event, int32_t keyCode)](#oh_arkui_keyevent_setkeycode) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件键码。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyText(ArkUI_UIInputEvent* event, const char* keyText)](#oh_arkui_keyevent_setkeytext) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件键值。本函数会复制keyText。函数返回后，调用方可以释放或复用原字符串。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeySource(ArkUI_UIInputEvent* event, ArkUI_KeySourceType keySource)](#oh_arkui_keyevent_setkeysource) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件输入设备类型。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetDeviceId(ArkUI_UIInputEvent* event, int32_t deviceId)](#oh_arkui_keyevent_setdeviceid) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件设备ID。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetUnicode(ArkUI_UIInputEvent* event, uint32_t unicode)](#oh_arkui_keyevent_setunicode) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件Unicode码值。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetEventTime(ArkUI_UIInputEvent* event, int64_t timestamp)](#oh_arkui_keyevent_seteventtime) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件发生时间。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetPressedKeys(ArkUI_UIInputEvent* event, const int32_t* pressedKeyCodes, int32_t length)](#oh_arkui_keyevent_setpressedkeys) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中所有已按下的按键。本函数会复制pressedKeyCodes。函数返回后，调用方可以释放或复用原数组。将pressedKeyCodes传入空指针、length传入0可以清空已按下的按键。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyIntentionCode(ArkUI_UIInputEvent* event, OH_ArkUI_KeyIntention intentionCode)](#oh_arkui_keyevent_setkeyintentioncode) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件意图码。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetNumLockOn(ArkUI_UIInputEvent* event, bool isNumLockOn)](#oh_arkui_keyevent_setnumlockon) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中数字键盘锁定键（NumLock）的状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetCapsLockOn(ArkUI_UIInputEvent* event, bool isCapsLockOn)](#oh_arkui_keyevent_setcapslockon) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中大写字母锁定键（CapsLock）的状态。 |
| [ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetScrollLockOn(ArkUI_UIInputEvent* event, bool isScrollLockOn)](#oh_arkui_keyevent_setscrolllockon) | 设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中滚动锁定键（ScrollLock）的状态。 |
| [OH_ArkUI_KeyboardShortcutKey* OH_ArkUI_KeyboardShortcutKey_Create(void)](#oh_arkui_keyboardshortcutkey_create) | 创建键盘快捷键按键对象。 |
| [void OH_ArkUI_KeyboardShortcutKey_Destroy(OH_ArkUI_KeyboardShortcutKey** key)](#oh_arkui_keyboardshortcutkey_destroy) | 销毁键盘快捷键按键对象。 |
| [void OH_ArkUI_KeyboardShortcutKey_SetType(OH_ArkUI_KeyboardShortcutKey* key, OH_ArkUI_KeyboardShortcutKeyType type)](#oh_arkui_keyboardshortcutkey_settype) | 设置键盘快捷键按键的类型。 |
| [OH_ArkUI_KeyboardShortcutKeyType OH_ArkUI_KeyboardShortcutKey_GetType(const OH_ArkUI_KeyboardShortcutKey* key)](#oh_arkui_keyboardshortcutkey_gettype) | 获取键盘快捷键按键的类型。 |
| [void OH_ArkUI_KeyboardShortcutKey_SetCharacter(OH_ArkUI_KeyboardShortcutKey* key, char character)](#oh_arkui_keyboardshortcutkey_setcharacter) | 设置字符键的字符值。 |
| [char OH_ArkUI_KeyboardShortcutKey_GetCharacter(const OH_ArkUI_KeyboardShortcutKey* key)](#oh_arkui_keyboardshortcutkey_getcharacter) | 获取字符键的字符值。 |
| [void OH_ArkUI_KeyboardShortcutKey_SetFunctionKey(OH_ArkUI_KeyboardShortcutKey* key, OH_ArkUI_KeyboardShortcutFunctionKey functionKey)](#oh_arkui_keyboardshortcutkey_setfunctionkey) | 设置功能键。 |
| [OH_ArkUI_KeyboardShortcutFunctionKey OH_ArkUI_KeyboardShortcutKey_GetFunctionKey(const OH_ArkUI_KeyboardShortcutKey* key)](#oh_arkui_keyboardshortcutkey_getfunctionkey) | 获取功能键。 |
| [ArkUI_ErrorCode OH_ArkUI_ApplicationShortcut_Register(const OH_ArkUI_KeyboardShortcutKey* key, uint32_t modifierKeys, void* userData, OH_ArkUI_ApplicationShortcutCallback callback, int32_t* registrationId)](#oh_arkui_applicationshortcut_register) | 注册应用级键盘快捷键。 |
| [ArkUI_ErrorCode OH_ArkUI_ApplicationShortcut_Unregister(int32_t registrationId)](#oh_arkui_applicationshortcut_unregister) | 注销应用级键盘快捷键。 |
| [ArkUI_ContextHandle OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext(const OH_ArkUI_ApplicationShortcutCallbackInfo* info)](#oh_arkui_applicationshortcutcallbackinfo_getuicontext) | 获取触发快捷键的UI实例对应的UI上下文句柄。 |

## 枚举类型说明

### ArkUI_KeyCode

```c
enum ArkUI_KeyCode
```

**描述：**


按键事件的键码。

**起始版本：** 14

| 枚举项 | 描述                         |
| -- |----------------------------|
| ARKUI_KEYCODE_UNKNOWN = -1 | 未知按键。                      |
| ARKUI_KEYCODE_FN = 0 | 功能（Fn）键。                   |
| ARKUI_KEYCODE_VOLUME_UP = 16 | 音量增加键。                     |
| ARKUI_KEYCODE_VOLUME_DOWN = 17 | 音量减小键。                     |
| ARKUI_KEYCODE_POWER = 18 | 电源键。                       |
| ARKUI_KEYCODE_CAMERA = 19 | 拍照键。                       |
| ARKUI_KEYCODE_VOLUME_MUTE = 22 | 扬声器静音键。                    |
| ARKUI_KEYCODE_MUTE = 23 | 话筒静音键。                     |
| ARKUI_KEYCODE_BRIGHTNESS_UP = 40 | 亮度调节按键，调亮。                 |
| ARKUI_KEYCODE_BRIGHTNESS_DOWN = 41 | 亮度调节按键，调暗。                 |
| ARKUI_KEYCODE_0 = 2000 | 按键'0'。                     |
| ARKUI_KEYCODE_1 = 2001 | 按键'1'。                     |
| ARKUI_KEYCODE_2 = 2002 | 按键'2'。                     |
| ARKUI_KEYCODE_3 = 2003 | 按键'3'。                     |
| ARKUI_KEYCODE_4 = 2004 | 按键'4'。                     |
| ARKUI_KEYCODE_5 = 2005 | 按键'5'。                     |
| ARKUI_KEYCODE_6 = 2006 | 按键'6'。                     |
| ARKUI_KEYCODE_7 = 2007 | 按键'7'。                     |
| ARKUI_KEYCODE_8 = 2008 | 按键'8'。                     |
| ARKUI_KEYCODE_9 = 2009 | 按键'9'。                     |
| ARKUI_KEYCODE_STAR = 2010 | 按键'*'。                     |
| ARKUI_KEYCODE_POUND = 2011 | 按键'#'。                     |
| ARKUI_KEYCODE_DPAD_UP = 2012 | 导航键，向上。                    |
| ARKUI_KEYCODE_DPAD_DOWN = 2013 | 导航键，向下。                    |
| ARKUI_KEYCODE_DPAD_LEFT = 2014 | 导航键，向左。                    |
| ARKUI_KEYCODE_DPAD_RIGHT = 2015 | 导航键，向右。                    |
| ARKUI_KEYCODE_DPAD_CENTER = 2016 | 导航键，确定键。                   |
| ARKUI_KEYCODE_A = 2017 | 按键'A'。                     |
| ARKUI_KEYCODE_B = 2018 | 按键'B'。                     |
| ARKUI_KEYCODE_C = 2019 | 按键'C'。                     |
| ARKUI_KEYCODE_D = 2020 | 按键'D'。                     |
| ARKUI_KEYCODE_E = 2021 | 按键'E'。                     |
| ARKUI_KEYCODE_F = 2022 | 按键'F'。                     |
| ARKUI_KEYCODE_G = 2023 | 按键'G'。                     |
| ARKUI_KEYCODE_H = 2024 | 按键'H'。                     |
| ARKUI_KEYCODE_I = 2025 | 按键'I'。                     |
| ARKUI_KEYCODE_J = 2026 | 按键'J'。                     |
| ARKUI_KEYCODE_K = 2027 | 按键'K'。                     |
| ARKUI_KEYCODE_L = 2028 | 按键'L'。                     |
| ARKUI_KEYCODE_M = 2029 | 按键'M'。                     |
| ARKUI_KEYCODE_N = 2030 | 按键'N'。                     |
| ARKUI_KEYCODE_O = 2031 | 按键'O'。                     |
| ARKUI_KEYCODE_P = 2032 | 按键'P'。                     |
| ARKUI_KEYCODE_Q = 2033 | 按键'Q'。                     |
| ARKUI_KEYCODE_R = 2034 | 按键'R'。                     |
| ARKUI_KEYCODE_S = 2035 | 按键'S'。                     |
| ARKUI_KEYCODE_T = 2036 | 按键'T'。                     |
| ARKUI_KEYCODE_U = 2037 | 按键'U'。                     |
| ARKUI_KEYCODE_V = 2038 | 按键'V'。                     |
| ARKUI_KEYCODE_W = 2039 | 按键'W'。                     |
| ARKUI_KEYCODE_X = 2040 | 按键'X'。                     |
| ARKUI_KEYCODE_Y = 2041 | 按键'Y'。                     |
| ARKUI_KEYCODE_Z = 2042 | 按键'Z'。                     |
| ARKUI_KEYCODE_COMMA = 2043 | 按键','。                     |
| ARKUI_KEYCODE_PERIOD = 2044 | 按键'.'。                     |
| ARKUI_KEYCODE_ALT_LEFT = 2045 | 左Alt键。                     |
| ARKUI_KEYCODE_ALT_RIGHT = 2046 | 右Alt键。                     |
| ARKUI_KEYCODE_SHIFT_LEFT = 2047 | 左Shift键。                   |
| ARKUI_KEYCODE_SHIFT_RIGHT = 2048 | 右Shift键。                   |
| ARKUI_KEYCODE_TAB = 2049 | Tab键。                      |
| ARKUI_KEYCODE_SPACE = 2050 | 空格键。                       |
| ARKUI_KEYCODE_SYM = 2051 | 符号修改器按键。                   |
| ARKUI_KEYCODE_EXPLORER = 2052 | 浏览器功能键，此键用于启动浏览器应用程序。      |
| ARKUI_KEYCODE_ENVELOPE = 2053 | 电子邮件功能键，此键用于启动电子邮件应用程序。    |
| ARKUI_KEYCODE_ENTER = 2054 | 回车键。                       |
| ARKUI_KEYCODE_DEL = 2055 | 退格键。                       |
| ARKUI_KEYCODE_GRAVE = 2056 | 按键'`'。                     |
| ARKUI_KEYCODE_MINUS = 2057 | 按键'-'。                     |
| ARKUI_KEYCODE_EQUALS = 2058 | 按键'='。                     |
| ARKUI_KEYCODE_LEFT_BRACKET = 2059 | 按键'['。                     |
| ARKUI_KEYCODE_RIGHT_BRACKET = 2060 | 按键']'。                     |
| ARKUI_KEYCODE_BACKSLASH = 2061 | 按键'\\'。                    |
| ARKUI_KEYCODE_SEMICOLON = 2062 | 按键';'。                     |
| ARKUI_KEYCODE_APOSTROPHE = 2063 | 按键'''（单引号）。               |
| ARKUI_KEYCODE_SLASH = 2064 | 按键'/'。                     |
| ARKUI_KEYCODE_AT = 2065 | 按键'@'。                     |
| ARKUI_KEYCODE_PLUS = 2066 | 按键'+'。                     |
| ARKUI_KEYCODE_MENU = 2067 | 菜单键。                       |
| ARKUI_KEYCODE_PAGE_UP = 2068 | 向上翻页键。                     |
| ARKUI_KEYCODE_PAGE_DOWN = 2069 | 向下翻页键。                     |
| ARKUI_KEYCODE_ESCAPE = 2070 | ESC键。                      |
| ARKUI_KEYCODE_FORWARD_DEL = 2071 | 删除键。                       |
| ARKUI_KEYCODE_CTRL_LEFT = 2072 | 左Ctrl键。                    |
| ARKUI_KEYCODE_CTRL_RIGHT = 2073 | 右Ctrl键。                    |
| ARKUI_KEYCODE_CAPS_LOCK = 2074 | 大写锁定键。                     |
| ARKUI_KEYCODE_SCROLL_LOCK = 2075 | 滚动锁定键。                     |
| ARKUI_KEYCODE_META_LEFT = 2076 | 左元修改器键。                    |
| ARKUI_KEYCODE_META_RIGHT = 2077 | 右元修改器键。                    |
| ARKUI_KEYCODE_FUNCTION = 2078 | 功能键。                       |
| ARKUI_KEYCODE_SYSRQ = 2079 | 系统请求/打印屏幕键。                |
| ARKUI_KEYCODE_BREAK = 2080 | Break/Pause键。              |
| ARKUI_KEYCODE_MOVE_HOME = 2081 | 光标移动到开始键。                  |
| ARKUI_KEYCODE_MOVE_END = 2082 | 光标移动到末尾键。                  |
| ARKUI_KEYCODE_INSERT = 2083 | 插入键。                       |
| ARKUI_KEYCODE_FORWARD = 2084 | 前进键。                       |
| ARKUI_KEYCODE_MEDIA_PLAY = 2085 | 多媒体键，播放。                   |
| ARKUI_KEYCODE_MEDIA_PAUSE = 2086 | 多媒体键，暂停。                   |
| ARKUI_KEYCODE_MEDIA_CLOSE = 2087 | 多媒体键，关闭。                   |
| ARKUI_KEYCODE_MEDIA_EJECT = 2088 | 多媒体键，弹出。                   |
| ARKUI_KEYCODE_MEDIA_RECORD = 2089 | 多媒体键，录音。                   |
| ARKUI_KEYCODE_F1 = 2090 | 按键'F1'。                    |
| ARKUI_KEYCODE_F2 = 2091 | 按键'F2'。                    |
| ARKUI_KEYCODE_F3 = 2092 | 按键'F3'。                    |
| ARKUI_KEYCODE_F4 = 2093 | 按键'F4'。                    |
| ARKUI_KEYCODE_F5 = 2094 | 按键'F5'。                    |
| ARKUI_KEYCODE_F6 = 2095 | 按键'F6'。                    |
| ARKUI_KEYCODE_F7 = 2096 | 按键'F7'。                    |
| ARKUI_KEYCODE_F8 = 2097 | 按键'F8'。                    |
| ARKUI_KEYCODE_F9 = 2098 | 按键'F9'。                    |
| ARKUI_KEYCODE_F10 = 2099 | 按键'F10'。                   |
| ARKUI_KEYCODE_F11 = 2100 | 按键'F11'。                   |
| ARKUI_KEYCODE_F12 = 2101 | 按键'F12'。                   |
| ARKUI_KEYCODE_NUM_LOCK = 2102 | 小键盘锁。                      |
| ARKUI_KEYCODE_NUMPAD_0 = 2103 | 小键盘按键'0'。                  |
| ARKUI_KEYCODE_NUMPAD_1 = 2104 | 小键盘按键'1'。                  |
| ARKUI_KEYCODE_NUMPAD_2 = 2105 | 小键盘按键'2'。                  |
| ARKUI_KEYCODE_NUMPAD_3 = 2106 | 小键盘按键'3'。                  |
| ARKUI_KEYCODE_NUMPAD_4 = 2107 | 小键盘按键'4'。                  |
| ARKUI_KEYCODE_NUMPAD_5 = 2108 | 小键盘按键'5'。                  |
| ARKUI_KEYCODE_NUMPAD_6 = 2109 | 小键盘按键'6'。                  |
| ARKUI_KEYCODE_NUMPAD_7 = 2110 | 小键盘按键'7'。                  |
| ARKUI_KEYCODE_NUMPAD_8 = 2111 | 小键盘按键'8'。                  |
| ARKUI_KEYCODE_NUMPAD_9 = 2112 | 小键盘按键'9'。                  |
| ARKUI_KEYCODE_NUMPAD_DIVIDE = 2113 | 小键盘按键'/'。                  |
| ARKUI_KEYCODE_NUMPAD_MULTIPLY = 2114 | 小键盘按键'*'。                  |
| ARKUI_KEYCODE_NUMPAD_SUBTRACT = 2115 | 小键盘按键'-'。                  |
| ARKUI_KEYCODE_NUMPAD_ADD = 2116 | 小键盘按键'+'。                  |
| ARKUI_KEYCODE_NUMPAD_DOT = 2117 | 小键盘按键'.'。                  |
| ARKUI_KEYCODE_NUMPAD_COMMA = 2118 | 小键盘按键','。                  |
| ARKUI_KEYCODE_NUMPAD_ENTER = 2119 | 小键盘按键回车。                   |
| ARKUI_KEYCODE_NUMPAD_EQUALS = 2120 | 小键盘按键'='。                  |
| ARKUI_KEYCODE_NUMPAD_LEFT_PAREN = 2121 | 小键盘按键'('。                  |
| ARKUI_KEYCODE_NUMPAD_RIGHT_PAREN = 2122 | 小键盘按键')'。                  |
| ARKUI_KEYCODE_BUTTON_A = 2301 | 游戏手柄按键'A'。<br>**起始版本：** 15 |
| ARKUI_KEYCODE_BUTTON_B = 2302 | 游戏手柄按键'B'。<br>**起始版本：** 15                 |
| ARKUI_KEYCODE_BUTTON_X = 2304 | 游戏手柄按键'X'。<br>**起始版本：** 15                 |
| ARKUI_KEYCODE_BUTTON_Y = 2305 | 游戏手柄按键'Y'。<br>**起始版本：** 15                 |
| ARKUI_KEYCODE_BUTTON_L1 = 2307 | 游戏手柄按键'L1'。<br>**起始版本：** 15                |
| ARKUI_KEYCODE_BUTTON_R1 = 2308 | 游戏手柄按键'R1'。<br>**起始版本：** 15                |
| ARKUI_KEYCODE_BUTTON_L2 = 2309 | 游戏手柄按键'L2'。<br>**起始版本：** 15                |
| ARKUI_KEYCODE_BUTTON_R2 = 2310 | 游戏手柄按键'R2'。<br>**起始版本：** 15                |
| ARKUI_KEYCODE_BUTTON_SELECT = 2311 | 游戏手柄按键'Select'。<br>**起始版本：** 15            |
| ARKUI_KEYCODE_BUTTON_START = 2312 | 游戏手柄按键'Start'。<br>**起始版本：** 15             |
| ARKUI_KEYCODE_BUTTON_MODE = 2313 | 游戏手柄按键'Mode'。<br>**起始版本：** 15              |
| ARKUI_KEYCODE_BUTTON_THUMBL = 2314 | 游戏手柄按键'THUMBL'。<br>**起始版本：** 15            |
| ARKUI_KEYCODE_BUTTON_THUMBR = 2315 | 游戏手柄按键'THUMBR'。<br>**起始版本：** 15            |

### ArkUI_KeyEventType

```c
enum ArkUI_KeyEventType
```

**描述：**


按键的类型。

**起始版本：** 14

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_KEY_EVENT_UNKNOWN = -1 | 未知类型。 |
| ARKUI_KEY_EVENT_DOWN = 0 | 按键按下。 |
| ARKUI_KEY_EVENT_UP = 1 | 按键松开。 |
| ARKUI_KEY_EVENT_LONG_PRESS = 2 | 按键长按。 |
| ARKUI_KEY_EVENT_CLICK = 3 | 按键点击。 |

### ArkUI_KeySourceType

```c
enum ArkUI_KeySourceType
```

**描述：**


触发当前按键的输入设备类型。

**起始版本：** 14

| 枚举项 | 描述        |
| -- |-----------|
| ARKUI_KEY_SOURCE_UNKNOWN = 0 | 未知类型。     |
| ARKUI_KEY_SOURCE_TYPE_MOUSE = 1 | 鼠标。       |
| ARKUI_KEY_SOURCE_TYPE_KEYBOARD = 4 | 键盘。       |
| ARKUI_KEY_SOURCE_TYPE_JOYSTICK = 5 | 游戏手柄。<br>**起始版本：** 15 |

### ArkUI_KeyIntension

```c
enum ArkUI_KeyIntension
```

**描述：**


按键对应的意图。

**起始版本：** 14

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_KEY_INTENSION_UNKNOWN = -1 | 未知意图。 |
| ARKUI_KEY_INTENSION_UP = 1 | 向上。 |
| ARKUI_KEY_INTENSION_DOWN = 2 | 向下。 |
| ARKUI_KEY_INTENSION_LEFT = 3 | 向左。 |
| ARKUI_KEY_INTENSION_RIGHT = 4 | 向右。 |
| ARKUI_KEY_INTENSION_SELECT = 5 | 选中。 |
| ARKUI_KEY_INTENSION_ESCAPE = 6 | 返回。 |
| ARKUI_KEY_INTENSION_BACK = 7 | 后退。 |
| ARKUI_KEY_INTENSION_FORWARD = 8 | 前进。 |
| ARKUI_KEY_INTENSION_MENU = 9 | 菜单。 |
| ARKUI_KEY_INTENSION_HOME = 10 | 主页。 |
| ARKUI_KEY_INTENSION_PAGE_UP = 11 | 上一页。 |
| ARKUI_KEY_INTENSION_PAGE_DOWN = 12 | 下一页。 |
| ARKUI_KEY_INTENSION_ZOOM_OUT = 13 | 缩小。 |
| ARKUI_KEY_INTENSION_ZOOM_IN = 14 | 放大。 |
| ARKUI_KEY_INTENTION_MEDIA_PLAY_PAUSE = 100 | 播放/暂停。 |
| ARKUI_KEY_INTENTION_MEDIA_FAST_FORWARD = 101 | 快进。 |
| ARKUI_KEY_INTENTION_MEDIA_FAST_PLAYBACK = 103 | 快速播放。 |
| ARKUI_KEY_INTENTION_MEDIA_NEXT = 104 | 下一首。 |
| ARKUI_KEY_INTENTION_MEDIA_PREVIOUS = 105 | 上一首。 |
| ARKUI_KEY_INTENTION_MEDIA_MUTE = 106 | 静音。 |
| ARKUI_KEY_INTENTION_VOLUME_UP = 107 | 音量增加。 |
| ARKUI_KEY_INTENTION_VOLUME_DOWN = 108 | 音量降低。 |
| ARKUI_KEY_INTENTION_CALL = 200 | 接听电话。 |
| ARKUI_KEY_INTENTION_CAMERA = 300 | 拍照。 |


## 函数说明

### OH_ArkUI_KeyEvent_GetType()

```c
ArkUI_KeyEventType OH_ArkUI_KeyEvent_GetType(const ArkUI_UIInputEvent* event)
```

**描述：**


获取按键的类型。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 按键输入事件指针，用于获取该事件对应的按键事件类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_KeyEventType](#arkui_keyeventtype) | 按键的类型。 |

### OH_ArkUI_KeyEvent_GetKeyCode()

```c
int32_t OH_ArkUI_KeyEvent_GetKeyCode(const ArkUI_UIInputEvent* event)
```

**描述：**


获取按键的键码。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，用于获取该事件对应按键的键码。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 按键的键码标识，对应ArkUI_KeyCode枚举中定义的键码值。 |

### OH_ArkUI_KeyEvent_GetKeyText()

```c
const char *OH_ArkUI_KeyEvent_GetKeyText(const ArkUI_UIInputEvent* event)
```

**描述：**


获取按键的键值。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，用于获取该事件对应按键的键值文本。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| const char * | 按键对应的文本字符内容，即按键产生的键值字符串。 |

### OH_ArkUI_KeyEvent_GetKeySource()

```c
ArkUI_KeySourceType OH_ArkUI_KeyEvent_GetKeySource(const ArkUI_UIInputEvent* event)
```

**描述：**


获取当前按键的输入设备类型。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，用于获取触发该按键事件的输入设备类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_KeySourceType](#arkui_keysourcetype) | 当前按键的输入设备类型。 |

### OH_ArkUI_KeyEvent_StopPropagation()

```c
void OH_ArkUI_KeyEvent_StopPropagation(const ArkUI_UIInputEvent* event, bool stopPropagation)
```

**描述：**


在按键事件回调中，阻止事件冒泡传递，适用于嵌套组件结构中子组件已处理按键事件且不希望父组件再次响应同一按键的场景，如自定义快捷键处理时阻止事件向上冒泡。与OH_ArkUI_KeyEvent_SetConsumed不同，该接口控制事件的冒泡传递，而OH_ArkUI_KeyEvent_SetConsumed设置事件是否被回调消费，两者可同时使用且互不影响。建议根据是否需要阻止冒泡或标记消费选择对应接口。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 按键输入事件指针，表示需要设置冒泡传递行为的按键事件。 |
| bool stopPropagation | 表示是否阻止事件冒泡传递。true表示阻止事件冒泡传递，false表示不阻止事件冒泡传递。|

### OH_ArkUI_KeyEvent_GetKeyIntensionCode()

```c
ArkUI_KeyIntension OH_ArkUI_KeyEvent_GetKeyIntensionCode(const ArkUI_UIInputEvent* event)
```

**描述：**


获取按键对应的意图。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，用于获取该事件对应按键的意图。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_KeyIntension](#arkui_keyintension) | 按键对应的意图。 |

### OH_ArkUI_KeyEvent_GetUnicode()

```c
uint32_t OH_ArkUI_KeyEvent_GetUnicode(const ArkUI_UIInputEvent* event)
```

**描述：**


获取按键的Unicode码值。支持范围为非空格的基本拉丁字符：0x0021-0x007E，不在支持范围内的字符，返回值为0。组合键场景下，返回当前按键事件对应按键的Unicode码值。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，用于获取该事件对应按键的Unicode码值。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| uint32_t | Unicode码值。 |

### OH_ArkUI_KeyEvent_SetConsumed()

```c
void OH_ArkUI_KeyEvent_SetConsumed(const ArkUI_UIInputEvent* event, bool isConsumed)
```

**描述：**


在按键事件回调中，设置事件是否被该回调消费，适用于快捷键处理、组件自定义按键响应等需要标记事件已处理并避免重复处理的场景。与OH_ArkUI_KeyEvent_StopPropagation不同，本接口用于标记事件是否被当前回调消费，而非控制事件冒泡传递；若需阻止事件向上冒泡，请使用OH_ArkUI_KeyEvent_StopPropagation。

按键事件触发的流程和具体时机参考[按键事件数据流](../../ui/arkts-interaction-development-guide-keyboard.md#按键事件数据流)。

**起始版本：** 14


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，表示需要设置是否被当前回调消费的按键事件。 |
| bool isConsumed | 表示事件是否被该回调消费。true表示事件被消费，false表示事件未被消费。 |

### OH_ArkUI_KeyEvent_Dispatch()

```c
void OH_ArkUI_KeyEvent_Dispatch(ArkUI_NodeHandle node, const ArkUI_UIInputEvent* event)
```

**描述：**


将按键事件分发到指定组件节点。调用该接口后，按键事件将触发目标节点注册的按键事件回调。该接口可在按键事件回调中使用，用于将当前按键事件转发到指定组件节点进行二次处理；与StopPropagation和SetConsumed不同，Dispatch不影响当前事件的处理状态。

**起始版本：** 15


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) node | 目标组件节点，用于接收分发的按键事件。取值原则：必须传入有效的非空ArkUI_NodeHandle节点句柄。 |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 输入事件指针，表示需要分发到目标组件节点的按键事件。 |

### OH_ArkUI_KeyEvent_IsNumLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsNumLockOn(const ArkUI_UIInputEvent* event, bool* state)
```

**描述：**


获取按键事件发生时NumLock的状态。

**起始版本：** 19


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 按键输入事件指针，用于获取按键事件发生时NumLock的状态。取值原则：必须为按键类型的UIInputEvent事件。 |
| bool* state | 输出参数，返回NumLock的状态。true表示处于激活状态，false表示处于未激活状态。|

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>         [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 成功。<br>         [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_KeyEvent_IsCapsLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsCapsLockOn(const ArkUI_UIInputEvent* event, bool* state)
```

**描述：**


获取按键事件发生时CapsLock的状态。

**起始版本：** 19


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 按键输入事件指针，用于获取按键事件发生时CapsLock的状态。 |
| bool* state | 输出参数，返回CapsLock的状态。true表示处于激活状态，false表示处于未激活状态。|

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>         [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 成功。<br>         [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_KeyEvent_IsScrollLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_IsScrollLockOn(const ArkUI_UIInputEvent* event, bool* state)
```

**描述：**


获取按键事件发生时ScrollLock的状态。

**起始版本：** 19


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | 按键输入事件指针，用于获取按键事件发生时ScrollLock的状态。 |
| bool* state | 输出参数，返回ScrollLock的状态。true表示处于激活状态，false表示处于未激活状态。|

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>         [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 成功。<br>         [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_KeyEvent_Create()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_Create(ArkUI_UIInputEvent** event)
```

**描述：**

创建可通过[OH_ArkUI_KeyEvent_Dispatch](#oh_arkui_keyevent_dispatch)分发的按键事件。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)\*\* event | [出参] 二级指针，指向创建的[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象，不能为空。成功时创建的事件写入event，事件归调用方所有，必须调用[OH_ArkUI_KeyEvent_Destroy](#oh_arkui_keyevent_destroy)释放。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空。 |

### OH_ArkUI_KeyEvent_Destroy()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_Destroy(ArkUI_UIInputEvent** event)
```

**描述：**

销毁通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件，并将事件指针置空。

当event不为空且event指向的事件指针为空时，函数执行成功。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)\*\* event | [入参] 二级指针，指向待销毁的[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象，不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或者输入事件不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetType()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetType(ArkUI_UIInputEvent* event, ArkUI_KeyEventType type)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件类型。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| [ArkUI_KeyEventType](#arkui_keyeventtype) type | [入参] 按键事件类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetKeyCode()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyCode(ArkUI_UIInputEvent* event, int32_t keyCode)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件键码。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| int32_t keyCode | [入参] 按键键码，取值由[ArkUI_KeyCode](#arkui_keycode)定义。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetKeyText()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyText(ArkUI_UIInputEvent* event, const char* keyText)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件键值。

本函数会复制keyText。函数返回后，调用方可以释放或复用原字符串。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| const char* keyText | [入参] 以空字符结尾的按键键值，UTF-8编码，不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetKeySource()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeySource(ArkUI_UIInputEvent* event, ArkUI_KeySourceType keySource)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件输入设备类型。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| [ArkUI_KeySourceType](#arkui_keysourcetype) keySource | [入参] 输入设备类型。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetDeviceId()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetDeviceId(ArkUI_UIInputEvent* event, int32_t deviceId)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件设备ID。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| int32_t deviceId | [入参] 设备ID，由系统分配的输入设备标识。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetUnicode()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetUnicode(ArkUI_UIInputEvent* event, uint32_t unicode)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件Unicode码值。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| uint32_t unicode | [入参] Unicode码值，必须为有效的Unicode码位。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetEventTime()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetEventTime(ArkUI_UIInputEvent* event, int64_t timestamp)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件发生时间。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| int64_t timestamp | [入参] 事件发生时间，单位为ns，时间基准与[OH_ArkUI_UIInputEvent_GetEventTime](capi-ui-input-event-h.md#oh_arkui_uiinputevent_geteventtime)一致。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetPressedKeys()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetPressedKeys(ArkUI_UIInputEvent* event, const int32_t* pressedKeyCodes, int32_t length)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中所有已按下的按键。

本函数会复制pressedKeyCodes。函数返回后，调用方可以释放或复用原数组。将pressedKeyCodes传入空指针、length传入0可以清空已按下的按键。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| const int32_t* pressedKeyCodes | [入参] 所有已按下按键的键码数组，仅当length为0时可以为nullptr。每个元素的取值由[ArkUI_KeyCode](#arkui_keycode)定义。 |
| int32_t length | [入参] pressedKeyCodes中的元素个数，必须大于等于0。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetKeyIntentionCode()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetKeyIntentionCode(ArkUI_UIInputEvent* event, OH_ArkUI_KeyIntention intentionCode)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件意图码。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| [OH_ArkUI_KeyIntention](#变量) intentionCode | [入参] 按键事件关联的意图码。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetNumLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetNumLockOn(ArkUI_UIInputEvent* event, bool isNumLockOn)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中数字键盘锁定键（NumLock）的状态。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| bool isNumLockOn | [入参] 数字键盘锁定键（NumLock）是否开启。true表示已开启，false表示未开启。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetCapsLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetCapsLockOn(ArkUI_UIInputEvent* event, bool isCapsLockOn)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中大写字母锁定键（CapsLock）的状态。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| bool isCapsLockOn | [入参] 大写字母锁定键（CapsLock）是否开启。true表示已开启，false表示未开启。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

### OH_ArkUI_KeyEvent_SetScrollLockOn()

```c
ArkUI_ErrorCode OH_ArkUI_KeyEvent_SetScrollLockOn(ArkUI_UIInputEvent* event, bool isScrollLockOn)
```

**描述：**

设置通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件中滚动锁定键（ScrollLock）的状态。

**起始版本：** 26.1.0


**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)* event | [入参] 目标[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)对象的指针，不能为空，且必须是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |
| bool isScrollLockOn | [入参] 滚动锁定键（ScrollLock）是否开启。true表示已开启，false表示未开启。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)event为空，或不是通过[OH_ArkUI_KeyEvent_Create](#oh_arkui_keyevent_create)创建的按键事件。 |

## OH_ArkUI_KeyboardShortcutKey

```c
typedef struct OH_ArkUI_KeyboardShortcutKey OH_ArkUI_KeyboardShortcutKey
```

**描述：**

定义键盘快捷键按键结构体，描述快捷键的按键类型和按键值。应用可通过[OH_ArkUI_KeyboardShortcutKey_Create](#oh_arkui_keyboardshortcutkey_create)创建，通过[OH_ArkUI_KeyboardShortcutKey_Destroy](#oh_arkui_keyboardshortcutkey_destroy)销毁。

**起始版本：** 26.1.0

## OH_ArkUI_ApplicationShortcutCallbackInfo

```c
typedef struct OH_ArkUI_ApplicationShortcutCallbackInfo OH_ArkUI_ApplicationShortcutCallbackInfo
```

**描述：**

定义应用级键盘快捷键触发时的回调信息。该对象仅在回调执行期间有效，回调返回后不可持有。

**起始版本：** 26.1.0

## OH_ArkUI_ApplicationShortcutCallback

```c
typedef void (*OH_ArkUI_ApplicationShortcutCallback)(
    const OH_ArkUI_ApplicationShortcutCallbackInfo* info,
    void* userData
)
```

**描述：**

定义应用级键盘快捷键触发时的回调函数。回调在触发快捷键的UI实例所在的UI线程上同步执行。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_ApplicationShortcutCallbackInfo](#oh_arkui_applicationshortcutcallbackinfo)* info | [出参] 快捷键触发时的回调信息对象。不能为空，可通过[OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext](#oh_arkui_applicationshortcutcallbackinfo_getuicontext)获取UI上下文。该对象仅在回调期间有效。 |
| void* userData | [出参] 注册快捷键时传入的用户自定义数据。该值不被拷贝，需在注销前保持有效。 |

## OH_ArkUI_KeyboardShortcutModifierKey

```c
enum OH_ArkUI_KeyboardShortcutModifierKey
```

**描述：**

键盘快捷键支持的修饰键。取值为位标志，可通过按位或运算组合。

**起始版本：** 26.1.0

| 枚举值 | 描述 |
| -- | -- |
| OH_ARKUI_KEYBOARD_SHORTCUT_MODIFIER_NONE | 无修饰键。仅用于功能键场景。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_MODIFIER_CTRL | Ctrl键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_MODIFIER_SHIFT | Shift键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_MODIFIER_ALT | Alt键。 |

## OH_ArkUI_KeyboardShortcutFunctionKey

```c
enum OH_ArkUI_KeyboardShortcutFunctionKey
```

**描述：**

键盘快捷键支持的功能键。

**起始版本：** 26.1.0

| 枚举值 | 描述 |
| -- | -- |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_ESC | Esc键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F1 | F1键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F2 | F2键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F3 | F3键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F4 | F4键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F5 | F5键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F6 | F6键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F7 | F7键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F8 | F8键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F9 | F9键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F10 | F10键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F11 | F11键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_F12 | F12键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_TAB | Tab键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_DPAD_UP | 上方向键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_DPAD_DOWN | 下方向键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_DPAD_LEFT | 左方向键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_DPAD_RIGHT | 右方向键。 |


## OH_ArkUI_KeyboardShortcutKeyType

```c
enum OH_ArkUI_KeyboardShortcutKeyType
```

**描述：**

键盘快捷键支持的按键类型。

**起始版本：** 26.1.0

| 枚举值 | 描述 |
| -- | -- |
| OH_ARKUI_KEYBOARD_SHORTCUT_KEY_TYPE_CHARACTER | 字符键。 |
| OH_ARKUI_KEYBOARD_SHORTCUT_KEY_TYPE_FUNCTION_KEY | 功能键。 |

## OH_ArkUI_KeyboardShortcutKey_Create()

```c
OH_ArkUI_KeyboardShortcutKey* OH_ArkUI_KeyboardShortcutKey_Create(void)
```

**描述：**

创建键盘快捷键按键对象。需通过[OH_ArkUI_KeyboardShortcutKey_Destroy](#oh_arkui_keyboardshortcutkey_destroy)销毁。

**起始版本：** 26.1.0

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* | 成功返回按键对象指针，失败返回nullptr。 |

## OH_ArkUI_KeyboardShortcutKey_Destroy()

```c
void OH_ArkUI_KeyboardShortcutKey_Destroy(OH_ArkUI_KeyboardShortcutKey** key)
```

**描述：**

销毁键盘快捷键按键对象，并将指针置空。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)** key | [入参] 指向按键对象指针的指针。 |

## OH_ArkUI_KeyboardShortcutKey_SetType()

```c
void OH_ArkUI_KeyboardShortcutKey_SetType(OH_ArkUI_KeyboardShortcutKey* key, OH_ArkUI_KeyboardShortcutKeyType type)
```

**描述：**

设置键盘快捷键按键的类型。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |
| [OH_ArkUI_KeyboardShortcutKeyType](#oh_arkui_keyboardshortcutkeytype) type | [入参] 按键类型。 |

## OH_ArkUI_KeyboardShortcutKey_GetType()

```c
OH_ArkUI_KeyboardShortcutKeyType OH_ArkUI_KeyboardShortcutKey_GetType(const OH_ArkUI_KeyboardShortcutKey* key)
```

**描述：**

获取键盘快捷键按键的类型。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKeyType](#oh_arkui_keyboardshortcutkeytype) | 按键类型。key为nullptr时返回OH_ARKUI_KEYBOARD_SHORTCUT_KEY_TYPE_CHARACTER。 |

## OH_ArkUI_KeyboardShortcutKey_SetCharacter()

```c
void OH_ArkUI_KeyboardShortcutKey_SetCharacter(OH_ArkUI_KeyboardShortcutKey* key, char character)
```

**描述：**

设置字符键的字符值。调用前需将按键类型设为[OH_ARKUI_KEYBOARD_SHORTCUT_KEY_TYPE_CHARACTER](#oh_arkui_keyboardshortcutkeytype)。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |
| char character | [入参] 可通过键盘输入的单个字符。 |

## OH_ArkUI_KeyboardShortcutKey_GetCharacter()

```c
char OH_ArkUI_KeyboardShortcutKey_GetCharacter(const OH_ArkUI_KeyboardShortcutKey* key)
```

**描述：**

获取字符键的字符值。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| char | 字符值。key为nullptr时返回'\\0'。 |

## OH_ArkUI_KeyboardShortcutKey_SetFunctionKey()

```c
void OH_ArkUI_KeyboardShortcutKey_SetFunctionKey(OH_ArkUI_KeyboardShortcutKey* key, OH_ArkUI_KeyboardShortcutFunctionKey functionKey)
```

**描述：**

设置功能键。调用前需将按键类型设为[OH_ARKUI_KEYBOARD_SHORTCUT_KEY_TYPE_FUNCTION_KEY](#oh_arkui_keyboardshortcutkeytype)。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |
| [OH_ArkUI_KeyboardShortcutFunctionKey](#oh_arkui_keyboardshortcutfunctionkey) functionKey | [入参] 功能键。 |

## OH_ArkUI_KeyboardShortcutKey_GetFunctionKey()

```c
OH_ArkUI_KeyboardShortcutFunctionKey OH_ArkUI_KeyboardShortcutKey_GetFunctionKey(const OH_ArkUI_KeyboardShortcutKey* key)
```

**描述：**

获取功能键。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象指针。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_KeyboardShortcutFunctionKey](#oh_arkui_keyboardshortcutfunctionkey) | 功能键。key为nullptr时返回OH_ARKUI_KEYBOARD_SHORTCUT_FUNCTION_KEY_ESC。 |

## OH_ArkUI_ApplicationShortcut_Register()

```c
ArkUI_ErrorCode OH_ArkUI_ApplicationShortcut_Register(const OH_ArkUI_KeyboardShortcutKey* key, uint32_t modifierKeys, void* userData, OH_ArkUI_ApplicationShortcutCallback callback, int32_t* registrationId)
```

**描述：**

注册应用级键盘快捷键。必须在UI线程调用。快捷键在应用内全局生效，每次注册返回应用内唯一的注册标识符。同一个快捷键的多次注册均被保留，仅最近一次未注销的注册生效。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_KeyboardShortcutKey](#oh_arkui_keyboardshortcutkey)* key | [入参] 按键对象，描述快捷键的按键类型和按键值。不能为空。 |
| uint32_t modifierKeys | [入参] 修饰键组合，取值为[OH_ArkUI_KeyboardShortcutModifierKey](#oh_arkui_keyboardshortcutmodifierkey)的按位或。功能键场景可为OH_ARKUI_KEYBOARD_SHORTCUT_MODIFIER_NONE。 |
| void* userData | [入参] 用户自定义数据，回调时原样传回。该值不被拷贝，需在注销前保持有效。 |
| [OH_ArkUI_ApplicationShortcutCallback](#oh_arkui_applicationshortcutcallback) callback | [入参] 快捷键触发时的回调函数。不能为空。 |
| int32_t* registrationId | [出参] 用于接收注册标识符。不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。<br>        [ARKUI_ERROR_CODE_PARAM_INVALID](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)参数无效。<br>        [ARKUI_ERROR_CODE_INTERNAL_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)内部错误，如注册标识符耗尽。 |

## OH_ArkUI_ApplicationShortcut_Unregister()

```c
ArkUI_ErrorCode OH_ArkUI_ApplicationShortcut_Unregister(int32_t registrationId)
```

**描述：**

注销应用级键盘快捷键。必须在UI线程调用。仅移除该标识符对应的绑定，其他绑定不受影响。如果移除的是当前生效的绑定，则最近一次仍未注销的同快捷键绑定恢复生效。标识符不存在或已注销时，不执行任何操作。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t registrationId | [入参] 注册快捷键时返回的注册标识符。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode) | 错误码。<br>        [ARKUI_ERROR_CODE_NO_ERROR](capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)成功。 |

## OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext()

```c
ArkUI_ContextHandle OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext(const OH_ArkUI_ApplicationShortcutCallbackInfo* info)
```

**描述：**

获取触发快捷键的UI实例对应的UI上下文句柄。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const [OH_ArkUI_ApplicationShortcutCallbackInfo](#oh_arkui_applicationshortcutcallbackinfo)* info | [入参] 回调信息对象指针。不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ContextHandle](capi-arkui-nativemodule-arkui-context8h.md) | UI上下文句柄。info无效时返回nullptr。 |


