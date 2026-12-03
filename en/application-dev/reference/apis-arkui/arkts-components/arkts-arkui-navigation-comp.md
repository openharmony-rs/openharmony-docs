# Navigation

The **Navigation** component is the root view container for navigation. It typically functions as the root container of a page and includes a title bar, content area, and toolbar. The content area switches between the home page content (child components of **Navigation**) and non-home page content (child components of [NavDestination](arkts-arkui-navdestination-comp.md)) through routing.

> **NOTE:** 
> 
> - Since API version 11, this component supports the safe area attribute by default, with the default attribute value being
> **expandSafeArea([SafeAreaType.SYSTEM, SafeAreaType.KEYBOARD, SafeAreaType.CUTOUT], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])**.
> You can override this attribute to change the default behavior. In earlier versions, you need to use the
> [expandSafeArea](arkts-arkui-common-comp-commonmethod-c.md#expandsafearea) attribute to implement the safe area feature.
> 
> - When [NavBar](arkts-arkui-navigation-comp-navbar-t.md) is nested within a **Navigation** component, the lifecycle of the inner
> **NavDestination** component does not synchronize with the outer **NavDestination** component or the lifecycle of
> [bindContentCover](arkts-arkui-common-comp-commonmethod-c.md#bindcontentcover-1).
> 
> - If no [title](arkts-arkui-navigation-comp-attribute.md#title) is specified for **Navigation** and the [hideBackButton](arkts-arkui-navigation-comp-attribute.md#hidebackbutton) attribute is set to **true**, the title bar is not displayed.
> 
> - During subpage navigation within **Navigation**, the new page actively requests focus.
> 
> - You are not advised to use stack operations in [aboutToAppear](arkts-arkui-common-comp-basecustomcomponent-c.md#abouttoappear), as the page has not yet finished building at this stage, which may lead to issues such as white screens or navigation failures.

## Child Components

Supported

Since API version 9, it is recommended that this component be used together with the [NavRouter](arkts-arkui-navrouter-comp.md) component.

Since API version 10, it is recommended that this component be used together with the [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) component and [navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination) attribute for page routing.

## Navigation

```TypeScript
Navigation()
```

Creates a root view container for route navigation, suitable for page routing using the [NavRouter](arkts-arkui-navrouter-comp.md) component.

**Since:** 8

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-NavigationInterface-(): NavigationAttribute--><!--Device-NavigationInterface-(): NavigationAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Navigation

```TypeScript
Navigation(pathInfos: NavPathStack)
```

Binds a navigation controller to the **Navigation** component, suitable for page routing using [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) with the [navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination) attribute.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-NavigationInterface-(pathInfos: NavPathStack): NavigationAttribute--><!--Device-NavigationInterface-(pathInfos: NavPathStack): NavigationAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| pathInfos | [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | Yes | Navigation controller object. |

## Navigation

```TypeScript
Navigation(pathInfos: NavPathStack, homeDestination: HomePathInfo)
```

Binds a routing stack to the **Navigation** component and specifies a **NavDestination** component as the navigation page (home page) for **Navigation**. This is suitable for page routing using [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) with the [navDestination](arkts-arkui-navigation-comp-attribute.md#navdestination) attribute or the system routing table. For the usage example, see [Example 16: Using NavDestination as a Navigation Page in Navigation](../../../reference/apis-arkui/arkui-ts/ts-basic-components-navigation.md#example-16-using-navdestination-as-a-navigation-page-in-navigation).

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-NavigationInterface-(pathInfos: NavPathStack, homeDestination: HomePathInfo): NavigationAttribute--><!--Device-NavigationInterface-(pathInfos: NavPathStack, homeDestination: HomePathInfo): NavigationAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| pathInfos | [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | Yes | Information about the routing stack. |
| homeDestination | [HomePathInfo](arkts-arkui-navigation-comp-homepathinfo-i.md) | Yes | Home page **NavDestination** information. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [NavigationAttribute](arkts-arkui-navigation-comp-attribute.md#navigationattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |
| [NavPathInfo](arkts-arkui-navigation-comp-navpathinfo-c.md) | Provides the navigation page information. |
| [NavPathStack](arkts-arkui-navigation-comp-navpathstack-c.md) | A navigation controller that manages all child pages in the **Navigation** component with a stack data structure and provides stack operation methods for controlling page transitions. |

### Interfaces

| Name | Description |
| --- | --- |
| [HomePathInfo](arkts-arkui-navigation-comp-homepathinfo-i.md) | Defines the home page **NavDestination** information. |
| [MoreButtonOptions](arkts-arkui-navigation-comp-morebuttonoptions-i.md) | Defines the options for the more button menu. |
| [NavContentInfo](arkts-arkui-navigation-comp-navcontentinfo-i.md) | Provides the destination information. |
| [NavigationAnimatedTransition](arkts-arkui-navigation-comp-navigationanimatedtransition-i.md) | Defines the custom transition animation protocol. You need to implement this protocol to define the redirection animation of the navigation route. |
| [NavigationCommonTitle](arkts-arkui-navigation-comp-navigationcommontitle-i.md) | Defines a general title for the **Navigation** component. |
| [NavigationConfiguration](arkts-arkui-navigation-comp-navigationconfiguration-i.md) | Provides the navigation configuration item. |
| [NavigationCustomTitle](arkts-arkui-navigation-comp-navigationcustomtitle-i.md) | Defines a custom title for the **Navigation** component. |
| [NavigationDividerStyle](arkts-arkui-navigation-comp-navigationdividerstyle-i.md) | Color of the navigation divider and the upper and lower margins of the **Navigation** component. |
| [NavigationInterception](arkts-arkui-navigation-comp-navigationinterception-i.md) | Describes the object to be intercepted during navigation redirection. |
| [NavigationMenuItem](arkts-arkui-navigation-comp-navigationmenuitem-i.md) | Defines the navigation menu item, including the menu icon and menu information. |
| [NavigationMenuOptions](arkts-arkui-navigation-comp-navigationmenuoptions-i.md) | Defines options for menu items in the upper right corner of the page. |
| [NavigationOptions](arkts-arkui-navigation-comp-navigationoptions-i.md) | Defines the routing stack operation options. |
| [NavigationTitleOptions](arkts-arkui-navigation-comp-navigationtitleoptions-i.md) | Defines the title bar options. |
| [NavigationToolbarOptions](arkts-arkui-navigation-comp-navigationtoolbaroptions-i.md) | Defines the toolbar options. |
| [NavigationTransitionProxy](arkts-arkui-navigation-comp-navigationtransitionproxy-i.md) | Implements a custom transition animation proxy. |
| [PopInfo](arkts-arkui-navigation-comp-popinfo-i.md) | Provides the callback information returned when a page is popped out of the routing stack. |
| [PreloadOptions](arkts-arkui-navigation-comp-preloadoptions-i.md) | Indicates options for preloading a page. |
| [ScrollEffectOptions](arkts-arkui-navigation-comp-scrolleffectoptions-i.md) | Provides the scroll blur effect options of the title bar. |
| [ToolbarItem](arkts-arkui-navigation-comp-toolbaritem-i.md) | Provides customizable parameters of the toolbar. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [NavigationBackButtonOptions](arkts-arkui-navigation-comp-navigationbackbuttonoptions-i-sys.md) | Defines the options for the back button icon. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [InterceptionCallback](arkts-arkui-navigation-comp-interceptioncallback-t.md) | Defines the callback triggered before a navigation page is redirected. |
| [InterceptionModeCallback](arkts-arkui-navigation-comp-interceptionmodecallback-t.md) | Implements an interception callback invoked when the display mode of the **Navigation** component switches between single-column and split-column. |
| [InterceptionShowCallback](arkts-arkui-navigation-comp-interceptionshowcallback-t.md) | Represents the interception callback invoked before and after page redirection. |
| [Material](arkts-arkui-navigation-comp-material-t.md) | Provides the system material, which is used when the system material attribute of the title bar is set. |
| [NavBar](arkts-arkui-navigation-comp-navbar-t.md) | Defines the name of the navigation home page. |
| [SystemBarStyle](arkts-arkui-navigation-comp-systembarstyle-t.md) | Describes the properties of the status bar. These properties are valid for the page-level status bar. |

### Enums

| Name | Description |
| --- | --- |
| [BarStyle](arkts-arkui-navigation-comp-barstyle-e.md) | Enumerates the layout styles of the title bar and toolbar. Note that this API is not supported for the toolbar in **NavDestination**. |
| [LaunchMode](arkts-arkui-navigation-comp-launchmode-e.md) | Enumerates the operation modes for the routing stack. |
| [NavBarPosition](arkts-arkui-navigation-comp-navbarposition-e.md) | Position of the navigation page. |
| [NavigationMode](arkts-arkui-navigation-comp-navigationmode-e.md) | Display mode of the navigation page. When **Navigation** is displayed in split-column mode, a divider is displayed between the navigation page and the content area. |
| [NavigationOperation](arkts-arkui-navigation-comp-navigationoperation-e.md) | Enumerates the page redirection types. |
| [NavigationTitleMode](arkts-arkui-navigation-comp-navigationtitlemode-e.md) | Enumerates the display modes of the title bar. |
| [ScrollEffectType](arkts-arkui-navigation-comp-scrolleffecttype-e.md) | Provides the scroll blur effect type of the title bar. |
| [ToolbarItemStatus](arkts-arkui-navigation-comp-toolbaritemstatus-e.md) | Enumerates the toolbar item states. |
