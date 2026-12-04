# @ohos.arkui.advanced.FoldSplitContainer

The **FoldSplitContainer** component implements split-screen layout, providing region control for two-panel and three
 -panel layouts on foldable screens in the expanded state (device fully unfolded), hover state (device half-folded),
 and folded state (device fully folded). It is suitable for responsive layout adaptation scenarios in foldable screen
 apps, helping developers implement intelligent split-panel layouts across multiple screen states and improving user
 experience. For details about fold status, see [display.FoldStatus](arkts-arkui-display-foldstatus-e.md).

> **NOTE**
 >
 > - When the window width is less than or equal to 600 vp, the split-screen layout is used by default. When the
 > window width is greater than 600 vp, an expanded area can be supported in addition to the top-bottom split. When
 > the window width is greater than 600 vp and the device is in landscape half-folded state, the hover state layout
 > can be triggered. In the hover state layout, the crease area is avoided and the expanded area cannot cross the
 > crease area. In the hover state, you can set not to display the expanded area. For details, see
 > [Examples](../../../reference/apis-arkui/arkui-ts/ohos-arkui-advanced-FoldSplitContainer.md#examples).
 >
 > - If the **FoldSplitContainer** component has [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) or
 > [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) configured, the compiler toolchain automatically
 > generates an additional \_\_Common\_\_ node and mounts the universal attributes and universal events on this node
 > rather than the **FoldSplitContainer** component itself. As a result, the configured universal attributes and
 > universal events may fail to take effect or behave as intended. For this reason, avoid using universal attributes
 > and events with the **FoldSplitContainer** component.

## Child Components

Not supported

## Modules to Import

```TypeScript
import { ExtraRegionPosition, ExpandedRegionLayoutOptions, HoverModeRegionLayoutOptions, FoldedRegionLayoutOptions, PresetSplitRatio, FoldSplitContainer, HoverModeStatus, OnHoverStatusChangeHandler, } from '@kit.ArkUI';
```

## Summary

### Structs

| Name | Description |
| --- | --- |
| [FoldSplitContainer](arkts-arkui-arkui-advanced-foldsplitcontainer-foldsplitcontainer-s.md) | Implements region control for the two-panel split-screen layout (primary area + secondary area) and three-panel layout (primary area + secondary area + expanded area) on foldable screens in the expanded, hover, and folded states. |

### Interfaces

| Name | Description |
| --- | --- |
| [ExpandedRegionLayoutOptions](arkts-arkui-arkui-advanced-foldsplitcontainer-expandedregionlayoutoptions-i.md) | Defines layout information for the expanded state. |
| [FoldedRegionLayoutOptions](arkts-arkui-arkui-advanced-foldsplitcontainer-foldedregionlayoutoptions-i.md) | Defines the layout information for the folded state. |
| [HoverModeRegionLayoutOptions](arkts-arkui-arkui-advanced-foldsplitcontainer-hovermoderegionlayoutoptions-i.md) | Defines layout information for the hover state. |
| [HoverModeStatus](arkts-arkui-arkui-advanced-foldsplitcontainer-hovermodestatus-i.md) | Provides device or application information covering fold status, hover mode, application rotation, and window status type. |

### Types

| Name | Description |
| --- | --- |
| [OnHoverStatusChangeHandler](arkts-arkui-onhoverstatuschangehandler-t.md) | Defines an event handler for hover state changes. |

### Enums

| Name | Description |
| --- | --- |
| [ExtraRegionPosition](arkts-arkui-arkui-advanced-foldsplitcontainer-extraregionposition-e.md) | Provides the position information of the extra region. |
| [PresetSplitRatio](arkts-arkui-arkui-advanced-foldsplitcontainer-presetsplitratio-e.md) | Enumerates the split ratios. |
