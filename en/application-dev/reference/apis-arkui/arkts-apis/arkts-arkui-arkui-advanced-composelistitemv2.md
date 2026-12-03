# @ohos.arkui.advanced.ComposeListItemV2

The **ComposeListItemV2** component is used to display a series of list items with the same width, suitable for
 presenting continuous, multi-row combinations of similar data (such as images and text).

This component is implemented based on
 [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared
 with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1),
 state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no
 longer limited to the component level. With state management V2, you can more flexibly control the data and state of
 list items through this component, achieving more efficient UI refresh.

> **NOTE**
 >
 > - If [universal attributes](../arkts-components/arkts-arkui-common-comp.md) and
 > [universal events](../arkts-components/arkts-arkui-common-comp.md) are set for **ComposeListItemV2**, the compilation
 > toolchain will generate an additional node \_\_Common\_\_ and mount the universal attributes or universal events on
 > \_\_Common\_\_, rather than directly applying them to **ComposeListItemV2** itself. This may cause the set
 > universal attributes or universal events to not take effect or behave unexpectedly. Therefore, it is not
 > recommended to set universal attributes and universal events on **ComposeListItemV2**.



## Modules to Import

```TypeScript
import { ComposeListItemV2, ContentItemV2, ContentItemV2Options, IconTypeV2, OperateButtonV2, OperateButtonV2Options, OperateCheckV2, OperateCheckV2Options, OperateIconV2, OperateIconV2Options, OperateItemV2, OperateItemV2Options } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ContentItemV2](arkts-arkui-arkui-advanced-composelistitemv2-contentitemv2-c.md) | Defines the left icon, icon size, and middle element text content displayed in the list item. |
| [OperateButtonV2](arkts-arkui-arkui-advanced-composelistitemv2-operatebuttonv2-c.md) | Defines the type of the right button element of the list item. |
| [OperateCheckV2](arkts-arkui-arkui-advanced-composelistitemv2-operatecheckv2-c.md) | Defines the **Switch**, **CheckBox**, and **Radio** types for the right element of the list item. You can set the corresponding attribute based on the type. |
| [OperateIconV2](arkts-arkui-arkui-advanced-composelistitemv2-operateiconv2-c.md) | Defines the type of the right icon element of the list item. |
| [OperateItemV2](arkts-arkui-arkui-advanced-composelistitemv2-operateitemv2-c.md) | Defines the element types for the right element of list items. |

### Structs

| Name | Description |
| --- | --- |
| [ComposeListItemV2](arkts-arkui-arkui-advanced-composelistitemv2-composelistitemv2-s.md) | Defines the left element, middle element, and right display content of the list item. |

### Interfaces

| Name | Description |
| --- | --- |
| [ContentItemV2Options](arkts-arkui-arkui-advanced-composelistitemv2-contentitemv2options-i.md) | Defines the options for the **ContentItemV2** constructor. |
| [OperateButtonV2Options](arkts-arkui-arkui-advanced-composelistitemv2-operatebuttonv2options-i.md) | Defines options for the **OperateButtonV2** constructor. |
| [OperateCheckV2Options](arkts-arkui-arkui-advanced-composelistitemv2-operatecheckv2options-i.md) | Defines options for the **OperateCheckV2** constructor. |
| [OperateIconV2Options](arkts-arkui-arkui-advanced-composelistitemv2-operateiconv2options-i.md) | Defines options for the **OperateIconV2** constructor. |
| [OperateItemV2Options](arkts-arkui-arkui-advanced-composelistitemv2-operateitemv2options-i.md) | Defines the options for the **OperateItemV2** constructor. |

### Types

| Name | Description |
| --- | --- |
| [OnActionCallback](arkts-arkui-composelistitemv2-onactioncallback-t.md) | Defines the callback triggered for the tap event of the right icon or arrow of the list item. |
| [OnChangeCallback](arkts-arkui-onchangecallback-t.md) | Defines the callback triggered when the state of the right element **Switch**, **CheckBox**, or **Radio** of the list item changes. |

### Enums

| Name | Description |
| --- | --- |
| [IconTypeV2](arkts-arkui-arkui-advanced-composelistitemv2-icontypev2-e.md) | Enumerates icon types for the left element of list items. |
