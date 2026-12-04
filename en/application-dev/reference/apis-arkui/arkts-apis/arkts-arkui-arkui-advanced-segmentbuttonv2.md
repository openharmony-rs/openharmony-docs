# @ohos.arkui.advanced.SegmentButtonV2

The segmented button component is used to create tab-type, single-selection, or multi-selection capsule segmented
 buttons. It supports multiple option types such as text, icons, and symbols, as well as graphic-text hybrid
 configurations, and allows customization of fonts, colors, corner radii, and other styles. The tab segmented button
 is suitable for tab switching scenarios, the single-selection capsule segmented button is suitable for single-
 selection switching scenarios, and the multi-selection capsule segmented button is suitable for multi-selection
 filtering scenarios.

## Child Components

None

## Attributes

The [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are not supported.

## Events

The [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are not supported.

## Modules to Import

```TypeScript
import { SegmentButtonV2ItemOptions, OnSelectedIndexChange, OnSelectedIndexesChange, SegmentButtonV2Item, SegmentButtonV2Items, TabSegmentButtonV2, CapsuleSegmentButtonV2, SegmentButtonV2InteractionMode, MultiCapsuleSegmentButtonV2 } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [SegmentButtonV2Item](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2item-c.md) | **SegmentButtonV2** component option class, used to define properties such as the text and icon of a single segmented button item. |
| [SegmentButtonV2Items](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2items-c.md) | Represents items of the **SegmentButtonV2** component. |

### Structs

| Name | Description |
| --- | --- |
| [CapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-capsulesegmentbuttonv2-s.md) | Creates a single-selection capsule segmented button. |
| [MultiCapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-multicapsulesegmentbuttonv2-s.md) | Creates a multi-selection capsule segmented button. |
| [TabSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-tabsegmentbuttonv2-s.md) | Creates a tab segmented button. |

<!--Del-->
### Structs(System API)

| Name | Description |
| --- | --- |
| [CapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-capsulesegmentbuttonv2-s-sys.md) | Creates a single-selection capsule segmented button. |
| [MultiCapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-multicapsulesegmentbuttonv2-s-sys.md) | Creates a multi-selection capsule segmented button. |
| [TabSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-tabsegmentbuttonv2-s-sys.md) | Creates a tab segmented button. |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [SegmentButtonV2ItemOptions](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2itemoptions-i.md) | Defines segmented button item options. |

### Types

| Name | Description |
| --- | --- |
| [OnSelectedIndexChange](arkts-arkui-onselectedindexchange-t.md) | Defines a callback invoked when the selected segmented button item changes. |
| [OnSelectedIndexesChange](arkts-arkui-onselectedindexeschange-t.md) | Defines a callback invoked when the selected segmented button items change. |

### Enums

| Name | Description |
| --- | --- |
| [SegmentButtonV2InteractionMode](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2interactionmode-e.md) | Defines the drag interaction mode of the segmented button. |
