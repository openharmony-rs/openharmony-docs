# Deferred Photo Capture (ArkTS)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=97a53376e7997fa914982b39d3ea6b92f9108018 translatedAt=2026-12-08T02:45:57.498Z nl=1 -->

As an important feature of the camera, deferred photo capture enables the system, after receiving a photo capture task from an application, to report images of different quality levels in multiple phases.

- In the first phase, the system quickly reports a lightly processed image, which has lower quality than the full-quality image but is produced faster. The application receives a [PhotoAsset](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-PhotoAsset.md) object through the callback, which can be used to call media library APIs to read the image or save the image to storage.
- In the second phase, the camera framework enhances the image to achieve full quality, either in response to the application's request for higher quality or when the camera application runs in the background. The enhanced image is then sent back to the media library to replace the previously provided one.

Deferred photo capture further reduces the response delay, delivering a better user experience.

To develop deferred photo capture, perform the following steps:

- Listen for the **photoAssetAvailable** event through PhotoOutput to obtain a PhotoAsset object of [photoAccessHelper](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper.md).
- Call the media library APIs to read or flush images to the disk through the PhotoAsset object.

> **NOTE**
> 
> - Deferred photo capture varies according to the device and type. Therefore, if the device or type is changed, the deferred photo capture capability may change.
> - Applications do not need to proactively enable deferred photo capture. Instead, the camera framework checks whether the device and type support deferred photo capture during stream configuration and if so, automatically enables deferred photo capture.

Before developing a camera application, [request the required permissions](camera-preparation.md).

Before using deferred photo capture, familiarize yourself with [device input](camera-device-input.md), [session management](camera-session-management.md), and [photo capture](camera-shooting.md).

## Development Process

After obtaining the camera's supported output stream capabilities, create a photo output stream as shown below.

![deferred-capture-development-process](figures/deferred-capture-development-process.png)

## How to Develop

For detailed API descriptions, see [@ohos.multimedia.camera (Camera Management)](../../reference/apis-camera-kit/arkts-apis-camera.md).

