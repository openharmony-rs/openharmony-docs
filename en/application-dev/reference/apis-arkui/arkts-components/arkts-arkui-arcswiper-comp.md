# ArcSwiper

Defines the ArcSwiper Component that can provide the ability for sub components to swipe and display.

## ArcSwiper

```TypeScript
ArcSwiper(controller?: ArcSwiperController)
```

Creates an **ArcSwiper** component.

**Since:** 18

**Atomic service API:** This API can be used in atomic services since API version 18.

<!--Device-ArcSwiperInterface-(controller?: ArcSwiperController): ArcSwiperAttribute--><!--Device-ArcSwiperInterface-(controller?: ArcSwiperController): ArcSwiperAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Circle

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| controller | [ArcSwiperController](arkts-arkui-arcswiper-comp-arcswipercontroller-c.md) | No | Controller bound to the component for controlling page swiping. If this parameter is not passed, pages can still be switched by swiping gestures, but the page swiping method cannot be called through the controller. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [ArcDotIndicator](arkts-arkui-arcswiper-comp-arcdotindicator-c.md) | Describes the properties and behavior of the arc dot navigation indicator. |
| [ArcSwiperAttribute](arkts-arkui-arcswiper-comp-attribute.md#arcswiperattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |
| [ArcSwiperController](arkts-arkui-arcswiper-comp-arcswipercontroller-c.md) | Implements the controller of the **ArcSwiper** component. You can bind this object to the **ArcSwiper** component and use it to control page switching. |

### Interfaces

| Name | Description |
| --- | --- |
| [SwiperContentAnimatedTransition](arkts-arkui-arcswiper-comp-swipercontentanimatedtransition-i.md) | Provides the information about the custom page transition animation. |
| [SwiperContentTransitionProxy](arkts-arkui-arcswiper-comp-swipercontenttransitionproxy-i.md) | Implements the proxy object returned during the execution of the custom page transition animation of the **ArcSwiper** component. You can use this object to obtain the page information in the custom animation viewport. You can also call the **finishTransition** API of this object to notify the **ArcSwiper** component that the custom animation has finished playing. |

### Types

| Name | Description |
| --- | --- |
| [AnimationEndHandler](arkts-arkui-arcswiper-comp-animationendhandler-t.md) | Defines the callback triggered when the page transition animation ends. |
| [AnimationStartHandler](arkts-arkui-arcswiper-comp-animationstarthandler-t.md) | Defines the callback triggered when the page transition animation starts. |
| [FinishAnimationHandler](arkts-arkui-arcswiper-comp-finishanimationhandler-t.md) | Defines the callback to notify the application when the animation stops playing. |
| [GestureSwipeHandler](arkts-arkui-arcswiper-comp-gestureswipehandler-t.md) | Defines the callback triggered on a frame-by-frame basis during a swipe-based page turn. |
| [IndexChangedHandler](arkts-arkui-arcswiper-comp-indexchangedhandler-t.md) | Notifies the app when the index of the currently displayed element changes. The index sequence starts from 0. |

### Enums

| Name | Description |
| --- | --- |
| [ArcDirection](arkts-arkui-arcswiper-comp-arcdirection-e.md) | Declare the direction of arc indicator. |
