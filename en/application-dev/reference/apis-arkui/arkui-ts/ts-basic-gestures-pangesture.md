# PanGesture
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=e051a3408fd56e01bacd69be6f1daaeedb91a472 translatedAt=2026-12-01T09:44:29.921Z pushedAt=2026-12-04T06:50:52.881Z nl=1 -->

**PanGesture** is used to trigger a pan gesture when the movement distance reaches the set minimum value.

The table below describes the scenarios that can trigger a pan gesture:

| Trigger Mode             | Input Source Type          | Input Device Type           | Remarks                             | 
|----------------------|---------------------|------------------------|-----------------------------------|
| Swiping with a finger press         | [SourceTool](ts-gesture-settings.md#sourcetool9).Finger   | [SourceType](ts-gesture-settings.md#sourcetype8).TouchScreen | Both **axisVertical** and **axisHorizontal** are 0.|
| Swiping with a left mouse button press     | [SourceTool](ts-gesture-settings.md#sourcetool9).MOUSE    | [SourceType](ts-gesture-settings.md#sourcetype8).Mouse        | Both **axisVertical** and **axisHorizontal** are 0.|
| Scrolling with a mouse wheel         | [SourceTool](ts-gesture-settings.md#sourcetool9).MOUSE    | [SourceType](ts-gesture-settings.md#sourcetype8).Mouse        | Either **axisVertical** or **axisHorizontal** is non-zero.|
| Swiping after pressing the left button on a touchpad | [SourceTool](ts-gesture-settings.md#sourcetool9).MOUSE  | [SourceType](ts-gesture-settings.md#sourcetype8).Mouse     | Both **axisVertical** and **axisHorizontal** are 0.|
| Swiping with two fingers on a touchpad      | [SourceTool](ts-gesture-settings.md#sourcetool9).TOUCHPAD  | [SourceType](ts-gesture-settings.md#sourcetype8).Mouse      | Either **axisVertical** or **axisHorizontal** is non-zero.|
| Swiping with a stylus      | [SourceTool](ts-gesture-settings.md#sourcetool9).Pen  | [SourceType](ts-gesture-settings.md#sourcetype8).TouchScreen      | Both **axisVertical** and **axisHorizontal** are 0.|

>  **NOTE**
>
>  This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.


## APIs

### PanGesture

PanGesture(value?: { fingers?: number; direction?: PanDirection; distance?: number } | PanGestureOptions)

Creates a pan gesture. Inherits from [GestureInterface\<T>](ts-gesture-common.md#gestureinterfacet11).

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| value | { fingers?: number; direction?: [PanDirection](ts-basic-gestures-pangesture.md#pandirection); distance?: number } \| [PanGestureOptions](#pangestureoptions) | No | Parameters for the pan gesture.<br> - **fingers**: minimum number of fingers to trigger a pan gesture. The value ranges from 1 to 10.<br/>Default value: **1**<br/>Value range: [1, 10]<br/>**NOTE** <br/>If the value is less than 1 or is not set, the default value is used.<br> - **direction**: pan direction. The value supports the AND (&amp;) and OR (\|) operations.<br/>Default value: **PanDirection.All**<br> - **distance**: minimum pan distance to trigger the gesture, in vp.<br/>Value range: [0, +∞)<br/>Default value: **8** for the stylus and **5** for other input sources<br/>**NOTE**<br/>If a pan gesture and a [Tabs](ts-container-tabs.md) swipe occur at the same time, set **distance** to **1** to make the pan more sensitive and avoid unexpected response results between the pan gesture and the **Tabs** component swipe event.<br/>If the value specified is less than **0**, the default value is used.<br/>When the [scale](./ts-universal-attributes-transformation.md#scale) attribute is applied to the component, the actual pan distance is adjusted based on the **scale** ratio. |

### PanGesture<sup>15+</sup>

PanGesture(options?: PanGestureHandlerOptions)

Creates a pan gesture object. Compared with [PanGesture](#pangesture-1), this API adds the **isFingerCountLimited** parameter to **options**, which indicates whether to check the number of fingers touching the screen. The **distanceMap** parameter is supported since API version 19 and is used to specify the minimum pan distance, in vp, for triggering a pan gesture event by different input sources.

**Atomic service API**: This API can be used in atomic services since API version 15.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| -------- | -------- | -------- | -------- |
| options | [PanGestureHandlerOptions](./ts-gesturehandler.md#pangesturehandleroptions) | No | Options of the pan gesture handler, used to specify the conditions for triggering pan gesture events, including whether to check the number of fingers touching the screen (**isFingerCountLimited**) and the minimum pan distance for triggering pan gesture events for different input sources (**distanceMap**, supported since API version 19, in vp). Pass this parameter when you need to configure whether to check the number of fingers touching the screen, or when you need to specify the minimum pan distance for triggering pan gesture events separately for different input sources. If this parameter is not passed, the default pan gesture handler configuration is used. |

## PanDirection

Enumerates the pan directions. Unlike **SwipeDirection**, **PanDirection** has no angular restrictions.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name| Value| Description|
| ---- | -- | ----- |
| None | 0 | Panning disabled. |
| Left | 1 | Leftward. |
| Right | 2 | Rightward. |
| Horizontal | 3 | Horizontal direction. |
| Up | 4 | Upward. |
| Down | 8 | Downward. |
| Vertical | 12 | Vertical direction. |
| All | 15 | All directions. |


## PanGestureOptions

### constructor

constructor(value?: { fingers?: number; direction?: PanDirection; distance?: number })

Creates a pan gesture configuration object. The **PanGestureOptions** object can be used to dynamically modify the properties of a pan gesture, thereby avoiding UI refresh caused by modifying properties through state variables.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type| Mandatory| Description|
| --------- | ------------------------------------- | ---- | ------------------------------------------------------------ |
| value | { fingers?: number; direction?: [PanDirection](#pandirection); distance?: number } | No | Pan gesture configuration object.<br/>**fingers**: minimum number of fingers to trigger a pan gesture. The value ranges from 1 to 10.<br/>Default value: **1**<br/>**direction**: pan direction. The value supports the AND (&amp;) and OR (\|) operations.<br/>Default value: **PanDirection.All**<br/>**distance**: minimum pan distance to trigger the gesture, in vp.<br/>Value range: [0, +∞)<br/>Default value: **8** for the stylus and **5** for other input sources<br/>**NOTE**<br/>If a pan gesture and a [Tabs](ts-container-tabs.md) swipe occur at the same time, set **distance** to **1** to make the pan more sensitive and avoid event disorder.<br/>If the value specified is less than 0, the default value is used.<br/>It is recommended to set a reasonable pan distance. An excessively large pan distance will cause the problem that pan does not follow the finger (increased response latency).<br/>When the [scale](./ts-universal-attributes-transformation.md#scale) attribute is applied to the component, the actual pan distance is adjusted based on the **scale** ratio. |

### setDirection

setDirection(value: PanDirection)

Sets the pan direction.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                     |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| value  |  [PanDirection](#pandirection) | Yes   | Pan direction. The value supports the AND (&amp;) and logical OR (\|) operations.<br>Default value: **PanDirection.All** |

### setDistance

setDistance(value: number)

Sets the minimum pan distance to trigger the gesture, in vp. It is recommended to use 8 vp for the stylus and 5 vp for other input sources as the initial values, and adjust the pan distance based on the actual interaction scenario. When the pan distance increases, issues such as degraded gesture following and increased response latency may occur, leading to performance deterioration. For best practices, see [Reducing the Pan Distance for Gesture Recognition](https://developer.huawei.com/consumer/en/doc/doccenter-app-quality/bpta-application-latency-optimization-cases#section1116134115286).

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                       |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| value  |  number | Yes   | Minimum pan distance to trigger the gesture, in vp.<br>Value range: [0, +∞)<br>Default value: **8** for the stylus and **5** for other input sources.<br>**NOTE**<br>If a pan gesture and a [Tabs](ts-container-tabs.md) swipe occur at the same time, set **distance** to **1** to make the pan more sensitive and avoid unexpected response results between the pan gesture and the **Tabs** component swipe event.<br>If the value specified is less than **0**, the default value is used.<br/>It is recommended to set a reasonable pan distance. An excessively large pan distance will cause the problem that pan does not follow the finger (increased response latency).<br>When the [scale](./ts-universal-attributes-transformation.md#scale) attribute is applied to the component, the actual pan distance is adjusted based on the **scale** ratio. |

### setFingers

setFingers(value: number)

Sets the minimum number of fingers to trigger the gesture.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| value  |  number | Yes  | Minimum number of fingers to trigger a pan gesture. The value ranges from 1 to 10.<br>Default value: **1**|

### getDirection<sup>12+</sup>

getDirection(): PanDirection

Obtains the pan direction.

**Atomic service API**: This API can be used in atomic services since API version 12.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type    | Description       |
| ------ | --------- |
| [PanDirection](#pandirection) | Pan direction set in the current **PanGestureOptions** object. |

### getDistance<sup>18+</sup>

getDistance(): number

Obtains the minimum pan distance to trigger the gesture.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Return value**

| Type    | Description       |
| ------ | --------- |
| number | Minimum pan distance set in the current **PanGestureOptions** object to trigger the gesture event, in vp. |


## Events

>  **NOTE**
>
>  In **fingerList** of [GestureEvent](ts-gesture-common.md#gestureevent), the index of a finger corresponds to its position, that is, the ID of a finger in **fingerList[index]** refers to its index. If a finger is pressed first and does not participate in triggering of the current gesture, its position in **fingerList** is **undefined**. You are advised to use **fingerInfos** when possible.

### onActionStart

onActionStart(event: (event: GestureEvent) => void)

Registers the callback for successful pan gesture recognition.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback invoked when the pan gesture is recognized successfully. The callback parameter **event** indicates a **GestureEvent** object, used to obtain the event information of this pan gesture. |

### onActionUpdate

onActionUpdate(event: (event: GestureEvent) => void)

Registers the callback for pan gesture updates. If **fingerList** contains multiple fingers, this callback updates the location information of only one finger each time.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback invoked when the pan gesture is updated. The callback parameter **event** indicates a **GestureEvent** object, used to obtain the gesture event information during the pan process. |

### onActionEnd

onActionEnd(event: (event: GestureEvent) => void)

Registers the callback for pan gesture completion. This callback is triggered when all fingers are lifted after successful pan gesture recognition.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  (event: [GestureEvent](ts-gesture-common.md#gestureevent)) => void | Yes   | Callback invoked when the pan gesture ends. The callback parameter **event** indicates a **GestureEvent** object, used to obtain the gesture event information when the pan ends. |

### onActionCancel

onActionCancel(event: () => void)

Registers the callback for pan gesture cancellation. This callback is triggered when a touch cancellation event occurs after successful pan gesture recognition. No gesture event information is returned.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  () => void | Yes  | Callback for pan gesture cancellation.|

### onActionCancel<sup>18+</sup>

onActionCancel(event: Callback\<GestureEvent\>)

Registers the callback for pan gesture cancellation. This callback is triggered when a touch cancellation event occurs after successful pan gesture recognition. Gesture event information is returned.

**Atomic service API**: This API can be used in atomic services since API version 18.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name| Type                                      | Mandatory| Description                        |
| ------ | ------------------------------------------ | ---- | ---------------------------- |
| event  |  Callback\<[GestureEvent](ts-gesture-common.md#gestureevent)> | Yes   | Callback invoked when the pan gesture is canceled. The callback parameter indicates a **GestureEvent** object, used to obtain the gesture event information when the pan is canceled. |

## Example

This example demonstrates the recognition of single-finger and double-finger pan gestures using **PanGesture**.

```ts
// xxx.ets
@Entry
@Component
struct PanGestureExample {
  @State offsetX: number = 0;
  @State offsetY: number = 0;
  @State positionX: number = 0;
  @State positionY: number = 0;
  private panOption: PanGestureOptions = new PanGestureOptions({ direction: PanDirection.Left | PanDirection.Right });

  build() {
    Column() {
      Column() {
        Text('PanGesture offset:\nX: ' + this.offsetX + '\n' + 'Y: ' + this.offsetY)
      }
      .height(200)
      .width(300)
      .padding(20)
      .border({ width: 3 })
      .margin(50)
      .translate({ x: this.offsetX, y: this.offsetY, z: 0}) // Move the component with its upper left corner as the coordinate origin.
      // Pan left and right to trigger the gesture event
      .gesture(
      PanGesture(this.panOption)
        .onActionStart((event: GestureEvent) => {
          console.info('Pan start');
          console.info(`Pan start timeStamp is: ${event.timestamp}`);
        })
        .onActionUpdate((event: GestureEvent) => {
          if (event) {
            // Update the current position of the component based on the pan offset.
            this.offsetX = this.positionX + event.offsetX;
            this.offsetY = this.positionY + event.offsetY;
          }
        })
        .onActionEnd((event: GestureEvent) => {
          // Save the current position after the pan ends, as the start position for the next pan.
          this.positionX = this.offsetX;
          this.positionY = this.offsetY;
          console.info('Pan end');
          console.info(`Pan end timeStamp is: ${event.timestamp}`);
        })
      )

      Button('Set PanGesture Trigger Condition')
        .onClick(() => {
          // Change the trigger condition to double-finger panning in any direction.
          this.panOption.setDirection(PanDirection.All);
          this.panOption.setFingers(2);
        })
    }
  }
}
```

**Diagrams**

Panning left:

![panGesture2](figures/panGesture2.png)

When the button is clicked, the trigger condition of **PanGesture** is changed to moving in any direction with two fingers:

 ![panGesture](figures/panGesture.png)
