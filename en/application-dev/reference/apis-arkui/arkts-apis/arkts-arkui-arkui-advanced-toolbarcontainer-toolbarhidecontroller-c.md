# ToolBarHideController

```TypeScript
export declare class ToolBarHideController
```

Defines a controller for imperatively showing or hiding a toolbar.

**Since:** 26.1.0

<!--Device-unnamed-export declare class ToolBarHideController--><!--Device-unnamed-export declare class ToolBarHideController-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Modules to Import

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## getVisibility

```TypeScript
getVisibility(): Visibility
```

Obtains the current visibility of the toolbar.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarHideController-getVisibility(): Visibility--><!--Device-ToolBarHideController-getVisibility(): Visibility-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Return value:**

| Type | Description |
| --- | --- |
| [Visibility](arkts-arkui-visibility-e.md) | Current visibility. |

## hide

```TypeScript
hide(): void
```

Hides the toolbar.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarHideController-hide(): void--><!--Device-ToolBarHideController-hide(): void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## show

```TypeScript
show(): void
```

Shows the toolbar.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-ToolBarHideController-show(): void--><!--Device-ToolBarHideController-show(): void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
