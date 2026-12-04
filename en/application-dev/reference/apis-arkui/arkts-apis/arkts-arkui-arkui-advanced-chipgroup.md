# @ohos.arkui.advanced.ChipGroup

The **ChipGroup** component provides chip group capabilities, supporting single-selection or multi-selection modes,
 customizable styles, icons, and spacing, as well as selected state management and event callbacks. It is suitable for
 various scenarios such as file categorization, resource filtering, tag selection, and content grouping, helping
 developers quickly implement selection functionality while delivering a consistent visual and interactive experience.

> **NOTE**
 >
 > - If the **ChipGroup** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) or
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically
 > generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node
 > rather than the **ChipGroup** component itself. As a result, the configured universal attributes and universal
 > events may fail to take effect or behave as intended. For this reason, avoid using universal attributes and events
 > with the **ChipGroup** component.

## Child Components

None

## Modules to Import

```TypeScript
import { IconOptions, LabelOptions as ChipItemLabelOptions, ChipGroupItemOptions, ChipItemStyle, ChipGroupSpaceOptions, IconItemOptions, IconGroupSuffix, ChipGroup, SuffixImageIconOptions, SymbolItemOptions } from '@kit.ArkUI';
```

## Summary

### Structs

| Name | Description |
| --- | --- |
| [ChipGroup](arkts-arkui-arkui-advanced-chipgroup-chipgroup-s.md) | Creates a **ChipGroup** component. |
| [IconGroupSuffix](arkts-arkui-arkui-advanced-chipgroup-icongroupsuffix-s.md) | Defines the suffix area icon of a ChipGroup. It is used in the configurable suffix property, which displays custom content at the far right of the ChipGroup component. |

<!--Del-->
### Structs(System API)

| Name | Description |
| --- | --- |
| [ChipGroup](arkts-arkui-arkui-advanced-chipgroup-chipgroup-s-sys.md) | Creates a **ChipGroup** component. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [ChipGroupItemOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupitemoptions-i.md) | Defines the specific attributes of individual chips. |
| [ChipGroupPaddingOptions](arkts-arkui-arkui-advanced-chipgroup-chipgrouppaddingoptions-i.md) | Defines the top and bottom padding of a **ChipGroup** component, which is used to control the overall height of the **ChipGroup**. |
| [ChipGroupSpaceOptions](arkts-arkui-arkui-advanced-chipgroup-chipgroupspaceoptions-i.md) | Defines the left and right padding of the chip group, and the spacing between chips. |
| [ChipItemStyle](arkts-arkui-arkui-advanced-chipgroup-chipitemstyle-i.md) | Defines the common attributes of chips. |
| [IconItemOptions](arkts-arkui-arkui-advanced-chipgroup-iconitemoptions-i.md) | Defines the trailing builder API, which is used to configure the display properties of the trailing icon and its background area. |
| [IconOptions](arkts-arkui-arkui-advanced-chipgroup-iconoptions-i.md) | Defines the common attributes of icons. |
| [LabelOptions](arkts-arkui-arkui-advanced-chipgroup-labeloptions-i.md) | Defines the text attributes. |
| [SuffixImageIconOptions](arkts-arkui-arkui-advanced-chipgroup-suffiximageiconoptions-i.md) | Defines the configuration options for suffix icons. |
| [SymbolItemOptions](arkts-arkui-arkui-advanced-chipgroup-symbolitemoptions-i.md) | Defines the suffix icon option type for **ChipGroup**. |
