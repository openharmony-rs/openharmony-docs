# ArkUI_TouchTestInfoItem

```c
typedef struct ArkUI_TouchTestInfoItem ArkUI_TouchTestInfoItem
```

## 概述

定义触摸测试信息项。触摸测试是根据触摸事件坐标判定目标组件的命中测试过程。当用户通过[registerNodeEvent](capi-arkui-nativemodule-arkui-nativenodeapi-1.md#registernodeevent)注册了[NODE_ON_CHILD_TOUCH_TEST](capi-arkui-nodeeventtype.md#arkui_nodeeventtype)事件时， 才能在事件回调中获取触摸测试信息项。该信息项包含触摸测试中子组件的信息，适用于获取和识别子组件信息的场景；开发者可通过OH_ArkUI_TouchTestInfoItem_GetXXX系列接口 获取信息并处理触摸测试结果。

<!--Device-typedef struct ArkUI_TouchTestInfoItem ArkUI_TouchTestInfoItem--><!--Device-typedef struct ArkUI_TouchTestInfoItem ArkUI_TouchTestInfoItem-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**相关模块：** [ArkUI_EventModule](capi-arkui-arkui-eventmodule.md)

**所在头文件：** [ui_input_event.h](capi-ui-input-event-h.md)

