# TabContent

The **TabContent** component is used to define the content view of each tab in the [Tabs](arkts-arkui-tabs-comp.md) component. It supports features such as rendering a single child component, content cropping control, and customizing the page in approved sample mode. This component is applicable to application scenarios where multiple tabs need to be switched, such as category navigation and function module switching. It helps developers quickly implement content display and interaction by page.

> **NOTE:** 
> 
> - By default, the [clip](arkts-arkui-common-comp-commonmethod-c.md#clip-1) attribute of this component is set to **true**.If you want to extend the content area to the outside of the component, disable the **clip** attribute first.

## Child Components

This component supports only one child component.

> **NOTE:** 
> 
> Built-in system and custom components, and rendering control types (
> [if/else](../../../ui/rendering-control/arkts-rendering-control-ifelse.md),
> [ForEach](../../../ui/rendering-control/arkts-rendering-control-foreach.md), and
> [LazyForEach](../../../ui/rendering-control/arkts-rendering-control-lazyforeach.md)) are supported.

## TabContent

```TypeScript
TabContent()
```

Creates the **TabContent** component, which represents the content associated with a specific tab.

> **NOTE:** 
> 
> The **TabContent** component can only be used as a child component of the **Tabs** component. Otherwise, the
> component cannot be displayed properly.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TabContentInterface-(): TabContentAttribute--><!--Device-TabContentInterface-(): TabContentAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Classes

| Name | Description |
| --- | --- |
| [BottomTabBarStyle](arkts-arkui-tabcontent-comp-bottomtabbarstyle-c.md) | Implements the bottom and side tab style. |
| [SubTabBarStyle](arkts-arkui-tabcontent-comp-subtabbarstyle-c.md) | Implements the subtab style. A transition animation is played when the user switches between tabs. |
| [TabBarSymbol](arkts-arkui-tabcontent-comp-tabbarsymbol-c.md) | Represents a tab bar symbol style object. |
| [TabContentAttribute](arkts-arkui-tabcontent-comp-attribute.md#tabcontentattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [BoardStyle](arkts-arkui-tabcontent-comp-boardstyle-i.md) | Represents a board style object. |
| [DrawableTabBarIndicator](arkts-arkui-tabcontent-comp-drawabletabbarindicator-i.md) | Uses an image resource as the indicator. |
| [IndicatorStyle](arkts-arkui-tabcontent-comp-indicatorstyle-i.md) | Represents an indicator style object. |
| [LabelStyle](arkts-arkui-tabcontent-comp-labelstyle-i.md) | Represents a style object for the label text and font. |
| [SidebarSection](arkts-arkui-tabcontent-comp-sidebarsection-i.md) | Defines a partial grouping of sidebars with headings. |
| [TabBarBadgeStyle](arkts-arkui-tabcontent-comp-tabbarbadgestyle-i.md) | Represents a tab bar badge style object. |
| [TabBarIconStyle](arkts-arkui-tabcontent-comp-tabbariconstyle-i.md) | Represents a tab bar icon style object. |
| [TabBarOptions](arkts-arkui-tabcontent-comp-tabbaroptions-i.md) | Defines the options for configuring images and text content on the tabs. |

### Types

| Name | Description |
| --- | --- |
| [DrawableDescriptor](arkts-arkui-tabcontent-comp-drawabledescriptor-t.md) | Defines the input parameter object of the **drawable** attribute in the **DrawableTabBarIndicator** object. |
| [TabBarBadgeType](arkts-arkui-tabcontent-comp-tabbarbadgetype-t.md) | Types for TabBar badge. |

### Enums

| Name | Description |
| --- | --- |
| [LayoutMode](arkts-arkui-tabcontent-comp-layoutmode-e.md) | Enumerates the layout modes of the images and texts on the bottom tabs. |
| [SelectedMode](arkts-arkui-tabcontent-comp-selectedmode-e.md) | Enumerates the display modes of selected subtabs. |
| [SidebarSectionTitleStyle](arkts-arkui-tabcontent-comp-sidebarsectiontitlestyle-e.md) | Enumeration of the title font style. |
| [TabVisibility](arkts-arkui-tabcontent-comp-tabvisibility-e.md) | Enumerates the visibility of the tab. |
