# Refresh

**Refresh** is a container component that provides the pull-to-refresh interaction. It is suitable for scenarios where users need to trigger data updates, such as list data refresh and page content update. It supports custom refresh area display content and text, setting the pull-down offset and drag coefficient, controlling the maximum pull-down distance, and more. It can flexibly adapt to the pull-to-refresh requirements of different apps, delivering a consistent and smooth refresh experience.

> **NOTE:** 
> 
> - This component is supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.
> 
> - Since API version 12, this component supports linkage with vertically scrolling [Swiper](arkts-arkui-swiper-comp.md) and [Web](../../../reference/apis-arkui/arkui-js/js-components-basic-web.md). When the [loop](arkts-arkui-swiper-comp-attribute.md#loop) attribute of [Swiper](arkts-arkui-swiper-comp.md) is set to **true**, **Refresh** cannot link with [Swiper](arkts-arkui-swiper-comp.md).
> 
> - When the **Refresh** component is nested with a [List](arkts-arkui-list-comp.md) component whose content size is smaller than the component itself, and there are other components in between, gestures may be intercepted by the intermediate components, preventing the pull-to-refresh effect. In such cases, set the [alwaysEnabled](arkts-arkui-common-comp-edgeeffectoptions-i.md) parameter to **true** to allow [List](arkts-arkui-list-comp.md) to respond to gestures and drive the **Refresh** component through nested scrolling for the pull-to-refresh effect. For details, see [Example 9: Implementing Pull-to-Refresh in the Non-Full-Screen Scenario](../../../reference/apis-arkui/arkui-ts/ts-container-refresh.md#example-9-implementing-pull-to-refresh-in-the-non-full-screen-scenario).
> 
> - The component has built-in gestures for functions such as drag-follow scrolling. To add custom gesture operations, refer to [Gesture Blocking Enhancement](arkts-arkui-common-comp-commonmethod-c.md).
> 
> - Pull-to-refresh cannot be triggered by mouse click-and-drag operations.

## Child Components

This component supports only one child component.

Since API version 11, this component's child component moves down with the pull-down gesture.

## Refresh

```TypeScript
Refresh(value: RefreshOptions)
```

Creates a **Refresh** container.

**Since:** 8

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-RefreshInterface-(value: RefreshOptions): RefreshAttribute--><!--Device-RefreshInterface-(value: RefreshOptions): RefreshAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [RefreshOptions](arkts-arkui-refresh-comp-refreshoptions-i.md) | Yes | Parameters of the **Refresh** component. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [RefreshAttribute](arkts-arkui-refresh-comp-attribute.md#refreshattribute) | In addition to the [universal attributes](arkts-arkui-common-comp-commonmethod-c.md), the following attributes are supported. |

### Interfaces

| Name | Description |
| --- | --- |
| [RefreshOptions](arkts-arkui-refresh-comp-refreshoptions-i.md) | Defines the options of the **Refresh** component. |

### Enums

| Name | Description |
| --- | --- |
| [RefreshStatus](arkts-arkui-refresh-comp-refreshstatus-e.md) | Enumerates the states of a refresh operation. |
