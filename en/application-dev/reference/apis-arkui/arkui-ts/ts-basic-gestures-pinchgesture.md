# PinchGesture
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=e051a3408fd56e01bacd69be6f1daaeedb91a472 translatedAt=2026-12-01T09:43:00.725Z pushedAt=2026-12-04T07:07:34.491Z nl=1 -->

**PinchGesture** is used to trigger a pinch gesture, which is commonly used to implement scaling interactions for objects such as images and page content. A minimum of 2 fingers and a maximum of 5 fingers are required, and the minimum recognition distance is 5 vp. On devices that support mouse and keyboard input, the pinch gesture can also be triggered by pressing "Ctrl" and scrolling the mouse wheel.

>  **NOTE**
>
>  This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.
>
>  After a pinch gesture is successfully triggered, lift the fingers until the trigger conditions are no longer met. When the conditions are met again, the pinch gesture can be triggered again.


## APIs

### PinchGesture

PinchGesture(value?: { fingers?: number; distance?: number })

Sets the pinch gesture event. Inherits from [GestureInterface\<T>](ts-gesture-common.md#gestureinterfacet11). On devices that support mouse and keyboard input, the pinch gesture can also be triggered by pressing "Ctrl" and scrolling the mouse wheel.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| value | { fingers?: number; distance?: number } | No | Parameters for the pinch gesture.<br> - **fingers**: minimum number of fingers to trigger a pinch. The value ranges from 2 to 5.<br/>Default value: **2** <br/>Value range: [2, 5]. Values outside this range are automatically adjusted to the default value.<br/>While more fingers than the minimum number can be pressed to trigger the gesture, only the first fingers of the minimum number participate in gesture calculation.<br> - **distance**: minimum recognition distance, in vp. This distance refers to the difference between the scaling distance calculated from the average horizontal offset and average vertical offset of the multiple fingers currently participating in gesture calculation relative to the center of the fingers, and the corresponding scaling distance when the fingers land. When this difference is greater than or equal to the minimum recognition distance, the pinch gesture is considered successful.<br/>Default value: **5** <br/>**NOTE** <br/>Value range: (0, +∞). If the recognition distance is less than or equal to 0, it is converted to the default value. |

### PinchGesture<sup>15+</sup>

PinchGesture(options?: PinchGestureHandlerOptions)

Sets the pinch gesture event. On devices that support mouse and keyboard input, the pinch gesture can also be triggered by pressing "Ctrl" and scrolling the mouse wheel. Compared with [PinchGesture](#pinchgesture-1), this API adds the **isFingerCountLimited** parameter to **options**, which indicates whether to check the number of fingers touching the screen.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | -------- | -------- | -------- |
| options | [PinchGestureHandlerOptions](./ts-gesturehandler.md#pinchgesturehandleroptions) | No | Options of the pinch gesture handler. Pass this parameter when you need to customize the minimum number of fingers that trigger the pinch, the minimum recognition distance, or the finger count check behavior. If this parameter is not passed, the default pinch gesture configuration is used (the number of fingers that trigger the pinch is 2, the minimum recognition distance is 5 vp, and the finger count check uses the default behavior of **PinchGestureHandlerOptions**). |


## Events

>  **NOTE**
>
>  In **fingerList** of [GestureEvent](ts-gesture-common.md#gestureevent), the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use **fingerInfos** when possible.

### onActionStart

onActionStart(event: (event: GestureEvent) => void)

Triggered after the pinch gesture is recognized successfully.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                       | Mandatory | Description                         |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  | (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback for the gesture event. |

### onActionUpdate

onActionUpdate(event: (event: GestureEvent) => void)

Triggered when the user moves the finger in the pinch gesture on the screen.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event | (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes | Callback for the gesture event. |

### onActionEnd

onActionEnd(event: (event: GestureEvent) => void)

Triggered when the last finger that meets the gesture trigger condition is lifted after the pinch gesture is recognized successfully.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event | (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes | Callback for the gesture event. |

### onActionCancel

onActionCancel(event: () => void)

Triggered when a touch cancellation event is received after the pinch gesture is recognized successfully. This callback does not return gesture event information.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                       | Mandatory | Description                      |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  () => void | Yes   | Callback for the gesture event. |

### onActionCancel<sup>18+</sup>

onActionCancel(event: Callback\<GestureEvent\>)

Triggered when the pinch gesture is recognized successfully and a touch cancellation event is received. Compared with [onActionCancel](#onactioncancel), this callback returns the gesture event information.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type                                       | Mandatory | Description                         |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  Callback\<[GestureEvent](ts-gesture-common.md#gestureevent)> | Yes   | Callback for the gesture event. |

## Example

### Example 1: Implementing Simple Scaling

This example implements the recognition of a three-finger pinch gesture by configuring PinchGesture.

```ts
// xxx.ets
@Entry
@Component
struct PinchGestureExample {
  @State scaleValue: number = 1;
  @State pinchValue: number = 1;
  @State pinchX: number = 0;
  @State pinchY: number = 0;

  build() {
    Column() {
      Column() {
        Text('PinchGesture scale:\n' + this.scaleValue)
        Text('PinchGesture center:\n(' + this.pinchX + ',' + this.pinchY + ')')
      }
      .height(200)
      .width(300)
      .padding(20)
      .border({ width: 3 })
      .margin({ top: 100 })
      .scale({ x: this.scaleValue, y: this.scaleValue, z: 1 })
      // The gesture event is triggered by pinching three fingers together.
      .gesture(
      PinchGesture({ fingers: 3 }) // Three-finger pinch gesture for scaling.
        .onActionStart(() => {
          console.info('Pinch start');
        })
        // When the pinch gesture is updated, update the display state based on the scale ratio and center point coordinates.
        .onActionUpdate((event: GestureEvent) => {
          if (event) {
            this.scaleValue = this.pinchValue * event.scale;
            this.pinchX = event.pinchCenterX;
            this.pinchY = event.pinchCenterY;
          }
        })
        // Save the current scale ratio when the gesture ends, as the baseline for the next scaling.
        .onActionEnd(() => {
          this.pinchValue = this.scaleValue;
          console.info('Pinch end');
        })
      )
    }.width('100%')
  }
}
```

 ![pinchGesture](figures/pinchGesture.png)

### Example 2: Implementing Image Scaling with Finger Tracking

This example demonstrates how to implement image scaling with finger tracking by configuring **PinchGesture**.

```ts
// xxx.ets
import { UIContext, display, matrix4 } from '@kit.ArkUI';

@Entry
@Component
struct PinchGestureExample {
  private uiContext: UIContext = new UIContext();
  private contentWidth: number = 0;
  private contentHeight: number = 0;
  private scaleMin: number = 0.3;
  private scaleMax: number = 30.0;
  private screenWidth: number = 0;
  private screenHeight: number = 0;
  @State pointRatioX: number = 0;
  @State pointRatioY: number = 0;
  @State curScale: number = 1;
  @State preScale: number = 1;
  @State offsetX: number = 0;
  @State offsetY: number = 0;
  @State matrix: matrix4.Matrix4Transit = matrix4.identity()
    .translate({ x: this.offsetX, y: this.offsetY })
    .scale({ x: this.curScale, y: this.curScale });

  public updateMatrix(): void {
    this.matrix = matrix4.identity()
      .scale({ x: this.curScale, y: this.curScale })
      .translate({ x: this.uiContext.vp2px(this.offsetX), y: this.uiContext.vp2px(this.offsetY) });
  }

  aboutToAppear(): void {
    this.uiContext = this.getUIContext();
    let screenSize = display.getDefaultDisplaySync();
    this.screenWidth = this.uiContext.px2vp(screenSize.width);
    this.screenHeight = this.uiContext.px2vp(screenSize.height);
  }

  build() {
    Column() {
      // Replace $r('app.media.img') with the image resource file you use.
      Image($r('app.media.img'))
        .objectFit(ImageFit.Contain)
        .draggable(false)
        .onComplete((event) => {
          this.contentWidth = this.uiContext.px2vp(event!.contentWidth);
          this.contentHeight = this.uiContext.px2vp(event!.contentHeight);
        })
        .transform(this.matrix)
    }
    // The gesture event is triggered by a two-finger pinch.
    .gesture(
      PinchGesture({ fingers: 2 }) // Two-finger pinch gesture for image scaling.
        .onActionStart((event: GestureEvent) => {
          // Displayed size of the image before scaling
          const displayWidth = this.contentWidth * this.curScale;
          const displayHeight = this.contentHeight * this.curScale;
          // Upper left corner coordinates before scaling
          const left = (this.screenWidth - displayWidth) / 2 + this.offsetX;
          const top = (this.screenHeight - displayHeight) / 2 + this.offsetY;
          // Pinch center position (as a percentage) relative to the upper left corner of the displayed image before scaling.
          this.pointRatioX = (event.pinchCenterX - left) / displayWidth;
          this.pointRatioY = (event.pinchCenterY - top) / displayHeight;
          // Scale factor of the image before scaling
          this.preScale = this.curScale;
        })
        .onActionUpdate((event: GestureEvent) => {
          // Target scale factor.
          this.curScale = this.preScale * event.scale;
          let targetDisplayWidth = this.contentWidth * this.curScale;
          let targetDisplayHeight = this.contentHeight * this.curScale;
          // Coordinates of the pinch center after scaling
          const pointX = (this.screenWidth - targetDisplayWidth) / 2 + targetDisplayWidth * this.pointRatioX;
          const pointY = (this.screenHeight - targetDisplayHeight) / 2 + targetDisplayHeight * this.pointRatioY;
          // Offset required to align the calculated point (pointX, pointY) with the actual pinch center after scaling
          this.offsetX = event.pinchCenterX - pointX;
          this.offsetY = event.pinchCenterY - pointY;
          this.updateMatrix();
        })
        .onActionEnd((event: GestureEvent) => {
          // Reset the scale factor and offset of the image when the scale exceeds the allowed range.
          if (this.curScale < this.scaleMin || this.curScale > this.scaleMax) {
            this.curScale = 1;
            this.offsetX = 0;
            this.offsetY = 0;
            this.updateMatrix();
          }
        })
    )
  }
}
```

 ![image_pinch](figures/image_pinch.gif)
