# Device Status Awareness Development

<!--Kit: Multimodal Awareness Kit-->
<!--Subsystem: MultimodalAwareness-->
<!--Owner: @dilligencer-->
<!--Designer: @osmanthusblossom-->
<!--Tester: @judan-->
<!--Adviser: @hu-zhiqiong-->
<!-- md-trans-meta sourceCommit=0f46c10bd9be0cdd7e56ba1ed1418107dc8f1ac0 translatedAt=2026-11-30T10:46:51.814Z nl=2 -->

The **DeviceStatus** module provides device status awareness capabilities. It can be used to obtain device status information, such as the steady standing state (stand mode) and device drop detection status.

For details about the APIs, see [@ohos.multimodalAwareness.deviceStatus (Device Status Awareness)](../../reference/apis-multimodalawareness-kit/js-apis-awareness-deviceStatus.md).

## Concepts

Understanding the following concepts would be helpful for you in device status awareness development:

- Stand mode

    A device enters stand mode when it is stationary, and its screen is at an angle between 45 and 135 degrees relative to the horizontal plane. For a foldable, it must be in a folded state or fully unfolded state.

- Drop detection

    Detects device drop events using sensors and returns the drop detection status. The normal state (**STATUS_NORMAL**) indicates that the device is being held or placed normally. The dropped state (**STATUS_DROPPED**) indicates that the device has detected a drop event.

## How to Develop

### Overview

During development, you can subscribe to steady standing state change events and obtain the current state through the callback passed in during subscription.

This function is supported since API version 18.

### Constraints

The device must support accelerometers.

### APIs

| API                                                      | Description                                  |
| ------------------------------------------------------------ | -------------------------------------- |
| on(type: 'steadyStandingDetect', callback: Callback&lt;SteadyStandingStatus&gt;): void; | Subscribes to steady standing state change events. This API returns the result through a callback.|
| off(type: 'steadyStandingDetect', callback?: Callback&lt;SteadyStandingStatus&gt;): void; | Unsubscribes from steady standing state change events. |

### Development Procedure

1. Import the required module.

   <!-- @[import_the_device_status_module](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) --> 

   ``` TypeScript
   import { deviceStatus } from '@kit.MultimodalAwarenessKit';
   ```

2. Subscribe to steady standing state change events.

   <!-- @[device_status_subscribe](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) --> 

   ``` TypeScript
   try {
     deviceStatus.on('steadyStandingDetect', (data:deviceStatus.SteadyStandingStatus) => {
       console.info('succeed to get status, now status = ' + data);
     });
     // ...
   } catch (err) {
     console.error('on failed, err = ' + err);
     // ...
   }
   ```

3. Unsubscribe from all steady standing state change events subscribed by this client.

   <!-- @[device_status_unsubscribe_all](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) --> 

   ``` TypeScript
   try {
     deviceStatus.off('steadyStandingDetect');
     // ...
   } catch (err) {
     console.error('off failed, err = ' + err);
     // ...
   }
   ```

4. Unsubscribe from the specific callback of steady standing state change events.

   <!-- @[device_status_unsubscribe](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) --> 

   ``` TypeScript
   // Define a callback.
   let callback : Callback<deviceStatus.SteadyStandingStatus> = (data : deviceStatus.SteadyStandingStatus) => {
     console.info('succeed to get status, now status = ' + data);
   };
   // Subscribe to steady standing state change events with the callback.
   try {
     deviceStatus.on('steadyStandingDetect', callback);
     // ...
   } catch (err) {
     console.error('on failed, err = ' + err);
     // ...
   }
   // Unsubscribes the specified callback from steady standing state change events for this client.
   try {
     deviceStatus.off('steadyStandingDetect', callback);
     // ...
   } catch (err) {
     console.error('off failed, err = ' + err);
     // ...
   }
   ```

## Device Drop Detection Development

### When to Use

An application can subscribe to device drop detection events, obtain the device's drop detection status through a callback, and take appropriate protective measures based on service requirements.

### Constraints

- Only phones running HarmonyOS 26.1.0 or later are supported.
- The device must be equipped with an accelerometer.
- Only the stage model is supported.
- The device must support the `SystemCapability.MultimodalAwareness.DeviceStatus` system capability. Calling these APIs on a device that does not support device drop detection throws error code 801.
- Subscribing with the same callback more than once throws error code 32500002. Unsubscribe when listening is no longer needed to release resources.

### Available APIs

| API | Description |
| ---- | ---- |
| onDropDetect(callback: Callback&lt;DropDetectionStatus&gt;): void | Subscribes to device drop detection events and returns the device's drop detection status through a callback. |
| offDropDetect(callback?: Callback&lt;DropDetectionStatus&gt;): void | Unsubscribes from device drop detection events. If callback is omitted, all drop detection callbacks registered by the current client are unsubscribed. |

### How to Develop

1. Import the module.

   <!-- @[import_the_device_status_module](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { deviceStatus } from '@kit.MultimodalAwarenessKit';
   ```

2. Subscribe to device drop detection events.

   <!-- @[drop_detect_subscribe](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   try {
     deviceStatus.onDropDetect((data: deviceStatus.DropDetectionStatus) => {
       console.info('succeed to get status, now status = ' + data);
     });
     // ...
   } catch (err) {
     console.error('on failed, err = ' + err);
     // ...
   }
   ```

3. Unsubscribe from all device drop detection events subscribed by this client.

   <!-- @[drop_detect_unsubscribe_all](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   try {
     deviceStatus.offDropDetect();
     // ...
   } catch (err) {
     console.error('off failed, err = ' + err);
     // ...
   }
   ```

4. Unsubscribe the specific callback for device drop detection events.

   <!-- @[drop_detect_unsubscribe](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Stationary/DeviceStatus/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Define a callback.
   let callback: Callback<deviceStatus.DropDetectionStatus> = (data: deviceStatus.DropDetectionStatus) => {
     console.info('succeed to get DropDetect status, now status = ' + data);
   };
   // Subscribe to device drop detection events using callback.
   try {
     deviceStatus.onDropDetect(callback);
     // ...
   } catch (err) {
     console.error('on failed, err = ' + err);
     // ...
   }
   // Unsubscribe the specified callback for device drop detection events registered by this client.
   try {
     deviceStatus.offDropDetect(callback);
     // ...
   } catch (err) {
     console.error('off failed, err = ' + err);
     // ...
   }
   ```