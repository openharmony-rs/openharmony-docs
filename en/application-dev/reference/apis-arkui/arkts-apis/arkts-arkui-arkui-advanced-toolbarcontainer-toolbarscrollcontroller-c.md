# ToolBarScrollController

```TypeScript
export declare class ToolBarScrollController extends ToolBarHideController
```

Defines a controller that shows or hides a toolbar based on scroll events.

**Inheritance/Implementation:** ToolBarScrollController extends [ToolBarHideController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidecontroller-c.md)

**Since:** 26.1.0

**Decorator:** @ObservedV2

<!--Device-unnamed-export declare class ToolBarScrollController extends ToolBarHideController--><!--Device-unnamed-export declare class ToolBarScrollController extends ToolBarHideController-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)
```

Constructs a ToolBarScrollController instance.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)--><!--Device-ToolBarScrollController-constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| hideMode | [ToolBarHideMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidemode-e.md) | No | Initial hide mode. |
| scroller | [Scroller](../arkts-components/arkts-arkui-scroll-comp-scroller-c.md) | No | Scroller that drives show/hide. |
| hideOffsetThreshold | [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md) | No | Offset threshold. |

## hideMode

```TypeScript
hideMode: ToolBarHideMode
```

Current hide mode. Default value: ToolBarHideMode.DEFAULT.

**Type:** [ToolBarHideMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidemode-e.md)

**Since:** 26.1.0

**Decorator:** @Trace

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-hideMode: ToolBarHideMode--><!--Device-ToolBarScrollController-hideMode: ToolBarHideMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## hideOffsetThreshold

```TypeScript
hideOffsetThreshold: LengthMetrics
```

Offset threshold used to trigger hiding or showing. Default value: 56vp.

**Type:** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-hideOffsetThreshold: LengthMetrics--><!--Device-ToolBarScrollController-hideOffsetThreshold: LengthMetrics-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onScrollEdge

```TypeScript
readonly onScrollEdge: OnScrollEdgeCallback
```

Scroll edge callback that drives the hide/show behavior. It matches the Scroll component's onScrollEdge callback and can be passed to Scroll's onScrollEdge attribute directly.

**Type:** [OnScrollEdgeCallback](../arkts-components/arkts-arkui-scroll-comp-onscrolledgecallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-readonly onScrollEdge: OnScrollEdgeCallback--><!--Device-ToolBarScrollController-readonly onScrollEdge: OnScrollEdgeCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onScrollStop

```TypeScript
readonly onScrollStop: VoidCallback
```

Scroll stop callback that drives the hide/show behavior. It matches the Scroll component's onScrollStop callback and can be passed to Scroll's onScrollStop attribute directly.

**Type:** [VoidCallback](arkts-arkui-voidcallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-readonly onScrollStop: VoidCallback--><!--Device-ToolBarScrollController-readonly onScrollStop: VoidCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## onWillScroll

```TypeScript
readonly onWillScroll: OnWillScrollCallback
```

Scroll callback that drives the hide/show behavior. It matches the generic scrollable onWillScroll callback used by List, Grid, WaterFlow, and Scroll, and can be passed to their onWillScroll attribute directly.

**Type:** [OnWillScrollCallback](../arkts-components/arkts-arkui-common-comp-onwillscrollcallback-t.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-readonly onWillScroll: OnWillScrollCallback--><!--Device-ToolBarScrollController-readonly onWillScroll: OnWillScrollCallback-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## scroller

```TypeScript
scroller?: Scroller
```

Scroller that drives the hide/show behavior.

**Type:** [Scroller](../arkts-components/arkts-arkui-scroll-comp-scroller-c.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarScrollController-scroller?: Scroller--><!--Device-ToolBarScrollController-scroller?: Scroller-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
