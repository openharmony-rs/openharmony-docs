# Camera Device Management (ArkTS)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=dadb1ec2eb867c7065108991b014600cf1f6a4cc translatedAt=2026-12-08T02:45:57.498Z nl=1 -->

Before developing a camera app, you need to create a camera management instance by calling camera APIs.

## How to Develop

For detailed API descriptions, see [@ohos.multimedia.camera (Camera Management)](../../reference/apis-camera-kit/arkts-apis-camera.md).

1. Import the camera module, which provides camera-related properties and methods.

   ```ts
   import { camera } from '@kit.CameraKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { common } from '@kit.AbilityKit';
   ```

2. Call [getCameraManager](../../reference/apis-camera-kit/arkts-apis-camera-f.md#cameragetcameramanager) to obtain a CameraManager object.

   For details about how to obtain the context, see [Obtaining the Context of UIAbility](../../application-models/uiability-usage.md#obtaining-the-context-of-uiability).

   <!-- @[camera_getCameraManager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getCameraManagerFn(): camera.CameraManager | undefined {
     if (this.cameraManager) {
       return this.cameraManager;
     }
     let cameraManager: camera.CameraManager | undefined = undefined;
     try {
       cameraManager = camera.getCameraManager(GlobalContext.get().getCameraSettingContext());
       console.info(`getCameraManager success: ${cameraManager}`);
     } catch (error) {
       let err = error as BusinessError;
       console.error(`getCameraManager failed, err code: ${err.code}`);
     }
     return cameraManager;
   }
   ```

   > **NOTE**
   >
   > If obtaining the object fails, the camera device may be occupied or unusable. If it is occupied, wait until it is released.

3. Obtain the camera list.

   Method 1: Obtain logical cameras. Call [getSupportedCameras](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getsupportedcameras) of [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to obtain the cameras supported by the current device. The list contains all supported camera IDs. If the list is not empty, each ID can be used to create a camera object independently. If it is empty, the device has no available cameras and you cannot continue.

   > **NOTE**
   >
   > A logical camera is a system-defined virtual camera that consists of multiple physical cameras. The system handles switching between the physical cameras internally, so your application does not need to track these changes. When obtaining the camera list with [getSupportedCameras](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getsupportedcameras), use [CameraPosition](../../reference/apis-camera-kit/arkts-apis-camera-e.md#cameraposition) to distinguish the front and rear cameras.

   <!-- @[camera_getSupportedCameras](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getSupportedCamerasFn(cameraManager: camera.CameraManager): camera.CameraDevice[] {
     let supportedCameras: camera.CameraDevice[] = [];
     try {
       supportedCameras = cameraManager.getSupportedCameras();
     } catch (error) {
       let err = error as BusinessError;
       Logger.error(TAG, `getSupportedCameras failed: ${err.code}`);
     }
     if (supportedCameras != undefined && supportedCameras.length > 0) {
       for (let index = 0; index < supportedCameras.length; index++) {
         console.info(`cameraId : ${supportedCameras[index].cameraId}`);  // Obtain the camera ID.
         console.info(`cameraPosition : ${supportedCameras[index].cameraPosition}`);  // Obtain the camera position.
         console.info(`cameraType : ${supportedCameras[index].cameraType}`);  // Obtain the camera type.
         console.info(`connectionType : ${supportedCameras[index].connectionType}`);  // Obtain the camera connection type.
       }
       return supportedCameras;
     } else {
       console.error(`cameraManager.getSupportedCameras error`);
       return [];
     }
   }
   ```

   Method 2: Obtain physical cameras. Call [getCameraDevices](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getcameradevices23) of [CameraManager](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md) to obtain the cameras supported by the current device. Keep only the cameras whose [CameraDevice](../../reference/apis-camera-kit/arkts-apis-camera-i.md#cameradevice) property `isLogicalCamera` is `false`.

   Use [CameraType](../../reference/apis-camera-kit/arkts-apis-camera-e.md#cameratype) to distinguish the types of physical cameras. Select a camera that meets your capture requirements.

   <!-- @[camera_getCameraDevices](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getCameraDevicesFn(cameraManager: camera.CameraManager,
     position: camera.CameraPosition, cameraTypes: camera.CameraType[]): camera.CameraDevice[] {
     let cameraArray: camera.CameraDevice[] = []
     try {
       cameraArray =
         cameraManager.getCameraDevices(position, cameraTypes, camera.ConnectionType.CAMERA_CONNECTION_BUILT_IN);
     } catch (error) {
       let err = error as BusinessError;
       console.error(`getCameraDevices failed, err code: ${err.code}`);
     }
     if (cameraArray != undefined && cameraArray.length > 0) {
       for (let index = 0; index < cameraArray.length; index++) {
         console.info(`cameraId : ${cameraArray[index].cameraId}`);  // Obtain the camera ID.
         console.info(`cameraPosition : ${cameraArray[index].cameraPosition}`);  // Obtain the camera position.
         console.info(`cameraType : ${cameraArray[index].cameraType}`);  // Obtain the camera type.
         console.info(`isLogicalCamera : ${cameraArray[index].isLogicalCamera}`);  // Obtain the camera connection type.
       }
       // Filter out logical cameras and keep only physical cameras.
       cameraArray = cameraArray.filter((item: camera.CameraDevice) => !item.isLogicalCamera);
       return cameraArray;
     } else {
       console.error(`cameraManager.getSupportedCameras error`);
       return [];
     }
   }
   ```


## Status Listening

During camera application development, you can listen for the camera status, including the appearance of a new camera, removal of a camera, and availability of a camera. The camera ID and camera status are included in the callback function. When a new camera appears, the new camera can be added to the supported camera list.

  Register the **'cameraStatus'** event and return the listening result through a callback, which carries the **CameraStatusInfo** parameter. For details about the parameter, see [CameraStatusInfo](../../reference/apis-camera-kit/arkts-apis-camera-i.md#camerastatusinfo).

<!-- @[on_camera_status](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

``` TypeScript
registerCameraStatusChange(err: BusinessError, cameraStatusInfo: camera.CameraStatusInfo): void {
  // If a camera is connected through a USB cable, the callback function returns the CAMERA_STATUS_APPEAR status.
  if (cameraStatusInfo.status == camera.CameraStatus.CAMERA_STATUS_APPEAR) {
    console.info(`New Camera device appear.`);
  }
  // If the USB connection of the camera is interrupted, the callback function returns the CAMERA_STATUS_DISAPPEAR status.
  if (cameraStatusInfo.status == camera.CameraStatus.CAMERA_STATUS_DISAPPEAR) {
    console.info(`Camera device has been removed.`);
  }
  // If the camera is closed, the callback function returns the CAMERA_STATUS_AVAILABLE status.
  if (cameraStatusInfo.status == camera.CameraStatus.CAMERA_STATUS_AVAILABLE) {
    console.info(`Current Camera is available.`);
  }
  // If the camera is opened or occupied, the callback function returns the CAMERA_STATUS_UNAVAILABLE status.
  if (cameraStatusInfo.status == camera.CameraStatus.CAMERA_STATUS_UNAVAILABLE) {
    console.info(`Current Camera has been occupied.`);
  }
  console.info(`camera: ${cameraStatusInfo.camera.cameraId}`);
  console.info(`status: ${cameraStatusInfo.status}`);
}

/**
 * Listen for camera status changes.
 * @param cameraManager - Camera manager object.
 * @returns No return value.
 */
onCameraStatusChange(cameraManager: camera.CameraManager): void {
  Logger.info(TAG, 'onCameraStatusChange is called');
  try {
    cameraManager.on('cameraStatus', this.registerCameraStatusChange);
  } catch (error) {
    Logger.error(TAG, 'onCameraStatusChange error');
  }
}
```