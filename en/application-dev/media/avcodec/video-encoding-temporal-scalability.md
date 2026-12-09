---
kits: ["AVCodec Kit / Audio and Video Codec Services"]
description: "Describes temporal scalability video encoding using long-term reference frames or global temporal scalability to produce layered bitstreams. Supports frame rate scaling by dropping layers to improve resistance to packet loss on poor networks for video conferences, live streaming, and other real-time transmission scenarios."
keywords: [temporal scalability encoding, long-term reference frames, LTR, TGOP, frame rate scaling, packet loss resilience on poor networks, video conferencing, real-time encoding and transmission, layered bitstreams]
doctype: guide
status: active
---

# Temporal Scalable Encoding with Packet Loss Resilience in Poor Network Conditions

<!--Kit: AVCodec Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @rchdlee-->
<!--Designer: @dpy2650--->
<!--Tester: @cyakee-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=ae1e982fd6cbace2266160aad3806dbc44dbc662 translatedAt=2026-12-07T07:40:04.951Z nl=1 -->

## Basic Concepts

### Introduction to Temporally Scalable Video Coding

Scalable video coding is an extended standard for video coding. SVC (short for Scalable Video Coding, an extension of the H.264 standard) and SHVC (short for Scalable High Efficiency Video Coding, an extension of the H.265 standard) are popular nowadays.

Scalable video coding allows conveyance of information structured in a hierarchical manner of spatial scalability, temporal scalability, and quality scalability.

Temporally scalable video coding refers to the process of encoding a video sequence into a set of layers that provide an increasing temporal resolution. The following figure shows the structure of a bitstream that contains four temporal layers and is constructed based on the reference relationship.

![Temporal scalability 4 layers](figures/temporal-scalability-4layers.png)

In scenarios where the channel condition is poor, frames can be dropped layer by layer in descending order (L3- > L2- > L1) to meet the changing requirements of transmission and decoding capabilities.

The figure below shows the new bitstream structure when the frames at L3 are dropped. The bitstream can be normally decoded while the frame rate is reduced by half. Dropping can occur at other layers in a similar way.

![Temporal scalability 4 layers L3 dropped](figures/temporal-scalability-4layers-L3-dropped.png)

### Structure of a Temporally Scalable Bitstream
A bitstream is organized by one or more Group of Pictures (GOPs). A GOP is a collection of consecutive pictures that can be independently decoded. It measures the distance between two I-frames (also named key frames).

A GOP can be further divided into one or more Temporal Group of Pictures (TGOPs), and each TGOP is composed by a base layer (BL) and one or more associated enhancement layers (ELs). For example, frame 0 to frame 7 in the foregoing four-layer temporally scalable bitstream form a TGOP.

- BL: bottom layer (L0) in the GOP. In temporal scalability, this layer is encoded at the lowest frame rate.

- Enhancement layer (EL): layers above the BL. There are L1, L2, and L3 in ascending order. In temporal scalability, the lowest EL encodes, based on the BL, the frames at a higher frame rate; a higher EL encodes, based on the BL or a lower EL, the frames at a higher frame rate.

### How to Implement the Structure of a Temporally Scalable Bitstream

The temporally scalable bitstream structure is implemented by specifying reference frames, which are classified into the following types based on the duration of residence in a Decoded Picture Buffer (DPB):

- Short-Term Reference (STR): a reference frame that cannot reside in the DPB for a long period of time. It adopts the First In First Out (FIFO) approach, which means that the oldest STR is removed from the DPB once the DPB is full.

- Long-Term Reference (LTR): a reference frame that can reside in the DPB for a long period of time. It stays in the DPB until it is replaced by another decoded picture with the same ID.

Although a specific cross-frame reference structure can be implemented when there is more than one STR, the span supported by temporal scalability is limited due to an excessively short validity period. This problem does not exist when coming to the LTR, which also covers the cross-frame scenario of the STR. Therefore, the LTR is preferably used to implement the structure of a temporally scalable bitstream.

