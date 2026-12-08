# Accessibility

## Overview

Enumerates the attribute types that can be set by ArkUI on the native side.

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**Header file**: [native_node.h](capi-native-node-h.md)

### NODE_ACCESSIBILITY_GROUP

```c
NODE_ACCESSIBILITY_GROUP
```

**Description**

Sets the accessibility group. This attribute can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.value[0].i32: Accessibility group. The value <b>1</b> means that the component and all its child components form an entire selectable component.</li> <li>In this case, the accessibility service will no longer be available for the content of its child components.</li> <li>The value is <b>1</b> or <b>0</b>.</li> </ul> **Format of the return value [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md):** <ul> <li>.value[0].i32: Accessibility group. The value <b>1</b> means that the component and all its child components form an entire selectable component.</li> <li>In this case, the accessibility service will no longer be available for the content of its child components.</li> <li>The value is <b>1</b> or <b>0</b>.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_GROUP--><!--Device-NODE_ACCESSIBILITY_GROUP-End-->

**Since**: 12

### NODE_ACCESSIBILITY_TEXT

```c
NODE_ACCESSIBILITY_TEXT
```

**Description**

Sets the accessibility text. This attribute can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.string: accessibility text.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_TEXT--><!--Device-NODE_ACCESSIBILITY_TEXT-End-->

**Since**: 12

### NODE_ACCESSIBILITY_MODE

```c
NODE_ACCESSIBILITY_MODE
```

**Description**

Sets the accessibility service model. This attribute can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.value[0].i32: accessibility service model. The parameter type is [ArkUI_AccessibilityMode](capi-native-type-h.md#arkui_accessibilitymode).</li> </ul> **Format of the return value [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md):** <ul> <li>.value[0].i32: accessibility service model. The parameter type is [ArkUI_AccessibilityMode](capi-native-type-h.md#arkui_accessibilitymode).</li> </ul>

<!--Device-NODE_ACCESSIBILITY_MODE--><!--Device-NODE_ACCESSIBILITY_MODE-End-->

**Since**: 12

### NODE_ACCESSIBILITY_DESCRIPTION

```c
NODE_ACCESSIBILITY_DESCRIPTION
```

**Description**

Sets the accessibility description. This attribute can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.string: accessibility description.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_DESCRIPTION--><!--Device-NODE_ACCESSIBILITY_DESCRIPTION-End-->

**Since**: 12

### NODE_ACCESSIBILITY_ID

```c
NODE_ACCESSIBILITY_ID = 87
```

**Description**

Accessible ID, which can be obtained as required through APIs.<br> **Format of the return value [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md):** <ul> <li>.value[0].i32: Accessible ID.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_ID = 87--><!--Device-NODE_ACCESSIBILITY_ID = 87-End-->

**Since**: 12

### NODE_ACCESSIBILITY_ACTIONS

```c
NODE_ACCESSIBILITY_ACTIONS = 88
```

**Description**

Define accessible actions, which can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.value[0].u32: accessible action types, and uses the [ArkUI_AccessibilityActionType](capi-native-type-h.md#arkui_accessibilityactiontype) enumeration value.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_ACTIONS = 88--><!--Device-NODE_ACCESSIBILITY_ACTIONS = 88-End-->

**Since**: 12

### NODE_ACCESSIBILITY_ROLE

```c
NODE_ACCESSIBILITY_ROLE = 89
```

**Description**

Define accessible role, which can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.value[0].u32: accessible role type, and uses the [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype) enumeration value.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_ROLE = 89--><!--Device-NODE_ACCESSIBILITY_ROLE = 89-End-->

**Since**: 12

### NODE_ACCESSIBILITY_STATE

```c
NODE_ACCESSIBILITY_STATE = 90
```

**Description**

Define accessible state, which can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.object: the parameter type is [ArkUI_AccessibilityState](capi-arkui-nativemodule-arkui-accessibilitystate.md).</li> </ul>

<!--Device-NODE_ACCESSIBILITY_STATE = 90--><!--Device-NODE_ACCESSIBILITY_STATE = 90-End-->

**Since**: 12

### NODE_ACCESSIBILITY_VALUE

```c
NODE_ACCESSIBILITY_VALUE = 91
```

**Description**

Define accessible value, which can be set, reset, and obtained as required through APIs.<br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.object: the parameter type is [ArkUI_AccessibilityValue](capi-arkui-nativemodule-arkui-accessibilityvalue.md).</li> </ul>

<!--Device-NODE_ACCESSIBILITY_VALUE = 91--><!--Device-NODE_ACCESSIBILITY_VALUE = 91-End-->

**Since**: 12

### NODE_ACCESSIBILITY_NEXT_FOCUS_ID

```c
NODE_ACCESSIBILITY_NEXT_FOCUS_ID = 124
```

**Description**

[NODE_ID](capi-arkui-nodeattributetype.md#arkui_nodeattributetype) of the next focus component for accessibility of this component. After the node ID of the component is set, the accessibility service searches for the component whose node ID is the same as that of the next focus component on the current page. If no such component exists, the setting is invalid. This attribute can be set, reset, and obtained as required through APIs.<br> The format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute and the format of the return value **ArkUI_AttributeItem** are as follows.<br><br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.string: accessibility next focus ID.</li> </ul> **Format of the return value [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md):** <ul> <li>.string: accessibility next focus ID.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_NEXT_FOCUS_ID = 124--><!--Device-NODE_ACCESSIBILITY_NEXT_FOCUS_ID = 124-End-->

**Since**: 26.0.0

### NODE_ACCESSIBILITY_DEFAULT_FOCUS

```c
NODE_ACCESSIBILITY_DEFAULT_FOCUS = 125
```

**Description**

Default focus flag for accessibility to find the default focus component. This attribute can be set, reset, and obtained as required through APIs.<br> The format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute and the format of the return value **ArkUI_AttributeItem** are as follows.<br><br> **Format of the [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md) parameter for setting the attribute:** <ul> <li>.value[0].i32: Accessibility default focus. The value <b>1</b> means that the component is defined as default focus in accessibility services.</li> <li>The value is <b>1</b> or <b>0</b>.</li> </ul> **Format of the return value [ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md):** <ul> <li>.value[0].i32: Accessibility default focus. The value <b>1</b> means that the component is defined as default focus in accessibility services.</li> <li>The value is <b>1</b> or <b>0</b>.</li> </ul>

<!--Device-NODE_ACCESSIBILITY_DEFAULT_FOCUS = 125--><!--Device-NODE_ACCESSIBILITY_DEFAULT_FOCUS = 125-End-->

**Since**: 26.0.0


