# Camera Controller (ArkTS)

<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=c9144855b86efdcf0534814a26f7730eb965995f translatedAt=2026-11-28T08:05:01.373Z nl=2 -->

Starting from API version 20, the camera framework provides capabilities such as beautification and bokeh for apps in live streaming scenarios through the camera controller.

The camera controller is designed for live streaming and video calls and currently works only with the front camera in video mode, supporting up to 1080p resolution at 30fps.

## How to Develop

Read [Camera](../../reference/apis-camera-kit/arkts-apis-camera.md) for the API reference.

1. Import the camera module, which provides camera-related properties and methods.

   ```ts
   import { camera } from '@kit.CameraKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. Call [isControlCenterSupported](../../reference/apis-camera-kit/arkts-apis-camera-ControlCenterQuery.md#iscontrolcentersupported20) to check whether the current device and scenario support the camera controller.

   <!-- @[camera_controlCenterSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   isControlCenterSupported(videoSession: camera.VideoSession): boolean {
     let isSupported: boolean = videoSession.isControlCenterSupported();
     return isSupported;
   }
   ```

3. Call [getSupportedEffectTypes](../../reference/apis-camera-kit/arkts-apis-camera-ControlCenterQuery.md#getsupportedeffecttypes20) to query the effect types supported by the camera controller on the current device and in the current scenario.

   <!-- @[camera_getSupportedEffectType](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
   
   ``` TypeScript
   getSupportedEffectTypes(videoSession: camera.VideoSession): camera.ControlCenterEffectType[] {
     let effectTypes: camera.ControlCenterEffectType[] = [];
     effectTypes = videoSession.getSupportedEffectTypes();
     return effectTypes;
   }
   ```

4. Call [enableControlCenter](../../reference/apis-camera-kit/arkts-apis-camera-ControlCenter.md#enablecontrolcenter20) to enable or disable the camera controller, if it is supported.

   <!-- @[camera_enableControlCenter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
   
   ``` TypeScript
   enableControlCenter(videoSession: camera.VideoSession, enable: boolean): void {
     let isSupported: boolean = videoSession.isControlCenterSupported();
     if (isSupported) {
       videoSession.enableControlCenter(enable);
     }
   }
   ```

5. Once the camera controller is enabled, the **Video effects** icon is displayed in the status bar.

    ![camera-control-center-status](figures/camera-control-center-status.png)

6. You can tap the **Video effects** icon to go to the secondary screen, where you can adjust effects like **Beautification** and **Background blur**.

    ![camera-control-center](figures/camera-control-center.png)

## Status Listening

Applications can listen for the enabled status of the camera controller's effects.

Register the [controlCenterEffectStatusChange](../../reference/apis-camera-kit/arkts-apis-camera-VideoSession.md#oncontrolcentereffectstatuschange20) callback to track changes in the enabled status of each effect.

When the enabled status of an effect in the camera controller changes, the callback returns the [ControlCenterStatusInfo](../../reference/apis-camera-kit/arkts-apis-camera-i.md#controlcenterstatusinfo20) parameter.

<!-- @[camera_controlCenterStatusChange](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

``` TypeScript
controlCenterEffectStatusChangeCallback(err: BusinessError, status: camera.ControlCenterStatusInfo): void {
  if (err !== undefined && err.code !== 0) {
    console.error(`Callback Error, errorCode: ${err.code}`);
    return;
  }
  console.info(`controlCenterEffectStatusChange: ${status}`);
}

registerControlCenterEffectStatusChangeCallback(videoSession: camera.VideoSession): void {
  videoSession.on('controlCenterEffectStatusChange', this.controlCenterEffectStatusChangeCallback);
}
```