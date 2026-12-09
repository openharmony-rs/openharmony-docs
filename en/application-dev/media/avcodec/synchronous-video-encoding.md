---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes synchronous video encoding by actively requesting buffers and submitting frames, with Surface and Buffer input modes for app-controlled encoder input timing."
keywords: [video encoding, synchronous mode, Surface mode, Buffer mode, active buffer requests, NV12, stride]
doctype: guide
status: active
---

# Synchronous Video Encoding

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=da1f41734b7712dc6f8b46b5a6e8490d1cb396d1 translatedAt=2026-12-07T07:46:13.150Z nl=1 -->

This topic describes synchronous video encoding. In synchronous mode, you poll for input and output buffers. Use this mode when your application needs to request buffers explicitly to submit frames. Prefer [Asynchronous Video Encoding](video-encoding.md).

Synchronous video encoding supports two input modes: Surface mode and Buffer mode. It shares the same state machine and capabilities as asynchronous video encoding. For details, see [Asynchronous Video Encoding](video-encoding.md).

Synchronous video encoding is supported since API version 20. For supported formats, see [Video Encoding](avcodec-support-formats.md#video-encoding).

## When to Use

Asynchronous mode is generally recommended for most use cases. Synchronous mode can be used if you need to actively request buffers for frame delivery.

## How to Develop

Read [VideoEncoder](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md) for the API reference.

![Call relationship of synchronous video encoding](figures/synchronous-video-encode.png)

### Linking the Dynamic Libraries in the CMake Script

```cmake
target_link_libraries(sample PUBLIC libnative_media_codecbase.so)
target_link_libraries(sample PUBLIC libnative_media_core.so)
target_link_libraries(sample PUBLIC libnative_media_venc.so)
```

> **NOTE**
>
> The word **sample** in the preceding code snippet is only an example. Use the actual project directory name.
>

### Defining the Basic Structure

The sample code provided in this section adheres to the C++17 standard and is for reference only.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videoencoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avcodec_base.h>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <multimedia/player_framework/native_averrors.h>
   #include <native_buffer/native_buffer.h>
   #include <memory>
   #include <fstream>
   #include <mutex>
   #include <shared_mutex>
   ```

2. Define global variables. The values are examples only. Query the codec capabilities for supported ranges before configuring them.

   ```c++
   struct CodecUserData {
       SampleInfo *sampleInfo = nullptr;
       bool isEncFirstFrame = false;

       int32_t inputWidthStride = 0;
       int32_t inputHeightStride = 0;
       OH_AVPixelFormat inputPixelFormat = AV_PIXEL_FORMAT_NV12;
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

The following walks you through how to implement the entire video encoding process in surface mode and implement data rotation in synchronous mode. In this example, surface data is input and encoded into a H.264 stream.

1. Create an encoder instance.

   Create an encoder by name. In the code snippet below, the following variables are used:

   - `mime`: Video format, such as `OH_AVCODEC_MIMETYPE_VIDEO_AVC` (H.264) or `OH_AVCODEC_MIMETYPE_VIDEO_HEVC` (H.265).
   - `isEncoder`: `true` for an encoder or `false` for a decoder.
   - `category`: Codec category. `HARDWARE` selects a hardware codec, and `SOFTWARE` selects a software codec.
   - `capability`: Pointer to the encoder capability instance.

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

2. Call **OH_VideoEncoder_Configure()** to configure the encoder.

   - For details about the configurable options, see [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).
   - For details about the parameter verification rules, see [OH_VideoEncoder_Configure()](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_configure).
   - The parameter value ranges can be obtained through the capability query interface. For details, see [Obtaining Supported Codecs](obtain-supported-codecs.md).

   Currently, the following options must be configured for all supported formats: video frame width, video frame height, and video pixel format.

   <!-- @[encoder_sync_mode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Configure synchronous mode.
   if (codec.codecSyncMode) {
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ENABLE_SYNC_MODE, codec.codecSyncMode);
   }
   ```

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
   >
   > 1. To enable video encoding in synchronous mode, **OH_MD_KEY_ENABLE_SYNC_MODE** must be set to **1**.
   > 2. To use synchronous mode, do not call **OH_VideoEncoder_RegisterCallback** or **OH_VideoEncoder_RegisterParameterCallback** in prior to **OH_VideoEncoder_Configure**. Otherwise, the encoder will run in asynchronous mode instead.
   > 3. Synchronous mode is not supported for frame-specific channels in surface mode.

3. Set the surface.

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

4. Call **OH_VideoEncoder_Prepare()** to prepare the encoder.

   This API prepares data before the encoder starts running.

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

5. Call **OH_VideoEncoder_Start()** to start the encoder.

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

6. Obtain an available buffer and release the encoded frame.

   - Call [OH_VideoEncoder_QueryOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_queryoutputbuffer) to obtain the index of the next available output buffer.
   - Based on this index, call [OH_VideoEncoder_GetOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_getoutputbuffer) to obtain the buffer instance.
   - Call [OH_VideoEncoder_FreeOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_freeoutputbuffer) to release the encoded frame.

   Encoder output frame loop:

   <!-- @[encoder_sync_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/output/video/RecorderVideoOutput.cpp) -->

   ```c++
   while (isStarted_) {
       // ...
       CodecBufferInfo bufferInfo;
       const int32_t ret = videoEncoder_->GetOutputBuffer(bufferInfo, codecBufferTimeoutUs);
       if (!isStarted_) {
           if (ret == AVCODEC_SAMPLE_ERR_OK &&
               videoEncoder_->FreeOutputBuffer(bufferInfo) != AVCODEC_SAMPLE_ERR_OK) {
               failure_.Record("recorder.video.release", AVCODEC_SAMPLE_ERR_ERROR,
                   "Return video output while stopping failed");
           }
           break;
       }
       if (ret == AVCODEC_SAMPLE_ERR_AGAIN) {
           continue;
       }
       // ...
   }
   ```

   Obtain the output buffer:

   <!-- @[encoder_sync_get_outputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::GetOutputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       // Retry only once after a format change. Handle further changes on the next poll.
       for (uint32_t retry = 0; retry < OUTPUT_BUFFER_QUERY_RETRY_COUNT; ++retry) {
           const int32_t ret = OH_VideoEncoder_QueryOutputBuffer(encoder_, &info.bufferIndex, timeoutUs);
           switch (ret) {
               case AV_ERR_OK: {
                   OH_AVBuffer *buffer = OH_VideoEncoder_GetOutputBuffer(encoder_, info.bufferIndex);
                   CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Output buffer is null");
                   const OH_AVErrCode getBufferRet = OH_AVBuffer_GetBufferAttr(buffer, &info.attr);
                   CHECK_AND_RETURN_RET_LOG(getBufferRet == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
                       "Get buffer attr error, ret: %{public}d", getBufferRet);
                   info.buffer = buffer;
                   // Save or release the output as needed.
                   /**
                    * Example: Write the encoded frame buffer to the corresponding output file.
                    * uint8_t *addr = OH_AVBuffer_GetAddr(buffer);
                    * if (addr == nullptr) {
                    *    // Handle errors.
                    * }
                    * if (outputFile != nullptr && outputFile->is_open()) {
                    *     outputFile->write(reinterpret_cast<char *>(addr), attr.size);
                    * }
                    */
                   return AVCODEC_SAMPLE_ERR_OK;
               }
               case AV_ERR_TRY_AGAIN_LATER: {
                   AVCODEC_SAMPLE_LOGD("Get output buffer timeout.");
                   return AVCODEC_SAMPLE_ERR_AGAIN;
               }
               case AV_ERR_STREAM_CHANGED: {
                   int32_t width = 0;
                   int32_t height = 0;
                   auto format =
                       std::shared_ptr<OH_AVFormat>(OH_VideoEncoder_GetOutputDescription(encoder_), OH_AVFormat_Destroy);
                   CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Format is nullptr.");
                   const bool getIntRet = OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_WIDTH, &width) &&
                                          OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_HEIGHT, &height);
                   CHECK_AND_RETURN_RET_LOG(getIntRet, AVCODEC_SAMPLE_ERR_ERROR, "Encoder get int value failed.");
                   AVCODEC_SAMPLE_LOGI("Stream Changed. Width: %{public}i, height: %{public}i", width, height);
                   continue;
               }
               default: {
                   AVCODEC_SAMPLE_LOGE("Query output buffer failed, ret: %{public}d", ret);
                   return AVCODEC_SAMPLE_ERR_ERROR;
               }
           }
       }
       AVCODEC_SAMPLE_LOGD("Output stream changed repeatedly, defer buffer acquisition to next poll");
       return AVCODEC_SAMPLE_ERR_AGAIN;
   }
   ```

   Release the output buffer:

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

7. Call **OH_VideoEncoder_NotifyEndOfStream()** to notify the encoder that the input stream has ended.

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

8. (Optional) Call **OH_VideoEncoder_Flush()** to flush the encoder.

   After **OH_VideoEncoder_Flush** is called, the encoder remains in the Running state, but the input and output data and parameter set (such as the H.264 PPS/SPS) buffered in the encoder are cleared. To continue encoding, you must call **OH_VideoEncoder_Start** again.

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

   To resume encoding, start the encoder as described in step 5 of [Surface Mode](#surface-mode).

9. (Optional) Call **OH_VideoEncoder_Reset()** to reset the encoder.

   After **OH_VideoEncoder_Reset** is called, the encoder returns to the initialized state. To continue encoding, you must call [OH_VideoEncoder_Configure](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_configure) and [OH_VideoEncoder_Prepare](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_prepare).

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

   To resume encoding, configure and start the encoder as described in steps 2 through 5 of [Surface Mode](#surface-mode).

   > **NOTE**
   >
   > When the encoder returns to the initialized state, you must call **OH_VideoEncoder_Configure** to set **OH_MD_KEY_ENABLE_SYNC_MODE** to **1** to reconfigure the encoder parameters. Otherwise, the encoder will run in asynchronous mode.

10. (Optional) Call **OH_VideoEncoder_Stop()** to stop the encoder.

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

    To resume encoding, start the encoder as described in step 5 of [Surface Mode](#surface-mode).

11. Call **OH_VideoEncoder_Destroy()** to destroy the encoder instance and release resources.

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
    > After this step, set `encoder_` to `nullptr` to avoid errors caused by a dangling pointer.

### Buffer Mode

The following example shows the complete video encoding workflow and synchronous buffer handling in Buffer mode. It reads frames from the camera and submits them to the encoder to produce H.264 video.

1. Create an encoder instance.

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

2. Call **OH_VideoEncoder_Configure()** to configure the encoder.

   The procedure is the same as that in surface mode and is not described here.

   <!-- @[encoder_sync_mode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   // Configure synchronous mode.
   if (codec.codecSyncMode) {
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ENABLE_SYNC_MODE, codec.codecSyncMode);
   }
   ```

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
   >
   > 1. To enable video encoding in synchronous mode, **OH_MD_KEY_ENABLE_SYNC_MODE** must be set to **1**.
   > 2. To use synchronous mode, do not call **OH_VideoEncoder_RegisterCallback** or **OH_VideoEncoder_RegisterParameterCallback** in prior to **OH_VideoEncoder_Configure**. Otherwise, the encoder will run in asynchronous mode instead.

3. Call **OH_VideoEncoder_Prepare()** to prepare the encoder.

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

4. Call **OH_VideoEncoder_Start()** to start the encoder.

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

5. Obtain an available buffer and submit frame data to the encoder.

   - Call [OH_VideoEncoder_QueryInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_queryinputbuffer) to obtain the index of the next available input buffer.
   - Based on this index, call [OH_VideoEncoder_GetInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_getinputbuffer) to obtain the buffer instance.
   - Write the data to be encoded to the buffer, and call [OH_VideoEncoder_PushInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_pushinputbuffer) to push it into the encoding input queue for encoding. Once the last frame of data is sent to the input buffer for encoding, set the flag to [AVCODEC_BUFFER_FLAGS_EOS](../../reference/apis-avcodec-kit/capi-native-avbuffer-info-h.md#oh_avcodecbufferflags) to notify the encoder that the input is complete.

   In the code snippet below, the following variables are used:
   - `width`, `height`, `widthStride`, and `heightStride`: Video width, height, width stride, and height stride.
   - `frameData`, `size`, `offset`, `pts`, and `flags`: Frame data, input size, offset, timestamp, and buffer flags.

   Encoder input frame loop:

   <!-- @[recorder_video_buffer_input_sync](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/input/video/RecorderVideoInput.cpp) -->

   ```c++
   // Use videoInputStopping_ to stop only the video input thread from reading camera frames and submitting regular frames. Let the output thread drain the encoded data.
   while (isStarted_.load() && !videoInputStopping_.load()) {
       // ...
       CodecBufferInfo info;
       // In synchronous mode, query for an input index, then obtain the corresponding encoder buffer.
       const int32_t ret = videoEncoder_->GetInputBuffer(info, INPUT_WAIT_US);
       if (ret == AVCODEC_SAMPLE_ERR_AGAIN) {
           continue;
       }
       /**
        * Example: Configure the input file.
        * std::string_view inputFilePath = "/*yourpath*.yuv";
        * std::unique_ptr<std::ifstream> inputFile = std::make_unique<std::ifstream>();
        * if (inputFile != nullptr) {
        *     inputFile->open(inputFilePath.data(), std::ios::in | std::ios::binary);
        * }
        */
       if (ret != AVCODEC_SAMPLE_ERR_OK || !InitSyncVideoInputContext()) {
           AbortRecording("Get video input buffer or input description failed");
           break;
       }
       // ...
   }
   ```
   Obtain the input buffer:

   <!-- @[encoder_sync_get_inputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::GetInputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       const int32_t ret = OH_VideoEncoder_QueryInputBuffer(encoder_, &info.bufferIndex, timeoutUs);
       if (ret == AV_ERR_TRY_AGAIN_LATER) {
           AVCODEC_SAMPLE_LOGD("Get input buffer timeout.");
           return AVCODEC_SAMPLE_ERR_AGAIN;
       }
       CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
           "Query input buffer failed, ret: %{public}d", ret);
       OH_AVBuffer *buffer = OH_VideoEncoder_GetInputBuffer(encoder_, info.bufferIndex);
       CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
       // Keep buffer and bufferIndex together. PushInputBuffer uses the same index to return the buffer to the encoder.
       info.buffer = buffer;
       /**
        * // Example: Write the frame to encode into the buffer.
        * uint8_t *addr = OH_AVBuffer_GetAddr(buffer);
        * CHECK_AND_RETURN_RET_LOG(addr != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer addr is null");
        * // Write the image data.
        * int32_t frameSize = 0;
        * if (widthStride == width && heightStride == height) {
        *     // Calculate the frame size for the NV12 pixel format.
        *     frameSize = width * height * 3 / 2;
        *     int32_t capacity = OH_AVBuffer_GetCapacity(buffer);
        *     if (frameSize > capacity) {
        *         // Handle errors.
        *     }
        *     // Read the frame length from the file stream, then write the data to encode into the buffer at the corresponding index.
        *     memcpy(addr, frameData, frameSize);
        * } else {
        *     // Align the data to the stride if it differs from the width.
        * }
        *
        * OH_AVCodecBufferAttr attr;
        * // Set the buffer attributes.
        * // Set frame attributes such as input size, offset, and timestamp.
        * attr.size = frameSize;
        * attr.offset = offset;
        * attr.pts = pts;
        * // Initialize flags explicitly, for example to 0 for a regular frame, to avoid accidentally setting AVCODEC_BUFFER_FLAGS_EOS.
        * attr.flags = flags;
        * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(buffer, &attr);
        * if (setBufferRet != AV_ERR_OK) {
        *     // Handle errors.
        * }
        */
       return AVCODEC_SAMPLE_ERR_OK;
   }
   ```
   <!-- @[recorder_buffer_input_first](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/input/video/RecorderVideoInput.cpp) -->

   ```c++
   // Obtain the width and height strides for the first video frame.
   bool Recorder::InitSyncVideoInputContext()
   {
       if (!encContext_->isEncFirstFrame) {
           return true;
       }
       std::unique_ptr<OH_AVFormat, decltype(&OH_AVFormat_Destroy)> format(videoEncoder_->GetInputDescription(),
                                                                              OH_AVFormat_Destroy);
       int32_t pixelFormat = -1;
       // As with reading the output description for the first decoded frame in synchronous mode, read the actual encoder input layout after obtaining the first input buffer.
       if (format == nullptr ||
           !OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_STRIDE, &encContext_->inputWidthStride) ||
           !OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_SLICE_HEIGHT, &encContext_->inputHeightStride) ||
           !OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_PIXEL_FORMAT, &pixelFormat)) {
           return false;
       }
       encContext_->inputPixelFormat = static_cast<OH_AVPixelFormat>(pixelFormat);
       encContext_->isEncFirstFrame = false;
       return true;
   }
   ```
   For stride alignment, see step 8 (writing image data for encoding) in [Buffer Mode](video-encoding.md#buffer-mode) for asynchronous video encoding.

   Submit the buffer to the encoder input queue:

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

6. Obtain an available buffer and release the encoded frame.

   - Call [OH_VideoEncoder_QueryOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_queryoutputbuffer) to obtain the index of the next available output buffer.
   - Based on this index, call [OH_VideoEncoder_GetOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_getoutputbuffer) to obtain the buffer instance.
   - Call [OH_VideoEncoder_FreeOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videoencoder-h.md#oh_videoencoder_freeoutputbuffer) to release the encoded frame.

   Encoder output frame loop:

   <!-- @[encoder_sync_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/recorder/output/video/RecorderVideoOutput.cpp) -->

   ```c++
   while (isStarted_) {
       // ...
       CodecBufferInfo bufferInfo;
       const int32_t ret = videoEncoder_->GetOutputBuffer(bufferInfo, codecBufferTimeoutUs);
       if (!isStarted_) {
           if (ret == AVCODEC_SAMPLE_ERR_OK &&
               videoEncoder_->FreeOutputBuffer(bufferInfo) != AVCODEC_SAMPLE_ERR_OK) {
               failure_.Record("recorder.video.release", AVCODEC_SAMPLE_ERR_ERROR,
                   "Return video output while stopping failed");
           }
           break;
       }
       if (ret == AVCODEC_SAMPLE_ERR_AGAIN) {
           continue;
       }
       // ...
   }
   ```

   Obtain the output buffer:

   <!-- @[encoder_sync_get_outputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_encoder.cpp) -->

   ```c++
   int32_t VideoEncoder::GetOutputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(encoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Encoder is null");
       // Retry only once after a format change. Handle further changes on the next poll.
       for (uint32_t retry = 0; retry < OUTPUT_BUFFER_QUERY_RETRY_COUNT; ++retry) {
           const int32_t ret = OH_VideoEncoder_QueryOutputBuffer(encoder_, &info.bufferIndex, timeoutUs);
           switch (ret) {
               case AV_ERR_OK: {
                   OH_AVBuffer *buffer = OH_VideoEncoder_GetOutputBuffer(encoder_, info.bufferIndex);
                   CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Output buffer is null");
                   const OH_AVErrCode getBufferRet = OH_AVBuffer_GetBufferAttr(buffer, &info.attr);
                   CHECK_AND_RETURN_RET_LOG(getBufferRet == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
                       "Get buffer attr error, ret: %{public}d", getBufferRet);
                   info.buffer = buffer;
                   // Save or release the output as needed.
                   /**
                    * Example: Write the encoded frame buffer to the corresponding output file.
                    * uint8_t *addr = OH_AVBuffer_GetAddr(buffer);
                    * if (addr == nullptr) {
                    *    // Handle errors.
                    * }
                    * if (outputFile != nullptr && outputFile->is_open()) {
                    *     outputFile->write(reinterpret_cast<char *>(addr), attr.size);
                    * }
                    */
                   return AVCODEC_SAMPLE_ERR_OK;
               }
               case AV_ERR_TRY_AGAIN_LATER: {
                   AVCODEC_SAMPLE_LOGD("Get output buffer timeout.");
                   return AVCODEC_SAMPLE_ERR_AGAIN;
               }
               case AV_ERR_STREAM_CHANGED: {
                   int32_t width = 0;
                   int32_t height = 0;
                   auto format =
                       std::shared_ptr<OH_AVFormat>(OH_VideoEncoder_GetOutputDescription(encoder_), OH_AVFormat_Destroy);
                   CHECK_AND_RETURN_RET_LOG(format != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Format is nullptr.");
                   const bool getIntRet = OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_WIDTH, &width) &&
                                          OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_HEIGHT, &height);
                   CHECK_AND_RETURN_RET_LOG(getIntRet, AVCODEC_SAMPLE_ERR_ERROR, "Encoder get int value failed.");
                   AVCODEC_SAMPLE_LOGI("Stream Changed. Width: %{public}i, height: %{public}i", width, height);
                   continue;
               }
               default: {
                   AVCODEC_SAMPLE_LOGE("Query output buffer failed, ret: %{public}d", ret);
                   return AVCODEC_SAMPLE_ERR_ERROR;
               }
           }
       }
       AVCODEC_SAMPLE_LOGD("Output stream changed repeatedly, defer buffer acquisition to next poll");
       return AVCODEC_SAMPLE_ERR_AGAIN;
   }
   ```

   Release the output buffer:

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

The remaining steps (flushing, resetting, stopping, and destroying the encoder) are essentially the same as in Surface mode. See steps 8 through 11 of [Surface Mode](#surface-mode).
