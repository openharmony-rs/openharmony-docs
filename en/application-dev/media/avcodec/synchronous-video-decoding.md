---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes synchronous video decoding by actively requesting buffers and submitting frames, with Surface and Buffer output modes for app-controlled decoder output and frame retrieval."
keywords: [video decoding, synchronous mode, Surface mode, Buffer mode, active buffer requests, YUV, NV12]
doctype: guide
status: active
---

# Synchronous Video Decoding

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=362a79e90b642fb3879e4d8ee043f5c75f131ab2 translatedAt=2026-12-07T07:46:13.150Z nl=1 -->

This topic describes synchronous video decoding. In synchronous mode, you poll for input and output buffers. Use this mode when your application needs to request buffers explicitly to submit frames. Prefer [Asynchronous Video Decoding](video-decoding.md).

Synchronous video decoding supports two output modes: Surface mode and Buffer mode. It shares the same state machine and capabilities as asynchronous video decoding. For details, see [Asynchronous Video Decoding](video-decoding.md).

Synchronous video decoding is supported since API version 20. For supported formats, see [Video Decoding](avcodec-support-formats.md#video-decoding).

For implementation details, see the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVCodec/AVCodec).

## When to Use

Asynchronous mode is generally recommended for most use cases. Synchronous mode can be used if you need to actively request buffers for frame delivery.

## How to Develop

For details about the APIs, see [native_avcodec_videodecoder.h](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md).

![Call relationship of synchronous video decoding](figures/synchronous-video-decode.png)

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

The sample code provided in this section adheres to the C++17 standard and is for reference only.

1. Add the header files.

   ```c++
   #include <multimedia/player_framework/native_avcodec_videodecoder.h>
   #include <multimedia/player_framework/native_avcapability.h>
   #include <multimedia/player_framework/native_avcodec_base.h>
   #include <multimedia/player_framework/native_avformat.h>
   #include <multimedia/player_framework/native_avbuffer.h>
   #include <multimedia/player_framework/native_averrors.h>
   #include <native_window/external_window.h>
   #include <memory>
   #include <fstream>
   #include <mutex>
   #include <shared_mutex>
   #include <string.h>
   ```

2. Define global variables. The values are examples only. Query the codec capabilities for supported ranges before configuring them.

   ```c++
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

   struct CodecOptions {
       int32_t codecSyncMode = 0;
   };

   struct SampleInfo {
       VideoSampleInfo video;
       CodecOptions codec;
   };

   // Pointer to the decoder instance.
   OH_AVCodec *decoder_ = nullptr;
   // Output file.
   std::unique_ptr<std::ofstream> outputFile_ = nullptr;
   std::unique_ptr<VideoDecoder> videoDecoder_ = nullptr;
   ```

3. Define the decoder buffer information.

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

### Surface Mode

The following walks you through how to implement the entire video decoding process in surface mode and implement data rotation in synchronous mode. In this example, an H.264 stream file is input, decoded, and rendered.

1. Create a decoder instance.

   Create a decoder by name. In the code snippet below, the following variables are used:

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

