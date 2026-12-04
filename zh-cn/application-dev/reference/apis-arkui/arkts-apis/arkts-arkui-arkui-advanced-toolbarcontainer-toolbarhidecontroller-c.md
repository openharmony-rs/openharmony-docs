# ToolBarHideController

```TypeScript
export declare class ToolBarHideController
```

工具栏显隐控制器。

**起始版本：** 26.1.0

<!--Device-unnamed-export declare class ToolBarHideController--><!--Device-unnamed-export declare class ToolBarHideController-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## getVisibility

```TypeScript
getVisibility(): Visibility
```

获取当前显隐状态。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarHideController-getVisibility(): Visibility--><!--Device-ToolBarHideController-getVisibility(): Visibility-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Visibility](arkts-arkui-visibility-e.md) | 当前显隐状态。 |

## hide

```TypeScript
hide(): void
```

隐藏工具栏。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarHideController-hide(): void--><!--Device-ToolBarHideController-hide(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## show

```TypeScript
show(): void
```

显示工具栏。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarHideController-show(): void--><!--Device-ToolBarHideController-show(): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
