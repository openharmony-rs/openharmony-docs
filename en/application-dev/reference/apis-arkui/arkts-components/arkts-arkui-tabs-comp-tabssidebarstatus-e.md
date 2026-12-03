# TabsSidebarStatus

```TypeScript
declare enum TabsSidebarStatus
```

Indicates the enumeration of the tabbar display status. This enumeration is used for [onSidebarStatusChange](arkts-arkui-tabs-comp-attribute.md#onsidebarstatuschange) callback to notify developers when the sidebar switches between the hidden, collapsed, and expanded states. This parameter is valid only when the tab bar is displayed as a sidebar.

**Since:** 26.1.0

<!--Device-unnamed-declare enum TabsSidebarStatus--><!--Device-unnamed-declare enum TabsSidebarStatus-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## COLLAPSED

```TypeScript
COLLAPSED = 1
```

Collapsed state. The sidebar is displayed with the minimum width.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsSidebarStatus-COLLAPSED = 1--><!--Device-TabsSidebarStatus-COLLAPSED = 1-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## EXPANDED

```TypeScript
EXPANDED = 2
```

Expanded. The sidebar is displayed with a width greater than the minimum width.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsSidebarStatus-EXPANDED = 2--><!--Device-TabsSidebarStatus-EXPANDED = 2-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## HIDDEN

```TypeScript
HIDDEN = 0
```

Hidden state. The sidebar is completely folded and invisible.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-TabsSidebarStatus-HIDDEN = 0--><!--Device-TabsSidebarStatus-HIDDEN = 0-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
