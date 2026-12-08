---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes the core process and state machine interactions for asynchronous video decoding, with Surface and Buffer output modes to decode H.264, H.265, and other bitstreams into raw image data for playback, real-time preview, and editing."
keywords: [video decoding, asynchronous mode, Surface mode, Buffer mode, state machine, H.264, H.265, YUV]
doctype: guide
status: active
---

# Asynchronous Video Decoding

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=708cc01c75fd26ae88f27fb1ee3bcf490cbc86b6 translatedAt=2026-12-07T07:46:13.150Z nl=1 -->

Video decoding is a core part of multimedia processing that converts compressed video streams into raw pixel data. It supports synchronous and asynchronous modes, which differ primarily in how buffers are obtained. Choose the API calling mode that suits your application.

This document describes video decoding in asynchronous mode. For synchronous mode, see [Synchronous Video Decoding](synchronous-video-decoding.md). Depending on how decoded data is processed, video decoding provides surface and buffer output modes for different scenarios.

- Surface mode

  Decoded image frames are output through [NativeWindow](../../reference/apis-arkgraphics2d/capi-nativewindow-nativewindow.md), which can connect to other modules, such as the display module [Custom Rendering (XComponent)](../../ui/napi-xcomponent-guidelines.md). This mode is suitable for video playback, live previews, and other scenarios that render decoded frames to the screen.

- Buffer mode

  Decoded raw YUV data is output through shared memory, allowing you to access and process each image frame directly. This mode is suitable for video editing, saving raw YUV data, and other scenarios that require access to raw data.

| Difference | Surface Mode | Buffer Mode |
| --- | --- | --- |
| Configuration | Before calling **OH_VideoDecoder_Prepare**, call **OH_VideoDecoder_SetSurface** to set the OHNativeWindow. | - |
| Output processing | To discard a decoded frame without displaying it, call **OH_VideoDecoder_FreeOutputBuffer**.<br>To display and release a decoded frame, call **OH_VideoDecoder_RenderOutputBuffer**, or call **OH_VideoDecoder_RenderOutputBufferAtTime** to display and release it at a specified time. Prefer **OH_VideoDecoder_RenderOutputBufferAtTime** for audio-video synchronization or display speed control. | After processing the output data, call **OH_VideoDecoder_FreeOutputBuffer** to release it. |
| Callback data | Only metadata about the buffer passed to the output callback is available. | Both the shared memory address and metadata of the buffer passed to the output callback are available. |

For the video decoding formats supported by AVCodec, see [Video Decoding](avcodec-support-formats.md#video-decoding).

For implementation details, see the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec).

## State Machine Interaction

1. Initialized state.
   - A newly created decoder instance is in the Initialized state.
   - Call **OH_VideoDecoder_Reset** in any state to return to the Initialized state.
2. Configured state.
   - In the Initialized state, call **OH_VideoDecoder_Configure** to configure the decoder. After successful configuration, the decoder enters the Configured state.
3. Prepared state.
   - In the Configured state, call **OH_VideoDecoder_Prepare** to enter the Prepared state.
   - In the Executing state, call **OH_VideoDecoder_Stop** to return to the Prepared state.
