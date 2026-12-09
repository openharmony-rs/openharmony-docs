---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes the core process and state machine interactions for asynchronous video encoding, with Surface and Buffer input modes to compress raw video into H.264 and H.265 bitstreams from sources such as cameras and screen capture."
keywords: [video encoding, asynchronous mode, Surface mode, Buffer mode, state machine, H.264, NativeWindow]
doctype: guide
status: active
---

# Asynchronous Video Encoding

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=708cc01c75fd26ae88f27fb1ee3bcf490cbc86b6 translatedAt=2026-12-07T07:46:13.150Z nl=1 -->

Video encoding is an important process in multimedia processing. It compresses uncompressed video data into video bitstreams to reduce the size of raw video data for storage or transmission. Video encoding supports synchronous mode and asynchronous mode. The main difference between the two modes lies in whether buffers are obtained synchronously or asynchronously. You can choose the API calling mode that best suits your service requirements.

This topic describes the video encoding process in asynchronous mode. For synchronous mode, see [Synchronous Video Encoding](synchronous-video-encoding.md). Depending on how raw data is provided, the encoder supports Surface and Buffer input modes for different scenarios.

- Surface mode

  The encoder obtains input data through [NativeWindow](../../reference/apis-arkgraphics2d/capi-nativewindow-nativewindow.md). This mode can be connected to other modules, such as the camera module. It applies to encoding scenarios that directly connect to data sources such as cameras and screen recording.

- Buffer mode

  The encoder obtains input data through preallocated shared memory. You need to copy raw video data to the preallocated shared memory. This mode applies to scenarios where raw video data in files or memory needs to be encoded.

| Difference| Surface Mode| Buffer Mode|
| ----------- | ------------------ | ---------------------------------------- |
| Configuration| Before calling **OH_VideoEncoder_Prepare**, you must call **OH_VideoEncoder_GetSurface** to obtain OHNativeWindow for transferring video data.| - |
| Data input| Input frames are obtained through OHNativeWindow. Data is usually written directly by a producer module, such as the camera.| Shared memory buffer information is obtained through the **OnNeedInputBuffer** callback, and data is sent by calling **OH_VideoEncoder_PushInputBuffer**.|
| End of input| You must call **OH_VideoEncoder_NotifyEndOfStream** to notify the encoder that input is complete.| When encoding the last frame, set the **flags** field of the input buffer to **AVCODEC_BUFFER_FLAGS_EOS** to notify the encoder that input is complete.|

