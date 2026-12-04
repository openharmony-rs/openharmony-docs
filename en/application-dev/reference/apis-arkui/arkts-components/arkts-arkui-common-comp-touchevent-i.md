# TouchEvent

```TypeScript
declare interface TouchEvent extends BaseEvent
```

Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). In non-event injection scenarios, **changedTouches** contains points resampled at the screen refresh rate, while **touches** contains points reported at the device's refresh rate. As such, **changedTouches** data may differ from **touches**.

**Inheritance/Implementation:** TouchEvent extends [BaseEvent](arkts-arkui-common-comp-baseevent-i.md)

**Since:** 7

<!--Device-unnamed-declare interface TouchEvent extends BaseEvent--><!--Device-unnamed-declare interface TouchEvent extends BaseEvent-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## getHistoricalPoints

```TypeScript
getHistoricalPoints(): Array<HistoricalPoint>
```

Obtains all historical touch points for the current frame. The touch event frequency per frame varies by device. This API can be called only in [TouchEvent](arkts-arkui-common-comp-touchevent-i.md) to obtain information about the historical points of the current frame when [onTouch](arkts-arkui-common-comp-commonmethod-c.md#ontouch) is triggered. Typically, [onTouch](arkts-arkui-common-comp-commonmethod-c.md#ontouch) is invoked once per frame. If multiple [TouchEvent](arkts-arkui-common-comp-touchevent-i.md) instances are received in a single frame, the last point is returned through **onTouch**, and the remaining points are stored as historical points. For multi-touch events within the same frame, multiple **onTouch** calls may occur.

**Since:** 10

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TouchEvent-getHistoricalPoints(): Array<HistoricalPoint>--><!--Device-TouchEvent-getHistoricalPoints(): Array<HistoricalPoint>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[HistoricalPoint](arkts-arkui-common-comp-historicalpoint-i.md)&gt; | Array of historical points. |

## changedTouches

```TypeScript
changedTouches: TouchObject[]
```

Information about touch points that changed and triggered the event. When using this property, you need to check whether it is empty.

**Type:** [TouchObject](arkts-arkui-common-comp-touchobject-i.md)[]

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TouchEvent-changedTouches: TouchObject[]--><!--Device-TouchEvent-changedTouches: TouchObject[]-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## eventHandleId

```TypeScript
eventHandleId?: number
```

Unique identifier for event processing.

Value range: [0, +∞)

**NOTE:** 

This field is used when dispatching events using the postInputEventWithStrategy API. Each time an event is dispatched, this field is increased by 100000.

Using the same **eventHandleId** for multiple event dispatches will cause abnormal event responses. This field only needs to be assigned when constructing an event; developers do not need to handle it in other cases.

**Type:** number

**Since:** 24

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 24.

<!--Device-TouchEvent-eventHandleId?: number--><!--Device-TouchEvent-eventHandleId?: number-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## preventDefault

```TypeScript
preventDefault: () => void
```

Blocks the default event. This is applicable to scenarios where the default behavior of a component needs to be intercepted and custom processing needs to be performed.

**NOTE:** 

This API is only supported by the [Hyperlink](arkts-arkui-hyperlink-comp-attribute.md#hyperlinkattribute) component. Using it with unsupported components throws an exception. Asynchronous calls and **Modifier** API integration are not yet supported.

**Type:** () =&gt; void

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-TouchEvent-preventDefault: () => void--><!--Device-TouchEvent-preventDefault: () => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [100017](../errorcode-event.md#100017-component-does-not-support-default-event-prevention) | Component does not support prevent function. |

## stopPropagation

```TypeScript
stopPropagation: () => void
```

Disables [event bubbling](../../../ui/arkts-interaction-basic-principles.md#event-bubbling) propagation.

**Type:** () =&gt; void

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TouchEvent-stopPropagation: () => void--><!--Device-TouchEvent-stopPropagation: () => void-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## touches

```TypeScript
touches: TouchObject[]
```

Information about all touch points (for multi-touch). Each element represents one touch point. When using this property, you need to check whether it is empty.

**Type:** [TouchObject](arkts-arkui-common-comp-touchobject-i.md)[]

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TouchEvent-touches: TouchObject[]--><!--Device-TouchEvent-touches: TouchObject[]-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## type

```TypeScript
type: TouchType
```

Type of the touch event.

**Type:** [TouchType](../arkts-apis/arkts-arkui-touchtype-e.md)

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-TouchEvent-type: TouchType--><!--Device-TouchEvent-type: TouchType-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
