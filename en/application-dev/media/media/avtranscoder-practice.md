---
kits: ["Media Kit / Media Services"]
description: "Describes running AVTranscoder video transcoding tasks asynchronously in a Worker thread for background transcoding to save storage space and improve device compatibility."
keywords: [AVTranscoder, asynchronous thread, Worker, video transcoding, ArkTS, video compression, device compatibility, inter-thread communication, SendableObject]
doctype: guide
status: active
---
# Creating an Asynchronous Thread for AVTranscoder Video Transcoding (ArkTS)
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanzhengshi-->
<!--Designer: @yangde_dy-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=b0755e70f5fe6cf03940c8056152b19a1f4ce998 translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

During development, applications often create asynchronous threads to perform video transcoding tasks to meet various requirements, including:

- Saving storage space

  High-definition video files typically consume a significant amount of storage space, with just a few minutes of video potentially occupying several GB. Video compression can significantly reduce file size, thereby saving storage space.

- Improving device compatibility

  Different devices support various video formats for playback. Video transcoding can convert the source video format into commonly supported formats, meeting the playback needs of different devices and therefore enhancing the compatibility of video files across devices.

<!--RP1--><!--RP1End-->

## Using Asynchronous Threads for Transcoding

This example uses a Worker thread to perform asynchronous transcoding. For details about how to use Worker threads, refer to the following documents:

- [@ohos.worker (Starting the Worker)](../../reference/apis-arkts/js-apis-worker.md)
- [Worker](../../arkts-utils/worker-introduction.md)

### How to Develop

