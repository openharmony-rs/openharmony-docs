# Swiper

Defines a container that provides the capability to swipe and display child components in a carousel. It is suitable for scenarios such as carousel image display, image browsing, guide pages, and card carousels.

> **NOTE:** 
> 
> - The **Swiper** component implements the scrolling carousel effect through the built-in [PanGesture](arkts-arkui-tapgesture-comp-con.md#pangesture) gesture. When the [disableSwipe](arkts-arkui-swiper-comp-attribute.md#disableswipe) attribute is set to **true**, the gesture listening is disabled, thereby preventing the scrolling operation.
> 
> - When [NodeContainer](arkts-arkui-nodecontainer-comp-attribute.md#nodecontainerattribute) is reused in the **Swiper** component, recursive updates of parent component state variables by child nodes are prohibited.

## Child Components

Supported

> **NOTE:** 
> 
> - Allowed child component types: built-in and custom components, including rendering control types ([if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md),[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md),[LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md), and [Repeat](../../../ui/rendering-control/arkts-new-rendering-control-repeat.md)). To maximize the benefits of lazy loading, avoid mixing lazy loading components (including **LazyForEach** and **Repeat**) and non-lazy loading components, and exercise caution when using multiple lazy loading components. Avoid modifying the data source while an animation is in progress, as doing so can lead to layout issues.
> 
> - If a child component has its [visibility](arkts-arkui-common-comp-commonmethod-c.md#visibility) attribute set to **Visibility.None** and the **Swiper** component has its **displayCount** attribute set to **'auto'**, the child component does not take up space in the viewport, but does not affect the number of navigation points. If a child component has its
> **visibility** attribute set to **Visibility.None** or **Visibility.Hidden**, it takes up space in the viewport,
> but is not displayed.
> 
> - Child components of the **Swiper** component are drawn based on their level if they have the [offset](arkts-arkui-common-comp-commonmethod-c.md#offset) attribute set. A child component with a higher level overwrites one with a lower level. For example, if the **Swiper** contains three child components and **offset({ x: 100 })** is set for the third child component, the third child component overwrites the first child component during horizontal loop playback. To prevent the first child component from being overwritten, set its [zIndex](arkts-arkui-common-comp-commonmethod-c.md#zindex)attribute to a value greater than that of the third child component.
> 
> - When focus is moved to a custom child node, navigation indicators and arrows may be obscured by [focus styles](../../../ui/arkts-common-events-focus-event.md#focus-style) modifications that change **zIndex**.
> 
> - For a **Swiper** component with many child components, you can optimize the performance and reduce memory consumption by using lazy loading, data caching, preloading, and component reuse techniques. For best practices,see [Optimizing Frame Loss During Swiper Component Loading](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-swiper_high_performance_development_guide).

## Swiper

```TypeScript
Swiper(controller?: SwiperController)
```

Creates a **Swiper** component.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 10.

<!--Device-SwiperInterface-(controller?: SwiperController): SwiperAttribute--><!--Device-SwiperInterface-(controller?: SwiperController): SwiperAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| controller | [SwiperController](arkts-arkui-swiper-comp-swipercontroller-c.md) | No | Controller to bind to the component to manage page switching and preload specific child components. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [DigitIndicator](arkts-arkui-swiper-comp-digitindicator-c.md) | A constructor used to create a **DigitIndicator** object. It inherits from [Indicator](arkts-arkui-swiper-comp-indicator-c.md). |
| [DotIndicator](arkts-arkui-swiper-comp-dotindicator-c.md) | A constructor used to create a **DotIndicator** object. It inherits from [Indicator](arkts-arkui-swiper-comp-indicator-c.md). |
| [Indicator](arkts-arkui-swiper-comp-indicator-c.md) | Sets the distance between the indicator and the **Swiper** component. Because the indicator has a default interaction area with a height of 32 vp, the displayed part cannot be completely stuck to the bottom. To achieve a completely bottom-aligned effect, use the [IndicatorComponent](arkts-arkui-indicatorcomponent-comp.md#indicatorcomponentinterface) component to adjust the position more flexibly. |
| [SwiperAttribute](arkts-arkui-swiper-comp-attribute.md#swiperattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [SwiperController](arkts-arkui-swiper-comp-swipercontroller-c.md) | Implements the controller for the **Swiper** component. Bind this object to a **Swiper** component to control page turning and other functionalities. |

### Interfaces

| Name | Description |
| --- | --- |
| [ArrowStyle](arkts-arkui-swiper-comp-arrowstyle-i.md) | Describes the left and right arrow attributes. |
| [AutoPlayOptions](arkts-arkui-swiper-comp-autoplayoptions-i.md) | Defines the properties for controlling the automatic playback behavior. |
| [CachedCountOptions](arkts-arkui-swiper-comp-cachedcountoptions-i.md) | Describes the configuration options for child components to be preloaded. |
| [IndicatorIconInfo](arkts-arkui-swiper-comp-indicatoriconinfo-i.md) | Set the indicator item's icon for a specified index. |
| [SwiperAnimationEvent](arkts-arkui-swiper-comp-swiperanimationevent-i.md) | Describes the animation information of the **Swiper** component. |
| [SwiperAutoFill](arkts-arkui-swiper-comp-swiperautofill-i.md) | Describes the auto-fill attribute. |
| [SwiperContentAnimatedTransition](arkts-arkui-swiper-comp-swipercontentanimatedtransition-i.md) | Provides the information about the custom page transition animation. |
| [SwiperContentTransitionProxy](arkts-arkui-swiper-comp-swipercontenttransitionproxy-i.md) | Implements the proxy object returned during the execution of the custom page transition animation of the **Swiper** component. You can use this object to obtain the page information in the custom animation viewport. You can also call the **finishTransition** API of this object to notify the **Swiper** component that the custom animation has finished playing. |
| [SwiperContentWillScrollResult](arkts-arkui-swiper-comp-swipercontentwillscrollresult-i.md) | Provides information related to the upcoming scroll action, including the index of the current page, the index of the page that will be displayed in the scroll direction, and the displacement of the scroll action. |
| [IndicatorStyle](arkts-arkui-swiper-comp-indicatorstyle-i.md) | Defines the style of the navigation indicator. |

### Types

| Name | Description |
| --- | --- |
| [ContentDidScrollCallback](arkts-arkui-swiper-comp-contentdidscrollcallback-t.md) | Triggered during the swipe action of the **Swiper** component. For details about the parameters, see [SwiperContentTransitionProxy](arkts-arkui-swiper-comp-swipercontenttransitionproxy-i.md). |
| [ContentWillScrollCallback](arkts-arkui-swiper-comp-contentwillscrollcallback-t.md) | Defines the callback triggered when the **Swiper** component is about to scroll. The return value indicates whether the scroll action is allowed. |
| [OnSwiperAnimationEndCallback](arkts-arkui-swiper-comp-onswiperanimationendcallback-t.md) | Defines the callback triggered when the page transition animation ends. |
| [OnSwiperAnimationStartCallback](arkts-arkui-swiper-comp-onswiperanimationstartcallback-t.md) | Defines the callback triggered when the page transition animation starts. |
| [OnSwiperGestureSwipeCallback](arkts-arkui-swiper-comp-onswipergestureswipecallback-t.md) | Defines the callback triggered on a frame-by-frame basis when the page is turned by a swipe. |

### Enums

| Name | Description |
| --- | --- |
| [SwiperAnimationMode](arkts-arkui-swiper-comp-swiperanimationmode-e.md) | Enumerates the animation mode for moving to a specific page in the **Swiper** component. |
| [SwiperDisplayMode](arkts-arkui-swiper-comp-swiperdisplaymode-e.md) | Enumerates the modes in which elements are displayed along the main axis. |
| [SwiperNestedScrollMode](arkts-arkui-swiper-comp-swipernestedscrollmode-e.md) | Enumerates the nested scrolling modes of the **Swiper** component and its parent container. |