For details about the video encoding formats supported by AVCodec, see [Video Encoding](avcodec-support-formats.md#video-encoding).

## State Machine Interaction

1. Initialized state.
   - When an encoder instance is initially created, the encoder enters the Initialized state.
   - When **OH_VideoEncoder_Reset** is called in any state, the encoder can return to the Initialized state.
2. Configured state.
   - In the Initialized state, call **OH_VideoEncoder_Configure** to configure the encoder. After the configuration is successful, the encoder enters the Configured state.
3. Prepared state.
   - In the Configured state, call **OH_VideoEncoder_Prepare** to enter the Prepared state.
   - In the Executing state, call **OH_VideoEncoder_Stop** to return to the Prepared state.
4. Executing state.
   - In the Prepared state, call **OH_VideoEncoder_Start** to enter the Executing state.
   - The Executing state has three substates: Running, Flushed, and End-of-Stream.
     - Running: Call **OH_VideoEncoder_Start** to enter the Running substate.
     - Flushed: Call **OH_VideoEncoder_Flush** to enter the Flushed substate.
     - End-of-Stream: When the encoder receives an input buffer whose **flags** field is **AVCODEC_BUFFER_FLAGS_EOS** in [OH_AVCodecBufferFlags](../../reference/apis-avcodec-kit/capi-native-avbuffer-info-h.md#oh_avcodecbufferflags), or when **OH_VideoEncoder_NotifyEndOfStream** is called, the encoder enters the End-of-Stream substate. In this state, the encoder does not accept new inputs, but continues to generate outputs until the tail frame is output.
5. Error state.
   - In rare cases, the encoder enters the Error state when an exception occurs. An API returns an error code or an exception is reported through the **OH_AVCodecOnError** callback.
   - In the Error state, call **OH_VideoEncoder_Reset** to return to the Initialized state, or call **OH_VideoEncoder_Destroy** to enter the final Released state.
6. Released state.
   - After using the encoder, you must call **OH_VideoEncoder_Destroy** to destroy the encoder instance and switch the encoder to the Released state.

**Figure 1** State machine interaction

![Invoking relationship of state](figures/state-invocation.png)

## How to Develop

Read [native_avcodec_videoencoder.h](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md) for the API reference.

**Figure 2** Video encoding call relationship

- The dotted line indicates an optional operation.

- The solid line indicates a mandatory operation.

![Call relationship of video encoding](figures/video-encode.png)

### Linking the Dynamic Libraries in the CMake Script

```cmake
target_link_libraries(sample PUBLIC libnative_media_codecbase.so)
target_link_libraries(sample PUBLIC libnative_media_core.so)
target_link_libraries(sample PUBLIC libnative_media_venc.so)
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
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <native_window/external_window.h>
   ```

2. Define the information about the encoder callback buffer.

   <!-- @[codec_buffer_info](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_buffer.h) -->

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

3. Define the input and output queue for encoding.

   ```c++
   // Callback input and output buffer queues.
   class CodecBufferQueue {
   public:
       // Queue the callback buffer information.
       void Enqueue(const std::shared_ptr<CodecBufferInfo> bufferInfo)
       {
           std::unique_lock<std::mutex> lock(mutex_);
           // The queue shares buffer descriptors without taking ownership of OH_AVBuffer. Consumers must return bufferIndex to the codec that owns it.
           bufferQueue_.push(bufferInfo);
           cond_.notify_all();
       }

       // Obtain the callback buffer information.
       std::shared_ptr<CodecBufferInfo> Dequeue(int32_t timeoutMs = 1000)
       {
           std::unique_lock<std::mutex> lock(mutex_);
           (void)cond_.wait_for(lock, std::chrono::milliseconds(timeoutMs),
               [this]() { return cancelled_ || !bufferQueue_.empty(); });
           // A null result can indicate a timeout or that the encoder is not in the Running state. Check the pipeline state to decide what to do next.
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

4. Configure global variables.

   These global variables are for reference only. They can be encapsulated into an object based on service requirements.

   ```c++
   struct CodecUserData {
       SampleInfo *sampleInfo = nullptr;
       bool isEncFirstFrame = false;

       int32_t width = 0;
       int32_t height = 0;
       int32_t widthStride = 0;
       int32_t heightStride = 0;
       // Encoder synchronization lock.
       std::shared_mutex codecMutex;
       // Encoder input queue.
       CodecBufferQueue inputBufferQueue;
       // Encoder output queue.
       CodecBufferQueue outputBufferQueue;

       void ClearQueue()
       {
           inputBufferQueue.Flush();
           outputBufferQueue.Flush();
       }
   };

   struct VideoSampleInfo {
       // Video frame width.
       int32_t videoWidth = 0;
       // Video frame height.
       int32_t videoHeight = 0;
       // Video pixel format.
       OH_AVPixelFormat pixelFormat = AV_PIXEL_FORMAT_NV12;
       // Video frame rate.
       double frameRate = 0.0;
       // Bitrate mode.
       uint32_t bitrateMode = CBR;
       // Bitrate.
       int64_t bitrate = BITRATE_10M;
       // HEVC profile.
       int32_t hevcProfile = HEVC_PROFILE_MAIN;
       // Keyframe interval, in milliseconds (ms).
       int32_t iFrameInterval = 100;
       // Graphics interface.
       OHNativeWindow *window = nullptr;
   };

   struct SampleInfo {
       VideoSampleInfo video;
   };

   // Pointer to the encoder instance.
   OH_AVCodec *encoder_ = nullptr;
   std::unique_ptr<VideoEncoder> videoEncoder_ = nullptr;
   CodecUserData *encContext_ = nullptr;
   ```

### Surface Mode

The following walks you through how to implement the entire video encoding process in surface mode and implement data rotation in asynchronous mode. In this example, surface data is input and encoded into a H.264 stream.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videoencoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avcodec_base.h>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <fstream>
   ```

2. Create an encoder instance.

   Create an encoder by name or by MIME type.

   - `mime`: Video format, such as `OH_AVCODEC_MIMETYPE_VIDEO_AVC` (H.264) or `OH_AVCODEC_MIMETYPE_VIDEO_HEVC` (H.265).
   - `isEncoder`: `true` for an encoder or `false` for a decoder.
   - `category`: Codec category. `HARDWARE` selects a hardware codec, and `SOFTWARE` selects a software codec.
   - `capability`: Pointer to the encoder capability instance.

   Option 1: Create an encoder by name.

   <!-- @[encoder_create_byname](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Create an encoder by codec name. If the application needs specific capabilities, such as a particular resolution, query the capabilities first and then use the codec name.
   OH_AVCodec *VideoEncoder::GetCodecByCategory(const char *mime, bool isEncoder, OH_AVCodecCategory category)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       CHECK_AND_RETURN_RET_LOG(isEncoder, nullptr, "Encoder capability requires isEncoder=true");
       OH_AVCapability *capability = OH_AVCodec_GetCapabilityByCategory(mime, isEncoder, category);
       CHECK_AND_RETURN_RET_LOG(capability != nullptr, nullptr, "Encoder capability is nullptr");
       const char *codecName = OH_AVCapability_GetName(capability);
       CHECK_AND_RETURN_RET_LOG(codecName != nullptr, nullptr, "Encoder codec name is nullptr");
       return OH_VideoEncoder_CreateByName(codecName);
   }
   ```

   Option 2: Create an encoder by MIME type.

   <!-- @[encoder_create_bymime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Create an encoder by MIME type. The system selects the corresponding implementation.
   OH_AVCodec *VideoEncoder::GetCodecByMime(const char *mime)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       return OH_VideoEncoder_CreateByMime(mime);
   }
   ```

3. Call **OH_VideoEncoder_RegisterCallback()** to register the callback functions.

   Register the **OH_AVCodecCallback** struct that defines the following callback function pointers:

   - `OH_AVCodecOnError`: Reports encoder errors. For error code details, see [OH_AVCodecOnError](../../reference/apis-avcodec-kit/capi-native-avcodec-base-h.md#oh_avcodeconerror).
   - `OH_AVCodecOnStreamChanged`: Triggered when the resolution of the encoder input stream changes.
   - `OH_AVCodecOnNeedInputBuffer`: This callback is not used. Submit input data through the surface you obtained.
   - `OH_AVCodecOnNewOutputBuffer`: Indicates that new encoded output is available.

   The following is an example:

   ```c++
   // Implement the encoder error callback OH_AVCodecOnError.
   void SampleCallback::OnCodecError(OH_AVCodec *codec, int32_t errorCode, void *userData)
   {
       (void)codec;
       (void)userData;
       AVCODEC_SAMPLE_LOGE("On codec error, error code: %{public}d", errorCode);
   }

   // Implement the encoder stream change callback OH_AVCodecOnStreamChanged.
   void SampleCallback::OnCodecFormatChange(OH_AVCodec *codec, OH_AVFormat *format, void *userData)
   {
       (void)codec;
       AVCODEC_SAMPLE_LOGI("On codec format change");
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Use format to obtain updated values such as video width and height.
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_WIDTH, &codecUserData->width);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_HEIGHT, &codecUserData->height);
   }

   // Implement the encoder input callback OH_AVCodecOnNeedInputBuffer.
   void SampleCallback::OnNeedInputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       // This callback is not used in Surface mode. Submit input data through the surface you obtained.
       (void)userData;
       (void)index;
       (void)buffer;
   }

   // Implement the encoder output callback OH_AVCodecOnNewOutputBuffer.
   void SampleCallback::OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Queue the output frame buffer and its index in outputBufferQueue.
       codecUserData->outputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }
   ```

   <!-- @[encoder_set_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Call OH_VideoEncoder_RegisterCallback() to register asynchronous callbacks.
   // Register the encoder error callback OH_AVCodecOnError, the stream change callback OH_AVCodecOnStreamChanged,
   // the input callback OH_AVCodecOnNeedInputBuffer, and the output callback OH_AVCodecOnNewOutputBuffer.
   int32_t VideoEncoder::SetCallback(CodecUserData *codecUserData)
   {
       int32_t ret = OH_VideoEncoder_RegisterCallback(encoder_,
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

4. (Optional) Call **OH_VideoEncoder_RegisterParameterCallback()** to register the frame-specific parameter callback function.

   For details, see [Temporally Scalable Video Coding](video-encoding-temporal-scalability.md).

   <!--RP7-->
   ```c++
   // 4.1 Implement the encoder input parameter callback OH_VideoEncoder_OnNeedInputParameter.
   static void OnNeedInputParameter(OH_AVCodec *codec, uint32_t index, OH_AVFormat *parameter, void *userData)
   {
       // Queue the input frame parameter and its index in inQueue.
       inQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, parameter));
   }

   // 4.2 Register the per-frame parameter callback.
   OH_VideoEncoder_OnNeedInputParameter inParaCb = OnNeedInputParameter;
   OH_VideoEncoder_RegisterParameterCallback(encoder_, inParaCb, nullptr); // nullptr: No userData is provided to the callback.
   ```
   <!--RP7End-->

5. Call **OH_VideoEncoder_Configure()** to configure the encoder.

   For details about the configurable options, see [Video Dedicated Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).

   For details about the parameter verification rules, see [OH_VideoEncoder_Configure()](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_configure).

   The parameter value ranges can be obtained through the capability query interface. For details, see [Obtaining Supported Codecs](obtain-supported-codecs.md).

   Currently, the following options must be configured for all supported formats: video frame width, video frame height, and video pixel format.

   <!-- @[encoder_configure](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::Configure(const SampleInfo &sampleInfo)
   {
       // Before configuring the encoder, query its capabilities to ensure the device supports the requested parameters.
       // ...
       OH_AVFormat *format = OH_AVFormat_Create();
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "AVFormat create failed");

       OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, sampleInfo.video.videoWidth);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, sampleInfo.video.videoHeight);
       OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, sampleInfo.video.frameRate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, sampleInfo.video.pixelFormat);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODE_BITRATE_MODE, sampleInfo.video.bitrateMode);
       OH_AVFormat_SetLongValue(format, OH_MD_KEY_BITRATE, sampleInfo.video.bitrate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PROFILE, sampleInfo.video.hevcProfile);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_I_FRAME_INTERVAL, sampleInfo.video.iFrameInterval);
       // ...

       int ret = OH_VideoEncoder_Configure(encoder_, format);
       OH_AVFormat_Destroy(format);
       format = nullptr;
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Config failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   > **NOTE**
   > If an optional parameter is incorrectly configured, the error code **AV_ERR_INVALID_VAL** is returned. However, **OH_VideoEncoder_Configure()** does not fail. Instead, its execution continues with the default value.

6. Obtain a surface.

   Call `OH_VideoEncoder_GetSurface()` to obtain an `OHNativeWindow` before calling `OH_VideoEncoder_Prepare()`.

   <!-- @[encoder_get_surface](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Use OHNativeWindow* to obtain the address where the producer writes data.
   int32_t VideoEncoder::GetSurface(SampleInfo &sampleInfo)
   {
       int32_t ret = OH_VideoEncoder_GetSurface(encoder_, &sampleInfo.video.window);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK && sampleInfo.video.window, AVCODEC_SAMPLE_ERR_ERROR,
           "Get surface failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   Use the `OHNativeWindow*` to obtain the address where the producer writes data. For details, see [OHNativeWindow](../../reference/apis-arkgraphics2d/capi-nativewindow.md).

7. Call **OH_VideoEncoder_Prepare()**.

   This API prepares internal resources for the encoder.

   <!-- @[encoder_prepare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Allocate resources for the encoder. Call Start only after Prepare succeeds.
   int32_t VideoEncoder::Prepare()
   {
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       const int32_t ret = OH_VideoEncoder_Prepare(encoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Prepare failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

8. Call **OH_VideoEncoder_Start()** to start the encoder.

   <!-- @[encoder_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::Start()
   {
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

       const int32_t ret = OH_VideoEncoder_Start(encoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Start failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

9. (Optional) Call **OH_VideoEncoder_SetParameter()** to dynamically configure encoder parameters during running.

   <!-- @[encoder_setparameter](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::SetParameter(OH_AVFormat *format)
   {
       // The caller creates and destroys the parameter object. This method forwards the parameters only while the encoder is running and does not retain the format pointer.
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Parameter format is null");
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       const int32_t ret = OH_VideoEncoder_SetParameter(encoder_, format);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Set parameter failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

10. Write the image to encode.

    In step 6, you configured the `OHNativeWindow*` returned by `OH_VideoEncoder_GetSurface`. The configured surface supplies input continuously, so you do not need to handle `OnNeedInputBuffer` or call `OH_VideoEncoder_PushInputBuffer` to submit data.
    <!--RP13--><!--RP13End-->

11. (Optional) Call **OH_VideoEncoder_PushInputParameter()** to notify the encoder that the frame-specific parameter configuration is complete.

    In step 4, you have registered the frame-specific parameter callback function.

    In the code snippet below, the following variables are used:

    - **index**: parameter passed by the callback function **OnNeedInputParameter**, which uniquely corresponds to the buffer.

    ```c++
    std::shared_ptr<CodecBufferInfo> bufferInfo = inQueue.Dequeue();
    std::shared_lock<std::shared_mutex> lock(codecMutex);
    if (bufferInfo == nullptr || !bufferInfo->isValid) {
        // Handle errors.
    }
    // Choose a value appropriate for the application.
    int32_t isIFrame;
    OH_AVFormat_SetIntValue(bufferInfo->parameter, OH_MD_KEY_REQUEST_I_FRAME, isIFrame);
    OH_AVErrCode ret = OH_VideoEncoder_PushInputParameter(encoder_, bufferInfo->index);
    if (ret != AV_ERR_OK) {
        // Handle errors.
    }
    ```

12. Call **OH_VideoEncoder_NotifyEndOfStream()** to notify the encoder of EOS.

    <!-- @[encoder_notify_end_of_stream](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    // In Surface mode, use only this API to signal the end of the input stream to the video encoder.
    // Unlike in Buffer mode, do not set the flag to AVCODEC_BUFFER_FLAGS_EOS and call OH_VideoEncoder_PushInputBuffer to signal the end of input.
    int32_t VideoEncoder::NotifyEndOfStream()
    {
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

        int32_t ret = OH_VideoEncoder_NotifyEndOfStream(encoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Notify end of stream failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

13. Call **OH_VideoEncoder_FreeOutputBuffer()** to release encoded frames.

    In the following example, the member variables of **bufferInfo** are as follows:

    - `bufferIndex`: Parameter passed to `OnNewOutputBuffer` that uniquely identifies the buffer.
    - `buffer`: Parameter passed to `OnNewOutputBuffer`. Call [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain a pointer to shared memory.
    - `attr`: Buffer attributes: input size (`size`), offset (`offset`), timestamp (`pts`), and buffer flags (`flags`).

    Encoder output frame loop:

    <!-- @[encoder_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/output/video/RecorderVideoOutput.cpp) -->

    ```c++
    // Obtain the output buffer.
    std::shared_ptr<CodecBufferInfo> bufferInfo = encContext_->outputBufferQueue.Dequeue();
    // Save or release the output as needed.
    // Example: Write the encoded frame buffer to the corresponding output file.
    // outputFile->write(reinterpret_cast<char *>(OH_AVBuffer_GetAddr(bufferInfo->buffer)), bufferInfo->attr.size);
    ```

    Release the buffer:
    <!-- @[encoder_free_output](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    int32_t VideoEncoder::FreeOutputBuffer(const CodecBufferInfo &info)
    {
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

        int32_t ret = OH_VideoEncoder_FreeOutputBuffer(encoder_, info.bufferIndex);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Free output data failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > This example passes the encoded frame buffer to the muxer. To write encoded frames directly to an output file, call [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain a pointer to the shared memory.

14. (Optional) Call **OH_VideoEncoder_Flush()** to refresh the encoder.

    After **OH_VideoEncoder_Flush** is called, the encoder remains in the Running state, but the input and output data and parameter set (such as the H.264 PPS/SPS) buffered in the encoder are cleared.

    To continue encoding, you must call **OH_VideoEncoder_Start** again.

    <!-- @[encoder_flush](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    int32_t VideoEncoder::Flush()
    {
        // Flush invalidates buffer indices obtained through callbacks or synchronous queries. Stop accessing these buffers before flushing.
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
        const int32_t ret = OH_VideoEncoder_Flush(encoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Flush failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h) -->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume encoding, start the encoder as described in step 8 of [Surface Mode](#surface-mode).

15. (Optional) Call **OH_VideoEncoder_Reset()** to reset the encoder.

    After **OH_VideoEncoder_Reset** is called, the encoder returns to the initialized state. To continue encoding, you must call **OH_VideoEncoder_Configure** and then **OH_VideoEncoder_Prepare**.

    <!-- @[encoder_reset](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    int32_t VideoEncoder::Reset()
    {
        // Reset discards the current configuration and cached data and returns the encoder to the initial state. Unlike Flush, Reset does not let you resume encoding directly.
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
        const int32_t ret = OH_VideoEncoder_Reset(encoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Reset failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h) -->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume encoding, configure and start the encoder as described in steps 5 through 8 of [Surface Mode](#surface-mode).

16. (Optional) Call **OH_VideoEncoder_Stop()** to stop the encoder.

    After `OH_VideoEncoder_Stop` is called, the encoder retains its instance and releases its input and output buffers. Call `OH_VideoEncoder_Start` directly to resume encoding.

    <!-- @[encoder_stop](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    int32_t VideoEncoder::Stop()
    {
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
        const int32_t ret = OH_VideoEncoder_Stop(encoder_);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Stop failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    Clear the input and output buffers:

    <!-- @[buffer_clean](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/common/codec_user_data.h) -->

    ```c++
    void ClearQueue()
    {
        inputBufferQueue.Flush();
        outputBufferQueue.Flush();
    }
    ```

    To resume encoding, start the encoder as described in step 8 of [Surface Mode](#surface-mode).

17. Call **OH_VideoEncoder_Destroy()** to destroy the encoder instance and release resources.

    <!-- @[recorder_release](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/core/RecorderRelease.cpp) -->

    ```c++
    void Recorder::ReleaseVideoEncoder()
    {
        // Release the Receiver only after the camera stops supplying frames and the video input thread exits.
        frameReceiver_.reset();
        // ...
        if (videoEncoder_ != nullptr) {
            if (encContext_ != nullptr) {
                // Callbacks only borrow the context. Reject late callbacks before destroying the codec and context.
                encContext_->isDestroyed.store(true);
                // Clear the callback queue and acquire the write lock before releasing codec buffers.
                std::unique_lock<std::shared_mutex> codecLock(encContext_->codecMutex);
                encContext_->ClearQueue();
            }
            // The codec can still access its output surface until it is destroyed. Release the codec before releasing the application's window reference.
            const int32_t ret = videoEncoder_->Release();
            if (ret != AVCODEC_SAMPLE_ERR_OK) {
                releaseResult_ = ret;
                failure_.Record("recorder.video.destroy", ret, "Destroy video encoder failed");
            }
            videoEncoder_.reset();
            if (sampleInfo_.video.window != nullptr) {
                OH_NativeWindow_DestroyNativeWindow(sampleInfo_.video.window);
                sampleInfo_.video.window = nullptr;
            }
        }
    }
    ```

    <!-- @[encoder_destroy](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    // Call OH_VideoEncoder_Destroy to destroy the encoder and release resources.
    int32_t VideoEncoder::Release()
    {
        if (encoder_ != nullptr) {
            // Destroy is the final release of the encoder handle. Set it to null immediately so later calls do not use the invalid handle.
            const int32_t ret = OH_VideoEncoder_Destroy(encoder_);
            encoder_ = nullptr;
            CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Destroy failed, ret: %{public}d", ret);
        }
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > 1. This API cannot be called in the callback function.
    > 2. After this step, set `encoder_` to `nullptr` to avoid errors caused by a dangling pointer.

### Buffer Mode

The following example shows the complete video encoding workflow and asynchronous buffer handling in Buffer mode. It encodes YUV video data as H.264.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videoencoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avcodec_base.h>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <fstream>
   ```

2. Create an encoder instance.

   The procedure is the same as that in surface mode and is not described here.

   Option 1: Create an encoder by name.

   <!-- @[encoder_create_byname](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Create an encoder by codec name. If the application needs specific capabilities, such as a particular resolution, query the capabilities first and then use the codec name.
   OH_AVCodec *VideoEncoder::GetCodecByCategory(const char *mime, bool isEncoder, OH_AVCodecCategory category)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       CHECK_AND_RETURN_RET_LOG(isEncoder, nullptr, "Encoder capability requires isEncoder=true");
       OH_AVCapability *capability = OH_AVCodec_GetCapabilityByCategory(mime, isEncoder, category);
       CHECK_AND_RETURN_RET_LOG(capability != nullptr, nullptr, "Encoder capability is nullptr");
       const char *codecName = OH_AVCapability_GetName(capability);
       CHECK_AND_RETURN_RET_LOG(codecName != nullptr, nullptr, "Encoder codec name is nullptr");
       return OH_VideoEncoder_CreateByName(codecName);
   }
   ```

   Option 2: Create an encoder by MIME type.

   <!-- @[encoder_create_bymime](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Create an encoder by MIME type. The system selects the corresponding implementation.
   OH_AVCodec *VideoEncoder::GetCodecByMime(const char *mime)
   {
       CHECK_AND_RETURN_RET_LOG(mime != nullptr, nullptr, "Codec mime is nullptr");
       return OH_VideoEncoder_CreateByMime(mime);
   }
   ```

3. Call **OH_VideoEncoder_RegisterCallback()** to register the callback functions.

   Register the **OH_AVCodecCallback** struct that defines the following callback function pointers:
   - `OH_AVCodecOnError`: Reports encoder errors. For error code details, see [OH_AVCodecOnError](../../reference/apis-avcodec-kit/capi-native-avcodec-base-h.md#oh_avcodeconerror).
   - `OH_AVCodecOnStreamChanged`: Triggered when the resolution of the encoder input stream changes.
   - `OH_AVCodecOnNeedInputBuffer`: Indicates that the encoder is ready to receive YUV or RGB data.
   - `OH_AVCodecOnNewOutputBuffer`: Indicates that new encoded output is available.

   You need to process the callback functions to ensure that the encoder runs properly.

   ```c++
   // Implement the encoder error callback OH_AVCodecOnError.
   void SampleCallback::OnCodecError(OH_AVCodec *codec, int32_t errorCode, void *userData)
   {
       (void)codec;
       (void)userData;
       AVCODEC_SAMPLE_LOGE("On codec error, error code: %{public}d", errorCode);
   }

   // Implement the encoder stream change callback OH_AVCodecOnStreamChanged.
   void SampleCallback::OnCodecFormatChange(OH_AVCodec *codec, OH_AVFormat *format, void *userData)
   {
       // This callback is not used in Buffer mode.
       (void)codec;
       (void)format;
       (void)userData;
   }

   // Implement the encoder input callback OH_AVCodecOnNeedInputBuffer.
   void SampleCallback::OnNeedInputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // For the first frame, read the width, height, and strides from the encoder input description.
       if (codecUserData->isEncFirstFrame) {
           OH_AVFormat *format = OH_VideoEncoder_GetInputDescription(codec);
           if (format != nullptr) {
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_WIDTH, &codecUserData->width);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PIC_HEIGHT, &codecUserData->height);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_STRIDE, &codecUserData->widthStride);
               OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_SLICE_HEIGHT, &codecUserData->heightStride);
               OH_AVFormat_Destroy(format);
           }
           codecUserData->isEncFirstFrame = false;
       }

       // Queue the input frame buffer and its index in inputBufferQueue.
       codecUserData->inputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }

   // Implement the encoder output callback OH_AVCodecOnNewOutputBuffer.
   void SampleCallback::OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       auto *codecUserData = static_cast<CodecUserData *>(userData);

       // Queue the output frame buffer and its index in outputBufferQueue.
       codecUserData->outputBufferQueue.Enqueue(std::make_shared<CodecBufferInfo>(index, buffer));
   }
   ```

   <!-- @[encoder_set_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Call OH_VideoEncoder_RegisterCallback() to register asynchronous callbacks.
   // Register the encoder error callback OH_AVCodecOnError, the stream change callback OH_AVCodecOnStreamChanged,
   // the input callback OH_AVCodecOnNeedInputBuffer, and the output callback OH_AVCodecOnNewOutputBuffer.
   int32_t VideoEncoder::SetCallback(CodecUserData *codecUserData)
   {
       int32_t ret = OH_VideoEncoder_RegisterCallback(encoder_,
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

4. Call **OH_VideoEncoder_Configure()** to configure the encoder.

   The procedure is the same as that in surface mode and is not described here.

   <!-- @[encoder_configure](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::Configure(const SampleInfo &sampleInfo)
   {
       // Before configuring the encoder, query its capabilities to ensure the device supports the requested parameters.
       // ...
       OH_AVFormat *format = OH_AVFormat_Create();
       CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "AVFormat create failed");

       OH_AVFormat_SetIntValue(format, OH_MD_KEY_WIDTH, sampleInfo.video.videoWidth);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_HEIGHT, sampleInfo.video.videoHeight);
       OH_AVFormat_SetDoubleValue(format, OH_MD_KEY_FRAME_RATE, sampleInfo.video.frameRate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PIXEL_FORMAT, sampleInfo.video.pixelFormat);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODE_BITRATE_MODE, sampleInfo.video.bitrateMode);
       OH_AVFormat_SetLongValue(format, OH_MD_KEY_BITRATE, sampleInfo.video.bitrate);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_PROFILE, sampleInfo.video.hevcProfile);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_I_FRAME_INTERVAL, sampleInfo.video.iFrameInterval);
       // ...

       int ret = OH_VideoEncoder_Configure(encoder_, format);
       OH_AVFormat_Destroy(format);
       format = nullptr;
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Config failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

5. Call **OH_VideoEncoder_Prepare()**.

   The procedure is the same as that in surface mode and is not described here.

   <!-- @[encoder_prepare](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Allocate resources for the encoder. Call Start only after Prepare succeeds.
   int32_t VideoEncoder::Prepare()
   {
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       const int32_t ret = OH_VideoEncoder_Prepare(encoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Prepare failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

6. Call **OH_VideoEncoder_Start()** to start the encoder.

   Callbacks start responding to events after the encoder starts.

   <!-- @[encoder_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::Start()
   {
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

       const int32_t ret = OH_VideoEncoder_Start(encoder_);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Start failed, ret: %{public}d", ret);
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

7. (Optional) Dynamically configure encoder parameters during running.

   <!--RP11-->
   ```c++
   auto format = std::shared_ptr<OH_AVFormat>(OH_AVFormat_Create(), OH_AVFormat_Destroy);
   if (format == nullptr) {
       // Handle errors.
   }
   // Support dynamic requests for IDR frames.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_REQUEST_I_FRAME, true);
   OH_AVErrCode ret = OH_VideoEncoder_SetParameter(encoder_, format.get());
   if (ret != AV_ERR_OK) {
       // Handle errors.
   }
   ```
   <!--RP11End-->

8. Call **OH_VideoEncoder_PushInputBuffer()** to push the image to the input queue for encoding.

   Submit the buffer to the encoder input queue. The following example uses these variables:

   - `info`: Buffer information, including input size (`size`), offset (`offset`), timestamp (`pts`), and buffer flags (`flags`).

   The member variables of **bufferInfo** are as follows:

   - `buffer`: Parameter passed to `OnNeedInputBuffer`. Call [OH_AVBuffer_GetAddr](../../reference/apis-avcodec-kit/capi-native-avbuffer-h.md#oh_avbuffer_getaddr) to obtain a pointer to shared memory.
   - `bufferIndex`: Parameter passed to `OnNeedInputBuffer` that uniquely identifies the buffer.

   <!-- @[recorder_video_buffer_input_async](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/input/video/RecorderVideoInput.cpp) -->

   ```c++
   // In asynchronous mode, consume only the buffer and index queued by OnNeedInputBuffer. Do not call the Query or Get APIs.
   const auto bufferInfo = encContext_->inputBufferQueue.Dequeue(INPUT_WAIT_MS);
   if (bufferInfo == nullptr || bufferInfo->buffer == nullptr) {
       continue;
   }
   /**
    * // Example: Read input file data into the buffer, set its attributes, and submit it to the encoder.
    * // Configure the input file.
    * std::string_view inputFilePath = "/*yourpath*.yuv";
    * std::unique_ptr<std::ifstream> inputFile = std::make_unique<std::ifstream>();
    * if (inputFile != nullptr) {
    *     inputFile->open(inputFilePath.data(), std::ios::in | std::ios::binary);
    * }
    *
    * // Write data into the buffer, set its attributes, and submit it to the encoder.
    * int32_t frameSize = 0;
    * if (widthStride == width && heightStride == height) {
    *     frameSize = width * height * 3 / 2; // Calculate the frame size for the NV12 pixel format.
    *     int32_t capacity = OH_AVBuffer_GetCapacity(bufferInfo->buffer);
    *     if (frameSize > capacity) {
    *         // Handle errors.
    *     }
    *     // Read the frame length from the file stream, then write the data to encode into the buffer at the corresponding index.
    *     uint8_t *addr = OH_AVBuffer_GetAddr(bufferInfo->buffer);
    *     if (addr == nullptr) {
    *        // Handle errors.
    *     }
    *     if (inputFile != nullptr && inputFile->is_open()) {
    *        inputFile->read(reinterpret_cast<char *>(addr), frameSize);
    *     }
    * } else {
    *     // Align the data to the stride if it differs from the width.
    * }
    * // Set the buffer information.
    * OH_AVCodecBufferAttr info;
    * info.size = frameSize;
    * info.offset = 0;
    * // Unlike in Surface mode, the application must set pts based on the expected display time, for example, frame count * 1000000 / frameRate.
    * info.pts = 0;
    * // Initialize flags explicitly, for example to 0 for a regular frame, to avoid accidentally setting AVCODEC_BUFFER_FLAGS_EOS.
    * info.flags = 0;
    * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(bufferInfo->buffer, &info);
    * if (setBufferRet != AV_ERR_OK) {
    *     // Handle errors.
    * }
    * // Set the per-frame buffer information.
    * // Choose a value appropriate for the application.
    * int32_t isIFrame;
    * auto parameter =
    *     std::shared_ptr<OH_AVFormat>(OH_AVBuffer_GetParameter(bufferInfo->buffer), OH_AVFormat_Destroy);
    * if (parameter == nullptr) {
    *     // Handle errors.
    * }
    * OH_AVFormat_SetIntValue(parameter.get(), OH_MD_KEY_REQUEST_I_FRAME, isIFrame);
    * OH_AVErrCode parameterRet = OH_AVBuffer_SetParameter(bufferInfo->buffer, parameter.get());
    * if (parameterRet != AV_ERR_OK) {
    *     // Handle errors.
    * }
    */
   ```

   <!-- @[encoder_push_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Submit the buffer containing image data to the encoder input queue.
   int32_t VideoEncoder::PushInputBuffer(CodecBufferInfo &info)
   {
       // The buffer returned by GetInputBuffer is valid only until it is returned to the codec. Do not pass a null pointer to OH_AVBuffer_SetBufferAttr.
       CHECK_AND_RETURN_RET_LOG(info.buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

       int32_t ret = OH_AVBuffer_SetBufferAttr(info.buffer, &info.attr);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Set avbuffer attr failed");
       ret = OH_VideoEncoder_PushInputBuffer(encoder_, info.bufferIndex);
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR, "Push input data failed");
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```

   Stride alignment is used to skip padding in image memory. Memory layout varies by pixel format, so adapt the handling to the image format.

   presenting the image layout of **width**, **height**, **wStride**, and **hStride**.

   - **OH_MD_KEY_WIDTH** corresponds to **width**.
   - **OH_MD_KEY_HEIGHT** corresponds to **height**.
   - **OH_MD_KEY_VIDEO_STRIDE** corresponds to **wStride**.
   - **OH_MD_KEY_VIDEO_SLICE_HEIGHT** corresponds to **hStride**.

   **Figure 3** NV12 image layout

   ![copy by line](figures/copy-by-line-encoder.png)

   Add the header files.

   ```c++
   #include <string.h>
   ```

   The sample code is as follows:

   ```c++
   struct Rect   // Set the width and height of the source memory region.
   {
       int32_t width;
       int32_t height;
   };

   struct DstRect // Obtain the width and height strides of the destination memory region using OH_VideoEncoder_GetInputDescription.
   {
       int32_t wStride;
       int32_t hStride;
   };

   struct SrcRect // Set the width and height strides of the source memory region.
   {
       int32_t wStride;
       int32_t hStride;
   };

   Rect rect = {320, 240};
   DstRect dstRect = {320, 256};
   SrcRect srcRect = {320, 250};
   uint8_t* dst = new uint8_t[dstRect.hStride * dstRect.wStride * 3 / 2]; // Pointer to the destination memory region.
   uint8_t* src = new uint8_t[srcRect.hStride * srcRect.wStride * 3 / 2]; // Pointer to the source memory region.
   uint8_t* dstTemp = dst;
   uint8_t* srcTemp = src;
   rect.height = ((rect.height + 1) / 2) * 2; // Ensure height is even.
   rect.width = ((rect.width + 1) / 2) * 2; // Ensure width is even.

   // Y: Copy the Y plane from the source to the destination.
   for (int32_t i = 0; i < rect.height; ++i) {
       // Copy one row from the source to the destination.
       memcpy(dstTemp, srcTemp, rect.width);
       // Advance both pointers by one wStride to copy the next row.
       dstTemp += dstRect.wStride;
       srcTemp += srcRect.wStride;
   }
   // Padding.
   // Advance both pointers by one padding length.
   dstTemp += (dstRect.hStride - rect.height) * dstRect.wStride;
   srcTemp += (srcRect.hStride - rect.height) * srcRect.wStride;
   rect.height >>= 1;
   // UV: Copy the UV plane from the source to the destination.
   for (int32_t i = 0; i < rect.height; ++i) {
       memcpy(dstTemp, srcTemp, rect.width);
       dstTemp += dstRect.wStride;
       srcTemp += srcRect.wStride;
   }

   delete[] dst;
   dst = nullptr;
   delete[] src;
   src = nullptr;
   ```

   For hardware encoding, copy the width- and height-aligned image data into the `AVBuffer` from the input callback before submitting it.

   Obtain the width, height, strides, and pixel format to ensure the encoder processes the input correctly.

   For details, see step 3 in [Buffer Mode](#buffer-mode).

   The following figures show the layout of common image formats.

   **Figure 4** YUVI420

   ![copy by line](figures/copy-yuv-encoder.png)

   **Figure 5** RGBA1010102

   ![copy by line](figures/copy-rgb-encoder.png)

9. Notify the encoder of EOS.

   When submitting the last frame to the encoder input queue, set the flag in `info` to `AVCODEC_BUFFER_FLAGS_EOS` to signal the end of input.

   The following example uses this member of `info`:

   `attr`: Buffer attributes: input size (`size`), offset (`offset`), timestamp (`pts`), and buffer flags (`flags`).

   <!-- @[recorder_video_buffer_eos_async](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/input/video/RecorderVideoInput.cpp) -->

   ```c++
   int32_t Recorder::SendBufferVideoEndOfStreamAsync()
   {
       const auto input = encContext_->inputBufferQueue.Dequeue(DRAIN_WAIT_MS);
       if (input == nullptr || input->buffer == nullptr) {
           return AVCODEC_SAMPLE_ERR_ERROR;
       }
       // Set the buffer information and the AVCODEC_BUFFER_FLAGS_EOS flag.
       CodecBufferInfo info = *input;
       info.attr.size = 0;
       info.attr.offset = 0;
       // Unlike in Surface mode, the application must set pts based on the expected display time, for example, frame count * 1000000 / frameRate.
       info.attr.pts = lastVideoInputPtsUs_;
       info.attr.flags = AVCODEC_BUFFER_FLAGS_EOS;
       return videoEncoder_->PushInputBuffer(info);
   }
   ```

10. Call **OH_VideoEncoder_FreeOutputBuffer()** to release encoded frames.

    The procedure is the same as that in surface mode and is not described here.

    <!-- @[encoder_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/output/video/RecorderVideoOutput.cpp) -->

    ```c++
    // Obtain the output buffer.
    std::shared_ptr<CodecBufferInfo> bufferInfo = encContext_->outputBufferQueue.Dequeue();
    // Save or release the output as needed.
    // Example: Write the encoded frame buffer to the corresponding output file.
    // outputFile->write(reinterpret_cast<char *>(OH_AVBuffer_GetAddr(bufferInfo->buffer)), bufferInfo->attr.size);
    ```

    Release the buffer:
    <!-- @[encoder_free_output](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

    ```c++
    int32_t VideoEncoder::FreeOutputBuffer(const CodecBufferInfo &info)
    {
        CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");

        int32_t ret = OH_VideoEncoder_FreeOutputBuffer(encoder_, info.bufferIndex);
        CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
            "Free output data failed, ret: %{public}d", ret);
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

The subsequent processes (including refreshing, resetting, stopping, and destroying the encoder) are the same as those in surface mode. For details, see steps 14-17 in [Surface Mode](#surface-mode).

## Precautions

1. Buffer mode does not support 10-bit image data.
2. Due to limited hardware encoder resources, you must call **OH_VideoEncoder_Destroy** to destroy every encoder instance and release resources when the encoder is no longer needed.
3. The Flush, Reset, Stop, and Destroy APIs must be called in a non-callback thread. When these APIs are executed, they block and wait until all triggered callbacks are complete, and then return the execution result.
4. Once Flush, Reset, or Stop is called, the system reclaims OH_AVBuffer. Do not continue to operate the OH_AVBuffer obtained through the previous callback function.
5. In buffer mode, after obtaining the pointer to an OH_AVBuffer instance through the input callback function **OH_AVCodecOnNeedInputBuffer**, you must call **OH_VideoEncoder_PushInputBuffer** to notify the system that the instance has been used. This ensures that the system can encode the data in the instance. If you obtain the OH_NativeBuffer pointer instance by calling **OH_AVBuffer_GetNativeBuffer** and the lifecycle of this instance exceeds that of the current OH_AVBuffer pointer instance, you need to manually copy the data and manage the lifecycle of the newly generated OH_NativeBuffer instance to ensure that it is correctly used and released.
<!--RP14--><!--RP14End-->

## Supported Video Encoding Capabilities

<!--RP4-->
| Capability| Description|
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| Layered encoding, LTR frame setting, and reference frame setting| For details, see [Temporally Scalable Video Coding](video-encoding-temporal-scalability.md).|
| Repeated encoding of previous frames | See `OH_MD_KEY_VIDEO_ENCODER_REPEAT_PREVIOUS_FRAME_AFTER` and `OH_MD_KEY_VIDEO_ENCODER_REPEAT_PREVIOUS_MAX_COUNT` in [Variables](../../reference/apis-avcodec-kit/capi-native-avcodec-base-h.md#variables) in native_avcodec_base.h. |
<!--RP4End-->
