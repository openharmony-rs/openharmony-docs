# NavDestination

**NavDestination** is the root container of a destination page and represents the content area of the [Navigation](arkts-arkui-navigation-comp.md) component.

> **NOTE:** 
> 
> - Since API version 11, this component supports the safe area attribute by default, with the default attribute value being **expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])**. You can override this attribute to change the default behavior. In earlier versions, you need to use the [expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md) attribute to implement the safe area feature.
> 
> - The **NavDestination** component must be used in conjunction with the **Navigation** component to act as the root node for the navigation destination page. When used alone, it can only function as a standard container component and does not possess any routing-related attributes or capabilities.
> 
> - If the lifecycle of an intermediate page in the routing stack changes, the lifecycle callbacks (**onWillShow**,
> **onShown**, **onHidden**, **onWillDisappear**) of the top **NavDestination** in the stack both before and after
> the navigation will be triggered last in the sequence.
> 
> - If no main title or subtitle is set for **NavDestination** and there is no back button, the title bar is not displayed.
> 
> - Avoid setting layout-related attributes such as the position and size. They may result in display issues on the page. For example, do not apply the [zIndex](arkts-arkui-common-comp-commonmethod-c.md#zindex) attribute to a **NavDestination**component. This will override the system-defined stacking order and may cause display anomalies.

## Child Components


> **NOTE:** 
> 
> - Allowed child component types: built-in and custom components, including rendering control types ([if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md),[ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), and [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md)).
> 
> - Number of child components: multiple.

## NavDestination

```TypeScript
NavDestination()
```

Creates the root container for a subpage in [Navigation](arkts-arkui-navigation-comp.md).

**Since:** 9

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-NavDestinationInterface-(): NavDestinationAttribute--><!--Device-NavDestinationInterface-(): NavDestinationAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Classes

| Name | Description |
| --- | --- |
| [NavDestinationAttribute](arkts-arkui-navdestination-comp-attribute.md#navdestinationattribute) | The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [NavDestinationCommonTitle](arkts-arkui-navdestination-comp-navdestinationcommontitle-i.md) | Defines a general title for the **NavDestination** component. |
| [NavDestinationContext](arkts-arkui-navdestination-comp-navdestinationcontext-i.md) | Defines the context information for the **NavDestination** component. |
| [NavDestinationCustomTitle](arkts-arkui-navdestination-comp-navdestinationcustomtitle-i.md) | Defines a custom title for the **NavDestination** component. |
| [NavDestinationTransition](arkts-arkui-navdestination-comp-navdestinationtransition-i.md) | Defines a custom transition animation for the **NavDestination** component. |
| [NestedScrollInfo](arkts-arkui-navdestination-comp-nestedscrollinfo-i.md) | Provides the information about the nested scrollable containers. |
| [RouteMapConfig](arkts-arkui-navdestination-comp-routemapconfig-i.md) | Defines the routing configuration. |

### Types

| Name | Description |
| --- | --- |
| [NavDestinationTransitionDelegate](arkts-arkui-navdestination-comp-navdestinationtransitiondelegate-t.md) | Defines the delegate function for custom transition animations of the **NavDestination** component. |
| [Orientation](arkts-arkui-navdestination-comp-orientation-t.md) | Defines an instance object of the Orientation type. |
| [RestoreStateCallback](arkts-arkui-navdestination-comp-restorestatecallback-t.md) | Custom page state restore callback. |
| [SaveStateCallback](arkts-arkui-navdestination-comp-savestatecallback-t.md) | Custom page state save callback. |

### Enums

| Name | Description |
| --- | --- |
| [NavDestinationActiveReason](arkts-arkui-navdestination-comp-navdestinationactivereason-e.md) | Enumerates reasons for the activation state changes of the **NavDestination** component. |
| [NavDestinationMode](arkts-arkui-navdestination-comp-navdestinationmode-e.md) | Mode of the **NavDestination** component. |
| [NavigationSystemTransitionType](arkts-arkui-navdestination-comp-navigationsystemtransitiontype-e.md) | Type of the system transition animation. |
| [VisibilityChangeReason](arkts-arkui-navdestination-comp-visibilitychangereason-e.md) | Enumerates reasons for **NavDestination** visibility changes. |