4. Executing state.
   - In the Prepared state, call **OH_VideoDecoder_Start** to enter the Executing state.
   - The Executing state has three substates: Running, Flushed, and End-of-Stream.
     - Running: Call **OH_VideoDecoder_Start** to enter this substate.
     - Flushed: Call **OH_VideoDecoder_Flush** to enter this substate.
     - End-of-Stream: The decoder enters this substate when it receives an input buffer with its **flag** set to **AVCODEC_BUFFER_FLAGS_EOS** from [OH_AVCodecBufferFlags](../../reference/apis-avcodec-kit/capi-native-avbuffer-info-h.md#oh_avcodecbufferflags). In this state, the decoder does not accept new input, but continues to generate output until the last frame is output.
5. Error state.
   - In rare cases, the decoder enters the Error state when an error occurs. APIs return an error code, or an exception is reported through the **OH_AVCodecOnError** callback.
   - In the Error state, call **OH_VideoDecoder_Reset** to return to the Initialized state, or call **OH_VideoDecoder_Destroy** to enter the final Released state.
6. Released state.
   - When the decoder is no longer needed, call **OH_VideoDecoder_Destroy** to destroy the instance and enter the Released state.

**Figure 1** State machine interaction

![Invoking relationship of state](figures/state-invocation.png)

## How to Develop

For details about the APIs, see [native_avcodec_videodecoder.h](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md).

Use the following sample code to implement the basic video decoding process, including creating the decoder, setting decoding parameters, starting, flushing, resetting, stopping, and releasing resources.

**Figure 2** Video decoding call relationship

- The dotted line indicates an optional operation.

- The solid line indicates a mandatory operation.

![Call relationship of video decoding](figures/video-decode.png)

### Linking the Dynamic Libraries in the CMake Script

```cmake
target_link_libraries(sample PUBLIC libnative_media_codecbase.so)
target_link_libraries(sample PUBLIC libnative_media_core.so)
target_link_libraries(sample PUBLIC libnative_media_vdec.so)
```

> **NOTE**
>
> The word **sample** in the preceding code snippet is only an example. Use the actual project directory name.

### Defining the Basic Structure

The sample code provided in this section adheres to the C++17 standard and is for reference only. You can define your own buffer objects by referring to it.

1. Add the header files.

   ```c++
   #include <chrono>
   #include <condition_variable>
   #include <cstdint>
   #include <memory>
   #include <mutex>
   #include <queue>
   #include <fstream>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <native_window/external_window.h>
   ```

2. Define the information about the decoder callback buffer.

   <!-- @[codec_buffer_info](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_buffer.h)-->

   ```c++
   // Buffer information.
   struct CodecBufferInfo {
       // Buffer.
       OH_AVBuffer *buffer = nullptr;
       // Index corresponding to the buffer.
       uint32_t bufferIndex = 0;
       // Buffer attributes: input size, offset, timestamp (pts), and flags.
       OH_AVCodecBufferAttr attr = {0, 0, 0, AVCODEC_BUFFER_FLAGS_NONE};

       CodecBufferInfo() = default;

       CodecBufferInfo(uint32_t index, OH_AVBuffer *avBuffer)
           : buffer(avBuffer), bufferIndex(index)
       {
           // Obtain the buffer attributes.
           if (buffer != nullptr) {
               (void)OH_AVBuffer_GetBufferAttr(buffer, &attr);
           }
       }
   };
   ```

3. Define the input and output queue for decoding.


   ```c++
   // Callback input and output buffer queues.
   class CodecBufferQueue {
   public:
       void Enqueue(const std::shared_ptr<CodecBufferInfo> bufferInfo)
       {
           std::unique_lock<std::mutex> lock(mutex_);
           // The queue shares buffer descriptors without taking ownership of OH_AVBuffer. Consumers must return bufferIndex to the codec that owns it.
           bufferQueue_.push(bufferInfo);
           cond_.notify_all();
       }

       std::shared_ptr<CodecBufferInfo> Dequeue(int32_t timeoutMs = 1000)
       {
           std::unique_lock<std::mutex> lock(mutex_);
           (void)cond_.wait_for(lock, std::chrono::milliseconds(timeoutMs),
               [this]() { return cancelled_ || !bufferQueue_.empty(); });
           // A null result can indicate a timeout or that the decoder is not in the Running state. Check the pipeline state to decide what to do next.
           if (cancelled_ || bufferQueue_.empty()) {
               return nullptr;
           }
           std::shared_ptr<CodecBufferInfo> bufferInfo = bufferQueue_.front();
           bufferQueue_.pop();
           return bufferInfo;
       }

       void Flush()
       {
           std::unique_lock<std::mutex> lock(mutex_);
           // Clear the callback buffer queues.
           // Synchronize with the codec's Flush or Stop operation and worker threads before clearing the queues so no other thread is still accessing the buffers.
           while (!bufferQueue_.empty()) {
               bufferQueue_.pop();
           }
       }

   private:
       std::mutex mutex_;
       std::condition_variable cond_;
       std::queue<std::shared_ptr<CodecBufferInfo>> bufferQueue_;
       bool cancelled_ = false;
   };
   ```

4. Define variables.

   These global variables are for reference only. They can be encapsulated into an object based on service requirements.

   ```c++
   struct CodecUserData {
   public:
       bool isDecFirstFrame = false;

       int32_t width = 0;
       int32_t height = 0;
       int32_t widthStride = 0;
       int32_t heightStride = 0;

       std::shared_mutex codecMutex;
       // Decoder input queue.
       CodecBufferQueue inputBufferQueue;
       // Decoder output queue.
       CodecBufferQueue outputBufferQueue;

       void ClearQueue()
       {
           inputBufferQueue.Flush();
           outputBufferQueue.Flush();
       }
   };

   struct VideoSampleInfo {
       // Decoder MIME type.
       std::string videoCodecMime;
       // Video frame width.
       int32_t videoWidth = 0;
       // Video frame height.
       int32_t videoHeight = 0;
       // Video frame rate.
       double frameRate = 0.0;
       // Video pixel format.
       OH_AVPixelFormat pixelFormat = AV_PIXEL_FORMAT_NV12;
       // Key for the surface rotation angle.
       int32_t rotation = 0;
       // Graphics interface.
       OHNativeWindow *window = nullptr;
   };

   struct OutputOptions {
       std::string outputFilePath;
   };

   struct SampleInfo {
       VideoSampleInfo video;
       OutputOptions output;
   };

   // Pointer to the decoder instance.
   OH_AVCodec *decoder_ = nullptr;
   // Output file.
   std::unique_ptr<std::ofstream> outputFile_ = nullptr;
   std::unique_ptr<CodecUserData> videoDecContext_ = nullptr;
   std::unique_ptr<VideoDecoder> videoDecoder_ = nullptr;
   ```

### Surface Mode

The following walks you through how to implement the entire video decoding process in surface mode with asynchronous buffer processing. In this example, an H.264 stream file is input, decoded, and rendered.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videodecoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avbuffer_info.h>
   #include <multimedia/player_framework/native_averrors.h>
   ```

2. Create a decoder instance.

   Create a decoder by name or by MIME type.
   - `mime`: Video format, such as `OH_AVCODEC_MIMETYPE_VIDEO_AVC` (H.264) or `OH_AVCODEC_MIMETYPE_VIDEO_HEVC` (H.265).
   - `isEncoder`: `true` for an encoder or `false` for a decoder.
   - `category`: Codec category. `HARDWARE` selects a hardware codec, and `SOFTWARE` selects a software codec.
   - `capability`: Pointer to the decoder capability instance.
   - `decoder_`: Pointer to the video decoder instance.

   Option 1: Create a decoder by name.

   <!-- @[decoder_create_byname](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Create a decoder by codec name. If the application needs specific capabilities, such as a particular resolution, query the capabilities first and then use the codec name.
   OH_AVCodec *VideoDecoder::GetCodecByCategory(const char *mime, bool isEncoder, OH_AVCodecCategory category)
   {
       OH_AVCapability *capability = OH_AVCodec_GetCapabilityByCategory(mime, isEncoder, category);
       CHECK_AND_RETURN_RET_LOG(capability != nullptr, nullptr, "Capability is nullptr");
       const char *codecName = OH_AVCapability_GetName(capability);
       CHECK_AND_RETURN_RET_LOG(codecName != nullptr, nullptr, "Codec name is nullptr");
       return OH_VideoDecoder_CreateByName(codecName);
   }
   ```

   Option 2: Create a decoder by MIME type.

   <!-- @[decoder_create_bymime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Create a decoder by MIME type. This creates only the specific codec recommended by the system.
   // When creating multiple codec instances, create hardware decoders first and fall back to software decoders if hardware resources are insufficient.
   OH_AVCodec *VideoDecoder::GetCodecByMime(const char *mime)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       return OH_VideoDecoder_CreateByMime(mime);
   }
   ```

3. Call **OH_VideoDecoder_RegisterCallback()** to register the callback functions.

   Register the **OH_AVCodecCallback** struct that defines the following callback function pointers:

   - `OH_AVCodecOnError`: Reports decoder errors. For error code details, see [OH_AVCodecOnError](../../reference/apis-avcodec-kit/capi-native-avcodec-base-h.md#oh_avcodeconerror).
   - `OH_AVCodecOnStreamChanged`: Triggered when the resolution of the decoder input stream changes.
   - `OH_AVCodecOnNeedInputBuffer`: Indicates that the decoder is ready to receive input data.
   - `OH_AVCodecOnNewOutputBuffer`: Indicates that new decoded output is available.

   You need to process the callback functions to ensure that the decoder runs properly.

   <!--RP2--><!--RP2End-->

   ```c++
   // Implement the decoder error callback OH_AVCodecOnError.
   void SampleCallback::OnCodecError(OH_AVCodec *codec, int32_t errorCode, void *userData)
   {
       (void)codec;
       (void)userData;
       AVCODEC_SAMPLE_LOGE("On codec error, error code: %{public}d", errorCode);
   }

   // Implement the decoder stream change callback OH_AVCodecOnStreamChanged.
   // This callback is triggered when the resolution of the decoder input stream changes.
   void SampleCallback::OnCodecFormatChange(OH_AVCodec *codec, OH_AVFormat *format, void *userData)
   {
       (void)codec;
       AVCODEC_SAMPLE_LOGI("On codec format change");
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Use format to obtain updated values such as video width and height.
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_WIDTH, &codecUserData->width);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_HEIGHT, &codecUserData->height);
   }

   // Implement the decoder input callback OH_AVCodecOnNeedInputBuffer.
   void SampleCallback::OnNeedInputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Queue the input frame buffer and its index in inputBufferQueue.
       codecUserData->inputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }

   // Implement the decoder output callback OH_AVCodecOnNewOutputBuffer.
   void SampleCallback::OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Queue the output frame buffer and its index in outputBufferQueue.
       codecUserData->outputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }
   ```

   <!-- @[decoder_set_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Call OH_VideoDecoder_RegisterCallback() to register asynchronous callbacks.
   // Register the decoder error callback OH_AVCodecOnError, the stream change callback OH_AVCodecOnStreamChanged,
   // the input callback OH_AVCodecOnNeedInputBuffer, and the output callback OH_AVCodecOnNewOutputBuffer.
   int32_t VideoDecoder::SetCallback(CodecUserData *codecUserData)
   {
       int32_t ret = AV_ERR_OK;
       ret = OH_VideoDecoder_RegisterCallback(decoder_,
                                              {SampleCallback::OnCodecError, SampleCallback::OnCodecFormatChange,
                                               SampleCallback::OnNeedInputBuffer, SampleCallback::OnNewOutputBuffer},
                                              codecUserData);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Set callback failed, ret: %{public}d", ret);

       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   > **NOTE**
   >
   > 1. In the callback functions, pay attention to multi-thread synchronization for operations on the data queue.
   > 2. During video playback, if the Sequence Parameter Set (SPS) of the video stream contains color information (such as RangeFlag, ColorPrimary, MatrixCoefficient, and TransferCharacteristic), the decoder returns this information through the **OH_AVFormat** parameter in the **OH_AVCodecOnStreamChanged** callback.
   > 3. In surface mode of video decoding, the internal data is processed by using High Efficiency Bandwidth Compression (HEBC) by default, and the values of **widthStride** and **heightStride** cannot be obtained.

4. (Optional) Call **OH_VideoDecoder_SetDecryptionConfig** to set the decryption configuration. Call this API after obtaining the DRM information and completing the DRM license request, but before calling **Prepare()**. For details about how to obtain such information, see step 4 in [Media Data Demultiplexing](audio-video-demuxer.md).  In surface mode, the DRM decryption capability supports both secure and non-secure video channels. For details about DRM APIs, see [DRM](../../reference/apis-drm-kit/capi-drm.md).

   Add the header files.

   ```c++
   #include <multimedia/drm_framework/native_mediakeysystem.h>
   #include <multimedia/drm_framework/native_mediakeysession.h>
   #include <multimedia/drm_framework/native_drm_err.h>
   #include <multimedia/drm_framework/native_drm_common.h>
   ```

   Link the dynamic libraries in the CMake script.

   ```cmake
   target_link_libraries(sample PUBLIC libnative_drm.so)
   ```

   <!--RP4-->Example:<!--RP4End-->

   ```c++
   // Create the DRM system specified by the DRM information. This example uses "com.clearplay.drm".
   MediaKeySystem *system = nullptr;
   int32_t ret = OH_MediaKeySystem_Create("com.clearplay.drm", &system);
   if (system == nullptr) {
       printf("create media key system failed");
       return;
   }

   // Create a MediaKeySession with protection level CONTENT_PROTECTION_LEVEL_HW_CRYPTO or higher if using a secure video path.
   // For a non-secure video path, create a MediaKeySession with protection level CONTENT_PROTECTION_LEVEL_SW_CRYPTO or higher.
   MediaKeySession *session = nullptr;
   DRM_ContentProtectionLevel contentProtectionLevel = CONTENT_PROTECTION_LEVEL_SW_CRYPTO;
   ret = OH_MediaKeySystem_CreateMediaKeySession(system, &contentProtectionLevel, &session);
   if (ret != DRM_ERR_OK) {
       // If creation fails, check the DRM API reference and logs.
       printf("create media key session failed.");
       return;
   }
   if (session == nullptr) {
       printf("media key session is nullptr.");
       return;
   }

   // Obtain a license request, set the license response, and perform any other required license operations.

   // Configure decryption by passing the decryption session and the secure video path flag to the decoder.
   // If the DRM solution supports a secure video path and you use it, create a secure decoder before setting secureVideoPath to true.
   // In step 2, call OH_VideoDecoder_CreateByName with .secure appended to the decoder name (for example, "[CodecName].secure").
   bool secureVideoPath = false;
   ret = OH_VideoDecoder_SetDecryptionConfig(decoder_, session, secureVideoPath);
   ```

5. Call **OH_VideoDecoder_Configure()** to configure the decoder.

   For details about the configurable options, see the video-specific key-value pairs in [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

   For parameter validation rules, see [OH_VideoDecoder_Configure()](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_configure).

   The parameter value ranges can be obtained through the capability query interface. For details, see [Obtaining Supported Codecs](obtain-supported-codecs.md).

   Currently, the following options must be configured for all supported formats: video frame width and height.

   <!-- @[decoder_configure](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::Configure(const SampleInfo &sampleInfo)
   {
       // Before configuring the decoder, query its capabilities to ensure the device supports the requested parameters.
       // ...
       OH_AVFormat *format = OH_AVFormat_Create();
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "AVFormat create failed");

       OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, sampleInfo.video.videoWidth);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, sampleInfo.video.videoHeight);
       OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, sampleInfo.video.frameRate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, sampleInfo.video.pixelFormat);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ROTATION, sampleInfo.video.rotation);
       // ...
       int ret = OH_VideoDecoder_Configure(decoder_, format);
       OH_AVFormat_Destroy(format);
       format = nullptr;
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Config failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

6. Set the surface.

   You can obtain NativeWindow in either of the following ways:

   Option 1: For direct display after decoding, obtain the window from an XComponent.

   Add the header files.

   ```c++
   #include <native_window/external_window.h>
   ```

   Link the dynamic libraries in the CMake script.

   ```cmake
   target_link_libraries(sample PUBLIC libnative_window.so)
   ```

   - On the ArkTS side, call `getXComponentSurfaceId()` on `xComponentController` to obtain the surface ID of the XComponent. For details, see [Custom Rendering (XComponent)](../../ui/napi-xcomponent-guidelines.md).

   - On the native side, call `OH_NativeWindow_CreateNativeWindowFromSurfaceId` to create a NativeWindow instance.

   ```c++
   OHNativeWindow* nativeWindow;
   // Create the nativeWindow instance corresponding to the surfaceId obtained on the ArkTS side.
   OH_NativeWindow_CreateNativeWindowFromSurfaceId(surfaceId, &nativeWindow);
   ```

   Option 2: For OpenGL post-processing after decoding, obtain the window from a NativeImage. For details, see [NativeImage](../../graphics/native-image-guidelines.md).

   Set the surface. You can perform this step during decoding to switch surfaces dynamically.

   <!-- @[decoder_set_surface](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Set the decoder's render window after Configure. The caller manages the lifetime of window.
   int32_t VideoDecoder::SetSurface(OHNativeWindow *window)
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       CHECK_AND_RETURN_RET_LOG(window != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Surface window is null");
       const int32_t ret = OH_VideoDecoder_SetSurface(decoder_, window);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Set surface failed, ret: %{public}d", ret);
       // Set the scaling mode to preserve the buffer's aspect ratio. The shorter side fits the window, and the portion of the longer side outside the window is treated as transparent.
       // Optional scaling API: OH_NativeWindow_NativeWindowSetScalingModeV2(nativeWindow, OH_SCALING_MODE_SCALE_CROP_V2);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   > **NOTE**
   > If both decoder 1 and decoder 2 are bound to the same NativeWindow using the **OH_VideoDecoder_SetSurface** function, and decoder 2 is running, destroying decoder 1 with **OH_VideoDecoder_Destroy** will cause decoder 2's video playback to freeze.
   >
   > Consider the following approaches:
   > 1. Wait for decoder 1 to be fully released before starting decoder 2 with **OH_VideoDecoder_Start**.
   > 2. Use surface 1 for decoder 1, and create a temporary surface for decoder 2 using **OH_ConsumerSurface_Create**. Once decoder 1 is released, bind decoder 2 to surface 1 using **OH_VideoDecoder_SetSurface**. For details, see [Concurrently Creating a Video Decoder and Initializing NativeWindow](../../media/avcodec/parallel-decoding-nativeWindow.md).


7. Call **OH_VideoDecoder_Prepare()** to prepare the decoder.

   This API prepares data before the decoder starts running.

   <!-- @[decoder_prepare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Allocate resources for the decoder. Call Start only after Prepare succeeds.
   int32_t VideoDecoder::Prepare()
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       const int32_t ret = OH_VideoDecoder_Prepare(decoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Prepare failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

8. Call **OH_VideoDecoder_Start()** to start the decoder.

   <!-- @[decoder_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::Start()
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

       int ret = OH_VideoDecoder_Start(decoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Start failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

9. (Optional) Call **OH_VideoDecoder_SetParameter()** to set the surface parameters of the decoder.

   For details about the configurable options, see the video-specific key-value pairs in [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

   <!-- @[decoder_setparameter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::SetParameter(OH_AVFormat *format)
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Parameter format is null");

       // Set the display rotation angle.
       const int32_t ret = OH_VideoDecoder_SetParameter(decoder_, format);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Set parameter failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

10. (Optional) Call **OH_AVCencInfo_SetAVBuffer()** to set the Common Encryption Scheme (CENC) information.

    If the program to play is DRM encrypted and the application implements media demultiplexing instead of using the system's [demuxer](audio-video-demuxer.md), you must call **OH_AVCencInfo_SetAVBuffer()** to set the CENC information to the AVBuffer. In this way, the AVBuffer carries the data to be decrypted and CENC information, so that the media data in the AVBuffer can be decrypted. You do not need to call this API when the application uses the system's [demuxer](audio-video-demuxer.md).

    Add the header files.

    ```c++
    #include <multimedia/player_framework/native_cencinfo.h>
    ```

    Link the dynamic libraries in the CMake script.

    ```cmake
    target_link_libraries(sample PUBLIC libnative_media_avcencinfo.so)
    ```

    The sample code is as follows.
    - **buffer**: parameter passed by the callback function **OnNeedInputBuffer**.
    ```c++
    uint32_t keyIdLen = DRM_KEY_ID_SIZE;
    uint8_t keyId[] = {
        0xd4, 0xb2, 0x01, 0xe4, 0x61, 0xc8, 0x98, 0x96,
        0xcf, 0x05, 0x22, 0x39, 0x8d, 0x09, 0xe6, 0x28};
    uint32_t ivLen = DRM_KEY_IV_SIZE;
    uint8_t iv[] = {
        0xbf, 0x77, 0xed, 0x51, 0x81, 0xde, 0x36, 0x3e,
        0x52, 0xf7, 0x20, 0x4f, 0x72, 0x14, 0xa3, 0x95};
    uint32_t encryptedBlockCount = 0;
    uint32_t skippedBlockCount = 0;
    uint32_t firstEncryptedOffset = 0;
    uint32_t subsampleCount = 1;
    DrmSubsample subsamples[1] = { {0x10, 0x16} };
    // Create a CencInfo instance.
    OH_AVCencInfo *cencInfo = OH_AVCencInfo_Create();
    if (cencInfo == nullptr) {
        // Handle exceptions.
    }
    // Set the decryption algorithm.
    OH_AVErrCode errNo = OH_AVCencInfo_SetAlgorithm(cencInfo, DRM_ALG_CENC_AES_CTR);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    // Set KeyId and Iv.
    errNo = OH_AVCencInfo_SetKeyIdAndIv(cencInfo, keyId, keyIdLen, iv, ivLen);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    // Set the sample information.
    errNo = OH_AVCencInfo_SetSubsampleInfo(cencInfo, encryptedBlockCount, skippedBlockCount, firstEncryptedOffset,
        subsampleCount, subsamples);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    // Set the mode. KeyId, Iv, and SubSamples have been set.
    errNo = OH_AVCencInfo_SetMode(cencInfo, DRM_CENC_INFO_KEY_IV_SUBSAMPLES_SET);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    // Set CencInfo to the AVBuffer.
    errNo = OH_AVCencInfo_SetAVBuffer(cencInfo, buffer);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    // Destroy the CencInfo instance.
    errNo = OH_AVCencInfo_Destroy(cencInfo);
    if (errNo != AV_ERR_OK) {
        // Handle exceptions.
    }
    ```

11. Call **OH_VideoDecoder_PushInputBuffer()** to push the stream to the input buffer for decoding.

    Submit the buffer to the decoder input queue. The following example uses these `bufferInfo` members:

    - `buffer`: Parameter passed to `OnNeedInputBuffer` that holds frame data. Call [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain the virtual address of the input bitstream.
    - `bufferIndex`: Parameter passed to `OnNeedInputBuffer` that uniquely identifies the buffer.
    - `attr`: Frame attributes, including input size (`size`), offset (`offset`), timestamp (`pts`), and buffer flags (`flags`). To obtain these attributes, see step 9 (starting demuxing and reading samples in a loop) in [Media Data Demultiplexing](./audio-video-demuxer.md). For flag types, see [OH_AVCodecBufferFlags](../../reference/apis-avcodec-kit/capi-native-avbuffer-info-h.md#oh_avcodecbufferflags).

    <!-- @[decoder_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

    ```c++
    std::shared_ptr<CodecBufferInfo> bufferInfo = videoDecContext_->inputBufferQueue.Dequeue();
    std::shared_lock<std::shared_mutex> codecLock(videoDecContext_->codecMutex);
    /**
     *
     * // Example: Write data into the buffer, set its attributes, and submit it to the decoder.
     * uint8_t *addr = OH_AVBuffer_GetAddr(bufferInfo->buffer);
     * CHECK_AND_RETURN_RET_LOG(addr != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer addr is null");
     * int32_t capacity = OH_AVBuffer_GetCapacity(bufferInfo->buffer);
     * if (size > capacity) {
     *     // Handle errors.
     * }
     * memcpy(addr, frameData, size);
     * OH_AVCodecBufferAttr attrInfo;
     * attrInfo.size = size;
     * attrInfo.offset = offset;
     * attrInfo.pts = pts;
     * attrInfo.flags = flags;
     * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(bufferInfo->buffer, &attrInfo);
     * if (setBufferRet != AV_ERR_OK) {
     *     // Handle errors.
     * }
     *
     */
    // ...
    // Submit the buffer to the decoder input queue.
    ret = videoDecoder_->PushInputBuffer(*bufferInfo);
    ```

    <!-- @[decoder_push_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    // Submit the buffer containing bitstream data to the decoder input queue.
    int32_t VideoDecoder::PushInputBuffer(CodecBufferInfo &info)
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
        CHECK_AND_RETURN_RET_LOG(info.buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
        int32_t ret = OH_VideoDecoder_PushInputBuffer(decoder_, info.bufferIndex);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Push input data failed");
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

12. Call **OH_VideoDecoder_RenderOutputBuffer()** or **OH_VideoDecoder_RenderOutputBufferAtTime()** to render the data and free the output buffer, or call **OH_VideoDecoder_FreeOutputBuffer()** to directly free the output buffer.

    The following example uses these variables:
    - Members of `bufferInfo`:
      - `bufferIndex`: Parameter passed to `OnNewOutputBuffer` that uniquely identifies the buffer.
      - `buffer`: Parameter passed to `OnNewOutputBuffer`. In Surface mode, you cannot use [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain the image's virtual address.
    - `timeStamp`: Display time that you specify for your use case.
    - `render`: `true` renders the frame; `false` releases it without rendering.

    <!-- @[decoder_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

    ```c++
    // Obtain the output buffer.
    std::shared_ptr<CodecBufferInfo> bufferInfo = videoDecContext_->outputBufferQueue.Dequeue();
    std::shared_lock<std::shared_mutex> codecLock(videoDecContext_->codecMutex);
    // Render, save, or release the output as needed.
    ```

    <!-- @[decoder_render_output](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::FreeOutputBuffer(const CodecBufferInfo &info, bool render)
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

        int32_t ret = AVCODEC_SAMPLE_ERR_OK;
        if (render) {
            // Display and release the decoded frame.
            ret = OH_VideoDecoder_RenderOutputBuffer(decoder_, info.bufferIndex);
        } else {
            // Release the decoded frame.
            ret = OH_VideoDecoder_FreeOutputBuffer(decoder_, info.bufferIndex);
        }
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Free output data failed");
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    <!-- @[decoder_render_output_attime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::FreeOutputBuffer(const CodecBufferInfo &info, bool render, int64_t timeStamp)
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

        int32_t ret = AVCODEC_SAMPLE_ERR_OK;
        if (render) {
            // Display and release the decoded frame at a specified time to synchronize audio and video or control the display rate.
            // Set timeStamp to the display time required by the application.
            ret = OH_VideoDecoder_RenderOutputBufferAtTime(decoder_, info.bufferIndex, timeStamp);
        } else {
            // Release the decoded frame.
            ret = OH_VideoDecoder_FreeOutputBuffer(decoder_, info.bufferIndex);
        }
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Free output data failed");
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > 1. To obtain the buffer attributes, such as **pixel_format** and **stride**, call [OH_NativeWindow_NativeWindowHandleOpt](../../reference/apis-arkgraphics2d/capi-external-window-h.md#oh_nativewindow_nativewindowhandleopt).
    > 2. To render the data and free the output buffer, prefer [OH_VideoDecoder_RenderOutputBufferAtTime](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbufferattime).

13. (Optional) Call **OH_VideoDecoder_Flush()** to refresh the decoder.

    After `OH_VideoDecoder_Flush` is called, the decoder remains in the Running state but discards cached input, output, and parameter sets such as H.264 PPS/SPS. To resume decoding, call `OH_VideoDecoder_Start` and submit the video PPS/SPS data again.

    <!-- @[decoder_flush](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::Flush()
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
        const int32_t ret = OH_VideoDecoder_Flush(decoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Flush failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h)-->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume decoding, start the decoder as described in step 8 of [Surface Mode](#surface-mode), then submit the video PPS/SPS data again as described in step 11 of [Surface Mode](#surface-mode).

14. (Optional) Call **OH_VideoDecoder_Reset()** to reset the decoder.

    After `OH_VideoDecoder_Reset` is called, the decoder returns to the Initialized state. To resume decoding, reconfigure the decoder by calling `OH_VideoDecoder_Configure`, `OH_VideoDecoder_SetSurface`, and `OH_VideoDecoder_Prepare`, then call `OH_VideoDecoder_Start`.

    <!-- @[decoder_reset](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::Reset()
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

        // Reset returns the codec to the initial state. Call Configure, SetSurface (in Surface mode), and Prepare again.
        const int32_t ret = OH_VideoDecoder_Reset(decoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Reset failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h)-->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume decoding, configure and start the decoder as described in steps 5 through 8 of [Surface Mode](#surface-mode).

15. (Optional) Call **OH_VideoDecoder_Stop()** to stop the decoder.

    After `OH_VideoDecoder_Stop()` is called, the decoder retains its instance and releases its input and output buffers. Call `OH_VideoDecoder_Start` directly to resume decoding. Start with an IDR frame and include parameter sets such as PPS/SPS in the first frame.

    <!-- @[decoder_stop](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::Stop()
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

        const int32_t ret = OH_VideoDecoder_Stop(decoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Stop failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h)-->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume decoding, start the decoder as described in step 8 of [Surface Mode](#surface-mode).

16. Call **OH_VideoDecoder_Destroy()** to destroy the decoder instance and release resources.

    <!-- @[player_release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/core/PlayerRelease.cpp)-->

    ```c++
    void Player::ReleaseVideoDecoder()
    {
        OHNativeWindow *decoderWindow = decoderWindowLease_.GetWindow();
        if (videoDecoder_ != nullptr) {
            // ...
            videoDecoder_->Release();
            videoDecoder_.reset();
        }
        if (sampleInfo_.video.window == decoderWindow) {
            sampleInfo_.video.window = nullptr;
        }
        // Release the window reference only after OH_VideoDecoder_Destroy() completes and the codec no longer accesses the output surface.
        decoderWindowLease_ = {};
        if (videoDecContext_ != nullptr) {
            std::unique_lock<std::shared_mutex> codecLock(videoDecContext_->codecMutex);
            videoDecContext_->ClearQueue();
            codecLock.unlock();
            videoDecContext_.reset();
        }
    }
    ```

    <!-- @[decoder_destroy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    // Call OH_VideoDecoder_Destroy to destroy the decoder and release resources.
    int32_t VideoDecoder::Release()
    {
        if (decoder_ != nullptr) {
            OH_VideoDecoder_Destroy(decoder_);
            decoder_ = nullptr;
        }
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > 1. This API cannot be called in the callback function.
    > 2. After this step, set `decoder_` to `nullptr` to avoid errors caused by a dangling pointer.

### Buffer Mode

The following walks you through how to implement the entire video decoding process in buffer mode with asynchronous buffer processing. In this example, an H.264 stream file is input and decoded into a YUV file.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videodecoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avbuffer_info.h>
   #include <multimedia/player_framework/native_averrors.h>
   ```

