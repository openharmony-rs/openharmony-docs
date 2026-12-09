---
kits: ["Media Kit / Media Services"]
description: "Describes using AVImageGenerator ArkTS APIs to extract a thumbnail at a specified time in a video for cover generation and timeline previews."
keywords: [AVImageGenerator, video thumbnails, ArkTS, PixelMap, fetchFrameByTime, frame extraction, video cover, fdSrc, key frames]
doctype: guide
status: active
---
# Using AVImageGenerator to Extract Video Images at a Specified Time (ArkTS)
<!--Kit: Media Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @hanzhengshi-->
<!--Designer: @chris2981-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=a3055b805563aa4fb1f518a5e1cb626249f5f59a translatedAt=2026-12-08T03:52:52.830Z nl=1 -->

You can use the [AVImageGenerator](media-kit-intro.md#avimagegenerator) to obtain a thumbnail at a specified time from a local video resource. This topic describes the AVImageGenerator features using thumbnail extraction from a video resource as an example.

The full process of obtaining the video thumbnail includes creating an AVImageGenerator instance, setting resources, obtaining the thumbnail, and releasing the instance.

## How to Develop

For details about the APIs, see [AVImageGenerator](../../reference/apis-media-kit/arkts-apis-media-AVImageGenerator.md).

1. Use [createAVImageGenerator()](../../reference/apis-media-kit/arkts-apis-media-f.md#mediacreateavimagegenerator12-1) to create an instance.

   <!-- @[AVImageGenerator_CreateAVImageGenerator](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Create an AVImageGenerator instance.
   let avImageGenerator: media.AVImageGenerator = await media.createAVImageGenerator();
   ```

2. Set resources. Specifically, set the **fdSrc** property (indicating the file descriptor).
   > **NOTE**
   >
   > Verify resource validity and set **fdSrc** based on the actual situation:
   > - You can use **ResourceManager.getRawFd** to open a HAP resource file descriptor. For usage, refer to [getRawFd](../../reference/apis-localization-kit/js-apis-resource-manager.md#getrawfd9) in the **ResourceManager** API.
   >
   > - You can also use the app sandbox path to access the corresponding resource (ensure that the resource file is available). For details, see [Obtaining Application File Paths](../../application-models/application-context-stage.md#obtaining-application-file-paths). For an introduction to the app sandbox and how to push files to it, see [Application Sandbox](../../file-management/app-sandbox-directory.md).
   >
   > - If different **AVImageGenerator** or [AVMetadataExtractor](../../reference/apis-media-kit/arkts-apis-media-AVMetadataExtractor.md) instances need to operate on the same resource, you must open the file descriptor multiple times. Do not share the same file descriptor.

   <!-- @[AVImageGenerator_SetFdSrc](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Obtain the context of the ability to which the current component belongs and obtain the application file path through the context.
   let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
   // Set fdSrc. H264_AAC.mp4 is a preset resource in the rawfile directory. Replace it with the actual one.
   avImageGenerator.fdSrc = await context.resourceManager.getRawFd('H264_AAC.mp4');
   ```

3. Obtain the thumbnail at the specified time. Specifically, call **fetchFrameByTime()** to obtain a PixelMap object, which can be used for image display.
   
   <!-- @[AVImageGenerator_fetchFrameByTime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Initialize input parameters.
   let timeUs = 0; // Timestamp in the video where the thumbnail should be captured.
   let queryOption = media.AVImageQueryOptions.AV_IMAGE_QUERY_NEXT_SYNC; // AV_IMAGE_QUERY_NEXT_SYNC means that the key frame at or after the specified timestamp is selected.
   // Parameters for the output thumbnail format.
   let param: media.PixelMapParams = {
     width : 300, // Width of the output thumbnail.
     height : 300 // Height of the output thumbnail.
   };
   
   // Obtain the thumbnail (promise mode).
   this.pixelMap = await avImageGenerator.fetchFrameByTime(timeUs, queryOption, param);
   ```

4. Call **release()** to release the AVImageGenerator instance.

   <!-- @[AVImageGenerator_release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS/entry/src/main/ets/pages/Index.ets) -->
   
   ``` TypeScript
   // Release the instance (promise mode).
   avImageGenerator.release();
   ```

## Running the Sample Project

Refer to the sample project to obtain the video thumbnail at a specified time.

1. Create a project, download the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS), and copy its resources to the corresponding directories.
    ```txt
    AVImageGeneratorArkTS
    entry/src/main/ets/
    └── pages
        └── Index.ets (Thumbnail retrieval UI)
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