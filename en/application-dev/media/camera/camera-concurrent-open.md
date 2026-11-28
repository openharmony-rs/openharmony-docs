# Multi-Camera Concurrent Mode (ArkTS)

<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=e76636f4dfde0fa0c89140ab20c637f9273545a8 translatedAt=2026-11-28T08:05:01.373Z nl=1 -->

Starting from API version 18, multi-camera concurrent opening is supported, allowing an app to simultaneously open the front and rear cameras for preview and video recording. (Concurrent photo capture with both front and rear cameras is not yet available.)

>**NOTE**
>
> Operating both cameras at the same time imposes significant restrictions on available features. The current implementation supports seven core functions, as listed below. When using multi-camera concurrent mode, avoid accessing or enabling any capabilities beyond them.
>   1. Flash
>   2. Exposure
>   3. Zoom
>   4. Exposure compensation
>   5. Focus
>   6. Stabilization
>   7. Color space

## How to Develop

Read [Camera](../../reference/apis-camera-kit/arkts-apis-camera.md) for the API reference.

For details about how to obtain the context, see [Obtaining the Context of UIAbility](../../application-models/uiability-usage.md#obtaining-the-context-of-uiability).

1. Import dependencies related to the camera, media library, and image modules.

   ```ts
   import { photoAccessHelper } from '@kit.MediaLibraryKit';
   import { camera } from '@kit.CameraKit';
   import { media } from '@kit.MediaKit';
   import { fileIo } from '@kit.CoreFileKit';
   import { common } from '@kit.AbilityKit';
   import { colorSpaceManager } from '@kit.ArkGraphics2D';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. Obtain the corresponding front and rear cameras through [getCameraDevice](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getcameradevice18). If the API returns `undefined`, it indicates, based on the configuration in the example, that the current device does not support a default-type camera at the specified position (front or rear), and the multi-camera concurrent opening feature cannot be implemented.

   <!-- @[camera_getSupportedCameras_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getSupportedCamerasForConcurrentFn(cameraManager: camera.CameraManager) {
     let cameras = cameraManager.getSupportedCameras();

     // Exit if fewer than two cameras are available (multi-camera not supported).
     if (cameras.length < 2) {
       return;
     }

     // Obtain the logical rear and front cameras.
     let curCameraDeviceBack = cameraManager.getCameraDevice(camera.CameraPosition.CAMERA_POSITION_BACK,
       camera.CameraType.CAMERA_TYPE_DEFAULT);
     let curCameraDeviceFront = cameraManager.getCameraDevice(camera.CameraPosition.CAMERA_POSITION_FRONT,
       camera.CameraType.CAMERA_TYPE_DEFAULT);
   }
   ```

3. Obtain the corresponding concurrent capability set. Use [getCameraConcurrentInfos](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getcameraconcurrentinfos18) to obtain an array of [CameraConcurrentInfo](../../reference/apis-camera-kit/arkts-apis-camera-i.md#cameraconcurrentinfo18) objects, which contain the modes and output capabilities supported by the camera in the corresponding concurrent mode. **In a multi-camera concurrent opening scenario, the configured modes and output capabilities must fall within the concurrent capability set.** If [getCameraConcurrentInfos](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getcameraconcurrentinfos18) returns an empty array, the current device does not support the concurrent feature.

   <!-- @[camera_getSupportedOutputCapability_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getSupportedOutputCapabilityForConcurrentFn(cameraManager: camera.CameraManager,
     curCameraDeviceFront: camera.CameraDevice,
     curCameraDeviceBack: camera.CameraDevice): camera.CameraOutputCapability | undefined {
     // Check whether the current camera supports photo mode and obtain the original capability set.
     let sceneModes = cameraManager.getSupportedSceneModes(curCameraDeviceFront);
     if (sceneModes === undefined) {
       return undefined;
     }
     let isSupported: boolean = sceneModes.includes(camera.SceneMode.NORMAL_PHOTO);
     if (!isSupported) {
       return undefined;
     }
     let cameraOutputCapability = cameraManager.getSupportedOutputCapability(curCameraDeviceFront,
       camera.SceneMode.NORMAL_PHOTO);

     let deviceArray: camera.CameraDevice[] = [curCameraDeviceFront, curCameraDeviceBack];

     // Obtain the concurrent capability set.
     let concurrentInfo: camera.CameraConcurrentInfo[] = cameraManager.getCameraConcurrentInfos(deviceArray);

     if (concurrentInfo.length === 0) {
       return undefined;
     }

     // Replace the original capability set with the concurrent capability set.
     for (let i = 0; i < concurrentInfo.length; i++) {
       if (concurrentInfo[i].device.cameraPosition == camera.CameraPosition.CAMERA_POSITION_FRONT) {
         cameraOutputCapability = concurrentInfo[i].outputCapabilities[0];
         break;
       }
     }
     return cameraOutputCapability;
   }
   ```

4. Determine the preview output stream.

   <!-- @[camera_createPreviewOutput_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getPreviewOutputForConcurrentFn(cameraManager: camera.CameraManager,
     cameraOutputCapability: camera.CameraOutputCapability, surfaceId: string): camera.PreviewOutput | undefined {
     // Create a preview output stream using the preview profile with the format 1003 and size 1920*1080 as an example.
     let previewProfileObj: camera.Profile = {
       format: 1003,
       size: {
         width: 1920,
         height: 1080
       }
     };
     // Check whether the corresponding previewProfile exists. The previewProfile must be within the range of the concurrent capability information array obtained from getCameraConcurrentInfos.
     let previewProfiles = cameraOutputCapability.previewProfiles;
     if (previewProfiles.length < 1) {
       return undefined;
     }
     let index = previewProfiles.findIndex((previewProfile: camera.Profile) => {
       return previewProfile.size.width === previewProfileObj.size.width &&
         previewProfile.size.height === previewProfileObj.size.height &&
         previewProfile.format === previewProfileObj.format;
     });
     if (index === -1) {
       return undefined;
     }

     // Create a previewOutput object.
     let previewOutput = cameraManager.createPreviewOutput(previewProfileObj, surfaceId);
     if (previewOutput === undefined) {
       return undefined;
     }
     return previewOutput;
   }
   ```

5. Determine the photo output stream.

   <!-- @[camera_createPhotoOutput_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   getPhotoOutputForConcurrentFn(cameraManager: camera.CameraManager,
     cameraOutputCapability: camera.CameraOutputCapability): camera.PhotoOutput | undefined {
     // Create a photo output stream using the photo profile with the format 2000 and size 1920*1080 as an example.
     let photoProfileObj: camera.Profile = {
       format: 2000,
       size: {
         width: 1920,
         height: 1080
       }
     };
     // Query whether the corresponding photoProfile exists. The corresponding photoProfile must be within the range of the concurrent capability information array obtained from getCameraConcurrentInfos.
     let photoProfiles = cameraOutputCapability.photoProfiles;
     if (photoProfiles.length < 1) {
       return undefined;
     }
     let index = photoProfiles.findIndex((photoProfile: camera.Profile) => {
       return photoProfile.size.width === photoProfileObj.size.width &&
         photoProfile.size.height === photoProfileObj.size.height &&
         photoProfile.format === photoProfileObj.format;
     });
     if (index === -1) {
       return undefined;
     }
     let photoOutput = cameraManager.createPhotoOutput(photoProfileObj);
     if (photoOutput === undefined) {
       return undefined;
     }
     return photoOutput;
   }
   ```

6. Determine the video output stream.

   <!-- @[camera_createVideoOutput_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   async createAVRecorderForConcurrent(): Promise<media.AVRecorder | undefined> {
     let avRecorder: media.AVRecorder | undefined = undefined;
     try {
       avRecorder = await media.createAVRecorder();
     } catch (error) {
       console.error(`createAVRecorder error`)
     }
     return avRecorder;
   }

   initFdForConcurrent(context: common.Context): number {
     let filesDir = context.filesDir;
     let filePath = filesDir + `/${Date.now()}.mp4`;
     AppStorage.setOrCreate<string>('filePath', filePath);
     try {
       let file: fileIo.File = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
       return file.fd;
     } catch (error) {
       let err = error as BusinessError;
       console.error(`openSync failed, err code: ${err.code}.`);
       return -1;
     }
   }

   async prepareAVRecorderForConcurrent(videoProfileObj: camera.VideoProfile, curCameraDevice: camera.CameraDevice,
     avRecorder: media.AVRecorder, context: common.Context): Promise<void> {
     let fd = this.initFdForConcurrent(context);
     let videoConfig: media.AVRecorderConfig = {
       audioSourceType: media.AudioSourceType.AUDIO_SOURCE_TYPE_MIC,
       videoSourceType: media.VideoSourceType.VIDEO_SOURCE_TYPE_SURFACE_YUV,
       profile: {
         audioBitrate: 48000,
         audioChannels: 2,
         audioCodec: media.CodecMimeType.AUDIO_AAC,
         audioSampleRate: 48000,
         fileFormat: media.ContainerFormatType.CFT_MPEG_4,
         videoBitrate: 512000,
         videoCodec: media.CodecMimeType.VIDEO_AVC,
         videoFrameWidth: videoProfileObj.size.width,
         videoFrameHeight: videoProfileObj.size.height,
         videoFrameRate: videoProfileObj.frameRateRange.min
       },
       url: `fd://${fd.toString()}`,
       rotation: curCameraDevice?.cameraOrientation
     };
     await avRecorder?.prepare(videoConfig).catch((err: BusinessError): void => {
       console.error(`prepareAVRecorder prepare err code: ${err.code}.`);
     });
   }

   async getVideoOutputFn(cameraManager: camera.CameraManager, cameraOutputCapability: camera.CameraOutputCapability,
     concurrentInfo: camera.CameraConcurrentInfo[], curCameraDeviceFront: camera.CameraDevice,
     context: common.Context): Promise<camera.VideoOutput | undefined> {
     // Create a video output stream using a video profile with format 1003 and size 1920*1080 as an example.
     // The video recording profile must be within the concurrent capability information array obtained by getCameraConcurrentInfos.
     let videoProfileObj: camera.VideoProfile = {
       format: 1003,
       size: {
         width: 1920,
         height: 1080
       },
       frameRateRange: {
         min: 30,
         max: 60
       }
     };

     // Replace the capability set.
     for (let i = 0; i < concurrentInfo.length; i++) {
       if (concurrentInfo[i].device.cameraPosition == camera.CameraPosition.CAMERA_POSITION_FRONT) {
         cameraOutputCapability = concurrentInfo[i].outputCapabilities[1];
         break;
       }
     }
     let videoProfiles = cameraOutputCapability.videoProfiles;
     if (videoProfiles.length < 1) {
       return undefined;
     }
     let index = videoProfiles.findIndex((videoProfile: camera.VideoProfile) => {
       return videoProfile.size.width === videoProfileObj.size.width &&
         videoProfile.size.height === videoProfileObj.size.height &&
         videoProfile.format === videoProfileObj.format &&
         videoProfile.frameRateRange.min <= 60 &&
         videoProfile.frameRateRange.max <= 60;
     });
     if (index === -1) {
       return undefined;
     }
     videoProfileObj = videoProfiles[index];
     let avRecorder = await this.createAVRecorderForConcurrent();
     if (avRecorder === undefined) {
       return undefined;
     }
     // Save avRecorder for stopping recording and releasing resources.
     this.avRecorder = avRecorder;
     await this.prepareAVRecorderForConcurrent(videoProfileObj, curCameraDeviceFront, avRecorder, context);
     let videoSurfaceId = await avRecorder.getInputSurface();
     let videoOutput = cameraManager.createVideoOutput(videoProfileObj, videoSurfaceId);
     if (videoOutput === undefined) {
       return undefined;
     }
     return videoOutput;
   }
   ```

7. Open the camera. Call [open](../../reference/apis-camera-kit/arkts-apis-camera-CameraInput.md#open18) to open the specified camera in multi-camera concurrent mode. Before using this API, check whether the camera supports concurrent capabilities and call [getCameraConcurrentInfos](../../reference/apis-camera-kit/arkts-apis-camera-CameraManager.md#getcameraconcurrentinfos18) to obtain the concurrent capability set in the multi-camera concurrent mode. Do not use [open](../../reference/apis-camera-kit/arkts-apis-camera-CameraInput.md#open18) without querying the concurrency capability set, as this will result in camera opening failure.

   <!-- @[camera_openCamera_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   async openCameraForConcurrent(cameraManager: camera.CameraManager, cameraDevice: camera.CameraDevice) {
     let cameraInput: camera.CameraInput | undefined = undefined;
     try {
       cameraInput = cameraManager.createCameraInput(cameraDevice);
       console.info(`createCameraInputFn success`);
     } catch (error) {
       console.error(`createCameraInputFn failed`);
     }
     if (cameraInput === undefined) {
       return;
     }
     try {
       // The current version supports opening the camera in camera.CameraConcurrentType.CAMERA_LIMITED_CAPABILITY mode.
       await cameraInput.open(camera.CameraConcurrentType.CAMERA_LIMITED_CAPABILITY);
     } catch (error) {
       let err = error as BusinessError;
       console.error(`createCameraInput failed, err code: ${err.code}.`);
     }
   }
   ```

8. Implement the session flow.

   <!-- @[camera_sessionFlow_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   // Listen for capture session error changes.
   onSessionErrorChangeForConcurrent(session: camera.PhotoSession | camera.VideoSession): void {
     try {
       session.on('error', (captureSessionError: BusinessError): void => {
       });
     } catch (error) {
       let err = error as BusinessError;
       console.error(`onSessionErrorChangeForConcurrent err code: ${err.code}`);
     }
   }

   // Listen for photo capture events.
   photoOutputCallBackForConcurrent(photoOutput: camera.PhotoOutput): void {
     try {

       // Listen for capture start events.
       photoOutput.on('captureStartWithInfo', (err: BusinessError, captureStartInfo: camera.CaptureStartInfo): void => {
         if (err) {
           console.error(`captureStartWithInfo failed, err code:${err.code}`);
           return;
         }
         console.info(`capture is called, captureId: ${captureStartInfo.captureId}.`);
       });

       // Listen for frame shutter events.
       photoOutput.on('frameShutter', (err: BusinessError, frameShutterInfo: camera.FrameShutterInfo): void => {
         if (err) {
           console.error(`frameShutter failed, err code:${err.code}`);
           return;
         }
         console.info(`frameShutter is called, captureId: ${frameShutterInfo.captureId}.`);
       });

       // Listen for capture end events.
       photoOutput.on('captureEnd', (err: BusinessError, captureEndInfo: camera.CaptureEndInfo): void => {
         if (err) {
           console.error(`captureEnd failed, err code:${err.code}.`);
           return;
         }
         console.info(`captureEnd is called, captureId: ${captureEndInfo.captureId}.`);
       });

       // Listen for photo capture errors.
       photoOutput.on('error', (err: BusinessError): void => {
         console.error(`photoOutput error, err code: ${err.code}.`);
       });
       photoOutput.on('photoAssetAvailable', (err: BusinessError, photoAsset: photoAccessHelper.PhotoAsset) => {
         if (err) {
           console.error(`photoAssetAvailable error: ${err.code}.`);
           return;
         }
         console.info(`photoOutputCallBack photoAssetAvailable`);
         // You can call media library APIs through photoAsset to customize image processing.
         // Call the media library API to save the first-stage image. The media library automatically replaces the saved image when the second-stage image is ready.
         let accessHelper: photoAccessHelper.PhotoAccessHelper =
           photoAccessHelper.getPhotoAccessHelper(this.context);
         this.mediaLibSavePhoto(photoAsset, accessHelper);
       });
     } catch (error) {
       let err = error as BusinessError;
       console.error(`photoOutputCallBackForConcurrent failed, err code: ${err.code}`);
     }
   }

   // Session flow.
   async sessionFlowForConcurrentFn(cameraManager: camera.CameraManager, cameraInput: camera.CameraInput,
     previewOutput: camera.PreviewOutput, photoOutput: camera.PhotoOutput | undefined,
     videoOutput: camera.VideoOutput | undefined, curSceneMode: camera.SceneMode): Promise<void> {
     let session: camera.PhotoSession | camera.VideoSession | undefined = undefined;
     try {
       // Create a CaptureSession instance.
       if (curSceneMode === camera.SceneMode.NORMAL_PHOTO) {
         session = cameraManager.createSession(curSceneMode) as camera.PhotoSession;
       } else if (curSceneMode === camera.SceneMode.NORMAL_VIDEO) {
         session = cameraManager.createSession(curSceneMode) as camera.VideoSession;
       }
       if (session === undefined) {
         return;
       }
       this.onSessionErrorChangeForConcurrent(session);

       // Start configuration for the session.
       session.beginConfig();

       // Add the camera input stream to the session.
       session.addInput(cameraInput);

       // Add the preview output stream to the session.
       session.addOutput(previewOutput);

       if (curSceneMode === camera.SceneMode.NORMAL_PHOTO) {
         if (photoOutput === undefined) {
           return;
         }

         // Photo capture event listeners.
         this.photoOutputCallBackForConcurrent(photoOutput);

         // Add the photo output stream to the session.
         session.addOutput(photoOutput);
       } else if (curSceneMode === camera.SceneMode.NORMAL_VIDEO) {
         if (videoOutput === undefined) {
           return;
         }
         // Add the video output stream to the session.
         session.addOutput(videoOutput);
       }
       // Commit the configuration.
       await session.commitConfig();
       // Start the session.
       await session.start();
     } catch (error) {
       let err = error as BusinessError;
       console.error(`sessionFlowForConcurrentFn fail, err code: ${err.code}.`);
     }
   }
   ```

9. Capture photos. Use the `photoOutput` configured in step 8 to take photos with either the front or rear camera. Concurrent photo capture with both front and rear cameras is not supported in the multi-camera concurrent opening state.

   <!-- @[camera_takePicture_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

   ``` TypeScript
   async takePicture(photoOutput: camera.PhotoOutput): Promise<void> {
     if (photoOutput === undefined || photoOutput === null) {
       console.error(`photoOutput is undefined or null`);
       return;
     }
     try {
       await photoOutput.capture();
     } catch (error) {
       let err = error as BusinessError;
       console.error(`capture failed, err code: ${err.code}.`);
     }
   }
   ```

10. Record a video.

    <!-- @[camera_startVideo_forConcurrent](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

    ``` TypeScript
    // Start recording.
    async startVideoForConcurrent(videoOutput: camera.VideoOutput, avRecorder: media.AVRecorder): Promise<void> {
      try {
        await videoOutput?.start();
        await avRecorder?.start();
      } catch (error) {
        let err = error as BusinessError;
        console.error(`startVideo failed, err code: ${err.code}.`);
      }
    }

    // Stop recording.
    async stopVideoForConcurrent(videoOutput: camera.VideoOutput, avRecorder: media.AVRecorder): Promise<void> {
      try {
        if (avRecorder) {
          await avRecorder.stop();
        }
        if (videoOutput) {
          await videoOutput.stop();
        }
      } catch (error) {
        let err = error as BusinessError;
        console.error(`stopVideo failed, err code: ${err.code}.`);
      }
    }
    ```

11. The following provides examples of configurable capabilities for front and rear cameras in multi-camera concurrent mode. (Currently, only the seven core functions listed at the beginning of this document are supported.)

    <!-- @[camera_flash](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
 
    ``` TypeScript
    // Flash.
    hasFlashFn(flashMode: camera.FlashMode): void {
      try {
        // Check whether the camera device has flash.
        let hasFlash = this.session?.hasFlash();
        Logger.debug(TAG, `hasFlash success, hasFlash: ${hasFlash}`);
        // Check whether a flash mode is supported.
        let isFlashModeSupported = this.session?.isFlashModeSupported(flashMode);
        Logger.debug(TAG, `isFlashModeSupported success, isFlashModeSupported: ${isFlashModeSupported}`);
        // Set the flash mode.
        if (isFlashModeSupported) {
          this.session?.setFlashMode(flashMode);
        }
      } catch (error) {
        console.error(`hasFlashFn failed, err: ${error.code}`);
      }
    }
    ```

    <!-- @[camera_setExposureMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

    ``` TypeScript
    // Exposure.
    setExposureModeForConcurrentFn(exposureMode: camera.ExposureMode,
      session: camera.PhotoSession | camera.VideoSession | undefined = undefined): void {
      try {
        // Check whether an exposure mode is supported.
        let isExposureSupported = session?.isExposureModeSupported(exposureMode);
        // Set the exposure mode.
        if (isExposureSupported) {
          session?.setExposureMode(exposureMode);
        }
      } catch (error) {
        let err = error as BusinessError;
        console.error(`setExposureModeForConcurrentFn failed, err code: ${err.code}.`);
      }
    }
    ```

    <!-- @[camera_setZoomRatio](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

    ``` TypeScript
    // Zoom.
    setZoomRatioFn(zoomRatio: number): void {
      Logger.info(TAG, `setZoomRatioFn value ${zoomRatio}`);
      // Obtain the supported zoom ratio range.
      try {
        let zoomRatioRange = this.getZoomRatioRange();
        Logger.info(TAG, `getZoomRatioRange success: ${JSON.stringify(zoomRatioRange)}`);
      } catch (error) {
        let err = error as BusinessError;
        Logger.error(TAG, `getZoomRatioRange fail: ${err.code}`);
      }

      try {
        this.session?.setZoomRatio(zoomRatio);
        Logger.info(TAG, 'setZoomRatioFn success');
      } catch (error) {
        let err = error as BusinessError;
        Logger.error(TAG, `setZoomRatioFn fail: ${err.code}`);
      }
    }
    ```

    <!-- @[camera_setExposureBias](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

    ``` TypeScript
    // Exposure compensation.
    setExposureBiasFn(exposureBias: number,
      session: camera.PhotoSession | camera.VideoSession | undefined = undefined): void {
      // Obtain the exposure compensation values of the camera device.
      let biasRangeArray: number[] | undefined = [];
      try {
        biasRangeArray = session?.getExposureBiasRange();
        if (biasRangeArray == undefined || biasRangeArray.length !== 2 ||
          exposureBias < biasRangeArray[0] || exposureBias > biasRangeArray[1]) {
          console.error(`invalid exposureBias.`);
          return;
        }
        // Set an exposure compensation value for the device.
        session?.setExposureBias(exposureBias);
      } catch (error) {
        let err = error as BusinessError;
        console.error(`setExposureBiasFn failed, err code: ${err.code}.`);
      }
    }
    ```

    <!-- @[camera_setFocusMode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->

    ``` TypeScript
    // Focus mode.
    setFocusMode(focusMode: camera.FocusMode,
      session: camera.PhotoSession | camera.VideoSession | undefined = undefined): void {
      try {
        // Check whether a focus mode is supported.
        let isSupported = session?.isFocusModeSupported(focusMode);
        // Set the focus mode.
        if (!isSupported) {
          return;
        }
        session?.setFocusMode(focusMode);
      } catch (error) {
        let err = error as BusinessError;
        console.error(`setFocusMode failed, err code: ${err.code}`);
      }
    }
    ```

    <!-- @[camera_setStabilization](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
 
    ``` TypeScript
    // Set video stabilization.
    setStabilizationFn(session: camera.VideoSession, stabilizationMode: camera.VideoStabilizationMode) {
      try {
        session.setVideoStabilizationMode(stabilizationMode);
      } catch (error) {
        let err = error as BusinessError;
        console.error(`setVideoStabilizationMode failed, err code: ${err.code}`);
      }
    }
    ```

    <!-- @[camera_setColorSpace](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/PhotoSameSource/entry/src/main/ets/mode/CameraService.ets) -->
 
    ``` TypeScript
    // Set the color space.
    setColorSpaceFn(session: camera.PhotoSession | camera.VideoSession, color: colorSpaceManager.ColorSpace) {
      try {
        session.setColorSpace(color);
      } catch (error) {
        let err = error as BusinessError;
        console.error(`setColorspace failed, err code: ${err.code}`);
      }
    }
    ```