1. Import header files, create a Worker thread, and register callback functions.

   <!-- @[includeHeaderFile](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   import { ErrorEvent, MessageEvents, worker } from '@kit.ArkTS'
   import { SendableObject } from '../util/SendableObject';
   import { common, sendableContextManager } from '@kit.AbilityKit';
   ```

   <!-- @[workerCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // ...
     private workerInstance?: worker.ThreadWorker;
     // ...
     @State currentProgress: number = 0;
     // ...
       this.workerInstance = new worker.ThreadWorker('entry/ets/workers/task.ets');
   
   
       // Register the onmessage callback. It runs when the host thread receives a message sent from its worker using workerPort.postMessage.
       // Run on the host thread.
       this.workerInstance.onmessage = (e: MessageEvents) => {
         let data: string | number = e.data;
         if (typeof data === 'string') {
           console.info('workerInstance onmessage is: ', data);
           if (data === 'complete') {
             console.info('complete: ', data);
             this.workerInstance?.terminate();
           }
         } else if (typeof data === 'number') {
           this.currentProgress = data;
         }
       }
   
   
       // Register the onErrors callback to catch global exceptions from the worker thread's onmessage callback, timer callbacks, and file execution.
       // Run on the host thread.
       this.workerInstance.onerror = (err: ErrorEvent) => {
         console.error('workerInstance onerror message is: ' + err.message);
       }
   
   
       // Register the onmessageerror callback. When the Worker object receives a message that cannot be serialized, this callback is invoked and executed in the host thread.
       this.workerInstance.onmessageerror = () => {
         console.error('workerInstance onmessageerror');
       }
   
   
       // Register the onexit callback. When the Worker object is destroyed, this callback is invoked and executed in the host thread.
       this.workerInstance.onexit = (e: number) => {
         // When the Worker object exits normally, the code is 0. When the Worker object exits abnormally, the code is 1.
         console.info('workerInstance onexit code is: ', e);
       }
   ```

2. Create a parameter object and send it to the Worker thread.

   The parameter object model is as follows:

   <!-- @[CreateParameterObject](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/util/SendableObject.ets) -->
   
   ``` TypeScript
   import { sendableContextManager } from '@kit.AbilityKit';
   
   
   // Decorate the parameters with @Sendable.
   @Sendable
   export class SendableObject {
     constructor(sendableContext: sendableContextManager.SendableContext, data: string = '') {
       this.sendableContext = sendableContext;
       this.data = data;
     }
   
   
     private sendableContext: sendableContextManager.SendableContext;
     private data: string;
   
   
     public getSendableContext() {
       return this.sendableContext;
     }
   
   
     public getData() {
       return this.data;
     }
   }
   ```

   The logic for sending parameters is as follows:

   <!-- @[logicSendingParameters](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   private context: Context | undefined;
   // ...
     // Send a message to the Worker thread.
     this.context = this.getUIContext().getHostContext();
     if (this.context != undefined) {
       const sendableContext: sendableContextManager.SendableContext =sendableContextManager.convertFromContext(
         this.context);
       const sendableObject: SendableObject = new SendableObject(sendableContext, 'some information');
       this.workerInstance.postMessageWithSharedSendable(sendableObject);
     }
   ```

3. The Worker thread receives the parameters and executes the transcoding logic.

   Receiving parameters:

   <!-- @[ExecuteTranscodingLogic](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/workers/task.ets) -->
   
   ``` TypeScript
   // Receive the parameters.
   const sendableObject: SendableObject = event.data;
   const sendableContext: sendableContextManager.SendableContext =
     sendableObject.getSendableContext() as sendableContextManager.SendableContext;
   const context: common.Context =
     sendableContextManager.convertToContext(sendableContext) as common.Context;
   // Execute the transcoding logic.
   await doSome(context);
   // Send a message to the main thread.
   workerPort.postMessage('start end');
   ```

   Executing transcoding logic:

   <!-- @[performingTranscoding](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/workers/task.ets) -->
   
   ``` TypeScript
   async function doSome(context: common.Context) {
     console.info(`doSome in`);
     try {
       let transcoder = await media.createAVTranscoder();
       
       // Callback function for the completion of transcoding.
       transcoder.on('complete', async () => {
         console.info(`transcode complete`);
         await transcoder?.release()
         if (transcoder.fdDst != undefined) {
           fs.closeSync(transcoder.fdDst);
         }
         if (transcoder.fdSrc != undefined) {
           fs.closeSync(transcoder.fdSrc.fd);
         }
         // Send a message to the main thread when transcoding completes.
         workerPort.postMessage('complete');
       })
   
       // Callback function for transcoding errors.
       transcoder.on('error', async (err: BusinessError) => {
         await transcoder?.release();
         if (transcoder.fdDst != undefined) {
           fs.closeSync(transcoder.fdDst);
         }
         if (transcoder.fdSrc != undefined) {
           fs.closeSync(transcoder.fdSrc.fd);
         }
       })
       // Callback function for updating the transcoding progress.
       transcoder.on('progressUpdate', (progress: number) => {
         console.info(`AVTranscoder progressUpdate = ${progress}`);
         workerPort.postMessage(progress);
       })
   
       try {
         // Obtain the file descriptor of the input file. H264_AAC.mp4 is a preset resource in the rawfile directory. Replace it with the actual one.
         let fileDescriptor = await context.resourceManager.getRawFd('H264_AAC.mp4');
         transcoder.fdSrc = fileDescriptor; // Set fdSrc.
       } catch (error) {
         console.error('Failed to get the file descriptor, please check the resource and path.');
       }
       let fdPath = context.filesDir + '/' + 'VID_' + Date.parse(new Date().toString()) + '.mp4';
       let file = fs.openSync(fdPath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
       let fd = file.fd;
       console.info(`file fd ${fd}`);
       transcoder.fdDst = file.fd;
   
       let config: media.AVTranscoderConfig = {
         fileFormat: media.ContainerFormatType.CFT_MPEG_4, // Container format.
         audioCodec: media.CodecMimeType.AUDIO_AAC, // Audio encoding format.
         videoCodec: media.CodecMimeType.VIDEO_AVC, // Video encoding format.
         videoBitrate: 200000, // Video bit rate.
       }
       await transcoder?.prepare(config);
       await transcoder?.start();
     } catch (e) {
       console.error(`transcode error: code = ` + e.code.toString() + `, message = ${JSON.stringify(e.message)}`);
     }
   }
   ```

4. Listen for the complete callback and send a message to the main thread when transcoding finishes.

   <!-- @[transcoderCompleteCallback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/workers/task.ets) -->
   
   ``` TypeScript
   // Callback function for the completion of transcoding.
   transcoder.on('complete', async () => {
     console.info(`transcode complete`);
     await transcoder?.release()
     if (transcoder.fdDst != undefined) {
       fs.closeSync(transcoder.fdDst);
     }
     if (transcoder.fdSrc != undefined) {
       fs.closeSync(transcoder.fdSrc.fd);
     }
     // Send a message to the main thread when transcoding completes.
     workerPort.postMessage('complete');
   })
   ```

5. The main thread receives the message from the Worker thread indicating transcoding completion and destroys the Worker thread.

   <!-- @[DestroyWorkerThread](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Register the onmessage callback. It runs when the host thread receives a message sent from its worker using workerPort.postMessage.
   // Run on the host thread.
   this.workerInstance.onmessage = (e: MessageEvents) => {
     let data: string | number = e.data;
     if (typeof data === 'string') {
       console.info('workerInstance onmessage is: ', data);
       if (data === 'complete') {
         console.info('complete: ', data);
         this.workerInstance?.terminate();
       }
     } else if (typeof data === 'number') {
       this.currentProgress = data;
     }
   }
   ```

## Running the Sample Project

Refer to the sample project to use a Worker thread to implement asynchronous transcoding.

1. Create a project, download the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVTranscoder/AsyncTranscoder), and copy its resources to the corresponding directories.
    ```txt
    AsyncTranscoder
    entry/build-profile.json5 (Configure fields to package Worker thread files into the application.)
    entry/src/main/ets/
    ├── pages
    │    └── Index.ets (Transcoding UI)
    ├── util
    │    └── SendableObject.ets (Sendable object)
    │
    └── workers
        └── task.ets (Transcoding task)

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