---
kits: ["Media Kit"]
description: "Describes how to transcode audio and video with the AVTranscoder ArkTS APIs, including creating an instance, registering listeners, controlling transcoding, and releasing resources. It is intended for format conversion."
keywords: [AVTranscoder, audio and video transcoding, ArkTS, transcoding workflow, complete event, error event, progressUpdate, fdSrc, fdDst]
doctype: guide
status: active
---
# Using AVTranscoder for Audio/Video Transcoding (ArkTS)
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanzhengshi-->
<!--Designer: @yangde_dy-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=5b64ef3d9572915fc629adccef404a357b970d8b translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

You can use the [AVTranscoder](media-kit-intro.md#avtranscoder) to implement video transcoding. <!--RP1--><!--RP1End--> You can check whether the current device supports the AVTranscoder by calling [canIUse](../../reference/common/js-apis-syscap.md#caniuse). If the return value of **canIUse("SystemCapability.Multimedia.Media.AVTranscoder")** is **true**, the transcoding capability can be used.

This topic describes how to use the AVTranscoder to implement video transcoding, covering the process of starting, pausing, resuming, and exiting transcoding.

## Overall Structure and Required Headers

This sample consists of a UI (Index.ets) and a transcoding manager class (AVTranscoderManager.ets). The UI handles user interaction and progress display, and the transcoding manager class encapsulates the complete transcoding process. Import the following modules before development:

<!-- @[headerFile](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->

``` TypeScript
import { media } from '@kit.MediaKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { fileIo } from '@kit.CoreFileKit';
```

The overall structure of the transcoding manager class is as follows:

<!-- @[AVTranscoderDemo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->

``` TypeScript
export class AVTranscoderDemo {
  private avTranscoder: media.AVTranscoder | undefined = undefined;
  private context: Context | undefined;
  private currentProgress: number = 0;
  constructor(context: Context | undefined) {
    if (context != undefined) {
      this.context = context;
    }
  }
  // ...
}
```

For details about the APIs, see [AVTranscoder](../../reference/apis-media-kit/arkts-apis-media-AVTranscoder.md).

> **NOTE**
>
> To forward, upload, or save the transcoded file, the application must call the system API **await avTranscoder.release()** after receiving the complete event. This ensures the integrity of the video file.

## How to Develop

1. Create an [AVTranscoder](../../reference/apis-media-kit/arkts-apis-media-f.md#mediacreateavtranscoder12) instance.

   <!-- @[createInstance](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // 1. Create an AVTranscoder instance.
   this.avTranscoder = await media.createAVTranscoder();
   ```

2. Set the events to listen for.

   | Event Type| Description|
   | -------- | -------- |
   | complete | Mandatory; used to listen for the completion of transcoding.|
   | error | Mandatory; used to listen for errors that occur during transcoding.|
   | progressUpdate | Used to listen for the transcoding progress.|
   
   <!-- @[createCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // Register avTranscoder callbacks.
   setAVTranscoderCallback() {
     if (canIUse('SystemCapability.Multimedia.Media.AVTranscoder')) {
       if (this.avTranscoder != undefined) {
         // Callback function for the completion of transcoding.
         this.avTranscoder.on('complete', async () => {
           console.info(`AVTranscoder is completed`);
           await this.releaseTranscoderProcess();
         });
         // Callback function for errors.
         this.avTranscoder.on('error', (err: BusinessError) => {
           console.error(`AVTranscoder failed, code is ${err.code}, message is ${err.message}`);
         });
         // Callback function for progress updates.
         this.avTranscoder.on('progressUpdate', (progress: number) => {
           console.info(`AVTranscoder progressUpdate = ${progress}`);
           this.currentProgress = progress;
         })
       }
     }
   }
   // ...
   // Obtain the current progress.
   getCurrentProgress(): number {
     console.info(`getCurrentProgress = ${this.currentProgress}`);
     return this.currentProgress;
   }
   ```

3. Set the FD of the source video file (**fdSrc**).

   > **NOTE**
   >
   > The **fdSrc** in the following code example is for reference only. You need to verify resource availability and set it based on the actual situation:
   > 
   > - If you use a local resource for transcoding, ensure that the resource file is available and use the app sandbox path to access the corresponding resource. For details, see [Obtaining Application File Paths](../../application-models/application-context-stage.md#obtaining-application-file-paths). For an introduction to the app sandbox and how to push files to it, see [Application Sandbox](../../file-management/app-sandbox-directory.md).
   > 
   > - Obtain the app file path through the **Context** property. You are advised to use **getUIContext** to obtain a **UIContext** instance and use **getHostContext** to call **getContext** of the bound instance. For details, see [getHostContext](../../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#gethostcontext12).
   >
   > - To use **ResourceManager.getRawFd()** to open a HAP resource file descriptor, see [getRawFd](../../reference/apis-localization-kit/js-apis-resource-manager.md#getrawfd9) in ResourceManager.

   <!-- @[transcoderUi](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import {AVTranscoderDemo} from '../transcoder/AVTranscoderManager'
   
   @Entry
   @Component
   struct Index {
     // Obtain the context of the ability to which the current component belongs and obtain the application file path through the context.
     private context:Context | undefined = this.getUIContext().getHostContext();
     // Obtain the AVTranscoder instance.
     @State avTranscoder: AVTranscoderDemo = new AVTranscoderDemo(this.context);
   
     build() {
       RelativeContainer() {
         Column() {
           Button($r('app.string.StartTranscoder'))
             .onClick(async () => {
               console.info(`Button put`);
               await this.avTranscoder.avTranscoderDemo();
             })
             .id('AVTranscoderButton')
           Progress({ value: 0, total: 100, type: ProgressType.Linear }).value(this.avTranscoder.getCurrentProgress())
             .height(50)
             .width('80%')
         }
         .alignRules({
           center: { anchor: '__container__', align: VerticalAlign.Center },
           middle: { anchor: '__container__', align: HorizontalAlign.Center }
         })
       }
       .height('100%')
       .width('100%')
     }
   }
   ```

   <!-- @[createFdsrc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   try {
     // Obtain the file descriptor of the input file. H264_AAC.mp4 is a preset resource in the rawfile directory. Replace it with the actual one.
     let fileDescriptor = await this.context.resourceManager.getRawFd('H264_AAC.mp4');
     // Set fdSrc used for transcoding.
     this.avTranscoder.fdSrc = fileDescriptor;
   } catch (error) {
     console.error('Failed to get the file descriptor, please check the resource and path.');
   }
   ```

4. Set the FD of the target video file (**fdDst**).

   > **NOTE**
   >
   > **fdDst** specifies the FD of the output file after transcoding. The value is a number. You must call [@ohos.file.fs (File Management)](../../reference/apis-core-file-kit/js-apis-file-fs.md) to implement access to the application file. For details, see [Accessing Application Files (ArkTS)](../../file-management/app-file-access.md).
   
   <!-- @[createFddst](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   let outputFilePath = this.context.filesDir + '/output.mp4';
   let file = fileIo.openSync(outputFilePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
   // Set fdDst of the output file.
   this.avTranscoder.fdDst = file.fd;
   ```

5. Set audio and video transcoding parameters and call **prepare()**.

   > **NOTE**
   >
   > - Only transcoding-related parameters are set in the input parameter **avConfig** of the **prepare()** API.
   > - For the data formats supported for transcoding, see [Supported Formats](media-kit-intro.md#supported-formats-4) for AVTranscoder.

   <!-- @[createTranscoderConfig](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   private avConfig: media.AVTranscoderConfig = {
     audioBitrate: 100000, // Audio bit rate.
     audioCodec: media.CodecMimeType.AUDIO_AAC, // Audio encoding format.
     fileFormat: media.ContainerFormatType.CFT_MPEG_4, // Container format.
     videoBitrate: 200000, // Video bit rate.
     videoCodec: media.CodecMimeType.VIDEO_AVC, // Video encoding format.
   };
   ```

   <!-- @[doPrepare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // 3. Set transcoding parameters to complete the preparations.
   await this.avTranscoder.prepare(this.avConfig);
   ```
   <!--RP2--><!--RP2End-->

6. Call **start()** to start transcoding.

   <!-- @[doStart](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // 4. Start transcoding.
   await this.avTranscoder.start();
   ```

7. Call **pause()** to pause transcoding.

   <!-- @[doPause](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // Process of pausing transcoding.
   async pauseTranscoderProcess() {
     if (canIUse('SystemCapability.Multimedia.Media.AVTranscoder')) {
       if (this.avTranscoder != undefined) { // It is reasonable to call pause only after start is called and returns a value.
         await this.avTranscoder.pause();
       }
     }
   }
   ```

8. Call **resume()** to resume transcoding.

   <!-- @[doResume](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // Resume the corresponding transcoding process.
   async resumeTranscoderProcess() {
     if (canIUse('SystemCapability.Multimedia.Media.AVTranscoder')) {
       if (this.avTranscoder != undefined) { // It is reasonable to call resume only after pause is called and returns a value.
         await this.avTranscoder.resume();
       }
     }
   }
   ```

9. Call **release()** to destroy the instance and exit transcoding.

   <!-- @[doRelease](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->
   
   ``` TypeScript
   // Release the transcoding process.
   async releaseTranscoderProcess() {
     if (canIUse('SystemCapability.Multimedia.Media.AVTranscoder')) {
       if (this.avTranscoder != undefined) {
         // 1. Release the AVTranscoder instance.
         await this.avTranscoder.release();
         let lastFdDst = this.avTranscoder.fdDst;
         let lastFdSrc = this.avTranscoder.fdSrc;
         this.avTranscoder = undefined;
         // 2. Close the FD of the output file.
         if (lastFdDst != undefined) {
           fileIo.closeSync(lastFdDst);
         }
         // 3. Close the transcoding source file fd.
         if (lastFdSrc != undefined) {
           fileIo.closeSync(lastFdSrc.fd);
         }
       }
     }
   }
   ```

10. A complete example of starting, pausing, resuming, and completing transcoding.

    <!-- @[transcoderProcess](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS/entry/src/main/ets/transcoder/AVTranscoderManager.ets) -->

    ``` TypeScript
    // A complete example of starting, pausing, resuming, and completing transcoding.
    async avTranscoderDemo() {
      await this.startTranscoderProcess(); // Start transcoding.
      await this.pauseTranscoderProcess(); // Pause transcoding.
      await this.resumeTranscoderProcess(); // Resume transcoding.
    }
    ```

## Running the Sample Project

Refer to the sample code below to implement transcoding, covering the process of starting, pausing, resuming, and exiting transcoding.
  
1. Create a project, download the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVTranscoder/AVTranscoderArkTS), and copy its resources to the corresponding directories.
    ```txt
    AVTranscoderArkTS
    entry/src/main/ets/
    └── pages
    │    └── Index.ets (Transcoding UI)
    │
    └── transcoder
        └── AVTranscoderManager.ets (Transcoding function)

    entry/src/main/resources/
    ├── base
    │   ├── element
    │   │   ├── color.json
    │   │   ├── float.json
    │   │   └── string.json
    │   └── media
    │
    └── rawfile
        └── H264_AAC.mp4 (Video resource)
    ```
2. Compile and run the project.