2. Create a decoder instance.

   The procedure is the same as that in surface mode and is not described here.

   Option 1: Create a decoder by name.

   <!-- @[decoder_create_byname](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Create a decoder by codec name. If the application needs specific capabilities, such as a particular resolution, query the capabilities first and then use the codec name.
   OH_AVCodec *VideoDecoder::GetCodecByCategory(const char *mime, bool isEncoder, OH_AVCodecCategory category)
   {
       OH_AVCapability *capability = OH_AVCodec_GetCapabilityByCategory(mime, isEncoder, category);
       CHECK_AND_RETURN_RET_LOG(capability != nullptr, nullptr, "Capability is nullptr");
       const char *codecName = OH_AVCapability_GetName(capability);
       CHECK_AND_RETURN_RET_LOG(codecName != nullptr, nullptr, "Codec name is nullptr");
       return OH_VideoDecoder_CreateByName(codecName);
   }
   ```

   Option 2: Create a decoder by MIME type.

   <!-- @[decoder_create_bymime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Create a decoder by MIME type. This creates only the specific codec recommended by the system.
   // When creating multiple codec instances, create hardware decoders first and fall back to software decoders if hardware resources are insufficient.
   OH_AVCodec *VideoDecoder::GetCodecByMime(const char *mime)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       return OH_VideoDecoder_CreateByMime(mime);
   }
   ```

3. Call **OH_VideoDecoder_RegisterCallback()** to register the callback functions.

   Register the **OH_AVCodecCallback** struct that defines the following callback function pointers:

   - `OH_AVCodecOnError`: Reports decoder errors. For error code details, see [OH_AVCodecOnError](../../reference/apis-avcodec-kit/capi-native-avcodec-base-h.md#oh_avcodeconerror).
   - `OH_AVCodecOnStreamChanged`: Triggered when the resolution of the decoder input stream changes.
   - `OH_AVCodecOnNeedInputBuffer`: Indicates that the decoder is ready to receive input data.
   - `OH_AVCodecOnNewOutputBuffer`: Indicates that new decoded output is available.

   You need to process the callback functions to ensure that the decoder runs properly.

   ```c++
   // Implement the error callback OH_AVCodecOnError.
   void SampleCallback::OnCodecError(OH_AVCodec *codec, int32_t errorCode, void *userData)
   {
       (void)codec;
       (void)userData;
       AVCODEC_SAMPLE_LOGE("On codec error, error code: %{public}d", errorCode);
   }

   // Implement the decoder stream change callback OH_AVCodecOnStreamChanged.
   // This callback is triggered when the resolution of the decoder input stream changes.
   void SampleCallback::OnCodecFormatChange(OH_AVCodec *codec, OH_AVFormat *format, void *userData)
   {
       (void)codec;
       AVCODEC_SAMPLE_LOGI("On codec format change");
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Optionally use format to obtain updated values such as video width, height, and strides.
       std::unique_lock<std::shared_mutex> codecLock(codecUserData->codecMutex);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_WIDTH, &codecUserData->width);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_HEIGHT, &codecUserData->height);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_STRIDE, &codecUserData->widthStride);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_SLICE_HEIGHT, &codecUserData->heightStride);
       // Optionally obtain the crop rectangle.
       // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_TOP, &cropTop);
       // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_BOTTOM, &cropBottom);
       // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_LEFT, &cropLeft);
       // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_RIGHT, &cropRight);
       AVCODEC_SAMPLE_LOGI("Format changed: %{public}d*%{public}d, stride: %{public}d*%{public}d",
                           codecUserData->width, codecUserData->height,
                           codecUserData->widthStride, codecUserData->heightStride);
   }

   // Implement the decoder input callback OH_AVCodecOnNeedInputBuffer.
   void SampleCallback::OnNeedInputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Queue the input frame buffer and its index in inputBufferQueue.
       codecUserData->inputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }

   // Implement the decoder output callback OH_AVCodecOnNewOutputBuffer.
   void SampleCallback::OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Configure this option to obtain values such as video width, height, and strides.
       if (codecUserData->isDecFirstFrame) {
           OH_AVFormat *format = OH_VideoDecoder_GetOutputDescription(codec);
           if (format != nullptr) {
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_WIDTH, &codecUserData->width);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_HEIGHT, &codecUserData->height);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_STRIDE, &codecUserData->widthStride);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_SLICE_HEIGHT, &codecUserData->heightStride);
               // Optionally obtain the crop rectangle.
               // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_TOP, &cropTop);
               // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_BOTTOM, &cropBottom);
               // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_LEFT, &cropLeft);
               // OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_CROP_RIGHT, &cropRight);
               OH_AVFormat_Destroy(format);
           }
           codecUserData->isDecFirstFrame = false;
       }
       // Queue the output frame buffer and its index in outputBufferQueue.
       codecUserData->outputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }
   ```

   <!-- @[decoder_set_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Call OH_VideoDecoder_RegisterCallback() to register asynchronous callbacks.
   // Register the decoder error callback OH_AVCodecOnError, the stream change callback OH_AVCodecOnStreamChanged,
   // the input callback OH_AVCodecOnNeedInputBuffer, and the output callback OH_AVCodecOnNewOutputBuffer.
   int32_t VideoDecoder::SetCallback(CodecUserData *codecUserData)
   {
       int32_t ret = AV_ERR_OK;
       ret = OH_VideoDecoder_RegisterCallback(decoder_,
                                              {SampleCallback::OnCodecError, SampleCallback::OnCodecFormatChange,
                                               SampleCallback::OnNeedInputBuffer, SampleCallback::OnNewOutputBuffer},
                                              codecUserData);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Set callback failed, ret: %{public}d", ret);

       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   > **NOTE**
   >
   > In the callback functions, pay attention to multi-thread synchronization for operations on the data queue.

4. (Optional) Call **OH_VideoDecoder_SetDecryptionConfig** to set the decryption configuration. Call this API after obtaining the DRM information and completing the DRM license request, but before calling **Prepare()**. For details about how to obtain such information, see step 4 in [Media Data Demultiplexing](audio-video-demuxer.md).  In buffer mode, the DRM decryption capability supports only non-secure video channels. For details about DRM APIs, see [DRM](../../reference/apis-drm-kit/capi-drm.md).

   Add the header files.

   ```c++
   #include <multimedia/drm_framework/native_mediakeysystem.h>
   #include <multimedia/drm_framework/native_mediakeysession.h>
   #include <multimedia/drm_framework/native_drm_err.h>
   #include <multimedia/drm_framework/native_drm_common.h>
   ```

   Link the dynamic libraries in the CMake script.

   ```cmake
   target_link_libraries(sample PUBLIC libnative_drm.so)
   ```

   The sample code is as follows.

   ```c++
   // Create the DRM system specified by the DRM information. This example uses "com.clearplay.drm".
   MediaKeySystem *system = nullptr;
   int32_t ret = OH_MediaKeySystem_Create("com.clearplay.drm", &system);
   if (system == nullptr) {
       printf("create media key system failed");
       return;
   }

   // Create a decryption session.
   // For a non-secure video path, create a MediaKeySession with protection level CONTENT_PROTECTION_LEVEL_SW_CRYPTO or higher.
   MediaKeySession *session = nullptr;
   DRM_ContentProtectionLevel contentProtectionLevel = CONTENT_PROTECTION_LEVEL_SW_CRYPTO;
   ret = OH_MediaKeySystem_CreateMediaKeySession(system, &contentProtectionLevel, &session);
   if (ret != DRM_ERR_OK) {
       // If creation fails, check the DRM API reference and logs.
       printf("create media key session failed.");
       return;
   }
   if (session == nullptr) {
       printf("media key session is nullptr.");
       return;
   }
   // Obtain a license request, set the license response, and perform any other required license operations.
   // Configure decryption by passing the decryption session and the secure video path flag to the decoder.
   bool secureVideoPath = false;
   ret = OH_VideoDecoder_SetDecryptionConfig(decoder_, session, secureVideoPath);
   ```

5. Call **OH_VideoDecoder_Configure()** to configure the decoder.

   The procedure is the same as that in surface mode and is not described here.

   <!-- @[decoder_configure](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::Configure(const SampleInfo &sampleInfo)
   {
       // Before configuring the decoder, query its capabilities to ensure the device supports the requested parameters.
       // ...
       OH_AVFormat *format = OH_AVFormat_Create();
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "AVFormat create failed");

       OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, sampleInfo.video.videoWidth);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, sampleInfo.video.videoHeight);
       OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, sampleInfo.video.frameRate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, sampleInfo.video.pixelFormat);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ROTATION, sampleInfo.video.rotation);
       // ...
       int ret = OH_VideoDecoder_Configure(decoder_, format);
       OH_AVFormat_Destroy(format);
       format = nullptr;
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Config failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

6. Call **OH_VideoDecoder_Prepare()** to prepare the decoder.

   This API prepares data before the decoder starts running.

   <!-- @[decoder_prepare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Allocate resources for the decoder. Call Start only after Prepare succeeds.
   int32_t VideoDecoder::Prepare()
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       const int32_t ret = OH_VideoDecoder_Prepare(decoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Prepare failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

7. Call **OH_VideoDecoder_Start()** to start the decoder.

   <!-- @[decoder_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::Start()
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

       int ret = OH_VideoDecoder_Start(decoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Start failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

8. (Optional) Call **OH_VideoDecoder_SetParameter()** to set the decoder parameters.

   For details about the configurable options, see the video-specific key-value pairs in [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

   <!-- @[decoder_setparameter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::SetParameter(OH_AVFormat *format)
   {
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Parameter format is null");

       // Set the display rotation angle.
       const int32_t ret = OH_VideoDecoder_SetParameter(decoder_, format);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Set parameter failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

9. (Optional) Call **OH_AVCencInfo_SetAVBuffer()** to set the CENC information.

   The procedure is the same as that in surface mode and is not described here.

   The sample code is as follows.

   ```c++
   uint32_t keyIdLen = DRM_KEY_ID_SIZE;
   uint8_t keyId[] = {
       0xd4, 0xb2, 0x01, 0xe4, 0x61, 0xc8, 0x98, 0x96,
       0xcf, 0x05, 0x22, 0x39, 0x8d, 0x09, 0xe6, 0x28};
   uint32_t ivLen = DRM_KEY_IV_SIZE;
   uint8_t iv[] = {
       0xbf, 0x77, 0xed, 0x51, 0x81, 0xde, 0x36, 0x3e,
       0x52, 0xf7, 0x20, 0x4f, 0x72, 0x14, 0xa3, 0x95};
   uint32_t encryptedBlockCount = 0;
   uint32_t skippedBlockCount = 0;
   uint32_t firstEncryptedOffset = 0;
   uint32_t subsampleCount = 1;
   DrmSubsample subsamples[1] = { {0x10, 0x16} };
   // Create a CencInfo instance.
   OH_AVCencInfo *cencInfo = OH_AVCencInfo_Create();
   if (cencInfo == nullptr) {
       // Handle exceptions.
   }
   // Set the decryption algorithm.
   OH_AVErrCode errNo = OH_AVCencInfo_SetAlgorithm(cencInfo, DRM_ALG_CENC_AES_CTR);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   // Set KeyId and Iv.
   errNo = OH_AVCencInfo_SetKeyIdAndIv(cencInfo, keyId, keyIdLen, iv, ivLen);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   // Set the sample information.
   errNo = OH_AVCencInfo_SetSubsampleInfo(cencInfo, encryptedBlockCount, skippedBlockCount, firstEncryptedOffset,
       subsampleCount, subsamples);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   // Set the mode. KeyId, Iv, and SubSamples have been set.
   errNo = OH_AVCencInfo_SetMode(cencInfo, DRM_CENC_INFO_KEY_IV_SUBSAMPLES_SET);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   // Set CencInfo to the AVBuffer.
   errNo = OH_AVCencInfo_SetAVBuffer(cencInfo, buffer);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   // Destroy the CencInfo instance.
   errNo = OH_AVCencInfo_Destroy(cencInfo);
   if (errNo != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

10. Call **OH_VideoDecoder_PushInputBuffer()** to push the stream to the input buffer for decoding.

    The procedure is the same as that in surface mode and is not described here.

    <!-- @[decoder_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

    ```c++
    std::shared_ptr<CodecBufferInfo> bufferInfo = videoDecContext_->inputBufferQueue.Dequeue();
    std::shared_lock<std::shared_mutex> codecLock(videoDecContext_->codecMutex);
    /**
     *
     * // Example: Write data into the buffer, set its attributes, and submit it to the decoder.
     * uint8_t *addr = OH_AVBuffer_GetAddr(bufferInfo->buffer);
     * CHECK_AND_RETURN_RET_LOG(addr != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer addr is null");
     * int32_t capacity = OH_AVBuffer_GetCapacity(bufferInfo->buffer);
     * if (size > capacity) {
     *     // Handle errors.
     * }
     * memcpy(addr, frameData, size);
     * OH_AVCodecBufferAttr attrInfo;
     * attrInfo.size = size;
     * attrInfo.offset = offset;
     * attrInfo.pts = pts;
     * attrInfo.flags = flags;
     * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(bufferInfo->buffer, &attrInfo);
     * if (setBufferRet != AV_ERR_OK) {
     *     // Handle errors.
     * }
     *
     */
    // ...
    // Submit the buffer to the decoder input queue.
    ret = videoDecoder_->PushInputBuffer(*bufferInfo);
    ```

    <!-- @[decoder_push_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    // Submit the buffer containing bitstream data to the decoder input queue.
    int32_t VideoDecoder::PushInputBuffer(CodecBufferInfo &info)
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
        CHECK_AND_RETURN_RET_LOG(info.buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
        int32_t ret = OH_VideoDecoder_PushInputBuffer(decoder_, info.bufferIndex);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Push input data failed");
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

11. Call **OH_VideoDecoder_FreeOutputBuffer()** to free the output buffer.

    The following example uses these variables:

    - `bufferIndex`: Parameter passed to `OnNewOutputBuffer` that uniquely identifies the buffer.
    - `bufferAddr`: Address of the callback buffer. Call [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain the buffer's virtual address.

    <!-- @[decoder_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

    ```c++
    // Obtain the output buffer.
    std::shared_ptr<CodecBufferInfo> bufferInfo = videoDecContext_->outputBufferQueue.Dequeue();
    std::shared_lock<std::shared_mutex> codecLock(videoDecContext_->codecMutex);
    // Render, save, or release the output as needed.
    ```

    Release the output buffer:

    <!-- @[decoder_free_output](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

    ```c++
    int32_t VideoDecoder::FreeOutputBuffer(const CodecBufferInfo &info)
    {
        CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");

        const int32_t ret = OH_VideoDecoder_FreeOutputBuffer(decoder_, info.bufferIndex);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Free output buffer failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Save the output buffer data:

    <!-- @[decoder_outputFile](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoPresentation.cpp)-->

    ```c++
    if (outputFile_ == nullptr) {
        const auto time = std::chrono::duration_cast<std::chrono::microseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        if (info.output.outputFilePath.empty()) {
            info.output.outputFilePath = "/data/storage/el2/base/haps/entry/files/VideoDecoderOut_"s +
                ToString(pixelFormat) + "_" + std::to_string(info.video.videoWidth) + "_" +
                std::to_string(info.video.videoHeight) + "_" + std::to_string(time) + ".yuv";
        }
        dumpStarted_ = std::chrono::steady_clock::now();
        outputFile_ = std::make_unique<std::ofstream>(info.output.outputFilePath,
            std::ios::out | std::ios::binary | std::ios::trunc);
        dumpSession_.Open(info.output.outputFilePath, "sessionId=" + info.output.sessionId +
            "\nmime=" + info.video.videoCodecMime +
            "\nmaxMiB=" + std::to_string(info.output.dumpMaxMiB) +
            "\nmaxSeconds=" + std::to_string(info.output.dumpMaxSeconds));
        if (!outputFile_->is_open()) {
            dumpSession_.Stop("open_failed");
            info.output.enableVideoDump = false;
            outputFile_ = nullptr;
            AVCODEC_SAMPLE_LOGE("Output file open failed");
            return;
        }
        // ...
    }
    ```

    Image buffers from a hardware decoder contain padding to satisfy hardware memory alignment requirements. Obtain the width, height, strides, and pixel format to save or process the decoded output correctly.

    presenting the image layout of **width**, **height**, **wStride**, and **hStride**.

    - **OH_MD_KEY_VIDEO_PIC_WIDTH** corresponds to **width**.
    - **OH_MD_KEY_VIDEO_PIC_HEIGHT** corresponds to **height**.
    - `OH_MD_KEY_VIDEO_STRIDE` specifies `widthStride`.
    - `OH_MD_KEY_VIDEO_SLICE_HEIGHT` specifies `heightStride`.

     To obtain `width`, `height`, `widthStride`, and `heightStride`, see step 3 (registering callbacks with `OH_VideoDecoder_RegisterCallback()`) in [Buffer Mode](#buffer-mode).

    ![copy by line](figures/copy-by-line-decoder.png)

    <!-- @[decoder_save_file_YUV420](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoPresentation.cpp)-->

    ```c++
    void Player::WriteOutputFileWithStrideYUV420SP(uint8_t *bufferAddr)
    {
        CHECK_AND_RETURN_LOG(bufferAddr != nullptr, "Buffer is nullptr");
        const auto &info = sampleInfo_;
        const int32_t videoWidth = videoDecContext_->width *
            (IsTenBitOutput(info, videoDecContext_.get()) ? TEN_BIT_OUTPUT_BYTES_PER_COMPONENT : 1);
        const int32_t stride = videoDecContext_->widthStride;
        for (int32_t row = 0; row < videoDecContext_->height; row++) {
            outputFile_->write(reinterpret_cast<char *>(bufferAddr), videoWidth);
            bufferAddr += stride;
        }
        bufferAddr += (videoDecContext_->heightStride - videoDecContext_->height) * stride;
        for (int32_t row = 0; row < videoDecContext_->height / YUV420_SAMPLE_RATIO; row++) {
            outputFile_->write(reinterpret_cast<char *>(bufferAddr), videoWidth);
            bufferAddr += stride;
        }
    }
    ```

> **NOTE**
>
> The preceding example supports 8-bit NV12/NV21 and 10-bit HEVC Main10. The Y component uses one byte per pixel in 8-bit NV12/NV21 and two bytes per pixel in 10-bit HEVC Main10.

The subsequent processes (including refreshing, resetting, stopping, and destroying the decoder) are the same as those in surface mode. For details, see steps 13–16 in [Surface Mode](#surface-mode).

## Precautions

1. After a flush, reset, or stop operation, resend the SPS/PPS parameter sets when calling **OH_VideoDecoder_Start** to restart decoding. For an example, see step 13, calling **OH_VideoDecoder_Flush()**, in [Surface Mode](#surface-mode).
2. Call **Flush**, **Reset**, **Stop**, and **Destroy** from a non-callback thread. These APIs block until all triggered callbacks have completed, and then return the execution result.
3. Hardware decoder resources are limited. Call **OH_VideoDecoder_Destroy** to destroy each decoder instance and release its resources when it is no longer needed.
4. Video decoding input streams support only the AnnexB format. All slices of the same frame must be submitted to the decoder together.
5. Calling **Flush**, **Reset**, or **Stop** causes the system to reclaim OH_AVBuffer instances. Do not continue to operate on OH_AVBuffer instances obtained through earlier callbacks.
6. DRM decryption supports both secure and non-secure video paths in surface mode, but only non-secure video paths in buffer mode.
7. In buffer mode, after obtaining an OH_AVBuffer through **OH_AVCodecOnNewOutputBuffer**, call **OH_VideoDecoder_FreeOutputBuffer** to release it so that the system can write subsequent decoded data to the corresponding location. If you call **OH_AVBuffer_GetNativeBuffer** to obtain an OH_NativeBuffer whose lifetime extends beyond that of the current OH_AVBuffer, copy the data manually and manage the lifetime of the newly created OH_NativeBuffer to ensure that it is used and released correctly.
<!--RP6--><!--RP6End-->

<!--RP5--><!--RP5End-->

## Supported Video Decoding Capabilities

| Capability | Description |
| --- | --- |
| Dynamic resolution switching | Only hardware decoders support changes to the input stream resolution. A resolution change triggers the **OnStreamChanged()** callback registered through **OH_VideoDecoder_RegisterCallback**.<br>For details, see step 3 in surface mode or step 3 in buffer mode. |
| Dynamic surface switching | Call **OH_VideoDecoder_SetSurface** to switch the OHNativeWindow dynamically. This capability is available only in surface mode.<br>For details, see step 6 in surface mode. |
| Low-latency decoding | Call **OH_VideoDecoder_Configure** to set the low-latency key.<br>For details, see step 5 in surface mode or step 5 in buffer mode. |
