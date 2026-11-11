# OH_ArkUI_KeyboardShortcutKey
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @yao-qianlong-->
<!--Designer: @yao-qianlong-->
<!--Tester: @yao-qianlong-->
<!--Adviser: @Brilliantry_Rui-->

```c
typedef struct OH_ArkUI_KeyboardShortcutKey OH_ArkUI_KeyboardShortcutKey
```

## 概述

定义键盘快捷键按键结构体，描述快捷键的按键类型和按键值，用于应用级键盘快捷键的注册。<br>调用[OH_ArkUI_KeyboardShortcutKey_Create](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_create)接口创建按键对象。<br>对象创建后，调用[OH_ArkUI_KeyboardShortcutKey_SetType](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_settype)接口设置按键类型为字符键或功能键。<br>对于字符键，调用[OH_ArkUI_KeyboardShortcutKey_SetCharacter](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_setcharacter)接口设置具体的字符值；对于功能键，调用[OH_ArkUI_KeyboardShortcutKey_SetFunctionKey](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_setfunctionkey)接口设置具体的功能键枚举值。<br>设置完成后，将按键对象传入[OH_ArkUI_ApplicationShortcut_Register](capi-native-key-event-h.md#oh_arkui_applicationshortcut_register)接口注册应用级快捷键。<br>使用完毕后，调用[OH_ArkUI_KeyboardShortcutKey_Destroy](capi-native-key-event-h.md#oh_arkui_keyboardshortcutkey_destroy)接口销毁按键对象。

**起始版本：** 26.1.0

**相关模块：** [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**所在头文件：** [native_key_event.h](capi-native-key-event-h.md)


