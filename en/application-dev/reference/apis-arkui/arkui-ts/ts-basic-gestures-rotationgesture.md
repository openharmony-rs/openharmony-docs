# RotationGesture
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=e051a3408fd56e01bacd69be6f1daaeedb91a472 translatedAt=2026-12-01T09:44:07.852Z pushedAt=2026-12-04T07:17:25.027Z nl=1 -->

**RotationGesture** is used to trigger a rotation gesture. It requires at least 2 fingers and at most 5 fingers, with a minimum angle change of 1 degree. It is suitable for scenarios where multi-finger rotation operations of users need to be recognized and rotation-based interactions need to be implemented. This gesture cannot be triggered by a two-finger rotation operation on the touchpad.

>  **NOTE**
>
>  This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.


## APIs

### RotationGesture

RotationGesture(value?: { fingers?: number; angle?: number })

Sets the parameters for the rotation gesture. Inherits from [GestureInterface\<T>](ts-gesture-common.md#gestureinterfacet11).

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| value | { fingers?: number; angle?: number } | No | Parameters for the rotation gesture.<br> - **fingers**: minimum number of fingers to trigger the rotation gesture. The value ranges from 2 to 5.<br>Default value: **2** <br>Value range: [2, 5]. Values less than 2 or greater than 5 are automatically adjusted to the default value.<br>While more fingers than the minimum number can be pressed to trigger the gesture, only the first two fingers participate in gesture calculation.<br> - **angle**: minimum angle change required to trigger the rotation gesture, in deg.<br>Default value: **1** <br>**NOTE** <br>If the value is less than or equal to 0 or greater than 360, it will be converted to the default value. |

### RotationGesture<sup>15+</sup>

RotationGesture(options?: RotationGestureHandlerOptions)

Sets the parameters for the rotation gesture. Compared with [RotationGesture](#rotationgesture-1), this API adds the **isFingerCountLimited** parameter to **options**, which determines whether to enforce the exact number of fingers touching the screen.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| options | [RotationGestureHandlerOptions](./ts-gesturehandler.md#rotationgesturehandleroptions) | No| Options of the rotation gesture handler.|


## Events

>  **NOTE**
>
>  In **fingerList** of [GestureEvent](ts-gesture-common.md#gestureevent), the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use fingerInfos when possible.

### onActionStart

onActionStart(event: (event: GestureEvent) => void)

Triggered when the rotation gesture is recognized successfully.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback for the gesture event. In **fingerList** of **GestureEvent**, the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use fingerInfos when possible. |

### onActionUpdate

onActionUpdate(event: (event: GestureEvent) => void)

Triggered during the movement of the rotation gesture.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                       |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes  | Callback for the gesture event.|

### onActionEnd

onActionEnd(event: (event: GestureEvent) => void)

Triggered when the last finger that meets the gesture triggering condition is lifted after the rotation gesture is recognized successfully.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes  | Callback for the gesture event.|

### onActionCancel

onActionCancel(event: () => void)

Triggered when a touch cancellation event is received after the rotation gesture is recognized successfully. This callback does not return gesture event information.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  () => void | Yes   | Callback for the gesture event, used to handle the rotation gesture cancellation event. This callback does not receive parameters and does not return gesture event information. |

### onActionCancel<sup>18+</sup>

onActionCancel(event: Callback\<GestureEvent\>)

Triggered when a touch cancellation event is received after the rotation gesture is recognized successfully. Compared with [onActionCancel](#onactioncancel), this callback returns gesture event information.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  | Callback\<[GestureEvent](ts-gesture-common.md#gestureevent)\> | Yes  | Callback invoked when the rotation gesture is canceled, used to receive the gesture event information. The callback parameter indicates a **GestureEvent** object. |

## Example

This example demonstrates the recognition of a two-finger rotation gesture using **RotationGesture**.

```ts
// xxx.ets
@Entry
@Component
struct RotationGestureExample {
  @State angle: number = 0;
  @State rotateValue: number = 0;

  build() {
    Column() {
      Column() {
        Text('RotationGesture angle:' + this.angle)
      }
      .height(200)
      .width(300)
      .padding(20)
      .border({ width: 3 })
      .margin(80)
      .rotate({ angle: this.angle })
      // The gesture event is triggered by rotating with two fingers.
      .gesture(
      RotationGesture()
        .onActionStart(() => {
          console.info('Rotation start');
        })
        .onActionUpdate((event: GestureEvent) => {
          if (event) {
            // Update the current rotation angle of the component based on the angle changed in this gesture and the saved rotation angle.
            this.angle = this.rotateValue + event.angle;
          }
        })
        .onActionEnd(() => {
          // Save the current rotation angle when the gesture ends, as the initial value for the next rotation calculation.
          this.rotateValue = this.angle;
          console.info('Rotation end');
        })
      )
    }.width('100%')
  }
}
```

 ![rotationGesture](figures/rotationGesture.png)