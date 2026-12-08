# video_processing_types.h

## Overview

Type definitions for video processing.

**Library**: libvideo_processing.so

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Related module**: [VideoProcessing](capi-media-kit-videoprocessing.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [VideoProcessing_ColorSpaceInfo](capi-videoprocessing-videoprocessing-colorspaceinfo.md) | VideoProcessing_ColorSpaceInfo | The struct describes the color space information of video processing. |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md) | OH_VideoProcessing | Define the video processing object.<br> Define a null pointer of OH_VideoProcessing and call [OH_VideoProcessing_Create](capi-video-processing-h.md#oh_videoprocessing_create) to create a video processing instance. The pointer should be null before creating instance. User can create multiple video processing instances for different processing types. |
| [NativeWindow](capi-videoprocessing-nativewindow.md) | OHNativeWindow | Forward declaration of NativeWindow. |
| [OH_AVFormat](capi-videoprocessing-oh-avformat.md) | OH_AVFormat | Forward declaration of OH_AVFormat. |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md) | VideoProcessing_Callback | Video processing asynchronous callback object type.<br> Define a null pointer of VideoProcessing_Callback and call [OH_VideoProcessingCallback_Create](capi-video-processing-h.md#oh_videoprocessingcallback_create) to create a callback object. The pointer should be null before creating the callback object. Register the callback to a video processing instance by calling [OH_VideoProcessing_RegisterCallback](capi-video-processing-h.md#oh_videoprocessing_registercallback). |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [VideoDetailEnhancer_QualityLevel](#videodetailenhancer_qualitylevel) | VideoDetailEnhancer_QualityLevel | The quality level is used for detail enhancement.<br> It is the value of the key parameter [VIDEO_DETAIL_ENHANCER_PARAMETER_KEY_QUALITY_LEVEL](capi-video-processing-types-h.md#variables). |
| [VideoMetadataGeneratorStyleControl](#videometadatageneratorstylecontrol) | VideoMetadataGeneratorStyleControl | The style control is used for video metadata generator.<br> It is the value of the key parameter [VIDEO_METADATA_GENERATOR_STYLE_CONTROL](capi-video-processing-types-h.md#variables). |
| [VideoProcessing_ErrorCode](#videoprocessing_errorcode) | VideoProcessing_ErrorCode | Video processing error code. |
| [VideoProcessing_State](#videoprocessing_state) | VideoProcessing_State | Video processing states.<br> The state is reported to user by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate). |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_VideoProcessingCallback_OnError)(OH_VideoProcessing\* videoProcessor, VideoProcessing_ErrorCode error, void\* userData)](#oh_videoprocessingcallback_onerror) | OH_VideoProcessingCallback_OnError | The callback function pointer definition for reporting error during video processing.<br> Errors: [VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING](capi-video-processing-types-h.md#videoprocessing_errorcode), the processing is not supported. For example, the color space conversion according to the source and destination videos' properties is not supported. [VIDEO_PROCESSING_ERROR_INVALID_VALUE](capi-video-processing-types-h.md#videoprocessing_errorcode), some property of the video is invalid. For example, the color space of the video is invalid. [VIDEO_PROCESSING_ERROR_NO_MEMORY](capi-video-processing-types-h.md#videoprocessing_errorcode), out of memory. [VIDEO_PROCESSING_ERROR_PROCESS_FAILED](capi-video-processing-types-h.md#videoprocessing_errorcode), some processing error occurs. For more errors, see [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode). |
| [typedef void (\*OH_VideoProcessingCallback_OnState)(OH_VideoProcessing\* videoProcessor, VideoProcessing_State state, void\* userData)](#oh_videoprocessingcallback_onstate) | OH_VideoProcessingCallback_OnState | The callback function pointer definition for reporting video processing state.<br> The state will be [VIDEO_PROCESSING_STATE_RUNNING](capi-video-processing-types-h.md#videoprocessing_state) after [OH_VideoProcessing_Start](capi-video-processing-h.md#oh_videoprocessing_start) is called successfully. The state will be [VIDEO_PROCESSING_STATE_STOPPED](capi-video-processing-types-h.md#videoprocessing_state) after all the buffers cached before [OH_VideoProcessing_Stop](capi-video-processing-h.md#oh_videoprocessing_stop) is called are processed. |
| [typedef void (\*OH_VideoProcessingCallback_OnNewOutputBuffer)(OH_VideoProcessing\* videoProcessor, uint32_t index, void\* userData)](#oh_videoprocessingcallback_onnewoutputbuffer) | OH_VideoProcessingCallback_OnNewOutputBuffer | The callback function pointer definition for reporting a new output buffer is filled with processed data.<br> Every new output buffer's index will report to user once the buffer is filled with processed data. Then call [OH_VideoProcessing_RenderOutputBuffer](capi-video-processing-h.md#oh_videoprocessing_renderoutputbuffer) with the buffer's index to send the output buffer out. If this function is not registered, the output buffer is sent out as soon as the buffer is filled with processed data without reporting. |

### Variables

| Name | Description |
| -- | -- |
| const int32_t VIDEO_PROCESSING_TYPE_COLOR_SPACE_CONVERSION | Used to create a video processing instance for color space conversion.<br> Some capabilities are supported by vendor. Use [OH_VideoProcessing_IsColorSpaceConversionSupported](capi-video-processing-h.md#oh_videoprocessing_iscolorspaceconversionsupported) to query if the conversion is supported.<br>**Since**: 12<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const int32_t VIDEO_PROCESSING_TYPE_COLOR_SPACE_CONVERSION--><!--Device-const int32_t VIDEO_PROCESSING_TYPE_COLOR_SPACE_CONVERSION-End--> |
| const int32_t VIDEO_PROCESSING_TYPE_METADATA_GENERATION | Used to create a video processing instance for metadata generation.<br> Generate HDR vivid metadata for video. The capability is supported by vendor. If the capability is not supported, [OH_VideoProcessing_Create](capi-video-processing-h.md#oh_videoprocessing_create) returns [VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING](capi-video-processing-types-h.md#videoprocessing_errorcode).<br>**Since**: 12<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const int32_t VIDEO_PROCESSING_TYPE_METADATA_GENERATION--><!--Device-const int32_t VIDEO_PROCESSING_TYPE_METADATA_GENERATION-End--> |
| const int32_t VIDEO_PROCESSING_TYPE_DETAIL_ENHANCER | Used to create an video processing instance of detail enhancement.<br> Scale or resize video with the specified quality or just enhance details for rendering without changing its resolution.<br>**Since**: 12<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const int32_t VIDEO_PROCESSING_TYPE_DETAIL_ENHANCER--><!--Device-const int32_t VIDEO_PROCESSING_TYPE_DETAIL_ENHANCER-End--> |
| const char \*VIDEO_DETAIL_ENHANCER_PARAMETER_KEY_QUALITY_LEVEL | The key is used to specify the quality level for video detail enhancement.<br> See [VideoDetailEnhancer_QualityLevel](capi-video-processing-types-h.md#videodetailenhancer_qualitylevel) for its values. Use [OH_VideoProcessing_SetParameter](capi-video-processing-h.md#oh_videoprocessing_setparameter) to set the quality level. Use [OH_VideoProcessing_GetParameter](capi-video-processing-h.md#oh_videoprocessing_getparameter) to get the current quality level.<br>**Since**: 12<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const char *VIDEO_DETAIL_ENHANCER_PARAMETER_KEY_QUALITY_LEVEL--><!--Device-const char *VIDEO_DETAIL_ENHANCER_PARAMETER_KEY_QUALITY_LEVEL-End--> |
| const char \*VIDEO_METADATA_GENERATOR_STYLE_CONTROL | The key is used to specify the style control for video metadata generator.<br> See [VideoMetadataGeneratorStyleControl](capi-video-processing-types-h.md#videometadatageneratorstylecontrol) for its values. Use [OH_AVFormat_SetIntValue](../../apis-avcodec-kit/c-apis/capi-native-avformat-h.md#oh_avformat_setintvalue) to set the mode value into AVFormat parameter. Use [OH_VideoProcessing_SetParameter](capi-video-processing-h.md#oh_videoprocessing_setparameter) to set parameter into video processing instance. Use [OH_VideoProcessing_GetParameter](capi-video-processing-h.md#oh_videoprocessing_getparameter) to get the current mode.<br>**Since**: 22<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const char *VIDEO_METADATA_GENERATOR_STYLE_CONTROL--><!--Device-const char *VIDEO_METADATA_GENERATOR_STYLE_CONTROL-End--> |
| const int32_t VIDEO_PROCESSING_TYPE_AUTOEFFECT_AISR | Used to define video aisr autoeffect in XComponent.<br> Use [OH_VideoProcessing_IsAutoEffectSupported](capi-video-processing-h.md#oh_videoprocessing_isautoeffectsupported) to query if aisr autoeffect is supported.<br>**Since**: 26.0.1<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const int32_t VIDEO_PROCESSING_TYPE_AUTOEFFECT_AISR--><!--Device-const int32_t VIDEO_PROCESSING_TYPE_AUTOEFFECT_AISR-End--> |
| const char \*VIDEO_AUTOEFFECT_ENABLE | Sets the key value for enabling or disabling AutoEffect.<br> Use [OH_AVFormat_SetIntValue](../../apis-avcodec-kit/c-apis/capi-native-avformat-h.md#oh_avformat_setintvalue) to set the enable value (0 is false, 1 is true) to the AVFormat parameter. Use [OH_VideoProcessing_SetAutoEffectParam](capi-video-processing-h.md#oh_videoprocessing_setautoeffectparam) to set the parameters to the video processing instance.<br>**Since**: 26.0.1<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const char *VIDEO_AUTOEFFECT_ENABLE--><!--Device-const char *VIDEO_AUTOEFFECT_ENABLE-End--> |
| const char \*VIDEO_AUTOEFFECT_AISR_STRENGTH | Sets the AISR strength.<br> Use [OH_AVFormat_SetFloatValue](../../apis-avcodec-kit/c-apis/capi-native-avformat-h.md#oh_avformat_setfloatvalue) to set the strength value to the AVFormat parameter. When the value is in the range [0.0, 1.0], the larger the value, the better the image quality, If this parameter is set to a value less than 0, the image quality enhancement is adaptive. Use [OH_VideoProcessing_SetAutoEffectParam](capi-video-processing-h.md#oh_videoprocessing_setautoeffectparam) to set the parameters of the video processing instance.<br>**Since**: 26.0.1<br>**System capability**: SystemCapability.Multimedia.VideoProcessingEngine<br><!--Device-const char *VIDEO_AUTOEFFECT_AISR_STRENGTH--><!--Device-const char *VIDEO_AUTOEFFECT_AISR_STRENGTH-End--> |

## Enum type description

### VideoDetailEnhancer_QualityLevel

```c
enum VideoDetailEnhancer_QualityLevel
```

**Description**

The quality level is used for detail enhancement.<br> It is the value of the key parameter [VIDEO_DETAIL_ENHANCER_PARAMETER_KEY_QUALITY_LEVEL](capi-video-processing-types-h.md#variables).

<!--Device-enum VideoDetailEnhancer_QualityLevel--><!--Device-enum VideoDetailEnhancer_QualityLevel-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

| Enum item | Description |
| -- | -- |
| VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_NONE | No detail enhancement<br><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_NONE--><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_NONE-End--> |
| VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_LOW | A low level of detail enhancement quality but with a fast speed. It's the default level<br><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_LOW--><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_LOW-End--> |
| VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_MEDIUM | A medium level of detail enhancement quality. Its speed is between the low setting and high setting<br><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_MEDIUM--><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_MEDIUM-End--> |
| VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_HIGH | A high level of detail enhancement quality but with a relatively slow speed<br><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_HIGH--><!--Device-VIDEO_DETAIL_ENHANCER_QUALITY_LEVEL_HIGH-End--> |

**Reference**:

OH_VideoProcessing_SetParameter
OH_VideoProcessing_GetParameter


### VideoMetadataGeneratorStyleControl

```c
enum VideoMetadataGeneratorStyleControl
```

**Description**

The style control is used for video metadata generator.<br> It is the value of the key parameter [VIDEO_METADATA_GENERATOR_STYLE_CONTROL](capi-video-processing-types-h.md#variables).

<!--Device-enum VideoMetadataGeneratorStyleControl--><!--Device-enum VideoMetadataGeneratorStyleControl-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 22

| Enum item | Description |
| -- | -- |
| VIDEO_METADATA_GENERATOR_CONTRAST_MODE = 0 | Style Control into contrast mode<br><!--Device-VIDEO_METADATA_GENERATOR_CONTRAST_MODE = 0--><!--Device-VIDEO_METADATA_GENERATOR_CONTRAST_MODE = 0-End--> |
| VIDEO_METADATA_GENERATOR_BRIGHT_MODE = 1 | Style Control into bright mode<br><!--Device-VIDEO_METADATA_GENERATOR_BRIGHT_MODE = 1--><!--Device-VIDEO_METADATA_GENERATOR_BRIGHT_MODE = 1-End--> |

**Reference**:

OH_AVFormat_SetIntValue
OH_VideoProcessing_SetParameter
OH_VideoProcessing_GetParameter


### VideoProcessing_ErrorCode

```c
enum VideoProcessing_ErrorCode
```

**Description**

Video processing error code.

<!--Device-enum VideoProcessing_ErrorCode--><!--Device-enum VideoProcessing_ErrorCode-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

| Enum item | Description |
| -- | -- |
| VIDEO_PROCESSING_SUCCESS | &nbsp;Operation is successful.<br><!--Device-VIDEO_PROCESSING_SUCCESS--><!--Device-VIDEO_PROCESSING_SUCCESS-End--> |
| VIDEO_PROCESSING_ERROR_INVALID_PARAMETER = 401 | &nbsp;Input parameter is invalid. This error is returned for all of the following error conditions: 1 - Invalid input or output video buffer - The video buffer is null. 2 - Invalid parameter - The parameter is null. 3 - Invalid type - The type passed in the create function does not exist.<br><!--Device-VIDEO_PROCESSING_ERROR_INVALID_PARAMETER = 401--><!--Device-VIDEO_PROCESSING_ERROR_INVALID_PARAMETER = 401-End--> |
| VIDEO_PROCESSING_ERROR_UNKNOWN = 29210001 | &nbsp;Some unknown error occurred, such as GPU calculation failure or memcpy failure.<br><!--Device-VIDEO_PROCESSING_ERROR_UNKNOWN = 29210001--><!--Device-VIDEO_PROCESSING_ERROR_UNKNOWN = 29210001-End--> |
| VIDEO_PROCESSING_ERROR_INITIALIZE_FAILED | &nbsp;The global environment initialization for video processing failed, such as failure to initialize the GPU environment.<br><!--Device-VIDEO_PROCESSING_ERROR_INITIALIZE_FAILED--><!--Device-VIDEO_PROCESSING_ERROR_INITIALIZE_FAILED-End--> |
| VIDEO_PROCESSING_ERROR_CREATE_FAILED | &nbsp;Failed to create video processing instance. For example, the number of instances exceeds the upper limit.<br><!--Device-VIDEO_PROCESSING_ERROR_CREATE_FAILED--><!--Device-VIDEO_PROCESSING_ERROR_CREATE_FAILED-End--> |
| VIDEO_PROCESSING_ERROR_PROCESS_FAILED | &nbsp;Failed to process video buffer. For example, the processing times out.<br><!--Device-VIDEO_PROCESSING_ERROR_PROCESS_FAILED--><!--Device-VIDEO_PROCESSING_ERROR_PROCESS_FAILED-End--> |
| VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING | &nbsp;The processing is not supported. You may call OH_VideoProcessing_IsXXXSupported to check whether the capability is supported.<br><!--Device-VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING--><!--Device-VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING-End--> |
| VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED | &nbsp;The operation is not permitted. This may be caused by incorrect status.<br><!--Device-VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED--><!--Device-VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED-End--> |
| VIDEO_PROCESSING_ERROR_NO_MEMORY | &nbsp;Out of memory.<br><!--Device-VIDEO_PROCESSING_ERROR_NO_MEMORY--><!--Device-VIDEO_PROCESSING_ERROR_NO_MEMORY-End--> |
| VIDEO_PROCESSING_ERROR_INVALID_INSTANCE | &nbsp;The video processing instance is invalid. This may be caused by null instance.<br><!--Device-VIDEO_PROCESSING_ERROR_INVALID_INSTANCE--><!--Device-VIDEO_PROCESSING_ERROR_INVALID_INSTANCE-End--> |
| VIDEO_PROCESSING_ERROR_INVALID_VALUE | &nbsp;Input value is invalid. This error is returned for all of the following error conditions: 1 - Invalid input or output video buffer - The video buffer width(height) is too large or colorspace is incorrect. 2 - Invalid parameter - The parameter does not contain valid information, such as detail enhancer level is incorrect.<br><!--Device-VIDEO_PROCESSING_ERROR_INVALID_VALUE--><!--Device-VIDEO_PROCESSING_ERROR_INVALID_VALUE-End--> |

### VideoProcessing_State

```c
enum VideoProcessing_State
```

**Description**

Video processing states.<br> The state is reported to user by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate).

<!--Device-enum VideoProcessing_State--><!--Device-enum VideoProcessing_State-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

| Enum item | Description |
| -- | -- |
| VIDEO_PROCESSING_STATE_RUNNING | Video processing is running<br><!--Device-VIDEO_PROCESSING_STATE_RUNNING--><!--Device-VIDEO_PROCESSING_STATE_RUNNING-End--> |
| VIDEO_PROCESSING_STATE_STOPPED | Video processing is stopped<br><!--Device-VIDEO_PROCESSING_STATE_STOPPED--><!--Device-VIDEO_PROCESSING_STATE_STOPPED-End--> |


## Function description

### OH_VideoProcessingCallback_OnError()

```c
typedef void (*OH_VideoProcessingCallback_OnError)(OH_VideoProcessing* videoProcessor, VideoProcessing_ErrorCode error, void* userData)
```

**Description**

The callback function pointer definition for reporting error during video processing.<br> Errors: [VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING](capi-video-processing-types-h.md#videoprocessing_errorcode), the processing is not supported. For example, the color space conversion according to the source and destination videos' properties is not supported. [VIDEO_PROCESSING_ERROR_INVALID_VALUE](capi-video-processing-types-h.md#videoprocessing_errorcode), some property of the video is invalid. For example, the color space of the video is invalid. [VIDEO_PROCESSING_ERROR_NO_MEMORY](capi-video-processing-types-h.md#videoprocessing_errorcode), out of memory. [VIDEO_PROCESSING_ERROR_PROCESS_FAILED](capi-video-processing-types-h.md#videoprocessing_errorcode), some processing error occurs. For more errors, see [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode).

<!--Device-typedef void (*OH_VideoProcessingCallback_OnError)(OH_VideoProcessing* videoProcessor, VideoProcessing_ErrorCode error, void* userData)--><!--Device-typedef void (*OH_VideoProcessingCallback_OnError)(OH_VideoProcessing* videoProcessor, VideoProcessing_ErrorCode error, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | The video processing instance. |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) error | Error code reporting to user. |
| void\* userData | User's custom data. |

### OH_VideoProcessingCallback_OnState()

```c
typedef void (*OH_VideoProcessingCallback_OnState)(OH_VideoProcessing* videoProcessor, VideoProcessing_State state, void* userData)
```

**Description**

The callback function pointer definition for reporting video processing state.<br> The state will be [VIDEO_PROCESSING_STATE_RUNNING](capi-video-processing-types-h.md#videoprocessing_state) after [OH_VideoProcessing_Start](capi-video-processing-h.md#oh_videoprocessing_start) is called successfully. The state will be [VIDEO_PROCESSING_STATE_STOPPED](capi-video-processing-types-h.md#videoprocessing_state) after all the buffers cached before [OH_VideoProcessing_Stop](capi-video-processing-h.md#oh_videoprocessing_stop) is called are processed.

<!--Device-typedef void (*OH_VideoProcessingCallback_OnState)(OH_VideoProcessing* videoProcessor, VideoProcessing_State state, void* userData)--><!--Device-typedef void (*OH_VideoProcessingCallback_OnState)(OH_VideoProcessing* videoProcessor, VideoProcessing_State state, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | The video processing instance. |
| [VideoProcessing_State](capi-video-processing-types-h.md#videoprocessing_state) state | see [VideoProcessing_State](capi-video-processing-types-h.md#videoprocessing_state). |
| void\* userData | User's custom data. |

### OH_VideoProcessingCallback_OnNewOutputBuffer()

```c
typedef void (*OH_VideoProcessingCallback_OnNewOutputBuffer)(OH_VideoProcessing* videoProcessor, uint32_t index, void* userData)
```

**Description**

The callback function pointer definition for reporting a new output buffer is filled with processed data.<br> Every new output buffer's index will report to user once the buffer is filled with processed data. Then call [OH_VideoProcessing_RenderOutputBuffer](capi-video-processing-h.md#oh_videoprocessing_renderoutputbuffer) with the buffer's index to send the output buffer out. If this function is not registered, the output buffer is sent out as soon as the buffer is filled with processed data without reporting.

<!--Device-typedef void (*OH_VideoProcessingCallback_OnNewOutputBuffer)(OH_VideoProcessing* videoProcessor, uint32_t index, void* userData)--><!--Device-typedef void (*OH_VideoProcessingCallback_OnNewOutputBuffer)(OH_VideoProcessing* videoProcessor, uint32_t index, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | The video processing instance. |
| uint32_t index | The index of the new output buffer. |
| void\* userData | The user's custom data. |


