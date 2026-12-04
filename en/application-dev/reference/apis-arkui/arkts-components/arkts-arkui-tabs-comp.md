# Tabs

A container component that switches between content views via tabs, with each tab corresponding to a content view. It is suitable for scenarios that require quick switching between different content views, such as the bottom navigation bar of an app, top tab switching, and sidebar navigation. Using the **Tabs** component simplifies the implementation of multi-view navigation and improves user switching efficiency.

> **NOTE:** 
> 
> - Since API version 11, this component supports the safe area avoidance feature. The default value of its [expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea) attribute is expandSafeArea([SafeAreaType.SYSTEM],[SafeAreaEdge.BOTTOM]). Developers can override this attribute to change the default behavior. For versions earlier than API version 11, the **expandSafeArea** attribute must be used to manually implement safe area avoidance.

## Child Components

Only the child component [TabContent](arkts-arkui-tabcontent-comp.md) and the rendering control types [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md) and [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md) are supported. Custom components are not recommended as child components. In addition, under **if/else** and **ForEach**, only **TabContent** is supported as the child component, and custom components are not recommended as child components.

> **NOTE:** 
> 
> When the universal attribute [visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility) of a **Tabs** child component is set to
> None or Hidden, the corresponding child component is not displayed but still occupies space in the viewport.
> 
> A displayed **Tabs** child component **TabContent** is not destroyed when it is subsequently hidden. If page lazy
> loading and release are required, see
> [Example 13](../../../reference/apis-arkui/arkui-ts/ts-container-tabs.md#example-13-implementing-lazy-loading-and-resource-release-of-pages).
> 
> When [height](arkts-arkui-common-comp-commonmethod-c.md#height-1) of **Tabs** is set to auto, the height adapts to the child
> component height. When [width](arkts-arkui-common-comp-commonmethod-c.md#width-1) is set to auto, the width adapts to the
> child component width.

## Tabs

```TypeScript
Tabs(options?: TabsOptions)
```

Creates a **Tabs** container.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TabsInterface-(options?: TabsOptions): TabsAttribute--><!--Device-TabsInterface-(options?: TabsOptions): TabsAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| options | [TabsOptions](arkts-arkui-tabs-comp-tabsoptions-i.md) | No | Component parameter of **Tabs**. Default value: **undefined**, which means the default configuration is used when no parameter is set. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [TabsAttribute](arkts-arkui-tabs-comp-attribute.md#tabsattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [TabsController](arkts-arkui-tabs-comp-tabscontroller-c.md) | Defines the controller of the **Tabs** component, used to control the **Tabs** component to perform tab switching. A single **TabsController** cannot control multiple **Tabs** components. |

### Interfaces

| Name | Description |
| --- | --- |
| [BarGridColumnOptions](arkts-arkui-tabs-comp-bargridcolumnoptions-i.md) | Defines an object for setting the grid layout of the tab bar, including the column margin and gutter in grid mode, and the number of columns occupied by tabs on small, medium, and large screens. |
| [DividerStyle](arkts-arkui-tabs-comp-dividerstyle-i.md) | Defines a divider style object. |
| [FloatingTabBarStyle](arkts-arkui-tabs-comp-floatingtabbarstyle-i.md) | Defines the floating style of the tab bar. |
| [FloatingTabBarWidth](arkts-arkui-tabs-comp-floatingtabbarwidth-i.md) | Defines the width of the tab bar under different **Tabs** widths. |
| [ScrollableBarModeOptions](arkts-arkui-tabs-comp-scrollablebarmodeoptions-i.md) | Defines a layout style object of the tab bar in Scrollable mode. |
| [TabContentAnimatedTransition](arkts-arkui-tabs-comp-tabcontentanimatedtransition-i.md) | Defines the information about the custom switching animation of **Tabs**. |
| [TabContentTransitionProxy](arkts-arkui-tabs-comp-tabcontenttransitionproxy-i.md) | Implements the proxy object returned during the execution of the custom switching animation of the **Tabs** component. You can use this object to obtain the information about the start and target pages of the custom animation. You can also call the **finishTransition** API of this object to notify the **Tabs** component that the custom animation has finished playing. |
| [TabsAnimationEvent](arkts-arkui-tabs-comp-tabsanimationevent-i.md) | Defines a collection of animation-related information of the **Tabs** component. |
| [TabsBreakpointType](arkts-arkui-tabs-comp-tabsbreakpointtype-i.md) | Defines the value type for different Tabs container sizes. |
| [TabsOptions](arkts-arkui-tabs-comp-tabsoptions-i.md) | Provides parameters for configuring the **Tabs** component, including tab positions, the current index of the displayed tab, the **Tabs** controller, and [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) for the **TabBar**. |
| [TabsSidebarSearchableOptions](arkts-arkui-tabs-comp-tabssidebarsearchableoptions-i.md) | Defines the options for the searchable sidebar tab bar. |
| [TabsSidebarTitleBarOptions](arkts-arkui-tabs-comp-tabssidebartitlebaroptions-i.md) | Defines ths options for the title bar of the sidebar tab bar. The title bar is displayed above the header area. When the title bar is set, the expand/collapse button moves from the default left side to the right side of the title bar. |
| [TabViewCustomization](arkts-arkui-tabs-comp-tabviewcustomization-i.md) | Defines the centralized customization configuration for the sidebar tab bar. |
| [TopFloatingTabBarStyle](arkts-arkui-tabs-comp-topfloatingtabbarstyle-i.md) | Provides an interface for the options for the top floating tab bar style. |

### Types

| Name | Description |
| --- | --- |
| [CommonModifier](arkts-arkui-tabs-comp-commonmodifier-t.md) | Defines a parameter object for the **Tabs** component. |
| [OnTabsAnimationEndCallback](arkts-arkui-tabs-comp-ontabsanimationendcallback-t.md) | Defines the callback triggered when the page transition animation ends. |
| [OnTabsAnimationStartCallback](arkts-arkui-tabs-comp-ontabsanimationstartcallback-t.md) | Defines the callback triggered when the page transition animation starts. |
| [OnTabsContentDidScrollCallback](arkts-arkui-tabs-comp-ontabscontentdidscrollcallback-t.md) | Triggered when the **Tabs** is swiped. |
| [OnTabsContentWillChangeCallback](arkts-arkui-tabs-comp-ontabscontentwillchangecallback-t.md) | Custom callback for intercepting **Tabs** page switching, triggered when a new page is about to be displayed. |
| [OnTabsGestureSwipeCallback](arkts-arkui-tabs-comp-ontabsgestureswipecallback-t.md) | Defines the callback triggered on a frame-by-frame basis when the page is turned by a swipe. |
| [TabsCustomContentTransitionCallback](arkts-arkui-tabs-comp-tabscustomcontenttransitioncallback-t.md) | Callback invoked when the custom page switching animation of **Tabs** starts. |
| [TabsSidebarSearchFilterCallback](arkts-arkui-tabs-comp-tabssidebarsearchfiltercallback-t.md) | Search filter callback. |
| [UIMaterial](arkts-arkui-tabs-comp-uimaterial-t.md) | Defines the system material module. Use the **ImmersiveMaterial** type in it when setting the system material attribute of the tab bar floating style. |

### Enums

| Name | Description |
| --- | --- |
| [AnimationMode](arkts-arkui-tabs-comp-animationmode-e.md) | Enumerates the animation forms for switching **TabContent** when a [TabBar](arkts-arkui-tabcontent-comp-attribute.md#tabbar) tab is tapped. |
| [BarMode](arkts-arkui-tabs-comp-barmode-e.md) | Enumerates layout modes of the tab bar. |
| [BarOverlapMode](arkts-arkui-tabs-comp-baroverlapmode-e.md) | Enumerates the overlap modes of the tab bar and tab content. |
| [BarPosition](arkts-arkui-tabs-comp-barposition-e.md) | Enumerates the positions of the **Tabs** component. |
| [LayoutStyle](arkts-arkui-tabs-comp-layoutstyle-e.md) | Enumerates the tab layout modes when the tab bar is not scrolled in [Scrollable](arkts-arkui-tabs-comp-attribute.md#barmode-2) mode. |
| [TabBarDisplayMode](arkts-arkui-tabs-comp-tabbardisplaymode-e.md) | Enumerates the actual display modes of the tab bar under different Tabs container sizes. This enum is used in [barDisplayModeBreakpoint](arkts-arkui-tabs-comp-attribute.md#bardisplaymodebreakpoint) to specify the display mode for different breakpoint sizes. It is only meaningful when **TabBarStyle** is set to **SIDEBAR_ADAPTABLE** or **SIDEBAR**. |
| [TabBarStyle](arkts-arkui-tabs-comp-tabbarstyle-e.md) | Enumerates the display styles of the tab bar. |
| [TabsCacheMode](arkts-arkui-tabs-comp-tabscachemode-e.md) | Enumerates the caching modes for child components. |
| [TabsNestedScrollMode](arkts-arkui-tabs-comp-tabsnestedscrollmode-e.md) | Enumerates the nested scrolling modes of the **Tabs** component and its parent container. |
| [TabsSidebarDisplayStyle](arkts-arkui-tabs-comp-tabssidebardisplaystyle-e.md) | Enumerates the display styles of the tab side bar. |
| [TabsSidebarStatus](arkts-arkui-tabs-comp-tabssidebarstatus-e.md) | Indicates the enumeration of the tabbar display status. This enumeration is used for [onSidebarStatusChange](arkts-arkui-tabs-comp-attribute.md#onsidebarstatuschange) callback to notify developers when the sidebar switches between the hidden, collapsed, and expanded states. This parameter is valid only when the tab bar is displayed as a sidebar. |