2. Call **OH_VideoDecoder_Configure()** to configure the decoder.

   - For details about the configurable options, see [Media Data Key-Value Pairs](../../reference/apis-avcodec-kit/capi-codecbase.md#media-data-key-value-pairs).
   - For details about the parameter verification rules, see [OH_VideoDecoder_Configure()](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_configure).
   - The parameter value ranges can be obtained through the capability query interface. For details, see [Obtaining Supported Codecs](obtain-supported-codecs.md).

   Currently, the following options must be configured for all supported formats: video frame width and height.

   <!-- @[decoder_sync_mode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Configure synchronous mode.
   if (sampleInfo.codec.codecSyncMode) {
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ENABLE_SYNC_MODE, sampleInfo.codec.codecSyncMode);
   }
   ```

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

   > **NOTE**
   >
   > 1. To enable video decoding in synchronous mode, **OH_MD_KEY_ENABLE_SYNC_MODE** must be set to **1**.
   > 2. To use synchronous mode, do not call **OH_VideoDecoder_RegisterCallback** in prior to **OH_VideoDecoder_Configure**. Otherwise, the decoder will run in asynchronous mode instead.

3. Set the surface.

   In the code snippet below, the following variables are used:

   `window`: To obtain this value, see step 6 (setting the surface) in [Surface Mode](video-decoding.md#surface-mode) for asynchronous video decoding.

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

4. Call **OH_VideoDecoder_Prepare()** to prepare the decoder.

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

5. Call **OH_VideoDecoder_Start()** to start the decoder.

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

6. Obtain an available buffer and write the bitstream to the decoder.

   - Call [OH_VideoDecoder_QueryInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryinputbuffer) to obtain the index (`bufferIndex`) of the next available input buffer.
   - Call [OH_VideoDecoder_GetInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getinputbuffer) with `bufferIndex` to obtain the corresponding buffer.
   - Write the data to be decoded into the buffer, and call [OH_VideoDecoder_PushInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_pushinputbuffer) to push it to the decoder for decoding. When all the data to be processed has been passed to the decoder, set flag to **AVCODEC_BUFFER_FLAGS_EOS** to notify the decoder that the input is complete.

   Send the input queue for decoding. In the code snippet below, the following variables are used:
   - **size**, **offset**, **pts**, and **frameData**: size, offset, timestamp, and frame data. For details about how to obtain such information, see "Step 9: Start demultiplexing and cyclically obtain samples" in [How to Develop](./audio-video-demuxer.md#how-to-develop) of media data demultiplexing.
   - **flags**: type of the buffer flag. For details, see [OH_AVCodecBufferFlags](../../reference/apis-avcodec-kit/capi-native-avbuffer-info-h.md#oh_avcodecbufferflags).
   - `timeoutUs`: Timeout in microseconds (μs). A negative value waits indefinitely, 0 returns immediately, and a positive value waits for the specified duration before returning.

   Decoder input frame loop:

   <!-- @[decoder_sync_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

   ```c++
   while (isStarted_) {
       // ...
       CHECK_AND_BREAK_LOG(isStarted_, "Decoder input thread out");
       CodecBufferInfo bufferInfo;
       int32_t ret = videoDecoder_->GetInputBuffer(bufferInfo, CODEC_BUFFER_TIMEOUT_US);
       // ...
       ret = videoDecoder_->PushInputBuffer(bufferInfo);
       if (ret != AVCODEC_SAMPLE_ERR_OK) {
           playbackFailed_ = true;
           isStarted_ = false;
           break;
       }
       CHECK_AND_BREAK_LOG(!(bufferInfo.attr.flags & AVCODEC_BUFFER_FLAGS_EOS), "Catch EOS, thread out");
   }
   ```

   <!-- @[decoder_sync_get_inputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::GetInputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       int32_t ret = OH_VideoDecoder_QueryInputBuffer(decoder_, &info.bufferIndex, timeoutUs);
       switch (ret) {
           case AV_ERR_OK: {
               OH_AVBuffer *buffer = OH_VideoDecoder_GetInputBuffer(decoder_, info.bufferIndex);
               CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
               info.buffer = buffer;
               /**
                * // Example: The caller writes the frame data and attributes to the buffer before decoding.
                * uint8_t *addr = OH_AVBuffer_GetAddr(buffer);
                * CHECK_AND_RETURN_RET_LOG(addr != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer addr is null");
                * // Fill the buffer with data.
                * int32_t capacity = OH_AVBuffer_GetCapacity(buffer);
                * if (size > capacity) {
                *     // Handle errors.
                * }
                * memcpy(addr, frameData, size);
                * OH_AVCodecBufferAttr attrInfo;
                * // Set the buffer attributes.
                * // Set frame attributes such as input size, offset, and timestamp.
                * attrInfo.size = size;
                * attrInfo.offset = offset;
                * attrInfo.pts = pts;
                * if (inFile_->eof()) {
                *     attrInfo.flags = AVCODEC_BUFFER_FLAGS_EOS;
                * } else {
                *     attrInfo.flags = flags;
                * }
                * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(buffer, &attrInfo);
                * if (setBufferRet != AV_ERR_OK) {
                *     // Handle errors.
                * }
                */
               return AVCODEC_SAMPLE_ERR_OK;
           }
           case AV_ERR_TRY_AGAIN_LATER: {
               return AVCODEC_SAMPLE_ERR_AGAIN;
           }
           default: {
               AVCODEC_SAMPLE_LOGE("Query input buffer failed, ret: %{public}d", ret);
               return AVCODEC_SAMPLE_ERR_ERROR;
           }
       }
       return AVCODEC_SAMPLE_ERR_ERROR;
   }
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

7. Obtain an available buffer and release the decoded frame.

   - Call [OH_VideoDecoder_QueryOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryoutputbuffer) to obtain the index (`bufferIndex`) of the next available output buffer.
   - Call [OH_VideoDecoder_GetOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getoutputbuffer) with `bufferIndex` to obtain the corresponding buffer.
   - Use the `render` flag to decide what to do next. If rendering is not needed, call [OH_VideoDecoder_FreeOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_freeoutputbuffer) to release the decoded frame. Otherwise, call [OH_VideoDecoder_RenderOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbuffer) to display and automatically release the frame, or call [OH_VideoDecoder_RenderOutputBufferAtTime](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_renderoutputbufferattime) to display and release it at a specified time.

   Decoder output frame loop:

   <!-- @[decoder_sync_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

   ```c++
   while (isStarted_) {
       // ...
       CodecBufferInfo bufferInfo;
       const int32_t ret = videoDecoder_->GetOutputBuffer(bufferInfo, CODEC_BUFFER_TIMEOUT_US);
       if (!isStarted_) {
           if (ret == AVCODEC_SAMPLE_ERR_OK &&
               videoDecoder_->FreeOutputBuffer(bufferInfo, false) != AVCODEC_SAMPLE_ERR_OK) {
               playbackFailed_ = true;
           }
           break;
       }
       CHECK_AND_CONTINUE_LOG(ret != AVCODEC_SAMPLE_ERR_AGAIN, "Get output buffer timeout, retry");
       if (ret != AVCODEC_SAMPLE_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Get video output buffer failed, ret: %{public}d", ret);
           playbackFailed_ = true;
           isStarted_ = false;
           break;
       }
       if (bufferInfo.attr.flags & AVCODEC_BUFFER_FLAGS_EOS) {
           if (videoDecoder_->FreeOutputBuffer(bufferInfo, false) != AVCODEC_SAMPLE_ERR_OK) {
               playbackFailed_ = true;
               isStarted_ = false;
           }
           AVCODEC_SAMPLE_LOGI("Catch EOS, video output thread out");
           break;
       }
       // ...
   }
   ```

   <!-- @[decoder_sync_get_outputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::GetOutputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null.");

       int32_t ret = OH_VideoDecoder_QueryOutputBuffer(decoder_, &info.bufferIndex, timeoutUs);
       switch (ret) {
           case AV_ERR_OK: {
               OH_AVBuffer *buffer = OH_VideoDecoder_GetOutputBuffer(decoder_, info.bufferIndex);
               CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Output buffer is null");
               OH_AVErrCode getBufferRet = OH_AVBuffer_GetBufferAttr(buffer, &info.attr);
               CHECK_AND_RETURN_RET_LOG(getBufferRet == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
                   "Get buffer attr error, ret: %{public}d", getBufferRet);
               info.buffer = buffer;
               // Render, save, or release the output as needed.
               return AVCODEC_SAMPLE_ERR_OK;
           }
           case AV_ERR_TRY_AGAIN_LATER: {
               return AVCODEC_SAMPLE_ERR_AGAIN;
           }
           case AV_ERR_STREAM_CHANGED: {
               int32_t width = 0;
               int32_t height = 0;
               auto format =
                   std::shared_ptr<OH_AVFormat>(OH_VideoDecoder_GetOutputDescription(decoder_), OH_AVFormat_Destroy);
               CHECK_AND_BREAK_LOG(format != nullptr, "Format is nullptr.");
               // Obtain the updated video width, height, and strides.
               bool getIntRet = OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_PIC_WIDTH, &width) &&
                                OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_PIC_HEIGHT, &height);
               /**
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_STRIDE, &widthStride);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_SLICE_HEIGHT, &heightStride);
                * Optionally obtain the crop rectangle.
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_TOP, &cropTop);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_BOTTOM, &cropBottom);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_LEFT, &cropLeft);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_RIGHT, &cropRight);
                */
               CHECK_AND_BREAK_LOG(getIntRet, "Decoder get int value failed.");
               AVCODEC_SAMPLE_LOGI("Stream Changed. Width: %{public}i, height: %{public}i", width, height);
               return GetOutputBuffer(info, timeoutUs);
           }
           default: {
               AVCODEC_SAMPLE_LOGE("Query output buffer failed, ret: %{public}d", ret);
               return AVCODEC_SAMPLE_ERR_ERROR;
           }
       }
       return AVCODEC_SAMPLE_ERR_ERROR;
   }
   ```

   Render or release the output buffer:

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

8. (Optional) Call **OH_VideoDecoder_Flush()** to flush the decoder.

   After `OH_VideoDecoder_Flush` is called, the decoder remains in the Running state but discards cached input, output, and parameter sets (such as H.264 PPS/SPS). To resume decoding, call `OH_VideoDecoder_Start` and submit the video PPS/SPS data again.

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

   To resume decoding, start the decoder as described in step 5 of [Surface Mode](#surface-mode), then submit the video PPS/SPS data again as described in step 6 of [Surface Mode](#surface-mode).

9. (Optional) Call **OH_VideoDecoder_Reset()** to reset the decoder.

   After **OH_VideoDecoder_Reset** is called, the decoder returns to the Initialized state. To continue decoding, you must call [OH_VideoDecoder_Configure](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_configure), [OH_VideoDecoder_SetSurface](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_setsurface), and [OH_VideoDecoder_Prepare](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_prepare).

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

   To resume decoding, configure and start the decoder as described in steps 2 through 5 of [Surface Mode](#surface-mode).

   > **NOTE**
   >
   > When the decoder returns to the initialized state, you must call **OH_VideoDecoder_Configure** to set **OH_MD_KEY_ENABLE_SYNC_MODE** to **1** to reconfigure the decoder parameters. Otherwise, the decoder will run in asynchronous mode.

10. (Optional) Call **OH_VideoDecoder_Stop()** to stop the decoder.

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

    To resume decoding, start the decoder as described in step 5 of [Surface Mode](#surface-mode).

11. Call **OH_VideoDecoder_Destroy()** to destroy the decoder instance and release resources.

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
            const int32_t ret = OH_VideoDecoder_Destroy(decoder_);
            decoder_ = nullptr;
            CHECK_AND_RETURN_RET_LOG(ret == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
                "Destroy video decoder failed, ret: %{public}d", ret);
        }
        return AVCODEC_SAMPLE_ERR_OK;
    }
    ```

    > **NOTE**
    >
    > After this step, set `decoder_` to `nullptr` to avoid errors caused by a dangling pointer.

### Buffer Mode

The following walks you through how to implement the entire video decoding process in buffer mode and implement data rotation in synchronous mode. In this example, an H.264 stream file is input and decoded into a YUV file.

1. Create a decoder instance.

   The procedure is the same as that in surface mode and is not described here.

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

2. Call **OH_VideoDecoder_Configure()** to configure the decoder.

   The procedure is the same as that in surface mode and is not described here.

   <!-- @[decoder_sync_mode](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   // Configure synchronous mode.
   if (sampleInfo.codec.codecSyncMode) {
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_ENABLE_SYNC_MODE, sampleInfo.codec.codecSyncMode);
   }
   ```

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

   > **NOTE**
   >
   > 1. To enable video decoding in synchronous mode, **OH_MD_KEY_ENABLE_SYNC_MODE** must be set to **1**.
   > 2. To use synchronous mode, do not call **OH_VideoDecoder_RegisterCallback** in prior to **OH_VideoDecoder_Configure**. Otherwise, the decoder will run in asynchronous mode instead.

3. Call **OH_VideoDecoder_Prepare()** to prepare the decoder.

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

4. Call **OH_VideoDecoder_Start()** to start the decoder.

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

5. Obtain an available buffer and write the bitstream to the decoder.

   - Call [OH_VideoDecoder_QueryInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryinputbuffer) to obtain the index (`bufferIndex`) of the next available input buffer.
   - Call [OH_VideoDecoder_GetInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getinputbuffer) with `bufferIndex` to obtain the corresponding buffer.
   - Write the data to be decoded into the buffer, and call [OH_VideoDecoder_PushInputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_pushinputbuffer) to push it to the decoder for decoding. When all the data to be processed has been passed to the decoder, set flag to **AVCODEC_BUFFER_FLAGS_EOS** to notify the decoder that the input is complete.

   The meanings of the variables **size**, **offset**, **pts**, **frameData**, and **flags** in the example are the same as those in surface mode.

   Decoder input frame loop:

   <!-- @[decoder_sync_input_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

   ```c++
   while (isStarted_) {
       // ...
       CHECK_AND_BREAK_LOG(isStarted_, "Decoder input thread out");
       CodecBufferInfo bufferInfo;
       int32_t ret = videoDecoder_->GetInputBuffer(bufferInfo, CODEC_BUFFER_TIMEOUT_US);
       // ...
       ret = videoDecoder_->PushInputBuffer(bufferInfo);
       if (ret != AVCODEC_SAMPLE_ERR_OK) {
           playbackFailed_ = true;
           isStarted_ = false;
           break;
       }
       CHECK_AND_BREAK_LOG(!(bufferInfo.attr.flags & AVCODEC_BUFFER_FLAGS_EOS), "Catch EOS, thread out");
   }
   ```

   <!-- @[decoder_sync_get_inputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::GetInputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null");
       int32_t ret = OH_VideoDecoder_QueryInputBuffer(decoder_, &info.bufferIndex, timeoutUs);
       switch (ret) {
           case AV_ERR_OK: {
               OH_AVBuffer *buffer = OH_VideoDecoder_GetInputBuffer(decoder_, info.bufferIndex);
               CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer is null");
               info.buffer = buffer;
               /**
                * // Example: The caller writes the frame data and attributes to the buffer before decoding.
                * uint8_t *addr = OH_AVBuffer_GetAddr(buffer);
                * CHECK_AND_RETURN_RET_LOG(addr != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Input buffer addr is null");
                * // Fill the buffer with data.
                * int32_t capacity = OH_AVBuffer_GetCapacity(buffer);
                * if (size > capacity) {
                *     // Handle errors.
                * }
                * memcpy(addr, frameData, size);
                * OH_AVCodecBufferAttr attrInfo;
                * // Set the buffer attributes.
                * // Set frame attributes such as input size, offset, and timestamp.
                * attrInfo.size = size;
                * attrInfo.offset = offset;
                * attrInfo.pts = pts;
                * if (inFile_->eof()) {
                *     attrInfo.flags = AVCODEC_BUFFER_FLAGS_EOS;
                * } else {
                *     attrInfo.flags = flags;
                * }
                * OH_AVErrCode setBufferRet = OH_AVBuffer_SetBufferAttr(buffer, &attrInfo);
                * if (setBufferRet != AV_ERR_OK) {
                *     // Handle errors.
                * }
                */
               return AVCODEC_SAMPLE_ERR_OK;
           }
           case AV_ERR_TRY_AGAIN_LATER: {
               return AVCODEC_SAMPLE_ERR_AGAIN;
           }
           default: {
               AVCODEC_SAMPLE_LOGE("Query input buffer failed, ret: %{public}d", ret);
               return AVCODEC_SAMPLE_ERR_ERROR;
           }
       }
       return AVCODEC_SAMPLE_ERR_ERROR;
   }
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

6. Obtain an available buffer and release the decoded frame.

   - Call [OH_VideoDecoder_QueryOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_queryoutputbuffer) to obtain the index (`bufferIndex`) of the next available output buffer.
   - Call [OH_VideoDecoder_GetOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_getoutputbuffer) with `bufferIndex` to obtain the corresponding buffer.
   - Call [OH_VideoDecoder_FreeOutputBuffer](../../reference/apis-avcodec-kit/capi-native-avcodec-videodecoder-h.md#oh_videodecoder_freeoutputbuffer) to release the decoded frame.

   Decoder output frame loop:

   <!-- @[decoder_sync_output_buffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/sample/player/output/video/PlayerVideoOutput.cpp)-->

   ```c++
   while (isStarted_) {
       // ...
       CodecBufferInfo bufferInfo;
       const int32_t ret = videoDecoder_->GetOutputBuffer(bufferInfo, CODEC_BUFFER_TIMEOUT_US);
       if (!isStarted_) {
           if (ret == AVCODEC_SAMPLE_ERR_OK &&
               videoDecoder_->FreeOutputBuffer(bufferInfo, false) != AVCODEC_SAMPLE_ERR_OK) {
               playbackFailed_ = true;
           }
           break;
       }
       CHECK_AND_CONTINUE_LOG(ret != AVCODEC_SAMPLE_ERR_AGAIN, "Get output buffer timeout, retry");
       if (ret != AVCODEC_SAMPLE_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Get video output buffer failed, ret: %{public}d", ret);
           playbackFailed_ = true;
           isStarted_ = false;
           break;
       }
       if (bufferInfo.attr.flags & AVCODEC_BUFFER_FLAGS_EOS) {
           if (videoDecoder_->FreeOutputBuffer(bufferInfo, false) != AVCODEC_SAMPLE_ERR_OK) {
               playbackFailed_ = true;
               isStarted_ = false;
           }
           AVCODEC_SAMPLE_LOGI("Catch EOS, video output thread out");
           break;
       }
       // ...
   }
   ```

   <!-- @[decoder_sync_get_outputbuffer](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/AVCodec/entry/src/main/cpp/capabilities/video_decoder.cpp)-->

   ```c++
   int32_t VideoDecoder::GetOutputBuffer(CodecBufferInfo &info, int64_t timeoutUs)
   {
       info.buffer = nullptr;
       CHECK_AND_RETURN_RET_LOG(decoder_ != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Decoder is null.");

       int32_t ret = OH_VideoDecoder_QueryOutputBuffer(decoder_, &info.bufferIndex, timeoutUs);
       switch (ret) {
           case AV_ERR_OK: {
               OH_AVBuffer *buffer = OH_VideoDecoder_GetOutputBuffer(decoder_, info.bufferIndex);
               CHECK_AND_RETURN_RET_LOG(buffer != nullptr, AVCODEC_SAMPLE_ERR_ERROR, "Output buffer is null");
               OH_AVErrCode getBufferRet = OH_AVBuffer_GetBufferAttr(buffer, &info.attr);
               CHECK_AND_RETURN_RET_LOG(getBufferRet == AV_ERR_OK, AVCODEC_SAMPLE_ERR_ERROR,
                   "Get buffer attr error, ret: %{public}d", getBufferRet);
               info.buffer = buffer;
               // Render, save, or release the output as needed.
               return AVCODEC_SAMPLE_ERR_OK;
           }
           case AV_ERR_TRY_AGAIN_LATER: {
               return AVCODEC_SAMPLE_ERR_AGAIN;
           }
           case AV_ERR_STREAM_CHANGED: {
               int32_t width = 0;
               int32_t height = 0;
               auto format =
                   std::shared_ptr<OH_AVFormat>(OH_VideoDecoder_GetOutputDescription(decoder_), OH_AVFormat_Destroy);
               CHECK_AND_BREAK_LOG(format != nullptr, "Format is nullptr.");
               // Obtain the updated video width, height, and strides.
               bool getIntRet = OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_PIC_WIDTH, &width) &&
                                OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_PIC_HEIGHT, &height);
               /**
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_STRIDE, &widthStride);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_SLICE_HEIGHT, &heightStride);
                * Optionally obtain the crop rectangle.
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_TOP, &cropTop);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_BOTTOM, &cropBottom);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_LEFT, &cropLeft);
                * OH_AVFormat_GetIntValue(format.get(), OH_MD_KEY_VIDEO_CROP_RIGHT, &cropRight);
                */
               CHECK_AND_BREAK_LOG(getIntRet, "Decoder get int value failed.");
               AVCODEC_SAMPLE_LOGI("Stream Changed. Width: %{public}i, height: %{public}i", width, height);
               return GetOutputBuffer(info, timeoutUs);
           }
           default: {
               AVCODEC_SAMPLE_LOGE("Query output buffer failed, ret: %{public}d", ret);
               return AVCODEC_SAMPLE_ERR_ERROR;
           }
       }
       return AVCODEC_SAMPLE_ERR_ERROR;
   }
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

The remaining steps (flushing, resetting, stopping, and destroying the decoder) are essentially the same as in Surface mode. See steps 8 through 11 of [Surface Mode](#surface-mode).
