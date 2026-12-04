# ToolBarContainer
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @ybhou1993-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=332a5534417aa3d291fb4c4b069325b2608c095c translatedAt=2026-11-26T12:14:07.761Z pushedAt=2026-11-27T09:24:32.946Z nl=1 -->

**ToolBarContainer** is used to carry one or more toolbars above the business content, providing a unified drag and snap interaction mode. It supports three states: fixed, floating, and minimized floating ball, and supports hand-following. Each toolbar independently configures its child items, initial state, floating behavior, controller, and callbacks through [ToolBarConfigs](#toolbarconfigs); multiple toolbars share the dock spacing, content avoidance, and hand-following configuration in [ToolBarContainerConfigs](#toolbarcontainerconfigs).<br />
This component is implemented based on [State Management (V2)](../../../ui/state-management/arkts-state-management-overview.md). The toolbar child items and toolbar style reuse the capabilities provided by [ToolBarV2](ohos-arkui-advanced-ToolBarV2.md).

> **NOTE**
>
> - This component can only be used in the Stage model.
>
> - The toolbar is always docked to an edge or a corner of the container. It does not support staying at an arbitrary position after drag release.
>
> - If [universal attributes](ts-component-general-attributes.md) and [universal events](ts-component-general-events.md) are set for **ToolBarContainer**, the compilation toolchain additionally generates a node named **\_\_Common\_\_** and mounts the universal attributes or universal events on **\_\_Common\_\_** instead of applying them directly to **ToolBarContainer** itself. This may cause the universal attributes or universal events set by the developer to not take effect or to behave unexpectedly. Therefore, it is not recommended to set universal attributes and universal events for **ToolBarContainer**.

**Since:** 26.1.0

## Modules to Import

```ts
import { ToolBarContainer } from '@kit.ArkUI';
```

## Child Components

Not supported

## ToolBarContainer

ToolBarContainer({toolbars: ToolBarConfigs\[], containerConfigs?: ToolBarContainerConfigs, content: Callback\<void>})

Carries one or more floating toolbars, and supports docking, safe area avoidance, and hand-following.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Decorator**: @ComponentV2

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Mandatory | Decorator | Description |
| ---- | ---- | ---- | ---------- | ---- |
| toolbars | [ToolBarConfigs](#toolbarconfigs)\[] | Yes | @Param<br/>@Require | List of toolbar configurations. A maximum of 4 toolbars are supported, and the excess does not take effect. Each element corresponds to an independent toolbar instance. |
| containerConfigs | [ToolBarContainerConfigs](#toolbarcontainerconfigs) | No | @Param | Container-level configuration, including dock offset, toolbar spacing, content avoidance, and hand-following.<br/>Default value: undefined, which means the default configuration of each item is used. |
| content | [Callback](../../apis-basic-services-kit/js-apis-base.md#callback)\<void> | Yes | @BuilderParam | Business content builder. The content is displayed inside the container, and the toolbar covers it. |

**Example**

See [Example 1](#example-1-implementing-basic-toolbarcontainer-features).

## ToolBarConfigs

Defines the complete configuration of a single toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Decorator**: @ObservedV2

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| toolBarList | [AdvancedToolBarV2Item](ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)\[] | No | No | List of toolbar child items. The capabilities of the child items are the same as those of the ordinary **ToolBarV2** advanced toolbar.<br/>Decorator: @Trace |
| initialParams | [ToolBarInitialParams](#toolbarinitialparams) | No | No | Initial dock position, layout, and state of the toolbar. |
| advancedToolBarModifier | [AdvancedToolBarV2Modifier](ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier) | No | No | Advanced toolbar properties, used to set the main axis length, cross axis length, layout direction, toolbar style, and overflow menu style.<br/>Decorator: @Trace |
| floatingConfigs | [ToolBarFloatingConfigs](#toolbarfloatingconfigs) | No | Yes | Floating behavior configuration, including the drag switch, dockable hot zones, corner hot zone type, and minimization configuration.<br/>Default value: **undefined**, which means the default floating behavior is used.<br/>Decorator: @Trace |
| controller | [ToolBarController](#toolbarcontroller) | No | Yes | Toolbar controller, used to imperatively switch the state, dock, and query the current state.<br/>Default value: **undefined**, which means no controller is passed in. When the toolbar needs to be actively controlled, a controller instance held by the developer should be passed in. |
| callbacks | [ToolBarCallbacks](#toolbarcallbacks) | No | Yes | Toolbar callback collection.<br/>Default value: **undefined**, which means no callbacks are registered.<br/>Decorator: @Trace |

### constructor

constructor(params: ToolBarParams)

Constructor of **ToolBarConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| params | [ToolBarParams](#toolbarparams) | Yes | Configuration parameter of a single toolbar. |

## ToolBarParams

Constructs a **ToolBarConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| toolBarList | [AdvancedToolBarV2Item](ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2item)\[] | No | No | List of toolbar child items. |
| initialParams | [ToolBarInitialParams](#toolbarinitialparams) | No | No | Initial dock position, layout, and state of the toolbar. |
| advancedToolBarModifier | [AdvancedToolBarV2Modifier](ohos-arkui-advanced-ToolBarV2.md#advancedtoolbarv2modifier) | No | Yes | Advanced toolbar properties.<br/>Default value: **undefined**. |
| floatingConfigs | [ToolBarFloatingConfigs](#toolbarfloatingconfigs) | No | Yes | Floating behavior configuration.<br/>Default value: **undefined**, which means the default floating behavior is used. |
| controller | [ToolBarController](#toolbarcontroller) | No | Yes | Toolbar controller.<br/>Default value: **undefined**, which means no controller is passed in. |
| callbacks | [ToolBarCallbacks](#toolbarcallbacks) | No | Yes | Toolbar callback collection.<br/>Default value: **undefined**, which means no callbacks are registered. |

## ToolBarInitialParams

Defines the initial dock position, layout, and state of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| dockArea | [DockArea](#dockarea) | No | No | Initial dock position, supporting four edges and four corners. |
| direction | [Axis](ts-appendix-enums.md#axis) | No | Yes | Initial layout direction. It is **Axis.Horizontal** when docked to **TOP** or **BOTTOM**, and **Axis.Vertical** when docked to **LEFT** or **RIGHT**.<br/>Default value: **Axis.Horizontal**. |
| state | [ToolBarState](#toolbarstate) | No | Yes | Initial state.<br/>Default value: **ToolBarState.FLOATING**. |

## ToolBarFloatingConfigs

Defines the floating behavior of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Decorator**: @ObservedV2

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| draggable | boolean | No | Yes | Whether dragging is allowed. **true** indicates that the toolbar in the [FLOATING](#toolbarstate) and [MINIMIZED](#toolbarstate) states is allowed to be dragged; **false** indicates that the drag gesture is ignored and the drag callback is not triggered.<br/>Default value: **true**.<br/>When the number of toolbars is greater than 2, the drag gesture does not take effect, and other capabilities are not affected.<br/>Decorator: @Trace |
| dockAreas | [DockArea](#dockarea)\[] | No | Yes | Set of hot zones that allow docking when the drag is released. This configuration does not affect the [setDock](#setdock) command.<br/>Default value: all edges and corners of **DockArea**.<br/>Decorator: @Trace |
| minimizeConfigs | [ToolBarMinimizeConfigs](#toolbarminimizeconfigs) | No | Yes | Minimization configuration.<br/>Default value: **undefined**, which means the default minimization configuration is used.<br/>Decorator: @Trace |
| cornerMode | [DockCornerMode](#dockcornermode) | No | Yes | Corner hot zone type.<br/>Default value: **DockCornerMode.MINIMIZE**.<br/>Decorator: @Trace |

### constructor

constructor(options?: ToolBarFloatingOptions)

Constructor of **ToolBarFloatingConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| options | [ToolBarFloatingOptions](#toolbarfloatingoptions) | No | Floating behavior configuration. The default configuration is used when not passed in. |

## ToolBarFloatingOptions

Constructs a **ToolBarFloatingConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| draggable | boolean | No | Yes | Whether dragging is allowed. **true** indicates that dragging is allowed; **false** indicates that dragging is not allowed.<br/>Default value: **true**. |
| dockAreas | [DockArea](#dockarea)\[] | No | Yes | Set of hot zones that allow docking when the drag is released.<br/>Default value: all edges and corners of **DockArea**. |
| minimizeConfigs | [ToolBarMinimizeConfigs](#toolbarminimizeconfigs) | No | Yes | Minimization configuration.<br/>Default value: **undefined**, which means the default minimization configuration is used. |
| cornerMode | [DockCornerMode](#dockcornermode) | No | Yes | Corner hot zone type.<br/>Default value: **DockCornerMode.MINIMIZE**. |

## ToolBarMinimizeConfigs

Defines the text, icon, custom content, and size of the minimized floating ball.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Decorator**: @ObservedV2

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| text | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Floating ball text. It takes effect when builder is not configured.<br/>Default value: **undefined**, which means no custom text is displayed.<br/>Decorator: @Trace |
| icon | [ResourceStr](ts-types.md#resourcestr) \| [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No | Yes | Floating ball icon. It takes effect when builder is not configured; when not configured, the icon of the first active child item is preferred, and when there is no active child, the icon of the first inactive child item is used.<br/>Default value: **undefined**.<br/>Decorator: @Trace |
| textColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Floating ball text color.<br/>Default value: **$r('sys.color.font_primary')**.<br/>Decorator: @Trace |
| iconColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Floating ball icon color.<br/>Default value: **$r('sys.color.icon_primary')**.<br/>Decorator: @Trace |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | No | Yes | Floating ball custom content builder. After configuration, icon and text do not take effect.<br/>Default value: **undefined**, which means no custom content is used.<br/>Decorator: @Trace |
| iconSize | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Icon size.<br/>Unit: vp.<br/>Default value: **undefined**, which indicates that the icon size is not set and the icon uses the default size.<br/>Decorator: @Trace |
| buoySize | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Diameter of the minimized floating ball.<br/>Unit: vp.<br/>Default value: **undefined**.<br/>Decorator: @Trace |

### constructor

constructor(options?: ToolBarMinimizeOptions)

Constructor of **ToolBarMinimizeConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| options | [ToolBarMinimizeOptions](#toolbarminimizeoptions) | No | Minimization configuration. The default configuration is used when not passed in. |

## ToolBarMinimizeOptions

Constructs a **ToolBarMinimizeConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| text | [ResourceStr](ts-types.md#resourcestr) | No | Yes | Floating ball text. It takes effect when **builder** is not configured.<br/>Default value: **undefined**, which means no custom text is displayed. |
| icon | [ResourceStr](ts-types.md#resourcestr) \| [SymbolGlyphModifier](ts-universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | No | Yes | Floating ball icon. It takes effect when **builder** is not configured; when not configured, the icon of the first active child item is preferred, and when there is no active child, the icon of the first inactive child item is used.<br/>Default value: **undefined**. |
| textColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Floating ball text color.<br/>Default value: **$r('sys.color.font_primary')**. |
| iconColor | [ColorMetrics](../js-apis-arkui-graphics.md#colormetrics12) | No | Yes | Floating ball icon color.<br/>Default value: **$r('sys.color.icon_primary')**. |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | No | Yes | Floating ball custom content builder. After configuration, **icon** and **text** do not take effect.<br/>Default value: **undefined**, which means no custom content is used. |
| iconSize | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Icon size.<br/>Unit: vp.<br/>Default value: **undefined**, which indicates that the icon size is not set and the icon uses the default size. |
| buoySize | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Diameter of the minimized floating ball.<br/>Unit: vp.<br/>Default value: **undefined**. |

## ToolBarController

Toolbar controller. After the developer holds a controller instance and passes it into [ToolBarConfigs](#toolbarconfigs), the instance can be used to switch the state, set the dock position, and query the current state and layout direction. Invalid commands are silently ignored, do not trigger the state change callback, and do not throw exceptions.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### setDock

setDock(area: DockArea, direction?: Axis): void

Sets the dock position and layout direction of the toolbar. This command is not restricted by the **dockAreas** configuration of [ToolBarFloatingConfigs](#toolbarfloatingconfigs). When docking to an edge, **direction** is ignored and the layout direction is determined by the docked edge; when docking to a corner and **direction** is omitted, the current direction is kept. When neither the target position nor the **direction** changes, [onDock](#toolbarcallbacks) is not triggered.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| area | [DockArea](#dockarea) | Yes | Target dock position. |
| direction | [Axis](ts-appendix-enums.md#axis) | No | Target layout direction. It is valid when docking to a corner; when omitted, the current direction is kept. |

### pin

pin(): void

Switches the toolbar to the [FIXED](#toolbarstate) state. Calling in the **FIXED** state has no effect; in the **FLOATING** or **MINIMIZED** state, the toolbar is switched to the **FIXED** state and **onStateChange** is triggered once. The dock position and direction remain unchanged after switching.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### unpin

unpin(): void

Unpins and switches the toolbar to the **FLOATING** state. It takes effect only in the **FIXED** state; calling in the **FLOATING** or **MINIMIZED** state has no effect. The dock position and direction remain unchanged after switching.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### minimize

minimize(): void

Switches the toolbar to the **MINIMIZED** state and displays the floating ball. This takes effect only in the **FLOATING** state; calling it in other states has no effect. After an edge-docked toolbar is minimized, the floating ball is centered along that edge; after a corner-docked toolbar is minimized, the floating ball remains in the same corner. The dock position and direction remain unchanged after switching.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### restore

restore(): void

Switches the toolbar in the **MINIMIZED** state to the **FLOATING** state. This takes effect only in the **MINIMIZED** state; calling it in other states has no effect. The dock position and direction remain unchanged after switching.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### getState

getState(): ToolBarState

Queries the current state of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type | Description |
| ---- | ---- |
| [ToolBarState](#toolbarstate) | Current state of the toolbar. |

### getDockArea

getDockArea(): DockArea

Queries the current dock position of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type | Description |
| ---- | ---- |
| [DockArea](#dockarea) | Current docked edge or corner. |

### getDirection

getDirection(): Axis

Queries the current layout direction of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type | Description |
| ---- | ---- |
| [Axis](ts-appendix-enums.md#axis) | Current layout direction. |

## ToolBarCallbacks

Defines the callback collection of a single toolbar. All callbacks are optional; when not configured, they do not affect the state switching, dragging, and docking behavior of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| onDock | [ToolBarDockCallback](#toolbardockcallback) | No | Yes | Triggered when the dock position or layout direction actually changes. Rebound, position recalibration caused by container size changes, and form changes caused only by expansion or minimization do not trigger this callback.<br/>Default value: **undefined**, which means the callback is not registered. |
| onDragStart | [ToolBarDragStateCallback](#toolbardragstatecallback) | No | Yes | Triggered once when a drag session is established, before the first onDrag.<br/>Default value: **undefined**, which means the callback is not registered. |
| onDrag | [ToolBarDragOffsetCallback](#toolbardragoffsetcallback) | No | Yes | Triggered continuously during dragging to report the current position of the floating ball.<br/>Default value: **undefined**, which means the callback is not registered. |
| onDragEnd | [ToolBarDragStateCallback](#toolbardragstatecallback) | No | Yes | Triggered once when a drag session ends. This callback does not provide the release coordinates; the final docking result can be queried through [getDockArea](#getdockarea) and [getDirection](#getdirection).<br/>Default value: **undefined**, which means the callback is not registered. |
| onStateChange | [ToolBarStateCallback](#toolbarstatecallback) | No | Yes | Triggered once when the logical state of the toolbar is successfully switched. Invalid or duplicate commands and the temporary floating ball form during dragging do not trigger this callback.<br/>Default value: **undefined**, which means the callback is not registered. |

## ToolBarDragStateCallback

type ToolBarDragStateCallback = () => void

Triggered for the start or end of dragging.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

## ToolBarDragOffsetCallback

type ToolBarDragOffsetCallback = (x: number, y: number) => void

Triggered for the drag position.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| x | number | Yes | Horizontal coordinate of the top-left corner of the floating ball relative to the top-left corner of the content area of ToolBarContainer, in vp. |
| y | number | Yes | Vertical coordinate of the top-left corner of the floating ball relative to the top-left corner of the content area of ToolBarContainer, in vp. |

## ToolBarStateCallback

type ToolBarStateCallback = (state: ToolBarState) => void

Triggered for the toolbar state change.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| state | [ToolBarState](#toolbarstate) | Yes | New state after the switch is complete. |

## ToolBarDockCallback

type ToolBarDockCallback = (area: DockArea, direction: Axis) => void

Triggered for the toolbar docking change.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| area | [DockArea](#dockarea) | Yes | New dock position. |
| direction | [Axis](ts-appendix-enums.md#axis) | Yes | New layout direction. |

## ToolBarContainerConfigs

Defines the container-level configuration shared by multiple toolbars.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Decorator**: @ObservedV2

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

### Attributes

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| dockOffset | [ToolBarDockOffsetOptions](#toolbardockoffsetoptions) | No | Yes | Dock offset between the toolbar and each edge of the container. When edge docking is used, the offset of the corresponding edge is used; when corner docking is used, the offsets of the two adjacent edges are used respectively.<br/>Unit: vp.<br/>Default value: **undefined**, which means default offsets are used for each edge.<br/>Decorator: @Trace |
| gutter | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Spacing between multiple toolbars.<br/>Unit: vp.<br/>Default value: adaptively adjusted based on the container width.<br/>Decorator: @Trace |
| safeArea | [ToolBarSafeAreaOptions](#toolbarsafeareaoptions) | No | Yes | Per-edge avoidance strategy for business content, used for layout avoidance between the business content and the toolbar inside the container.<br/>Default value: **undefined**, which means all four edges are **ToolBarSafeAreaMode.NONE**.<br/>Decorator: @Trace |
| adaptToHandedness | [HandednessAdaptationMode](#handednessadaptationmode) | No | Yes | Follow-hand mode.<br/>Default value: **HandednessAdaptationMode.NONE**.<br/>Decorator: @Trace |

### constructor

constructor(options?: ToolBarContainerOptions)

Constructor of **ToolBarContainerConfigs**.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ---- | ---- | ---- |
| options | [ToolBarContainerOptions](#toolbarcontaineroptions) | No | Container-level configuration parameter. The default configuration is used when it is not passed in. |

## ToolBarContainerOptions

Builds a **ToolBarContainerConfigs** object.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| dockOffset | [ToolBarDockOffsetOptions](#toolbardockoffsetoptions) | No | Yes | Dock offset between the toolbar and each edge of the container.<br/>Unit: vp.<br/>Default value: **undefined**, which means default offsets are used for each edge. |
| gutter | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Spacing between multiple toolbars.<br/>Unit: vp.<br/>Default value: adaptively adjusted based on the container width. |
| safeArea | [ToolBarSafeAreaOptions](#toolbarsafeareaoptions) | No | Yes | Per-edge avoidance strategy for business content.<br/>Default value: **undefined**, which means all four edges are **ToolBarSafeAreaMode.NONE**. |
| adaptToHandedness | [HandednessAdaptationMode](#handednessadaptationmode) | No | Yes | Follow-hand mode.<br/>Default value: **HandednessAdaptationMode.NONE**. |

## ToolBarDockOffsetOptions

Defines the dock offset of the toolbar relative to the four edges of the container.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| top | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Offset between the toolbar and the top edge of the container.<br/>Default value: **16vp**.<br/>Negative values are treated as the default value. |
| right | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Offset between the toolbar and the right edge of the container.<br/>Default value: adaptively adjusted based on the container width.<br/>Negative values are treated as the default value. |
| bottom | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Offset between the toolbar and the bottom edge of the container.<br/>Default value: **16vp**.<br/>Negative values are treated as the default value. |
| left | [LengthMetrics](../js-apis-arkui-graphics.md#lengthmetrics12) | No | Yes | Offset between the toolbar and the left edge of the container.<br/>Default value: adaptively adjusted based on the container width.<br/>Negative values are treated as the default value. |

## ToolBarSafeAreaOptions

Defines the avoidance strategy for business content on the four edges of the container.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| ---- | ---- | ---- | ---- | ---- |
| top | [ToolBarSafeAreaMode](#toolbarsafeareamode) | No | Yes | Avoidance strategy for the top edge.<br/>Default value: **ToolBarSafeAreaMode.NONE**. |
| right | [ToolBarSafeAreaMode](#toolbarsafeareamode) | No | Yes | Avoidance strategy for the right edge.<br/>Default value: **ToolBarSafeAreaMode.NONE**. |
| bottom | [ToolBarSafeAreaMode](#toolbarsafeareamode) | No | Yes | Avoidance strategy for the bottom edge.<br/>Default value: **ToolBarSafeAreaMode.NONE**. |
| left | [ToolBarSafeAreaMode](#toolbarsafeareamode) | No | Yes | Avoidance strategy for the left edge.<br/>Default value: **ToolBarSafeAreaMode.NONE**. |

## HandednessAdaptationMode

Enumerates the hand-following modes. The adaptation takes effect only when the container width is greater than 600 vp, there is only one toolbar inside the container, and the toolbar is not in the FIXED state, regardless of whether **draggable** in [ToolBarFloatingConfigs](#toolbarfloatingconfigs) is enabled. When docked vertically on the left or right side, the toolbar is adjusted to the corresponding side based on the operating hand; when docked horizontally, the toolbar is adjusted to the adjacent corner of the edge corresponding to the operating hand.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| NONE | 0 | Follow-hand is not enabled. |
| DEFAULT | 1 | Follow-hand is enabled. |

## ToolBarState

Enumerates the toolbar states.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| FIXED | 0 | The toolbar is fixed at the current position and does not respond to dragging or hand-following. Its dock position can be adjusted through [setDock](#setdock). |
| FLOATING | 1 | The toolbar is in the floating state and can be dragged. |
| MINIMIZED | 2 | The toolbar is minimized to a floating ball. |

## DockArea

Enumerates the dock positions of the toolbar.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| TOP | 0 | Top edge of the container. |
| BOTTOM | 1 | Bottom edge of the container. |
| LEFT | 2 | Left edge of the container. |
| RIGHT | 3 | Right edge of the container. |
| TOP_LEFT | 4 | Top-left corner of the container. |
| TOP_RIGHT | 5 | Top-right corner of the container. |
| BOTTOM_LEFT | 6 | Bottom-left corner of the container. |
| BOTTOM_RIGHT | 7 | Bottom-right corner of the container. |

## DockCornerMode

Enumerates the corner hot zone types.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| MINIMIZE | 0 | Minimize-type corner hot zone. After the toolbar is dragged and released to the corner, it switches to the MINIMIZED state. |
| EXPAND | 1 | Expand-type corner hot zone. After the toolbar is dragged and released to the corner, it remains expanded and docks to the corner. |

## ToolBarSafeAreaMode

Enumerates the avoidance strategies for business content. For details about the effect, see [Example 2](#example-2-implementing-the-toolbarsafeareamode-avoidance-strategy-and-background-extension).

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Value | Description |
| ---- | -- | ---- |
| NONE | 0 | No avoidance is performed, and the toolbar covers the business content. |
| PADDING | 1 | Uses padding so that both the business content and the background avoid the toolbar area. |
| SAFEAREA_PADDING | 2 | Uses safe area padding so that the interactive content avoids the toolbar area. The business content background can extend below the toolbar by setting the width and height of the background node to [LayoutPolicy.matchParent](ts-universal-attributes-size.md#layoutpolicy15) and [ignoreLayoutSafeArea](ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20). |


## Examples

### Example 1: Implementing Basic ToolBarContainer Features

This example uses [ToolBarContainer](./ohos-arkui-advanced-ToolBarContainer.md) to create a bottom-docked toolbar, and switches between the fixed and floating states through the toolbar child items.

```ts
import {
  ToolBarContainer,
  ToolBarController,
  DockArea,
  ToolBarConfigs,
  ToolBarState,
  ToolBarContainerConfigs,
  ToolBarV2ItemState,
  AdvancedToolBarV2Item,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct ToolBarContainerExample {
  private controller = new ToolBarController();

  private togglePin(): void {
    if (this.controller.getState() === ToolBarState.FLOATING) {
      this.controller.pin();
      this.item1.state = ToolBarV2ItemState.ACTIVATE;
    } else {
      this.controller.unpin();
      this.item1.state = ToolBarV2ItemState.ENABLE;
    }
  }

  @Local
  private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Pin' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.pin')),
      activated: new SymbolGlyphModifier($r('sys.symbol.pin_fill')),
    }),
    groupID: 'A',
    state: ToolBarV2ItemState.ENABLE,
    placement: ToolBarV2ItemPlacement.LEADING,
    action: () => {
      this.togglePin();
    }
  })
  @Local
  private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.cut')),
    }),
    groupID: 'A',
    action: () => {
      promptAction.showToast({ message: 'edit' })
    }
  })
  @Local
  private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.trash')),
    }),
    groupID: 'A',
    action: () => {
      promptAction.showToast({ message: 'delete' })
    }
  })
  private toolbarConfig: ToolBarConfigs = new ToolBarConfigs({
    toolBarList: [this.item1, this.item2, this.item3],
    controller: this.controller,
    initialParams: {
      dockArea: DockArea.BOTTOM
    }
  })

  build() {
    Stack(){
      ToolBarContainer({
        toolbars: [this.toolbarConfig],
        containerConfigs: new ToolBarContainerConfigs({})
      }) {
        Stack() {
          Text('ToolBarContainer Simple')
            .fontSize(20)
            .fontWeight(FontWeight.Bold)
            .margin({ bottom: 16 })
        }
        .width('100%')
        .height('100%')
        .backgroundColor(Color.Pink)
      }
    }
    .width('100%')
    .height('100%')
  }
}
```

![en-us_image_ToolBarContainer_example01](figures/image-toolbarcontainer-example01.png)

### Example 2: Implementing the ToolBarSafeAreaMode Avoidance Strategy and Background Extension

This example uses **ToolBarContainer** to create a bottom-docked toolbar, sets the four-edge avoidance strategy through [ToolBarSafeAreaOptions](#toolbarsafeareaoptions), and supports clicking a button to cycle among **NONE**, **PADDING**, and **SAFEAREA_PADDING** of [ToolBarSafeAreaMode](#toolbarsafeareamode). The first child node inside the container is a **Stack**. The background node in the **Stack** extends below the toolbar by setting its width and height to [LayoutPolicy.matchParent](ts-universal-attributes-size.md#layoutpolicy15) and [ignoreLayoutSafeArea](ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20).

```ts
import {
  ToolBarContainer,
  ToolBarController,
  DockArea,
  ToolBarConfigs,
  ToolBarState,
  ToolBarContainerConfigs,
  ToolBarSafeAreaMode,
  ToolBarV2ItemState,
  AdvancedToolBarV2Item,
  ToolBarV2ItemPlacement,
  ToolBarV2ItemText,
  promptAction,
  SymbolGlyphModifier,
  ToolBarV2SymbolGlyph
} from '@kit.ArkUI';

@Entry
@ComponentV2
struct ToolBarContainerSafeAreaExample {
  private controller = new ToolBarController();

  private togglePin(): void {
    if (this.controller.getState() === ToolBarState.FLOATING) {
      this.controller.pin();
      this.item1.state = ToolBarV2ItemState.ACTIVATE;
    } else {
      this.controller.unpin();
      this.item1.state = ToolBarV2ItemState.ENABLE;
    }
  }

  @Local
  private item1: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Pin' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.pin')),
      activated: new SymbolGlyphModifier($r('sys.symbol.pin_fill')),
    }),
    groupID: 'A',
    state: ToolBarV2ItemState.ENABLE,
    placement: ToolBarV2ItemPlacement.LEADING,
    action: () => {
      this.togglePin();
    }
  })
  @Local
  private item2: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Edit' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.cut')),
    }),
    groupID: 'A',
    action: () => {
      promptAction.showToast({ message: 'edit' })
    }
  })
  @Local
  private item3: AdvancedToolBarV2Item = new AdvancedToolBarV2Item({
    content: new ToolBarV2ItemText({ text: 'Delete' }),
    // Reference system icon resources.
    icon: new ToolBarV2SymbolGlyph({
      normal: new SymbolGlyphModifier($r('sys.symbol.trash')),
    }),
    groupID: 'A',
    action: () => {
      promptAction.showToast({ message: 'delete' })
    }
  })
  private toolbarConfig: ToolBarConfigs = new ToolBarConfigs({
    toolBarList: [this.item1, this.item2, this.item3],
    controller: this.controller,
    initialParams: {
      dockArea: DockArea.BOTTOM
    }
  })
  @Local
  private currentMode: ToolBarSafeAreaMode = ToolBarSafeAreaMode.NONE;
  @Local
  private containerConfigs: ToolBarContainerConfigs = new ToolBarContainerConfigs({
    safeArea: {
      top: ToolBarSafeAreaMode.NONE,
      right: ToolBarSafeAreaMode.NONE,
      bottom: ToolBarSafeAreaMode.NONE,
      left: ToolBarSafeAreaMode.NONE
    }
  });

  private switchSafeAreaMode(): void {
    // Cycle the four-edge avoidance strategy among NONE, PADDING, and SAFEAREA_PADDING.
    if (this.currentMode === ToolBarSafeAreaMode.NONE) {
      this.currentMode = ToolBarSafeAreaMode.PADDING;
    } else if (this.currentMode === ToolBarSafeAreaMode.PADDING) {
      this.currentMode = ToolBarSafeAreaMode.SAFEAREA_PADDING;
    } else {
      this.currentMode = ToolBarSafeAreaMode.NONE;
    }
    this.containerConfigs.safeArea = {
      top: this.currentMode,
      right: this.currentMode,
      bottom: this.currentMode,
      left: this.currentMode
    };
  }

  private modeLabel(): string {
    if (this.currentMode === ToolBarSafeAreaMode.NONE) {
      return 'NONE';
    } else if (this.currentMode === ToolBarSafeAreaMode.PADDING) {
      return 'PADDING';
    }
    return 'SAFEAREA_PADDING';
  }

  build() {
    Stack() {
      ToolBarContainer({
        toolbars: [this.toolbarConfig],
        containerConfigs: this.containerConfigs
      }) {
        Stack() {
          // Background node: set the width and height to matchParent and ignore the layout safe area so that the background extends below the toolbar.
          Column()
            .width(LayoutPolicy.matchParent)
            .height(LayoutPolicy.matchParent)
            .backgroundColor('rgb(217, 217, 217)')
            .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.BOTTOM])

          // Content node: the interactive content avoids the toolbar area under the avoidance strategy.
          Column() {
            Text('Content')
              .fontSize(20)
              .fontWeight(FontWeight.Bold)
            Text(`Current avoidance strategy: ${this.modeLabel()}`)
              .fontSize(16)
              .margin({ top: 8 })
            Button('Switch four-edge avoidance strategy')
              .margin({ top: 16 })
              .onClick(() => {
                this.switchSafeAreaMode();
              })
          }
          .borderWidth(1)
          .width('100%')
          .height('100%')
          .alignItems(HorizontalAlign.Center)
          .justifyContent(FlexAlign.Center)
        }
        .width('100%')
        .height('100%')
      }
    }
    .width('100%')
    .height('100%')
  }
}
```

<!--Del--> <!--DelEnd-->
