# ArkUI_AccessibleAction

```c
typedef struct ArkUI_AccessibleAction {...} ArkUI_AccessibleAction
```

## 概述

无障碍操作内容结构，用于描述组件支持的无障碍操作。 开发者可通过该结构体定义操作类型（actionType）及对应的操作描述信息（description），支持无障碍服务向用户呈现并播报节点可执行的操作（如点击、长按、滚动等），并提供操作的文字说明，以帮助用户理解操作含义。

<!--Device-typedef struct ArkUI_AccessibleAction {...} ArkUI_AccessibleAction--><!--Device-typedef struct ArkUI_AccessibleAction {...} ArkUI_AccessibleAction-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 13

**相关模块：** [ArkUI_Accessibility](capi-arkui-arkui-accessibility.md)

**所在头文件：** [native_interface_accessibility.h](capi-native-interface-accessibility-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [ArkUI_Accessibility_ActionType](capi-native-interface-accessibility-h.md#arkui_accessibility_actiontype) actionType | 无障碍操作类型。<br><!--Device-ArkUI_Accessibility_ActionType actionType--><!--Device-ArkUI_Accessibility_ActionType actionType-End--> |
| const char\* description | 操作描述信息。<br><!--Device-const char* description--><!--Device-const char* description-End--> |


