# video_processing.h

## Overview

Declare video processing functions.<br> Provides SDR content processing for videos, including color space conversion, metadata generation and video scaling.

**Library**: libvideo_processing.so

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Related module**: [VideoProcessing](capi-media-kit-videoprocessing.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [VideoProcessing_ErrorCode OH_VideoProcessing_InitializeEnvironment(void)](#oh_videoprocessing_initializeenvironment) | Initialize global environment for video processing.<br> This function is optional. Typically, this function is called once when the host process is started to initialize the global environment for video processing, which can reduce the time of [OH_VideoProcessing_Create](capi-video-processing-h.md#oh_videoprocessing_create). To deinitialize global environment, call [OH_VideoProcessing_DeinitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_deinitializeenvironment). |
| [VideoProcessing_ErrorCode OH_VideoProcessing_DeinitializeEnvironment(void)](#oh_videoprocessing_deinitializeenvironment) | Deinitialize global environment for video processing.<br> This function is required if [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment) is called. Typically, this function is called when the host process is about to exit to deinitialize the global environment, which is initialized by calling [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment). If there is some video processing instance existing, this function should not be called. If the [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment) is not called, this function should not be called. |
| [bool OH_VideoProcessing_IsColorSpaceConversionSupported(const VideoProcessing_ColorSpaceInfo\* sourceVideoInfo, const VideoProcessing_ColorSpaceInfo\* destinationVideoInfo)](#oh_videoprocessing_iscolorspaceconversionsupported) | Query if the video color space conversion is supported. |
| [bool OH_VideoProcessing_IsMetadataGenerationSupported(const VideoProcessing_ColorSpaceInfo\* sourceVideoInfo)](#oh_videoprocessing_ismetadatagenerationsupported) | Query if the video metadata generation is supported. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_Create(OH_VideoProcessing\*\* videoProcessor, int type)](#oh_videoprocessing_create) | Create a video processing instance. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_Destroy(OH_VideoProcessing\* videoProcessor)](#oh_videoprocessing_destroy) | Destroy the video processing instance.<br> Stop the instance before destroying it. see [OH_VideoProcessing_Stop](capi-video-processing-h.md#oh_videoprocessing_stop). |
| [VideoProcessing_ErrorCode OH_VideoProcessing_RegisterCallback(OH_VideoProcessing\* videoProcessor, const VideoProcessing_Callback\* callback, void\* userData)](#oh_videoprocessing_registercallback) | Register callback object.<br> Register the callback object before starting video processing. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_SetSurface(OH_VideoProcessing\* videoProcessor, const OHNativeWindow\* window)](#oh_videoprocessing_setsurface) | Set the output surface for video processing.<br> Set the output surface before starting video processing. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_GetSurface(OH_VideoProcessing\* videoProcessor, OHNativeWindow\*\* window)](#oh_videoprocessing_getsurface) | Create an input surface.<br> Create the input surface before starting video processing. Call [OH_NativeWindow_DestroyNativeWindow](../../apis-arkgraphics2d/c-apis/capi-external-window-h.md#oh_nativewindow_destroynativewindow) to destroy the input surface. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_SetParameter(OH_VideoProcessing\* videoProcessor, const OH_AVFormat\* parameter)](#oh_videoprocessing_setparameter) | Set parameter for video processing.<br> Add parameter identified by the specified parameter key. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_GetParameter(OH_VideoProcessing\* videoProcessor, OH_AVFormat\* parameter)](#oh_videoprocessing_getparameter) | Get parameter of video processing.<br> Get parameter identified by the specified parameter key. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_Start(OH_VideoProcessing\* videoProcessor)](#oh_videoprocessing_start) | Start video processing instance.<br> After successfully calling this function, the state [VIDEO_PROCESSING_STATE_RUNNING](capi-video-processing-types-h.md#videoprocessing_state) is reported by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate). |
| [VideoProcessing_ErrorCode OH_VideoProcessing_Stop(OH_VideoProcessing\* videoProcessor)](#oh_videoprocessing_stop) | To stop video processing instance.<br> After the video processing instance is stopped successfully, the state [VIDEO_PROCESSING_STATE_STOPPED](capi-video-processing-types-h.md#videoprocessing_state) is reported by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate). |
| [VideoProcessing_ErrorCode OH_VideoProcessing_RenderOutputBuffer(OH_VideoProcessing\* videoProcessor, uint32_t index)](#oh_videoprocessing_renderoutputbuffer) | Send the output buffer out.<br> If the callback function [OH_VideoProcessingCallback_OnNewOutputBuffer](capi-video-processing-types-h.md#oh_videoprocessingcallback_onnewoutputbuffer) is set, the buffer's index is reported to user by the callback function when an output buffer is ready. |
| [VideoProcessing_ErrorCode OH_VideoProcessingCallback_Create(VideoProcessing_Callback\*\* callback)](#oh_videoprocessingcallback_create) | Create a video processing callback object. |
| [VideoProcessing_ErrorCode OH_VideoProcessingCallback_Destroy(VideoProcessing_Callback\* callback)](#oh_videoprocessingcallback_destroy) | Destroy the callback object.<br> The callback object can be destroyed after it is registered to video processing instance. |
| [VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnError(VideoProcessing_Callback\* callback, OH_VideoProcessingCallback_OnError onError)](#oh_videoprocessingcallback_bindonerror) | Bind the [OH_VideoProcessingCallback_OnError](capi-video-processing-types-h.md#oh_videoprocessingcallback_onerror) callback function to callback object. |
| [VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnState(VideoProcessing_Callback\* callback, OH_VideoProcessingCallback_OnState onState)](#oh_videoprocessingcallback_bindonstate) | Bind the [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate) callback function to callback object. |
| [VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnNewOutputBuffer(VideoProcessing_Callback\* callback, OH_VideoProcessingCallback_OnNewOutputBuffer onNewOutputBuffer)](#oh_videoprocessingcallback_bindonnewoutputbuffer) | Bind the [OH_VideoProcessingCallback_OnNewOutputBuffer](capi-video-processing-types-h.md#oh_videoprocessingcallback_onnewoutputbuffer) callback function to callback object. |
| [bool OH_VideoProcessing_IsAutoEffectSupported(uint32_t type)](#oh_videoprocessing_isautoeffectsupported) | Query if the autoeffect is supported. |
| [VideoProcessing_ErrorCode OH_VideoProcessing_UseAutoEffect(uint32_t type, bool enable, const char \*name)](#oh_videoprocessing_useautoeffect) | Specifies whether the type effect is required in the XComponent named name that will be created.<br> Records the mapping between type, enable, and name in the internal map. This should be called before [OH_VideoProcessing_SetAutoEffectParam](capi-video-processing-h.md#oh_videoprocessing_setautoeffectparam). |
| [VideoProcessing_ErrorCode OH_VideoProcessing_SetAutoEffectParam(uint32_t type, const char \*name, const OH_AVFormat \*param)](#oh_videoprocessing_setautoeffectparam) | Sets parameters for the automatic effect associated with the XComponent. Currently, the AutoEffect only takes effect on the last invoked XComponent. |

## Function description

### OH_VideoProcessing_InitializeEnvironment()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_InitializeEnvironment(void)
```

**Description**

Initialize global environment for video processing.<br> This function is optional. Typically, this function is called once when the host process is started to initialize the global environment for video processing, which can reduce the time of [OH_VideoProcessing_Create](capi-video-processing-h.md#oh_videoprocessing_create). To deinitialize global environment, call [OH_VideoProcessing_DeinitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_deinitializeenvironment).

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_InitializeEnvironment(void)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_InitializeEnvironment(void)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if initialization is successful. \n [VIDEO_PROCESSING_ERROR_INITIALIZE_FAILED](capi-video-processing-types-h.md#videoprocessing_errorcode) if initialization is failed. \n You can check if the device GPU is working properly. |

### OH_VideoProcessing_DeinitializeEnvironment()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_DeinitializeEnvironment(void)
```

**Description**

Deinitialize global environment for video processing.<br> This function is required if [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment) is called. Typically, this function is called when the host process is about to exit to deinitialize the global environment, which is initialized by calling [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment). If there is some video processing instance existing, this function should not be called. If the [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment) is not called, this function should not be called.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_DeinitializeEnvironment(void)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_DeinitializeEnvironment(void)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if deinitialization is successful. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if some video processing instance is not destroyed or [OH_VideoProcessing_InitializeEnvironment](capi-video-processing-h.md#oh_videoprocessing_initializeenvironment) is not called. \n |

### OH_VideoProcessing_IsColorSpaceConversionSupported()

```c
bool OH_VideoProcessing_IsColorSpaceConversionSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo, const VideoProcessing_ColorSpaceInfo* destinationVideoInfo)
```

**Description**

Query if the video color space conversion is supported.

<!--Device-bool OH_VideoProcessing_IsColorSpaceConversionSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo, const VideoProcessing_ColorSpaceInfo* destinationVideoInfo)--><!--Device-bool OH_VideoProcessing_IsColorSpaceConversionSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo, const VideoProcessing_ColorSpaceInfo* destinationVideoInfo)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const VideoProcessing_ColorSpaceInfo](capi-videoprocessing-videoprocessing-colorspaceinfo.md)\* sourceVideoInfo | Source video color space information. |
| [const VideoProcessing_ColorSpaceInfo](capi-videoprocessing-videoprocessing-colorspaceinfo.md)\* destinationVideoInfo | Destination video color space information. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <b>true</b> if the video color space conversion is supported. \n <b>false</b> if the video color space conversion is not supported. |

### OH_VideoProcessing_IsMetadataGenerationSupported()

```c
bool OH_VideoProcessing_IsMetadataGenerationSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo)
```

**Description**

Query if the video metadata generation is supported.

<!--Device-bool OH_VideoProcessing_IsMetadataGenerationSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo)--><!--Device-bool OH_VideoProcessing_IsMetadataGenerationSupported(const VideoProcessing_ColorSpaceInfo* sourceVideoInfo)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const VideoProcessing_ColorSpaceInfo](capi-videoprocessing-videoprocessing-colorspaceinfo.md)\* sourceVideoInfo | Source video color space information. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <b>true</b> if the video metadata generation is supported. \n <b>false</b> if the video metadata generation is not supported. |

### OH_VideoProcessing_Create()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_Create(OH_VideoProcessing** videoProcessor, int type)
```

**Description**

Create a video processing instance.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Create(OH_VideoProcessing** videoProcessor, int type)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Create(OH_VideoProcessing** videoProcessor, int type)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\*\* videoProcessor | Output parameter. The *videoProcessor points to a new video processing object. The *videoProcessor must be null before passed in. |
| int type | Use VIDEO_PROCESSING_TYPE_XXX to specify the processing type. The processing type of the instance can not be changed. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if creating a video processing instance successfully. \n [VIDEO_PROCESSING_ERROR_UNSUPPORTED_PROCESSING](capi-video-processing-types-h.md#videoprocessing_errorcode) if the type is not supported. For example, if metadata generation is not supported by vendor, it returns unsupported processing. \n [VIDEO_PROCESSING_ERROR_CREATE_FAILED](capi-video-processing-types-h.md#videoprocessing_errorcode) if failed to create a video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or <b>*</b>instance is <b>not</b> null. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if type is invalid. |

### OH_VideoProcessing_Destroy()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_Destroy(OH_VideoProcessing* videoProcessor)
```

**Description**

Destroy the video processing instance.<br> Stop the instance before destroying it. see [OH_VideoProcessing_Stop](capi-video-processing-h.md#oh_videoprocessing_stop).

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Destroy(OH_VideoProcessing* videoProcessor)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Destroy(OH_VideoProcessing* videoProcessor)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | The video processing instance pointer to be destroyed. It is recommended setting the instance pointer to null after the instance is destroyed. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the instance is destroyed successfully . \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if the instance is still running. |

### OH_VideoProcessing_RegisterCallback()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_RegisterCallback(OH_VideoProcessing* videoProcessor, const VideoProcessing_Callback* callback, void* userData)
```

**Description**

Register callback object.<br> Register the callback object before starting video processing.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_RegisterCallback(OH_VideoProcessing* videoProcessor, const VideoProcessing_Callback* callback, void* userData)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_RegisterCallback(OH_VideoProcessing* videoProcessor, const VideoProcessing_Callback* callback, void* userData)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |
| [const VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\* callback | Callback pointer to be registered. |
| void\* userData | User's custom data pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback is registered successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback is null. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if video processing instance is running. |

### OH_VideoProcessing_SetSurface()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_SetSurface(OH_VideoProcessing* videoProcessor, const OHNativeWindow* window)
```

**Description**

Set the output surface for video processing.<br> Set the output surface before starting video processing.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetSurface(OH_VideoProcessing* videoProcessor, const OHNativeWindow* window)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetSurface(OH_VideoProcessing* videoProcessor, const OHNativeWindow* window)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |
| [const OHNativeWindow](capi-videoprocessing-nativewindow.md)\* window | The output surface pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if setting output surface successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if window is null. |

### OH_VideoProcessing_GetSurface()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_GetSurface(OH_VideoProcessing* videoProcessor, OHNativeWindow** window)
```

**Description**

Create an input surface.<br> Create the input surface before starting video processing. Call [OH_NativeWindow_DestroyNativeWindow](../../apis-arkgraphics2d/c-apis/capi-external-window-h.md#oh_nativewindow_destroynativewindow) to destroy the input surface.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_GetSurface(OH_VideoProcessing* videoProcessor, OHNativeWindow** window)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_GetSurface(OH_VideoProcessing* videoProcessor, OHNativeWindow** window)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |
| [OHNativeWindow](capi-videoprocessing-nativewindow.md)\*\* window | The input surface pointer. For example, it is the output surface of a video decoder. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if operation is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if window is null or <b>*</b>window is <b>not</b> null. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if creating surface failed, input surface is already created or video processing instance is running. |

### OH_VideoProcessing_SetParameter()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_SetParameter(OH_VideoProcessing* videoProcessor, const OH_AVFormat* parameter)
```

**Description**

Set parameter for video processing.<br> Add parameter identified by the specified parameter key.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetParameter(OH_VideoProcessing* videoProcessor, const OH_AVFormat* parameter)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetParameter(OH_VideoProcessing* videoProcessor, const OH_AVFormat* parameter)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | An video processing instance pointer. |
| [const OH_AVFormat](capi-videoprocessing-oh-avformat.md)\* parameter | The parameter for video processing. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if setting parameter is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not an video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if the parameter is null. \n [VIDEO_PROCESSING_ERROR_INVALID_VALUE](capi-video-processing-types-h.md#videoprocessing_errorcode) if some property of the parameter is invalid. For example, the parameter contains unsupported parameter key or value. \n [VIDEO_PROCESSING_ERROR_NO_MEMORY](capi-video-processing-types-h.md#videoprocessing_errorcode) if memory allocation failed. |

### OH_VideoProcessing_GetParameter()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_GetParameter(OH_VideoProcessing* videoProcessor, OH_AVFormat* parameter)
```

**Description**

Get parameter of video processing.<br> Get parameter identified by the specified parameter key.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_GetParameter(OH_VideoProcessing* videoProcessor, OH_AVFormat* parameter)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_GetParameter(OH_VideoProcessing* videoProcessor, OH_AVFormat* parameter)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | An video processing instance pointer. |
| [OH_AVFormat](capi-videoprocessing-oh-avformat.md)\* parameter | The parameter used by the video processing instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if getting parameter is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not an video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if the parameter is null. \n |

### OH_VideoProcessing_Start()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_Start(OH_VideoProcessing* videoProcessor)
```

**Description**

Start video processing instance.<br> After successfully calling this function, the state [VIDEO_PROCESSING_STATE_RUNNING](capi-video-processing-types-h.md#videoprocessing_state) is reported by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate).

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Start(OH_VideoProcessing* videoProcessor)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Start(OH_VideoProcessing* videoProcessor)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the operation is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if output surface is not set, input surface is not created or instance is already running. |

### OH_VideoProcessing_Stop()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_Stop(OH_VideoProcessing* videoProcessor)
```

**Description**

To stop video processing instance.<br> After the video processing instance is stopped successfully, the state [VIDEO_PROCESSING_STATE_STOPPED](capi-video-processing-types-h.md#videoprocessing_state) is reported by callback function [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate).

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Stop(OH_VideoProcessing* videoProcessor)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_Stop(OH_VideoProcessing* videoProcessor)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the operation is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is already stopped. |

### OH_VideoProcessing_RenderOutputBuffer()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_RenderOutputBuffer(OH_VideoProcessing* videoProcessor, uint32_t index)
```

**Description**

Send the output buffer out.<br> If the callback function [OH_VideoProcessingCallback_OnNewOutputBuffer](capi-video-processing-types-h.md#oh_videoprocessingcallback_onnewoutputbuffer) is set, the buffer's index is reported to user by the callback function when an output buffer is ready.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_RenderOutputBuffer(OH_VideoProcessing* videoProcessor, uint32_t index)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_RenderOutputBuffer(OH_VideoProcessing* videoProcessor, uint32_t index)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)\* videoProcessor | A video processing instance pointer. |
| uint32_t index | The output buffer's index. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the operation is successful. \n [VIDEO_PROCESSING_ERROR_INVALID_INSTANCE](capi-video-processing-types-h.md#videoprocessing_errorcode) if instance is null or not a video processing instance. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if index is invalid. \n [VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback OH_VideoProcessing_OnNewOutputBuffer is not set or instance is stopped. |

### OH_VideoProcessingCallback_Create()

```c
VideoProcessing_ErrorCode OH_VideoProcessingCallback_Create(VideoProcessing_Callback** callback)
```

**Description**

Create a video processing callback object.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_Create(VideoProcessing_Callback** callback)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_Create(VideoProcessing_Callback** callback)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\*\* callback | Output parameter. The *callback points to a new callback object. The *callback should be null before creating the callback object. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback object is created successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback is null or <b>*</b>callback is <b>not</b> null. \n [VIDEO_PROCESSING_ERROR_NO_MEMORY](capi-video-processing-types-h.md#videoprocessing_errorcode) if out of memory. |

### OH_VideoProcessingCallback_Destroy()

```c
VideoProcessing_ErrorCode OH_VideoProcessingCallback_Destroy(VideoProcessing_Callback* callback)
```

**Description**

Destroy the callback object.<br> The callback object can be destroyed after it is registered to video processing instance.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_Destroy(VideoProcessing_Callback* callback)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_Destroy(VideoProcessing_Callback* callback)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\* callback | The callback object pointer. It is recommended setting the callback pointer to null after the callback object is destroyed. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback is successfully destroyed. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if callback is null. |

### OH_VideoProcessingCallback_BindOnError()

```c
VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnError(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnError onError)
```

**Description**

Bind the [OH_VideoProcessingCallback_OnError](capi-video-processing-types-h.md#oh_videoprocessingcallback_onerror) callback function to callback object.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnError(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnError onError)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnError(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnError onError)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\* callback | A callback object pointer. |
| [OH_VideoProcessingCallback_OnError](capi-video-processing-types-h.md#oh_videoprocessingcallback_onerror) onError | The callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the function is bound to callback object successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if the callback is null or onError is null. |

### OH_VideoProcessingCallback_BindOnState()

```c
VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnState(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnState onState)
```

**Description**

Bind the [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate) callback function to callback object.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnState(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnState onState)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnState(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnState onState)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\* callback | A callback object pointer. |
| [OH_VideoProcessingCallback_OnState](capi-video-processing-types-h.md#oh_videoprocessingcallback_onstate) onState | The callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the function is bound to callback object successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if the callback is null or onState is null. |

### OH_VideoProcessingCallback_BindOnNewOutputBuffer()

```c
VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnNewOutputBuffer(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnNewOutputBuffer onNewOutputBuffer)
```

**Description**

Bind the [OH_VideoProcessingCallback_OnNewOutputBuffer](capi-video-processing-types-h.md#oh_videoprocessingcallback_onnewoutputbuffer) callback function to callback object.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnNewOutputBuffer(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnNewOutputBuffer onNewOutputBuffer)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessingCallback_BindOnNewOutputBuffer(VideoProcessing_Callback* callback, OH_VideoProcessingCallback_OnNewOutputBuffer onNewOutputBuffer)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)\* callback | A callback object pointer. |
| [OH_VideoProcessingCallback_OnNewOutputBuffer](capi-video-processing-types-h.md#oh_videoprocessingcallback_onnewoutputbuffer) onNewOutputBuffer | The callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | [VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the function is bound to callback object successfully. \n [VIDEO_PROCESSING_ERROR_INVALID_PARAMETER](capi-video-processing-types-h.md#videoprocessing_errorcode) if the callback is null. |

### OH_VideoProcessing_IsAutoEffectSupported()

```c
bool OH_VideoProcessing_IsAutoEffectSupported(uint32_t type)
```

**Description**

Query if the autoeffect is supported.

<!--Device-bool OH_VideoProcessing_IsAutoEffectSupported(uint32_t type)--><!--Device-bool OH_VideoProcessing_IsAutoEffectSupported(uint32_t type)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t type | [in] The autoeffect type to query. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | <ul><li><b>true</b> if the autoeffect is supported.</li> <li><b>false</b> if the autoeffect is not supported.</li></ul> |

### OH_VideoProcessing_UseAutoEffect()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_UseAutoEffect(uint32_t type, bool enable, const char *name)
```

**Description**

Specifies whether the type effect is required in the XComponent named name that will be created.<br> Records the mapping between type, enable, and name in the internal map. This should be called before [OH_VideoProcessing_SetAutoEffectParam](capi-video-processing-h.md#oh_videoprocessing_setautoeffectparam).

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_UseAutoEffect(uint32_t type, bool enable, const char *name)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_UseAutoEffect(uint32_t type, bool enable, const char *name)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t type | [in] Specify AutoEffect to use. |
| bool enable | [in] Enable or disable the type effect in the XComponent named name to be created later. |
| const char \*name | [in] Specifies the name of an XComponent. If the current application has multiple XComponents with the same name, this parameter takes effect only on the first active XComponent. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | <ul><li>[VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the operation is successful.</li> <li>[VIDEO_PROCESSING_ERROR_INVALID_VALUE](capi-video-processing-types-h.md#videoprocessing_errorcode) if type is not [VIDEO_PROCESSING_TYPE_AUTOEFFECT_AISR](capi-video-processing-types-h.md#variables) or name is null.</li> <li>[VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if [OH_VideoProcessing_IsAutoEffectSupported](capi-video-processing-h.md#oh_videoprocessing_isautoeffectsupported) returns false for the type, or the same name has already been registered by calling this function.</li></ul> |

### OH_VideoProcessing_SetAutoEffectParam()

```c
VideoProcessing_ErrorCode OH_VideoProcessing_SetAutoEffectParam(uint32_t type, const char *name, const OH_AVFormat *param)
```

**Description**

Sets parameters for the automatic effect associated with the XComponent. Currently, the AutoEffect only takes effect on the last invoked XComponent.

<!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetAutoEffectParam(uint32_t type, const char *name, const OH_AVFormat *param)--><!--Device-VideoProcessing_ErrorCode OH_VideoProcessing_SetAutoEffectParam(uint32_t type, const char *name, const OH_AVFormat *param)-End-->

**System capability**: SystemCapability.Multimedia.VideoProcessingEngine

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t type | [in] Specify AutoEffect to use. |
| const char \*name | [in] Specifies the name of an XComponent. If the current application has multiple XComponents with the same name, this parameter takes effect only on the first active XComponent. |
| [const OH_AVFormat](capi-videoprocessing-oh-avformat.md) \*param | [in] The parameter according to the type see video_processing_type.h. |

**Returns**:

| Type | Description |
| -- | -- |
| [VideoProcessing_ErrorCode](capi-video-processing-types-h.md#videoprocessing_errorcode) | <ul><li>[VIDEO_PROCESSING_SUCCESS](capi-video-processing-types-h.md#videoprocessing_errorcode) if the operation is successful.</li> <li>[VIDEO_PROCESSING_ERROR_INVALID_VALUE](capi-video-processing-types-h.md#videoprocessing_errorcode) if the name is nullptr or the param value is invalid.</li> <li>[VIDEO_PROCESSING_ERROR_OPERATION_NOT_PERMITTED](capi-video-processing-types-h.md#videoprocessing_errorcode) if [OH_VideoProcessing_IsAutoEffectSupported](capi-video-processing-h.md#oh_videoprocessing_isautoeffectsupported) returns false for the type, or name does not match any registered name, or the VPE instance has not been created or [OH_VideoProcessing_UseAutoEffect](capi-video-processing-h.md#oh_videoprocessing_useautoeffect) has not been called for the name.</li> <li>[VIDEO_PROCESSING_ERROR_UNKNOWN](capi-video-processing-types-h.md#videoprocessing_errorcode) if an internal algorithm error occurs.</li></ul> |


