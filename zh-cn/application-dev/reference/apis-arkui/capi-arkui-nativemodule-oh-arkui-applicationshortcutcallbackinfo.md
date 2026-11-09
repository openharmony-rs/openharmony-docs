# OH_ArkUI_ApplicationShortcutCallbackInfo
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @yao-qianlong-->
<!--Designer: @yao-qianlong-->
<!--Tester: @yao-qianlong-->
<!--Adviser: @Brilliantry_Rui-->

```c
typedef struct OH_ArkUI_ApplicationShortcutCallbackInfo OH_ArkUI_ApplicationShortcutCallbackInfo
```

## 概述

定义应用级键盘快捷键触发时的回调信息。该对象仅在回调执行期间有效，回调返回后不可持有。可通过[OH_ArkUI_ApplicationShortcutCallbackInfo_GetUIContext](capi-native-key-event-h.md#oh_arkui_applicationshortcutcallbackinfo_getuicontext)获取触发快捷键的UI实例对应的UI上下文句柄。

**起始版本：** 26.1.0

**相关模块：** [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**所在头文件：** [native_key_event.h](capi-native-key-event-h.md)
