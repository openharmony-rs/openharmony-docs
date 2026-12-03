# @ohos.arkui.advanced.ChipGroupV2

The **ChipGroupV2** component provides a chip group container that supports single or multiple selection, custom
 styles and spacing, and custom suffix content. It is suitable for scenarios such as file or resource content
 categorization, tag selection, and filtering, helping you quickly build visually appealing and interactive chip group
 UIs.

This component is implemented based on
 [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared
 with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1),
 state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no
 longer limited to the component level. With state management V2, you can control component data and state more
 flexibly, achieving more efficient UI refresh.

> **NOTE**
 >
 > - If the **ChipGroupV2** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) or
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically
 > generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node
 > rather than the **ChipGroupV2** component itself. As a result, the configured universal attributes and universal
 > events may fail to take effect or behave as intended. For this reason, avoid using universal attributes and events
 > with the **ChipGroupV2** component.

## Child Components

No child component can be set.

## Modules to Import

```TypeScript
import { ChipGroupV2ItemConfig, ChipGroupV2Item, ChipGroupV2Items, ChipGroupV2ItemStyleConfig, ChipGroupV2ItemStyle, ChipGroupV2SpaceConfig, ChipGroupV2Space, ChipGroupV2IconItemConfig, ChipGroupV2SymbolItemConfig, ChipGroupV2PaddingConfig, ChipGroupV2Padding, ChipGroupV2IconGroupSuffix, ChipGroupV2 } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ChipGroupV2Item](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2item-c.md) | Defines a single chip item in the **ChipGroupV2** component. |
| [ChipGroupV2Items](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2items-c.md) | Defines the array class of the **ChipGroupV2** item. |
| [ChipGroupV2ItemStyle](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2itemstyle-c.md) | Defines the common attribute class of **ChipV2**. |
| [ChipGroupV2Padding](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2padding-c.md) | Defines the top and bottom padding of **ChipGroupV2**, which is used to control its overall height. |
| [ChipGroupV2Space](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2space-c.md) | Defines the left and right padding of **ChipGroupV2** and the spacing between **ChipV2** components. |

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [ChipGroupV2ItemStyle](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2itemstyle-c-sys.md) | Defines the common attribute class of **ChipV2**. |
<!--DelEnd-->

### Structs

| Name | Description |
| --- | --- |
| [ChipGroupV2](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2-s.md) | Creates a **ChipGroupV2** component. |
| [ChipGroupV2IconGroupSuffix](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2icongroupsuffix-s.md) | Display custom content on the far right of the **ChipGroupV2** component. It supports configuring image icons, symbol icons, symbol icon configuration items, and icon background material styles. It is suitable for scenarios where an additional operation entry needs to be added at the end of a chip group. |

### Interfaces

| Name | Description |
| --- | --- |
| [ChipGroupV2IconItemConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2iconitemconfig-i.md) | Defines the configuration of the suffix icon item, which is used to set the style, interaction, and accessibility attributes of the suffix icon. |
| [ChipGroupV2ItemConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2itemconfig-i.md) | Defines the non-common attribute configuration of a **ChipV2**. |
| [ChipGroupV2ItemStyleConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2itemstyleconfig-i.md) | Defines the common attribute configuration of **ChipV2**. |
| [ChipGroupV2PaddingConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2paddingconfig-i.md) | Defines the top and bottom padding configuration of **ChipGroupV2**, which is used to control its overall height. |
| [ChipGroupV2SpaceConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2spaceconfig-i.md) | Defines the left and right padding of **ChipGroupV2** and the spacing configuration between **ChipV2** components. |
| [ChipGroupV2SymbolItemConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2symbolitemconfig-i.md) | Defines the configuration type of the suffix symbol icon. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ChipGroupV2ItemStyleConfig](arkts-arkui-arkui-advanced-chipgroupv2-chipgroupv2itemstyleconfig-i-sys.md) | Defines the common attribute configuration of **ChipV2**. |
<!--DelEnd-->
