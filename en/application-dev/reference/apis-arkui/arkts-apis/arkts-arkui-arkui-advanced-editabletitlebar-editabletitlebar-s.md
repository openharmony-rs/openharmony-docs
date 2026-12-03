# EditableTitleBar

```TypeScript
export declare struct EditableTitleBar
```

An editable title bar component that provides a standard title bar implementation for editing scenarios. It supports custom left button types (back/cancel), profile picture display, right-side menu items, background blur styles, and other features. It is suitable for scenarios requiring content editing and multi-selection operations, such as album multi-select editing, text editors, and form editing pages. This component encapsulates common UI interaction patterns for editing scenarios (left close, right confirm), so developers do not need to implement the title bar layout and interaction logic themselves. It enables rapid construction of editing pages that comply with design specifications, improving development efficiency and ensuring UI consistency. It also supports accessibility property configuration to meet accessibility requirements.

> **NOTE:** 
> 
> - This component can be used only in the stage model.
> 
> - If the **EditableTitleBar** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) and [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node rather than the **EditableTitleBar** component itself. As a result, the configured universal attributes and universal events may fail to take effect or behave as intended. For this reason, avoid using universal attributes and events with the **EditableTitleBar** component.

**Since:** 10

**Decorator:** @Component

<!--Device-unnamed-export declare struct EditableTitleBar--><!--Device-unnamed-export declare struct EditableTitleBar-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { EditableLeftIconType, EditableTitleBar, EditableTitleBarMenuItem, EditableTitleBarItem, EditableTitleBarOptions } from '@kit.ArkUI';
```

## contentMargin

```TypeScript
contentMargin?: LocalizedMargin
```

Content margin. Negative numbers are not supported.

Default value:

{start: LengthMetrics.resource(*$r('sys.float.margin_left')*), end: LengthMetrics.resource(*$r('sys.float.margin_right')*)}

**Type:** [LocalizedMargin](arkts-arkui-localizedmargin-t.md)

**Default:** {start: LengthMetrics.resource($r('sys.float.margin_left')), <br> end: LengthMetrics.resource($r('sys.float.margin_right'))}

**Since:** 12

**Decorator:** @Prop

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-EditableTitleBar-contentMargin?: LocalizedMargin--><!--Device-EditableTitleBar-contentMargin?: LocalizedMargin-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## imageItem

```TypeScript
imageItem?: EditableTitleBarItem
```

A single menu item for the profile picture on the left. This parameter is required to display a profile picture on the left side of the title bar. If this parameter is not passed, the default value is used and no profile picture is displayed.

Default value: **undefined**

Note: Accessibility properties are not supported.

**Type:** [EditableTitleBarItem](arkts-arkui-editabletitlebaritem-t.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-EditableTitleBar-imageItem?: EditableTitleBarItem--><!--Device-EditableTitleBar-imageItem?: EditableTitleBarItem-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## isSaveIconRequired

```TypeScript
isSaveIconRequired: boolean
```

Whether to show the save button on the right. The value **true** indicates that the save button on the right is required, and **false** indicates the opposite.

Default value: **true**

**Note:** This parameter is not decorated with **@Require**, so it is not mandatory during construction. When **isSaveIconRequired** is set to **false**, the save button is not displayed and the **onSave** callback is not triggered.

**Type:** boolean

**Default:** true

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-EditableTitleBar-isSaveIconRequired: boolean--><!--Device-EditableTitleBar-isSaveIconRequired: boolean-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## leftIconDefaultFocus

```TypeScript
leftIconDefaultFocus?: boolean
```

Whether the left icon is the default focus. The value **true** indicates that it is the default focus, and **false** indicates the opposite.

Default value: **false**

**Note:** If multiple operable areas are set as the default focus simultaneously, the first one in display order among them is the default focus.

**Type:** boolean

**Default:** { false }

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-EditableTitleBar-leftIconDefaultFocus?: boolean--><!--Device-EditableTitleBar-leftIconDefaultFocus?: boolean-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## leftIconStyle

```TypeScript
leftIconStyle: EditableLeftIconType
```

Type of the icon on the left.

Default value: **EditableLeftIconType.Back**

**Type:** [EditableLeftIconType](arkts-arkui-arkui-advanced-editabletitlebar-editablelefticontype-e.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-EditableTitleBar-leftIconStyle: EditableLeftIconType--><!--Device-EditableTitleBar-leftIconStyle: EditableLeftIconType-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## menuItems

```TypeScript
menuItems?: Array<EditableTitleBarMenuItem>
```

List of menu items on the right. This parameter is required to display custom buttons on the right of the title bar. If this parameter is not passed, the default value is used, and no menu item list is displayed on the right.

Default value: **undefined**

**Type:** Array&lt;[EditableTitleBarMenuItem](arkts-arkui-arkui-advanced-editabletitlebar-editabletitlebarmenuitem-c.md)&gt;

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-EditableTitleBar-menuItems?: Array<EditableTitleBarMenuItem>--><!--Device-EditableTitleBar-menuItems?: Array<EditableTitleBarMenuItem>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onCancel

```TypeScript
onCancel?: () => void
```

Cancel action event, which is triggered when the left button is of the Cancel type. This parameter is required to customize the return or cancel operation logic. If this parameter is not specified, clicking the button on the left does not respond.

Default value: **() =&gt; void**

Back action event, which is triggered when the button on the left side is of the Back type, since API version 12.

**Type:** () =&gt; void

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-EditableTitleBar-onCancel?: () => void--><!--Device-EditableTitleBar-onCancel?: () => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onSave

```TypeScript
onSave?: () => void
```

Save button click event. This parameter is required to customize the save operation logic. If this parameter is not specified, clicking the button does not respond.

Default value: **() =&gt; void**

**Type:** () =&gt; void

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-EditableTitleBar-onSave?: () => void--><!--Device-EditableTitleBar-onSave?: () => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## options

```TypeScript
options: EditableTitleBarOptions
```

Title style.

Default value:

{

safeAreaTypes: [SafeAreaType.SYSTEM],

safeAreaEdges: [SafeAreaEdge.TOP],

backgroundColor: '#00000000'

}

**NOTE:** 

If not decorated by @Require, this parameter is not subject to mandatory validation during construction.

**Type:** [EditableTitleBarOptions](arkts-arkui-arkui-advanced-editabletitlebar-editabletitlebaroptions-i.md)

**Default:** {expandSafeAreaTypes: SafeAreaType.SYSTEM, expandSafeAreaEdges: SafeAreaEdge.TOP}

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-EditableTitleBar-options: EditableTitleBarOptions--><!--Device-EditableTitleBar-options: EditableTitleBarOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## saveIconDefaultFocus

```TypeScript
saveIconDefaultFocus?: boolean
```

Whether the save icon is the default focus. The value **true** indicates that it is the default focus, and **false** indicates the opposite.

Default value: **false**

**Note:** This attribute takes effect only when the save button on the right is required (**isSaveIconRequired** is **true**). If multiple operable areas are set as the default focus simultaneously, the first one in display order among them is the default focus.

**Type:** boolean

**Default:** { false }

**Since:** 18

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-EditableTitleBar-saveIconDefaultFocus?: boolean--><!--Device-EditableTitleBar-saveIconDefaultFocus?: boolean-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## subtitle

```TypeScript
subtitle?: ResourceStr
```

Subtitle. Pass this parameter when supplementary information needs to be displayed below the title. If not passed, no subtitle is displayed.

Default value: **''**, indicating that the subtitle content is empty.

**Type:** [ResourceStr](arkts-arkui-resourcestr-t.md)

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-EditableTitleBar-subtitle?: ResourceStr--><!--Device-EditableTitleBar-subtitle?: ResourceStr-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## title

```TypeScript
title: ResourceStr
```

Title.

Default value: **''**, indicating that the title is empty.

**Type:** [ResourceStr](arkts-arkui-resourcestr-t.md)

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-EditableTitleBar-title: ResourceStr--><!--Device-EditableTitleBar-title: ResourceStr-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