## When to Use
You are advised to use temporal scalability in the following scenarios:

- Real-time encoding and transmission scenarios with no cache or low cache on the playback side, for example, video conferencing, live streaming, and collaborative office.

- Video encoding and recording scenario that requires video preview or multi-speed playback.

If your application does not involve dynamic adjustment of the temporal reference structure and the hierarchical structure is simple, you are advised to use [global temporal scalability](#global-temporal-scalability). Otherwise, enable [LTR](#ltr).

## Constraints

- The global temporal scalability and LTR features are mutually exclusive.

  The two features cannot be both enabled because they have normalized bottom-layer implementation.

- When using the forcible IDR configuration along with the two features, use the frame channel configuration.

  The reference frame is valid only in the GOP. After an I-frame is refreshed, the DPB is cleared, so does the reference frame. In other words, the I-frame refresh location has a great impact on the reference relationship.

  When temporal scalability is enabled, to temporarily request an I-frame through `OH_MD_KEY_REQUEST_I_FRAME`, you must configure the frame channel with a determined effective time to notify the system of the I-frame refresh location, so as to avoid disorder of the reference relationship. For details, see the configuration guide of the frame channel. Do not use `OH_VideoEncoder_SetParameter`, which uses an uncertain effective time. For details, see step 4 in [Surface Mode](video-encoding.md#surface-mode) of asynchronous video encoding.

- The callback using **OH_AVBuffer** is supported, but the callback using **OH_AVMemory** is not.

   Temporal scalability depends on the frame feature. Do not use **OH_AVMemory** to trigger **OH_AVCodecAsyncCallback**. Instead, use **OH_AVBuffer** to trigger **OH_AVCodecCallback**.

- Temporal scalability employs P-pictures, but not B-pictures.

  Temporal scalability can be hierarchical-P or hierarchical-B. Currently, this feature can only be hierarchical-P.

- In the case of **UNIFORMLY_SCALED_REFERENCE**, TGOP can only be 2 or 4.

## Global Temporal Scalability

### Available APIs

The global temporal scalability feature is suitable for low-latency real-time video communication scenarios. During encoder operation, you can switch between the scalable coding mode and the normal coding mode. After temporal layering is configured and takes effect on the encoder, the layering-related parameters cannot be dynamically modified. The development configuration parameters are as follows.

| Parameter| Description                        |
| -------- | ---------------------------- |
| OH_MD_KEY_VIDEO_ENCODER_ENABLE_TEMPORAL_SCALABILITY  | Enabled status of the global temporal scalability feature.|
| OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_SIZE  | TGOP size of the global temporal scalability feature.|
| OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_REFERENCE_MODE  | TGOP reference mode of the global temporal scalability feature.|

- **OH_MD_KEY_VIDEO_ENCODER_ENABLE_TEMPORAL_SCALABILITY**: This parameter is set in the configuration phase. The feature can be successfully enabled only when it is supported.

- **OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_SIZE**: This optional parameter controls the interval between temporal keyframes. Set the temporal keyframe density based on your frame extraction requirements. The value range is [2, GopSize). If omitted, the default is 2 when GopSize is 4 or less, and 4 when GopSize is greater than 4. If GopSize is not set, it defaults to 30, so the default TGOP size is 4.

- **OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_REFERENCE_MODE**: This parameter is optional and affects the reference mode of non-I-frames. The value can be **ADJACENT_REFERENCE**, **JUMP_REFERENCE**, or **UNIFORMLY_SCALED_REFERENCE**. **ADJACENT_REFERENCE** provides better compression performance, whereas **JUMP_REFERENCE** is more flexible in dropping frames. **UNIFORMLY_SCALED_REFERENCE** enables streams to be distributed more evenly in the case of frame loss. If omitted, **ADJACENT_REFERENCE** is used.

    > **NOTE**
    >
    > In the case of **UNIFORMLY_SCALED_REFERENCE**, TGOP can only be 2 or 4.

Example 1: ADJACENT_REFERENCE in TGOP=4

![Temporal gop 4 adjacent reference](figures/temporal-scalability-tgop4-adjacent.png)

Example 2: JUMP_REFERENCE in TGOP=4

![TGOP4 jump reference](figures/temporal-scalability-tgop4-jump.png)

Example 3: UNIFORMLY_SCALED_REFERENCE in TGOP = 4

![TGOP4 uniformly scaled reference](figures/temporal-scalability-tgop4-uniformly.png)

### How to Develop

You can learn the basic encoding process in [Asynchronous Video Encoding](video-encoding.md). This section describes the differences from the basic video encoding process.

1. When creating an encoder instance, check whether the video encoder supports the global temporal scalability feature.

   <!-- @[temporal_scalability_feature_check](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   // 1.1 Obtain the video encoder capability instance. The following uses H.264 as an example.
   OH_AVCapability *cap = OH_AVCodec_GetCapability(OH_AVCODEC_MIMETYPE_VIDEO_AVC, true);
   // 1.2 Check whether the global temporal scalability feature is supported.
   bool isSupported = OH_AVCapability_IsFeatureSupported(cap, VIDEO_ENCODER_TEMPORAL_SCALABILITY);
   ```

   If the feature is supported, it can be enabled.

   <!-- @[temporal_scalability_create_encoder](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   // Create a hardware encoder instance.
   OH_AVCodec *videoEnc = OH_VideoEncoder_CreateByMime(OH_AVCODEC_MIMETYPE_VIDEO_AVC);
   ```

2. In the configuration phase, configure the parameters related to the global temporal scalability feature.

   <!-- @[temporal_scalability_configure](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   constexpr int32_t TGOP_SIZE = 3;
   // 2.1 Create a temporary AVFormat used for configuration.
   auto format = std::shared_ptr<OH_AVFormat>(OH_AVFormat_Create(), OH_AVFormat_Destroy);
   if (format == nullptr) {
       // Handle exceptions.
   }
   // 2.2 Fill in the key-value pair of the parameter used to enable the feature.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_ENABLE_TEMPORAL_SCALABILITY, 1);
   // 2.3 (Optional) Fill in the key-value pairs of the parameters that specify the TGOP size and reference mode.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_SIZE, TGOP_SIZE);
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_REFERENCE_MODE, ADJACENT_REFERENCE);
   // 2.4 Configure the parameters.
   int32_t ret = OH_VideoEncoder_Configure(videoEnc, format.get());
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

3. (Optional) During operation, you can dynamically enable or disable the temporal scalability capability.

   The sample code for dynamically enabling the temporal scalability capability is as follows:

   <!-- @[temporal_scalability_dynamic_enable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   std::unique_lock<std::shared_mutex> lock(codecMutex);
   // Reset the videoEnc encoder.
   OH_AVErrCode resetRet = OH_VideoEncoder_Reset(videoEnc);
   if (resetRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   inQueue.Flush();
   outQueue.Flush();
   // Reconfigure the encoder parameters.
   auto format = std::shared_ptr<OH_AVFormat>(OH_AVFormat_Create(), OH_AVFormat_Destroy);
   if (format == nullptr) {
       // Handle exceptions.
   }
   // Configure the temporal scalability coding feature parameters.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_ENABLE_TEMPORAL_SCALABILITY, 1);
   constexpr int32_t TGOP_SIZE = 3;
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_SIZE, TGOP_SIZE);
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_GOP_REFERENCE_MODE, ADJACENT_REFERENCE);
   OH_AVErrCode configRet = OH_VideoEncoder_Configure(videoEnc, format.get());
   if (configRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   // The encoder is ready again.
   OH_AVErrCode prepareRet = OH_VideoEncoder_Prepare(videoEnc);
   if (prepareRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

   The sample code for dynamically disabling the temporal scalability capability is as follows:

   <!-- @[temporal_scalability_dynamic_disable](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   std::unique_lock<std::shared_mutex> lock(codecMutex);
   // Reset the videoEnc encoder.
   OH_AVErrCode resetRet = OH_VideoEncoder_Reset(videoEnc);
   if (resetRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   inQueue.Flush();
   outQueue.Flush();
   // Reconfigure the encoder parameters.
   auto format = std::shared_ptr<OH_AVFormat>(OH_AVFormat_Create(), OH_AVFormat_Destroy);
   if (format == nullptr) {
       // Handle exceptions.
   }
   // Configure the temporal scalability coding feature parameters.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_ENABLE_TEMPORAL_SCALABILITY, 0);
   OH_AVErrCode configRet = OH_VideoEncoder_Configure(videoEnc, format.get());
   if (configRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   // The encoder is ready again.
   OH_AVErrCode prepareRet = OH_VideoEncoder_Prepare(videoEnc);
   if (prepareRet != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

4. (Optional) During output rotation, you can obtain the temporal layer information corresponding to the bitstream.

   You can obtain the temporal layer information based on the configured TGOP parameters and the number of encoded frames.

   The sample code is as follows:

   <!-- @[temporal_scalability_output_layer_by_tgop](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   constexpr int32_t TGOP_SIZE = 3;
   uint32_t g_outPoc = 0;
   // Obtain the relative position in the TGOP based on the number of valid frames in the output callback and determine the layer based on the configuration.
   static void OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       struct OH_AVCodecBufferAttr attr;
       OH_AVErrCode ret = OH_AVBuffer_GetBufferAttr(buffer, &attr);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
       // Set POC to 0 after the I-frame is refreshed.
       if (attr.flags & AVCODEC_BUFFER_FLAGS_SYNC_FRAME) {
           g_outPoc = 0;
       }
       // Skip this step only for the XPS output.
       if (attr.flags != AVCODEC_BUFFER_FLAGS_CODEC_DATA) {
           int32_t tGopInner = g_outPoc % TGOP_SIZE;
           if (tGopInner == 0) {
               // I-frames cannot be dropped in subsequent transmission and decoding processes.
           } else {
               // Non-I-frames can be dropped in subsequent transmission and decoding processes.
           }
           g_outPoc++;
       }
   }
   ```

   Starting from API version 26.0.0, you can obtain temporal layer information through the OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_LAYER_ID field, eliminating the need to calculate the temporal layer based on TGOP parameters and frame output information. A temporal layer number of 0 indicates the base layer, and 1 or above indicates an enhancement layer.

   The sample code is as follows:
   <!-- @[quick_start](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/BasicFeature/Media/AVCodec/entry/src/main/cpp/common/sample_callback.cpp) -->

   ``` C++
   static int32_t GetTemporalLayerID(OH_AVBuffer *buffer)
   {
       int32_t layerID = -1;
       OH_AVFormat *format = OH_AVBuffer_GetParameter(buffer);
       OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_ENCODER_TEMPORAL_LAYER_ID, &layerID);
       return layerID;
   }

   void SampleCallback::OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       if (userData == nullptr) {
           return;
       }
       // ...

       // Obtain the temporal layer information from AVBuffer.
       int32_t layerID = GetTemporalLayerID(buffer);
   }
   ```

5. (Optional) During output, use the temporal layer information obtained in step 4 to implement adaptive transmission or adaptive decoding based on the actual bandwidth or service scenario.

   Based on the temporally scalable bitstream and layer information, select a required layer for transmission, or carry the information to the peer for adaptive decoding.

## LTR

### Available APIs

The LTR feature provides a configuration of the frame-level reference relationship. It is suitable for flexible and complex temporally hierarchical structures.

| Parameter| Description                |
| -------- | ---------------------------- |
| OH_MD_KEY_VIDEO_ENCODER_LTR_FRAME_COUNT  |  Number of LTR frames.|
| OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_MARK_LTR  | Marked as an LTR frame.|
| OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_USE_LTR   | POC number of the LTR frame referenced by the current frame. |

- **OH_MD_KEY_VIDEO_ENCODER_LTR_FRAME_COUNT**: This parameter is set in the configuration phase. The value of this parameter must not be greater than the maximum number of supported LTR frames. For details, see step 3 below.
- **OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_MARK_LTR **: The BL layer and the EL layer to skip are marked as an LTR frame.
- **OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_USE_LTR**: POC number of the frame marked as the LTR frame.

For example, to implement the four-layer temporally hierarchical structure described in [Introduction to Temporally Scalable Video Coding](#introduction-to-temporally-scalable-video-coding), perform the following steps:

1. In the configuration phase, set **OH_MD_KEY_VIDEO_ENCODER_LTR_FRAME_COUNT** to **5**.

2. In the input rotation of the running phase, configure the LTR parameters according to the following table, where **\** means that no configuration is required.

   | Configuration\POC| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
   | -------- |---|---|---|---|---|---|---|---|---|---|----|----|----|----|----|----|----|
   | MARK_LTR | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0  | 0  | 1  | 0  | 0  | 0  | 1  |
   | USE_LTR  | \ | \ | 0 | \ | 0 | \ | 4 | \ | 0 | \ | 8  | \  | 8  | \  | 12 | \  | 8  |

### How to Develop

This section describes only the steps that are different from the basic encoding process. You can learn the basic encoding process in [Asynchronous Video Encoding](video-encoding.md).

1. When creating an encoder instance, check whether the video encoder supports the LTR feature.

   <!-- @[ltr_feature_check](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   constexpr int32_t NEEDED_LTR_COUNT = 5;
   bool isSupported = false;
   int32_t supportedLTRCount = 0;
   // 1.1 Obtain the encoder capability instance. The following uses H.264 as an example.
   OH_AVCapability *cap = OH_AVCodec_GetCapability(OH_AVCODEC_MIMETYPE_VIDEO_AVC, true);
   // 1.2 Check whether the LTR feature is supported.
   isSupported = OH_AVCapability_IsFeatureSupported(cap, VIDEO_ENCODER_LONG_TERM_REFERENCE);
   // 1.3 Determine the number of supported LTR frames.
   if (isSupported) {
       OH_AVFormat *properties = OH_AVCapability_GetFeatureProperties(cap, VIDEO_ENCODER_LONG_TERM_REFERENCE);
       if (!OH_AVFormat_GetIntValue(properties, OH_FEATURE_PROPERTY_KEY_VIDEO_ENCODER_MAX_LTR_FRAME_COUNT,
                                    &supportedLTRCount)) {
           // Handle exceptions.
       }
       OH_AVFormat_Destroy(properties);
       // 1.4 Check whether the number of supported LTR frames meets the structure requirements.
       isSupported = supportedLTRCount >= NEEDED_LTR_COUNT;
   }
   ```

   If the LTR feature is supported and the number of LTR frames meets the requirements, the feature can be enabled.

2. Register the frame channel callback functions.

   The following is an example of the configuration in buffer input mode:

   <!-- @[ltr_buffer_callback_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   // 2.1 Implement the OH_AVCodecOnNeedInputBuffer callback function.
   static void OnNeedInputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       // The index of the input frame buffer is sent to InIndexQueue.
       // The input frame data (specified by buffer) is sent to InBufferQueue.
       // Perform data processing. For details, see:
       // - Write the stream to encode.
       // - Notify the encoder of EOS.
       // - Write the frame parameter.
       OH_AVFormat *format = OH_AVBuffer_GetParameter(buffer);
       if (format == nullptr) {
           // Handle exceptions.
           return;
       }
       // Set per-frame parameters: mark the current frame as an LTR frame and specify the POC of the reference LTR frame.
       constexpr int32_t useLtrFramePoc = 4; // POC of the LTR frame used as a reference. The frame must already be marked as an LTR frame.
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_MARK_LTR, 1);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_USE_LTR, useLtrFramePoc);
       OH_AVBuffer_SetParameter(buffer, format);
       OH_AVFormat_Destroy(format);
       // Notify the encoder that the buffer input is complete.
       OH_AVErrCode ret = OH_VideoEncoder_PushInputBuffer(codec, index);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
   }
    
   // 2.2 Implement the OH_AVCodecOnNewOutputBuffer callback function.
   static void OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       // The index of the output frame buffer is sent to outIndexQueue.
       // The encoded frame data (specified by buffer) is sent to outBufferQueue.
       // Perform data processing. For details, see:
       // - Release the encoded frame.
       // - Record POC and the enabled status of LTR.
       // Obtain the output frame attributes. Use attr.pts as the key to match input and output parameters.
       struct OH_AVCodecBufferAttr attr;
       OH_AVErrCode ret = OH_AVBuffer_GetBufferAttr(buffer, &attr);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
           return;
       }
       // To verify that the reference structure is as expected, read the encoded frame's POC and LTR flag,
       // and compare them with the per-frame MARK_LTR and USE_LTR settings recorded during input.
       OH_AVFormat *format = OH_AVBuffer_GetParameter(buffer);
       if (format != nullptr) {
           int32_t framePoc = -1;
           int32_t isLtrFrame = 0;
           OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PER_FRAME_POC, &framePoc);
           OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PER_FRAME_IS_LTR, &isLtrFrame);
           OH_AVFormat_Destroy(format);
       }
       // Release the encoded frame.
       ret = OH_VideoEncoder_FreeOutputBuffer(codec, index);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
   }
    
   // 2.3 Register the callback functions.
   static OH_AVErrCode RegisterLtrBufferCallbacks(OH_AVCodec *videoEnc)
   {
       // Zero-initialize the callback struct. The framework skips null callbacks when the corresponding events occur.
       OH_AVCodecCallback cb = {};
       cb.onNeedInputBuffer = OnNeedInputBuffer;
       cb.onNewOutputBuffer = OnNewOutputBuffer;
       OH_AVErrCode ret = OH_VideoEncoder_RegisterCallback(videoEnc, cb, nullptr);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
       return ret;
   }
   ```

   The following is an example of the configuration in surface input mode:

   <!-- @[ltr_surface_callback_register](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   // 2.1 Implement the OH_VideoEncoder_OnNeedInputParameter callback function.
   static void OnNeedInputParameter(OH_AVCodec *codec, uint32_t index, OH_AVFormat *parameter, void *userData)
   {
       if (parameter == nullptr) {
           // Exception handling.
           return;
       }
       // The index of the input frame buffer is sent to InIndexQueue.
       // The input frame data (specified by avformat) is sent to InFormatQueue.
       // Perform data processing. For details, see:
       // - Write the stream to encode.
       // - Notify the encoder of EOS.
       // - Write the frame parameter.
       // Set per-frame parameters: mark the current frame as an LTR frame and specify the POC of the reference LTR frame.
       constexpr int32_t useLtrFramePoc = 4; // POC of the LTR frame used as a reference. The frame must already be marked as an LTR frame.
       OH_AVFormat_SetIntValue(parameter, OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_MARK_LTR, 1);
       OH_AVFormat_SetIntValue(parameter, OH_MD_KEY_VIDEO_ENCODER_PER_FRAME_USE_LTR, useLtrFramePoc);
       // Notify the encoder that the frame input is complete.
       OH_AVErrCode ret = OH_VideoEncoder_PushInputParameter(codec, index);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
   }
    
   // 2.2 Implement the OH_AVCodecOnNewOutputBuffer callback function.
   static void OnNewOutputBuffer(OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData)
   {
       // The index of the output frame buffer is sent to outIndexQueue.
       // The encoded frame data (specified by buffer) is sent to outBufferQueue.
       // Perform data processing. For details, see:
       // - Release the encoded frame.
       // - Record POC and the enabled status of LTR.
       // Obtain the output frame attributes. Use attr.pts as the key to match input and output parameters.
       struct OH_AVCodecBufferAttr attr;
       OH_AVErrCode ret = OH_AVBuffer_GetBufferAttr(buffer, &attr);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
           return;
       }
       // To verify that the reference structure is as expected, read the encoded frame's POC and LTR flag,
       // and compare them with the per-frame MARK_LTR and USE_LTR settings recorded during input.
       OH_AVFormat *format = OH_AVBuffer_GetParameter(buffer);
       if (format != nullptr) {
           int32_t framePoc = -1;
           int32_t isLtrFrame = 0;
           OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PER_FRAME_POC, &framePoc);
           OH_AVFormat_GetIntValue(format, OH_MD_KEY_VIDEO_PER_FRAME_IS_LTR, &isLtrFrame);
           OH_AVFormat_Destroy(format);
       }
       // Release the encoded frame.
       ret = OH_VideoEncoder_FreeOutputBuffer(codec, index);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
   }
    
   // 2.3 Register the callback functions.
   // 2.4 Register the frame channel callback functions.
   static OH_AVErrCode RegisterLtrSurfaceCallbacks(OH_AVCodec *videoEnc)
   {
       // Zero-initialize the callback struct. The framework skips null callbacks when the corresponding events occur.
       OH_AVCodecCallback cb = {};
       cb.onNewOutputBuffer = OnNewOutputBuffer;
       OH_AVErrCode ret = OH_VideoEncoder_RegisterCallback(videoEnc, cb, nullptr);
       if (ret != AV_ERR_OK) {
           // Handle exceptions.
       }
       // Register the callback that passes per-frame parameters in Surface input mode.
       OH_VideoEncoder_OnNeedInputParameter inParaCb = OnNeedInputParameter;
       OH_AVErrCode paramRet = OH_VideoEncoder_RegisterParameterCallback(videoEnc, inParaCb, nullptr);
       if (paramRet != AV_ERR_OK) {
           // Handle exceptions.
       }
       return ret != AV_ERR_OK ? ret : paramRet;
   }
   ```

3. In the configuration phase, configure the maximum number of LTR frames.

   <!-- @[ltr_configure_count](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVCodec/CodecCapabilitySample/entry/src/main/cpp/capability/TemporalScalabilityQuery.cpp) -->

   ``` c++
   constexpr int32_t NEEDED_LTR_COUNT = 5;
   // 3.1 Create a temporary AVFormat used for configuration.
   auto format = std::shared_ptr<OH_AVFormat>(OH_AVFormat_Create(), OH_AVFormat_Destroy);
   if (format == nullptr) {
       // Handle exceptions.
   }
   // 3.2 Fill in the key-value pair of the parameter that specifies the number of LTR frames.
   OH_AVFormat_SetIntValue(format.get(), OH_MD_KEY_VIDEO_ENCODER_LTR_FRAME_COUNT, NEEDED_LTR_COUNT);
   // 3.3 Configure the parameters.
   int32_t ret = OH_VideoEncoder_Configure(videoEnc, format.get());
   if (ret != AV_ERR_OK) {
       // Handle exceptions.
   }
   ```

4. (Optional) During output rotation, obtain the temporal layer information corresponding to the bitstream.

   This procedure is the same as that described in the global temporal scalability feature.

   The LTR parameters are configured in the input rotation. You can also record the LTR parameters in the input rotation and find the corresponding input parameters in the output rotation.

5. (Optional) During output rotation, use the temporal layer information obtained for adaptive transmission or decoding.

   This procedure is the same as that described in the global temporal scalability feature.