1. Import dependencies. Specifically, import the camera, image, and media library modules.

   <!-- @[camera_deferredCaptureImport](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

   ``` TypeScript
   import { camera } from '@kit.CameraKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { photoAccessHelper } from '@kit.MediaLibraryKit';
   ```

2. Check whether the camera supports photo mode.

   Call [getSupportedSceneModes](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getsupportedscenemodes11) to obtain the modes supported by the camera and check for photo mode.

   <!-- @[camera_getSupportedSceneMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
   
   ``` TypeScript
   getSupportedSceneMode(cameraDevice: camera.CameraDevice,
     cameraManager: camera.CameraManager): camera.SceneMode[] {
     // Obtain the list of scene modes supported by the camera device.
     let sceneModeArray: camera.SceneMode[] = cameraManager.getSupportedSceneModes(cameraDevice);
     if (sceneModeArray != undefined && sceneModeArray.length > 0) {
       for (let index = 0; index < sceneModeArray.length; index++) {
         console.info(`Camera SceneMode : ${sceneModeArray[index]}`);
       }
       return sceneModeArray;
     } else {
       console.error(`getSupportedSceneModes error`);
       return [];
     }
   }
   ```

3. Determine the photo output stream.

   You can use the **photoProfiles** property of [CameraOutputCapability](../../reference/apis-camera-kit/arkts-apis-camera-i.md#cameraoutputcapability) to obtain the photo output streams supported by the device and use [createPhotoOutput](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#createphotooutput11) to create a photo output stream.

   <!-- @[camera_getPhotoOutput](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

   ``` TypeScript
   getPhotoOutput(cameraManager: camera.CameraManager,
     cameraOutputCapability: camera.CameraOutputCapability): camera.PhotoOutput | undefined {
     let photoProfilesArray: camera.Profile[] = cameraOutputCapability.photoProfiles;
     if (!photoProfilesArray || photoProfilesArray.length === 0) {
       console.error(`photoProfilesArray is null or []`);
       return undefined;
     }
     let photoOutput: camera.PhotoOutput | undefined = undefined;
     try {
       if (photoProfilesArray.length > 0) {
         photoOutput = cameraManager.createPhotoOutput(photoProfilesArray[0]);
       } else {
         console.error(`the length of photoProfiles=0!`);
         return undefined;
       }
     } catch (error) {
       let err = error as BusinessError;
       console.error(`Failed to createPhotoOutput. error: ${err}`);
     }
     return photoOutput;
   }
   ```

4. Set the photoAssetAvailable callback for photo capture.

   > **NOTE**
   >
   > If the **photoAssetAvailable** callback has been registered and the **photoAvailable** callback is registered after the session starts, the stream will be restarted. In this case, only the **photoAssetAvailable** callback takes effect.
   >
   > You are not advised to register both [photoAvailable](../../reference/apis-camera-kit/arkts-apis-camera-PhotoOutput.md#onphotoavailable11) and [photoAssetAvailable](../../reference/apis-camera-kit/arkts-apis-camera-PhotoOutput.md#onphotoassetavailable12).

   <!-- @[camera_getPhotoAccessHelper](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

   ``` TypeScript
   getPhotoAccessHelper(context: Context): photoAccessHelper.PhotoAccessHelper {
     let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context);
     return phAccessHelper;
   }

   onPhotoOutputPhotoAssetAvailable(photoOutput: camera.PhotoOutput, context: Context): void {
     photoOutput.on('photoAssetAvailable', (err: BusinessError, photoAsset: photoAccessHelper.PhotoAsset) => {
       if (err) {
         console.error(`photoAssetAvailable error: ${err}.`);
         return;
       }
       console.info(`photoOutputCallBack photoAssetAvailable`);
       // You can call media library APIs through photoAsset to customize image processing.
       // Processing method 1: Call the media library API to save the image in the first phase. After the image in the second phase is ready, the media library proactively replaces the image flushed.
       this.mediaLibSavePhoto(photoAsset, this.getPhotoAccessHelper(context));
       // Processing method 2: Call the media library API to request an image and register the buffer callback to receive the first-phase or second-phase image.
       this.mediaLibRequestBuffer(photoAsset, context);
     });
   }

   async mediaLibSavePhoto(photoAsset: photoAccessHelper.PhotoAsset,
     phAccessHelper: photoAccessHelper.PhotoAccessHelper): Promise<void> {
     try {
       let assetChangeRequest: photoAccessHelper.MediaAssetChangeRequest =
         new photoAccessHelper.MediaAssetChangeRequest(photoAsset);
       assetChangeRequest.saveCameraPhoto();
       await phAccessHelper.applyChanges(assetChangeRequest);
       console.info(`apply saveCameraPhoto successfully`);
     } catch (err) {
       console.error(`apply saveCameraPhoto failed with error: ${err.code}, ${err.message}`);
     }
   }

   async mediaLibRequestBuffer(photoAsset: photoAccessHelper.PhotoAsset, context: Context) {
     let requestOptions: photoAccessHelper.RequestOptions = {
       // Configure the image return mode based on service requirements.
       // FAST_MODE: callback for receiving the first-phase image
       // HIGH_QUALITY_MODE: callback for receiving the second-phase image
       // BALANCE_MODE: callback for receiving both images
       deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
     }
     const handler = new MediaDataHandler();
     await photoAccessHelper.MediaAssetManager.requestImageData(context, photoAsset, requestOptions, handler);
     console.info(`requestImageData successfully`);
   }
   ```

   For details about the API used to flush images, see [saveCameraPhoto](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetChangeRequest.md#savecameraphoto12).

   For details about the APIs used to request images, see [requestImageData](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetManager.md#requestimagedata11) and [onDataPrepared](../../reference/apis-media-library-kit/arkts-apis-photoAccessHelper-MediaAssetDataHandler.md#ondataprepared11).

5. Session configuration and capture triggering are the same as for standard photo capture. See steps 6-7 in [Photo Capture](camera-shooting.md).

## Status Listening

During camera application development, you can listen for the status of the photo output stream, including the start of the photo stream, the start and end of the photo frame, and errors of the photo output stream.

- Register the **captureStartWithInfo** event to listen for photo capture start events. This event can be registered when a PhotoOutput instance is created and is triggered when the camera device starts photo capture. The capture ID is returned.

  <!-- @[camera_onPhotoOutputCaptureStart](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

  ``` TypeScript
  onPhotoOutputCaptureStart(photoOutput: camera.PhotoOutput): void {
    photoOutput.on('captureStartWithInfo', (err: BusinessError, captureStartInfo: camera.CaptureStartInfo) => {
      if (err !== undefined && err.code !== 0) {
        return;
      }
      console.info(`photo capture started, captureId : ${captureStartInfo.captureId}`);
    });
  }
  ```

- Register the **'captureEnd'** event to listen for photo capture end events. This event can be registered when a PhotoOutput instance is created and is triggered when the photo capture is complete. [CaptureEndInfo](../../reference/apis-camera-kit/arkts-apis-camera-i.md#captureendinfo) is returned.

  <!-- @[camera_onPhotoOutputCaptureEnd](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

  ``` TypeScript
  onPhotoOutputCaptureEnd(photoOutput: camera.PhotoOutput): void {
    photoOutput.on('captureEnd', (err: BusinessError, captureEndInfo: camera.CaptureEndInfo) => {
      if (err !== undefined && err.code !== 0) {
        return;
      }
      console.info(`photo capture end, captureId : ${captureEndInfo.captureId}`);
      console.info(`frameCount : ${captureEndInfo.frameCount}`);
    });
  }
  ```

- Register the **'captureReady'** event to obtain the result of the next photo capture. This event can be registered when a PhotoOutput instance is created and is triggered when the camera device is ready for taking a photo. The information about the next photo capture is returned.

  <!-- @[camera_onPhotoOutputCaptureReady](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

  ``` TypeScript
  onPhotoOutputCaptureReady(photoOutput: camera.PhotoOutput): void {
    photoOutput.on('captureReady', (err: BusinessError) => {
      if (err !== undefined && err.code !== 0) {
        return;
      }
      console.info(`photo capture ready`);
    });
  }
  ```

- Register a fixed error callback to monitor error results of the photo output stream. The callback returns the corresponding error code when the photo output API is used incorrectly. For details about the error codes, see [CameraErrorCode](../../reference/apis-camera-kit/arkts-apis-camera-e.md#cameraerrorcode).

  <!-- @[camera_onPhotoOutputError](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/sample/deferredCapture.ets) -->

  ``` TypeScript
  onPhotoOutputError(photoOutput: camera.PhotoOutput): void {
    photoOutput.on('error', (error: BusinessError) => {
      console.error(`Photo output error code: ${error.code}`);
    });
  }
  ```
