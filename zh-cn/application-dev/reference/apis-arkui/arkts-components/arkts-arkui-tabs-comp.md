# Tabs

通过页签进行内容视图切换的容器组件，每个页签对应一个内容视图。适用于应用底部导航栏、顶部页签切换、侧边栏导航等需要在不同内容视图间快速切换的场景。使用Tabs组件可以简化多视图导航的实现，提升用户切换效率。

> **说明：** 

> - 该组件从API version 11开始，支持安全区域避让特性，其[expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea)属性的默认值为expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.BOTTOM])。开发者可通过重写该属性覆盖默认行为。对于API version 11之前的版本，则需配合expandSafeArea属性手动实现安全区域避让。

## 子组件

仅支持子组件[TabContent](arkts-arkui-tabcontent-comp.md)，以及渲染控制类型[if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md)和[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md)，不建议自定义组件作为子组件。并且if/else和ForEach下也仅支持TabContent作为子组件，不建议自定义组件作为子组件。

> **说明：** 
> 
> Tabs子组件设置了通用属性[visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility)的值为None，或者设置值为Hidden时，对应子组件不显示，但依然会在视窗内占位。
> 
> 已经显示的Tabs子组件TabContent后续隐藏时不会被销毁，若需要页面懒加载和释放，可以参考
> [示例13](arkts-arkui-tabs-comp.md)。
> 
> Tabs设置[height](arkts-arkui-common-comp-commonmethod-c.md#height-1)为auto时，可根据子组件高度自适应高度大小。设置
> [width](arkts-arkui-common-comp-commonmethod-c.md#width-1)为auto时，可根据子组件宽度自适应宽度大小。

## Tabs

```TypeScript
Tabs(options?: TabsOptions)
```

创建Tabs容器。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TabsInterface-(options?: TabsOptions): TabsAttribute--><!--Device-TabsInterface-(options?: TabsOptions): TabsAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TabsOptions](arkts-arkui-tabs-comp-tabsoptions-i.md) | 否 | Tabs组件参数。 默认值：undefined，不设置参数时使用默认配置。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [TabsAttribute](arkts-arkui-tabs-comp-attribute.md) | 除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性： |
| [TabsController](arkts-arkui-tabs-comp-tabscontroller-c.md) | Tabs组件的控制器，用于控制Tabs组件进行页签切换。不支持一个TabsController控制多个Tabs组件。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [BarGridColumnOptions](arkts-arkui-tabs-comp-bargridcolumnoptions-i.md) | TabBar栅格化方式设置的对象，包括栅格模式下的column边距和间隔，以及小、中、大屏下，页签占用的columns数量。 |
| [DividerStyle](arkts-arkui-tabs-comp-dividerstyle-i.md) | 分割线样式对象。 |
| [FloatingTabBarStyle](arkts-arkui-tabs-comp-floatingtabbarstyle-i.md) | 提供浮动条模式选项的接口。 |
| [FloatingTabBarWidth](arkts-arkui-tabs-comp-floatingtabbarwidth-i.md) | 提供了一个接口，用于设置不同断点处的tab宽度的浮动栏宽度。 |
| [ScrollableBarModeOptions](arkts-arkui-tabs-comp-scrollablebarmodeoptions-i.md) | Scrollable模式下的TabBar的布局样式对象。 |
| [TabContentAnimatedTransition](arkts-arkui-tabs-comp-tabcontentanimatedtransition-i.md) | Tabs自定义切换动画相关信息。 |
| [TabContentTransitionProxy](arkts-arkui-tabs-comp-tabcontenttransitionproxy-i.md) | Tabs自定义切换动画执行过程中，返回给开发者的proxy对象。开发者可通过该对象获取自定义动画的起始和目标页面信息，同时，也可以通过调用该对象的finishTransition接口通知Tabs组件自定义动画已结束。 |
| [TabsAnimationEvent](arkts-arkui-tabs-comp-tabsanimationevent-i.md) | Tabs组件动画相关信息集合。 |
| [TabsBreakpointType](arkts-arkui-tabs-comp-tabsbreakpointtype-i.md) | 定义不同Tabs容器大小的值类型。 |
| [TabsOptions](arkts-arkui-tabs-comp-tabsoptions-i.md) | Tabs组件参数，设置Tabs的页签位置，当前显示页签的索引，Tabs控制器和页签栏（TabBar）的[通用属性](arkts-arkui-common-comp-commonmethod-c.md)。 |
| [TabsSidebarSearchableOptions](arkts-arkui-tabs-comp-tabssidebarsearchableoptions-i.md) | 定义可搜索侧边栏标签栏的选项。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [CommonModifier](arkts-arkui-tabs-comp-commonmodifier-t.md) | CommonModifier类型用于设置Tabs组件参数。 |
| [OnTabsAnimationEndCallback](arkts-arkui-tabs-comp-ontabsanimationendcallback-t.md) | 切换动画结束时触发的回调。 |
| [OnTabsAnimationStartCallback](arkts-arkui-tabs-comp-ontabsanimationstartcallback-t.md) | 切换动画开始时触发的回调。 |
| [OnTabsContentDidScrollCallback](arkts-arkui-tabs-comp-ontabscontentdidscrollcallback-t.md) | Tabs滑动时触发的回调。 |
| [OnTabsContentWillChangeCallback](arkts-arkui-tabs-comp-ontabscontentwillchangecallback-t.md) | 自定义Tabs页面切换拦截事件能力，新页面即将显示时触发的回调。 |
| [OnTabsGestureSwipeCallback](arkts-arkui-tabs-comp-ontabsgestureswipecallback-t.md) | 在页面跟手滑动过程中，逐帧触发的回调。 |
| [TabsCustomContentTransitionCallback](arkts-arkui-tabs-comp-tabscustomcontenttransitioncallback-t.md) | 自定义Tabs页面切换动画开始时触发的回调。 |
| [TabsSidebarSearchFilterCallback](arkts-arkui-tabs-comp-tabssidebarsearchfiltercallback-t.md) | 定义可搜索侧边栏标签栏的选项。 |
| [UIMaterial](arkts-arkui-tabs-comp-uimaterial-t.md) | 材质 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [AnimationMode](arkts-arkui-tabs-comp-animationmode-e.md) | 点击[TabBar](arkts-arkui-tabcontent-comp-attribute.md#tabbar)页签时切换TabContent的动画形式枚举。 |
| [BarMode](arkts-arkui-tabs-comp-barmode-e.md) | TabBar布局模式枚举。 |
| [BarPosition](arkts-arkui-tabs-comp-barposition-e.md) | Tabs页签位置枚举。 |
| [LayoutStyle](arkts-arkui-tabs-comp-layoutstyle-e.md) | [Scrollable](arkts-arkui-tabs-comp-attribute.md#barmode-2)模式下不滚动时的页签排布方式枚举。 |
| [TabBarDisplayMode](arkts-arkui-tabs-comp-tabbardisplaymode-e.md) | 枚举不同Tabs容器大小下标签栏的实际显示方式。此枚举用于[barDisplayModeBreakpoint](arkts-arkui-tabs-comp-attribute.md#bardisplaymodebreakpoint)中指定不同断点大小的显示模式。只有当**TabBarStyle**设置为**侧栏自适应表**或**侧栏**。 |
| [TabBarStyle](arkts-arkui-tabs-comp-tabbarstyle-e.md) | 枚举标签栏的显示样式。 |
| [TabsCacheMode](arkts-arkui-tabs-comp-tabscachemode-e.md) | 子组件的缓存模式。 |
| [TabsNestedScrollMode](arkts-arkui-tabs-comp-tabsnestedscrollmode-e.md) | Tabs组件和父组件的嵌套滚动模式枚举。 |
