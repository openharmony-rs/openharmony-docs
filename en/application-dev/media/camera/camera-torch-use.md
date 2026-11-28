# Using the Flashlight (ArkTS)

<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=c9144855b86efdcf0534814a26f7730eb965995f translatedAt=2026-11-28T08:05:01.373Z nl=2 -->

To use the flashlight mode, you manipulate your device to turn on the flashlight, which then stays on persistently.

When you use the flashlight mode with a camera application, the following situations may occur:

- When the rear camera is used and [FlashMode](../../reference/apis-camera-kit/arkts-apis-camera-e.md#flashmode) is set to off, the flashlight cannot be turned on.

- When the front camera is used, the flashlight can be turned on and remains steady on.

- When you switch from the front camera to the rear camera, the flashlight will be automatically turned off if it was turned on previously.

## How to Develop

For detailed API descriptions, refer to [@ohos.multimedia.camera (Camera Management)](../../reference/apis-camera-kit/arkts-apis-camera.md).

1. Import the camera module, which provides camera-related properties and methods.

    ```ts
    import { camera } from '@kit.CameraKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    ```

2. Call [isTorchSupported](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#istorchsupported11) in [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to check whether the current device supports the flashlight.

   <!-- @[camera_isTorchSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
  
   ``` TypeScript
   isTorchSupported(cameraManager: camera.CameraManager) : boolean {
     let torchSupport: boolean = false;
     try {
       torchSupport = cameraManager.isTorchSupported();
     } catch (error) {
       let err = error as BusinessError;
       console.error(`Failed to torch. errorCode = ${err.code}`);
     }
     console.info(`Returned with the torch support status:${torchSupport}`);
     return torchSupport;
   }
   ```

3. Call [isTorchModeSupported](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#istorchmodesupported11) in [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to check whether a specific [TorchMode](../../reference/apis-camera-kit/arkts-apis-camera-e.md#torchmode11) is supported.

   <!-- @[camera_isTorchModeSupported](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
  
   ``` TypeScript
   isTorchModeSupported(cameraManager: camera.CameraManager, torchMode: camera.TorchMode) : boolean {
     let isTorchModeSupport: boolean = false;
     try {
       isTorchModeSupport = cameraManager.isTorchModeSupported(torchMode);
     } catch (error) {
       let err = error as BusinessError;
       console.error(`Failed to check the torch mode. err code: ${err.code}.`);
     }
     return isTorchModeSupport;
   }
   ```

4. Call [setTorchMode](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#settorchmode11) in [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to set the flashlight mode, and then [getTorchMode](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#gettorchmode11) in [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to obtain the flashlight mode in use.

    > **NOTE**
    >
    > Before using [getTorchMode](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#gettorchmode11), register a listener for the flashlight status. For details, see [Status Listening](camera-torch-use.md#status-listening).

   <!-- @[camera_setTorchMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
  
   ``` TypeScript
   setTorchMode(cameraManager: camera.CameraManager, torchMode: camera.TorchMode) : void {
     try {
       if (this.isTorchModeSupported(cameraManager, torchMode)) {
         cameraManager.setTorchMode(torchMode);
         let isTorchMode = cameraManager.getTorchMode();
         console.info(`Returned with the torch mode supported mode: ${isTorchMode}`);
       }
     } catch (error) {
       let err = error as BusinessError;
       console.error(`Failed to setTorchMode, err code: ${err.code}.`);
     }
   }
   ```

## Status Listening

During camera application development, you can listen for the flashlight status, including on, off, unavailable, and available.

Register the **'torchStatusChange'** event and return the listening result through a callback, which carries the **TorchStatusInfo** parameter. For details about the parameter, see [TorchStatusInfo](../../reference/apis-camera-kit/arkts-apis-camera-i.md#torchstatusinfo11).

<!-- @[camera_onTorchStatusChange](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

``` TypeScript
onTorchStatusChange(cameraManager: camera.CameraManager): void {
  cameraManager.on('torchStatusChange', (err: BusinessError, torchStatusInfo: camera.TorchStatusInfo) => {
    if (err !== undefined && err.code !== 0) {
      console.error(`Callback Error, errorCode: ${err.code}`);
      return;
    }
    console.info(`onTorchStatusChange, isTorchAvailable: ${torchStatusInfo.isTorchAvailable}, isTorchActive: ${torchStatusInfo.
    isTorchActive}, level: ${torchStatusInfo.torchLevel}`);
  });
}
```