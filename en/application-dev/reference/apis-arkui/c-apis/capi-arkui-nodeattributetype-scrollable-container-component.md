# Scrollable Container Component

## Overview

Enumerates the attribute types that can be set by ArkUI on the native side.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**Header file**: [native_node.h](capi-native-node-h.md)

### NODE_WATER_FLOW_SET_HEADER

```c
NODE_WATER_FLOW_SET_HEADER = 1010015
```

**Description**

Sets the head display component of the waterfall component. The head is shown at the beginning of the main axis, participating in the total size of the waterfall flow and the rollable boundary. When the header size changes, the total size and scrollable range are updated accordingly. Interfaces for setting, resetting, and obtaining attributes are supported.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The parameter type is [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md), which is used as the header display component of the waterfall component. Default value: nullptr. </li> </ul> **Return value of the attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) object of the display component as the head of the Waterfall Flow component. </li> </ul>

<!--Device-NODE_WATER_FLOW_SET_HEADER = 1010015--><!--Device-NODE_WATER_FLOW_SET_HEADER = 1010015-End-->

**Since**: 26.1.0

### NODE_WATER_FLOW_SET_FOOTER

```c
NODE_WATER_FLOW_SET_FOOTER = 1010016
```

**Description**

Sets the tail display component of the waterfall component. The tail is shown at the end of the main axis, participating in the total size of the waterfall flow and the rollable boundary. When the tail size changes, the total size and scrollable range are updated accordingly. Interfaces for setting, resetting, and obtaining attributes are supported.<br> The priority of this attribute is higher than that of [NODE_WATER_FLOW_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype). If both of them are set, the end of this attribute takes effect, and [NODE_WATER_FLOW_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) does not take effect.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.object The parameter type is [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md), which is used as the tail display component of the waterfall component. Default value: nullptr. </li> </ul> **Return value of the attribute obtaining method[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)format: * * <ul> <li>.object as the [ArkUI_NodeHandle](capi-arkui-nativemodule-arkui-node8h.md) object of the display component as the tail of the Waterfall Flow component. </li> </ul>

<!--Device-NODE_WATER_FLOW_SET_FOOTER = 1010016--><!--Device-NODE_WATER_FLOW_SET_FOOTER = 1010016-End-->

**Since**: 26.1.0

### NODE_WATER_FLOW_STICKY

```c
NODE_WATER_FLOW_STICKY = 1010017
```

**Description**

For the head display assembly set by [NODE_WATER_FLOW_SET_HEADER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) and the tail display assembly set by [NODE_WATER_FLOW_SET_FOOTER](capi-arkui-nodeattributetype.md#arkui_nodeattributetype), set whether the head is ceiling-mounted and whether the tail is bottom-mounted. This parameter is valid only when the head or tail display component is set. Interfaces for setting, resetting, and obtaining attributes are supported.The format of * as the return value of the attribute setting method parameter and attribute obtaining method [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) is as follows:<br> **Property Setting Method Parameter[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) Format: * * <ul> <li>.value[0].i32: ceiling and bottom styles of the head and tail display components. The parameter type is [ArkUI_StickyStyle](capi-list-h.md#arkui_stickystyle). Default value: ARKUI_STICKY_ FLIGHT_NONE. </li> </ul> **Return value of the attribute obtaining method[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)format: * * <ul> <li>.value[0].i32: ceiling and bottom styles of the head and tail display components. The parameter type is [ArkUI_StickyStyle](capi-list-h.md#arkui_stickystyle). </li> </ul>

<!--Device-NODE_WATER_FLOW_STICKY = 1010017--><!--Device-NODE_WATER_FLOW_STICKY = 1010017-End-->

**Since**: 26.1.0


