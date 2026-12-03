# ToolBarScrollController

```TypeScript
export declare class ToolBarScrollController extends ToolBarHideController
```

跟随滚动事件控制工具栏显隐的控制器。

**继承/实现关系：** ToolBarScrollController extends [ToolBarHideController](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidecontroller-c.md)

**起始版本：** 26.1.0

**装饰器类型：** @ObservedV2

<!--Device-unnamed-export declare class ToolBarScrollController extends ToolBarHideController--><!--Device-unnamed-export declare class ToolBarScrollController extends ToolBarHideController-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 导入模块

```TypeScript
import { ToolBarState, DockArea, DockCornerMode, ToolBarSafeAreaMode, HandednessAdaptationMode, ToolBarFloatingOptions, ToolBarFloatingConfigs, ToolBarMinimizeOptions, ToolBarMinimizeConfigs, ToolBarController, ToolBarInitialParams, ToolBarParams, ToolBarConfigs, ToolBarCallbacks, ToolBarDockOffsetOptions, ToolBarSafeAreaOptions, ToolBarContainerOptions, ToolBarContainerConfigs, ToolBarHideMode, ToolBarHideController, ToolBarScrollController, ToolBarContainer, ToolBarDragStateCallback, ToolBarDragOffsetCallback, ToolBarStateCallback, ToolBarDockCallback, } from '@kit.ArkUI';
```

## constructor

```TypeScript
constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)
```

构造ToolBarScrollController实例。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)--><!--Device-ToolBarScrollController-constructor(hideMode?: ToolBarHideMode, scroller?: Scroller, hideOffsetThreshold?: LengthMetrics)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| hideMode | [ToolBarHideMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidemode-e.md) | 否 | 初始隐藏模式。 |
| scroller | [Scroller](../arkts-components/arkts-arkui-scroll-comp-scroller-c.md) | 否 | 驱动显隐的滚动控制器。 |
| hideOffsetThreshold | [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md) | 否 | 偏移阈值，默认单位为vp。 |

## hideMode

```TypeScript
hideMode: ToolBarHideMode
```

当前隐藏模式。默认值：ToolBarHideMode.DEFAULT。

**类型：** [ToolBarHideMode](arkts-arkui-arkui-advanced-toolbarcontainer-toolbarhidemode-e.md)

**起始版本：** 26.1.0

**装饰器类型：** @Trace

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-hideMode: ToolBarHideMode--><!--Device-ToolBarScrollController-hideMode: ToolBarHideMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## hideOffsetThreshold

```TypeScript
hideOffsetThreshold: LengthMetrics
```

触发隐藏/显示的滚动偏移阈值。默认值：56vp。

**类型：** [LengthMetrics](arkts-arkui-graphics-lengthmetrics-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-hideOffsetThreshold: LengthMetrics--><!--Device-ToolBarScrollController-hideOffsetThreshold: LengthMetrics-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onScrollEdge

```TypeScript
readonly onScrollEdge: OnScrollEdgeCallback
```

驱动显隐的滚动边缘回调。

**类型：** [OnScrollEdgeCallback](../arkts-components/arkts-arkui-scroll-comp-onscrolledgecallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-readonly onScrollEdge: OnScrollEdgeCallback--><!--Device-ToolBarScrollController-readonly onScrollEdge: OnScrollEdgeCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onScrollStop

```TypeScript
readonly onScrollStop: VoidCallback
```

驱动显隐的滚动停止回调。

**类型：** [VoidCallback](arkts-arkui-voidcallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-readonly onScrollStop: VoidCallback--><!--Device-ToolBarScrollController-readonly onScrollStop: VoidCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onWillScroll

```TypeScript
readonly onWillScroll: OnWillScrollCallback
```

驱动显隐的滚动回调。与通用滚动组件的onWillScroll回调匹配，可直接传它们的onWillScroll属性。

**类型：** [OnWillScrollCallback](../arkts-components/arkts-arkui-common-comp-onwillscrollcallback-t.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-readonly onWillScroll: OnWillScrollCallback--><!--Device-ToolBarScrollController-readonly onWillScroll: OnWillScrollCallback-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## scroller

```TypeScript
scroller?: Scroller
```

驱动显隐的滚动控制器。默认值：undefined，表示无滚动控制器。

**类型：** [Scroller](../arkts-components/arkts-arkui-scroll-comp-scroller-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-ToolBarScrollController-scroller?: Scroller--><!--Device-ToolBarScrollController-scroller?: Scroller-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
