# SwipeGesture
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=e051a3408fd56e01bacd69be6f1daaeedb91a472 translatedAt=2026-12-01T09:44:57.957Z pushedAt=2026-12-04T07:19:32.522Z nl=1 -->

**SwipeGesture** is used to trigger a swipe gesture. It applies to scenarios that require recognition of quick swiping operations, such as quick page turning, carousel switching, and quick switching of list items. The swiping speed must be greater than the speed threshold, and the default minimum speed is 100 vp/s.

>  **NOTE**
>
>  This component is supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.


## APIs

### SwipeGesture

SwipeGesture(value?: { fingers?: number; direction?: SwipeDirection; speed?: number })

Sets the parameters for the swipe gesture. Inherits from [GestureInterface\<T>](ts-gesture-common.md#gestureinterfacet11).

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| value | { fingers?: number; direction?: SwipeDirection; speed?: number } | No | Parameters for the swipe gesture. <br> - **fingers**: minimum number of fingers to trigger the swipe gesture.<br>Default value: **1** <br>Value range: [1, 10]<br>If the value set is out of the range, the default value is used.<br> - **direction**: swipe direction.<br>Default value: **SwipeDirection.All** <br> - **speed**: minimum speed of the swipe gesture.<br>Default value: 100 vp/s <br>Value range: (0, +∞) <br>**NOTE** <br>If the value is less than or equal to 0, it will be converted to the default value. |

### SwipeGesture<sup>15+</sup>

SwipeGesture(options?: SwipeGestureHandlerOptions)

Sets the parameters for the swipe gesture. Compared with [SwipeGesture](#swipegesture-1), this API adds the **isFingerCountLimited** parameter to **options**, which determines whether to enforce the exact number of fingers touching the screen.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| options | [SwipeGestureHandlerOptions](./ts-gesturehandler.md#swipegesturehandleroptions) | No | Options of the swipe event handler. This parameter is passed when you need to customize the minimum number of fingers, swipe direction, minimum recognition speed, or whether to check the number of fingers touching the screen. If not passed, the default configuration of the swipe gesture handler is used. |

## SwipeDirection

Enumerates the directions in which the swipe gesture can be recognized.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| ---- | -- | ----- |
| All | - | All directions.|
| Horizontal | - | Horizontal direction. The gesture is triggered when the angle between the finger moving direction and the x-axis is less than 45 degrees.|
| Vertical | - | Vertical direction. The gesture is triggered when the angle between the finger moving direction and the y-axis is less than 45 degrees.|
| None | - | Swiping disabled.|


## Events

>  **NOTE**
>
>  In **fingerList** of [GestureEvent](ts-gesture-common.md#gestureevent), the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use **fingerInfos** when possible.

### onAction

onAction(event: (event: GestureEvent) => void)

Triggered when the swipe gesture is recognized successfully.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback for the gesture event. In **fingerList** of **GestureEvent**, the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use **fingerInfos** when possible. |

## Example

This example demonstrates how to implement swipe gesture recognition.

```ts
// xxx.ets
@Entry
@Component
struct SwipeGestureExample {
  @State rotateAngle: number = 0;
  @State speed: number = 1;

  build() {
    Column() {
      Column() {
        Text('SwipeGesture speed\n' + this.speed)
        Text('SwipeGesture angle\n' + this.rotateAngle)
      }
      .border({ width: 3 })
      .width(300)
      .height(200)
      .margin(100)
      .rotate({ angle: this.rotateAngle })
      // This event is triggered when the user swipes vertically with one finger.
      .gesture(
      SwipeGesture({ direction: SwipeDirection.Vertical })
        .onAction((event: GestureEvent) => {
          if (event) {
            this.speed = event.speed;
            this.rotateAngle = event.angle;
          }
        })
      )
    }.width('100%');
  }
}
```

 ![swipeGesture](figures/swipeGesture.png)