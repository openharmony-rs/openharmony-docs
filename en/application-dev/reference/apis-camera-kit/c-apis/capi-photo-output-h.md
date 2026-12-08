# photo_output.h

## Overview

The file declares the photo output concepts.

**Library**: libohcamera.so

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Related module**: [OH_Camera](capi-camera-kit-oh-camera.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) | PhotoOutput_Callbacks | The struct describes the callbacks related to photo output. |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md) | Camera_PhotoOutput | The struct describes the photo output object. |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) | OH_Camera_C2PASignatureConfig | Defines the C2PA signature configuration. |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md) | OH_Camera_PhotoCaptureSettingExt | The struct describes the photo capture setting ext. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_onframestart) | OH_PhotoOutput_OnFrameStart | Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output frame start events. |
| [typedef void (\*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput\* photoOutput, Camera_FrameShutterInfo\* info)](#oh_photooutput_onframeshutter) | OH_PhotoOutput_OnFrameShutter | Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report frame shutter events. |
| [typedef void (\*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput\* photoOutput, int32_t frameCount)](#oh_photooutput_onframeend) | OH_PhotoOutput_OnFrameEnd | Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output frame end events. |
| [typedef void (\*OH_PhotoOutput_OnError)(Camera_PhotoOutput\* photoOutput, Camera_ErrorCode errorCode)](#oh_photooutput_onerror) | OH_PhotoOutput_OnError | Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output errors. |
| [typedef void (\*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput\* photoOutput, int32_t frameCount)](#oh_photooutput_captureend) | OH_PhotoOutput_CaptureEnd | Defines the callback invoked when the capture ends. |
| [typedef void (\*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput\* photoOutput, Camera_CaptureStartInfo\* Info)](#oh_photooutput_capturestartwithinfo) | OH_PhotoOutput_CaptureStartWithInfo | Defines the callback invoked when the capture starts. |
| [typedef void (\*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput\* photoOutput, Camera_FrameShutterInfo\* Info)](#oh_photooutput_onframeshutterend) | OH_PhotoOutput_OnFrameShutterEnd | Defines the callback invoked when frame shutter ends. |
| [typedef void (\*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_captureready) | OH_PhotoOutput_CaptureReady | Defines the callback invoked when the camera is ready to take photos. When the callback is received, the next capture can be performed. |
| [typedef void (\*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput\* photoOutput, int64_t duration)](#oh_photooutput_estimatedcaptureduration) | OH_PhotoOutput_EstimatedCaptureDuration | Defines the callback for the estimated capture duration. |
| [typedef void (\*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput\* photoOutput, OH_PhotoNative\* photo)](#oh_photooutput_photoavailable) | OH_PhotoOutput_PhotoAvailable | Defines the callback invoked when a high-resolution photo is available. |
| [typedef void (\*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput\* photoOutput, OH_MediaAsset\* photoAsset)](#oh_photooutput_photoassetavailable) | OH_PhotoOutput_PhotoAssetAvailable | Defines the callback invoked when a photo asset is available. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput\* photoOutput, PhotoOutput_Callbacks\* callback)](#oh_photooutput_registercallback) | - | Registers a callback to listen for photo output events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput\* photoOutput, PhotoOutput_Callbacks\* callback)](#oh_photooutput_unregistercallback) | - | Unregisters the callback used to listen for photo output events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)](#oh_photooutput_registercapturestartwithinfocallback) | - | Registers a callback to listen for capture start events. |
| [Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput\* photoOutput, int deviceDegree, Camera_ImageRotation\* imageRotation)](#oh_photooutput_getphotorotation) | - | Obtains the photo rotation angle. |
| [Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput\* photoOutput, Camera_ImageRotation\* imageRotation)](#oh_photooutput_getphotorotationwithoutdevicedegree) | - | Obtains the photo rotation angle. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)](#oh_photooutput_unregistercapturestartwithinfocallback) | - | Unregisters the callback used to listen for capture start events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureEnd callback)](#oh_photooutput_registercaptureendcallback) | - | Registers a callback to listen for capture end events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureEnd callback)](#oh_photooutput_unregistercaptureendcallback) | - | Unregisters the callback used to listen for capture end events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)](#oh_photooutput_registerframeshutterendcallback) | - | Registers a callback to listen for frame shutter end events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)](#oh_photooutput_unregisterframeshutterendcallback) | - | Unregisters the callback used to listen for frame shutter end events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureReady callback)](#oh_photooutput_registercapturereadycallback) | - | Registers a callback to listen for camera ready events. When the callback is received, the next capture can be performed. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureReady callback)](#oh_photooutput_unregistercapturereadycallback) | - | Unregisters the callback used to listen for camera ready events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)](#oh_photooutput_registerestimatedcapturedurationcallback) | - | Registers a callback to listen for estimated capture duration events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)](#oh_photooutput_unregisterestimatedcapturedurationcallback) | - | Unregisters the callback used to listen for estimated capture duration events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAvailable callback)](#oh_photooutput_registerphotoavailablecallback) | - | Registers a callback to listen for photo availability events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAvailable callback)](#oh_photooutput_unregisterphotoavailablecallback) | - | Unregisters the callback used to listen for photo availability events. |
| [Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)](#oh_photooutput_registerphotoassetavailablecallback) | - | Registers a callback to listen for photo asset availability events. |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)](#oh_photooutput_unregisterphotoassetavailablecallback) | - | Unregisters the callback used to listen for photo asset availability events. |
| [Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_capture) | - | Captures a photo. This function must be called in prior to [OH_PreviewOutput_Release](capi-preview-output-h.md#oh_previewoutput_release). Otherwise, photo capture fails. |
| [Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput\* photoOutput, Camera_PhotoCaptureSetting setting)](#oh_photooutput_capture_withcapturesetting) | - | Captures a photo with photographing parameters. |
| [Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_release) | - | Releases a PhotoOutput instance. |
| [Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_ismirrorsupported) | - | Checks whether mirroring is supported. |
| [Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enablemirror) | - | Enables dynamic photo capture. |
| [Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput\* photoOutput, Camera_Profile\*\* profile)](#oh_photooutput_getactiveprofile) | - | Obtains the profile of a PhotoOutput instance. |
| [Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile\* profile)](#oh_photooutput_deleteprofile) | - | Deletes the profile of a PhotoOutput instance. |
| [Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_ismovingphotosupported) | - | Checks whether moving photos are supported. |
| [Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enablemovingphoto) | - | Enables or disables moving photos. |
| [Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput\* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool\* isSupported)](#oh_photooutput_isphotoqualityprioritizationsupported) | - | Checks whether the specified photo quality prioritization strategy is supported. |
| [Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput\* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)](#oh_photooutput_setphotoqualityprioritization) | - | Sets the photo quality prioritization strategy. |
| [Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput\* photoOutput, OH_Camera_PhotoCaptureSettingExt\* setting)](#oh_photooutput_capture_withcapturesettingext) | - | Captures a photo with photo capture setting extension. |
| [Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput\* photoOutput, OH_Camera_PhotoCaptureSettingExt\*\* setting)](#oh_photooutput_createphotocapturesettingext) | - | Creates a **OH_Camera_PhotoCaptureSettingExt** instance. Release the photo capture setting ext memory by calling [OH_PhotoOutput_DestroyPhotoCaptureSettingExt](capi-photo-output-h.md#oh_photooutput_destroyphotocapturesettingext). |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, uint8_t compressionQuality)](#oh_photocapturesettingext_setcompressionquality) | - | Sets the image compression quality for the photo capture extension configuration. |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, Camera_ImageRotation rotation)](#oh_photocapturesettingext_setimagerotation) | - | Sets the image rotation for the photo capture extension configuration. |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, bool mirror)](#oh_photocapturesettingext_setmirror) | - | Sets the image mirror for the photo capture extension configuration. |
| [Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt\* setting)](#oh_photooutput_destroyphotocapturesettingext) | - | Destroy the photo capture setting ext. |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, Camera_Location location)](#oh_photocapturesettingext_setlocation) | - | Sets the image location for the photo capture extension configuration. |
| [Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enableautoextendedgainmapdelivery) | - | Enables auto extended gainmap delivery. |
| [bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput\* photoOutput)](#oh_photooutput_isautoextendedgainmapdeliverysupported) | - | Checks whether the auto extended gainmap delivery is supported. |
| [Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput\* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool\* isSupported)](#oh_photooutput_isautoauxiliaryphotodeliverysupported) | - | Check if the automatic auxiliary photo delivery is supported. |
| [Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput\* photoOutput, const OH_Camera_AuxiliaryPhotoType\* auxPhotoTypes, uint32_t size, bool enable)](#oh_photooutput_setautoauxiliaryphotosdeliveryenabled) | - | Enable or disable auto auxiliary photo delivery. |
| [Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_isc2pasignaturesupported) | - | Checks whether C2PA signature is supported. |
| [OH_Camera_C2PASignatureConfig\* OH_Camera_C2PASignatureConfig_Create(void)](#oh_camera_c2pasignatureconfig_create) | - | Creates an [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance. Release the C2PA signature configuration by calling [OH_Camera_C2PASignatureConfig_Destroy](capi-photo-output-h.md#oh_camera_c2pasignatureconfig_destroy). |
| [void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig\* config)](#oh_camera_c2pasignatureconfig_destroy) | - | Destroys an [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance. |
| [Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig\* config, const char\* authorName)](#oh_camera_c2pasignatureconfig_setauthorname) | - | Sets the author name for the C2PA signature configuration. |
| [Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig\* config, const char\* authorID)](#oh_camera_c2pasignatureconfig_setauthorid) | - | Sets the author ID for the C2PA signature configuration. |
| [Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput\* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig\* config)](#oh_photooutput_configurec2pasignature) | - | Configures the C2PA signature settings. This function enables or disables C2PA signature and optionally sets the author information for the C2PA signature.<br> Before calling this function, check whether C2PA signature is supported by calling [OH_PhotoOutput_IsC2PASignatureSupported](capi-photo-output-h.md#oh_photooutput_isc2pasignaturesupported). |

## Function description

### OH_PhotoOutput_OnFrameStart()

```c
typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)
```

**Description**

Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output frame start events.

<!--Device-typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |

### OH_PhotoOutput_OnFrameShutter()

```c
typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)
```

**Description**

Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report frame shutter events.

<!--Device-typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [Camera_FrameShutterInfo](capi-oh-camera-camera-frameshutterinfo.md)\* info | Pointer to the frame shutter information. |

### OH_PhotoOutput_OnFrameEnd()

```c
typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)
```

**Description**

Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output frame end events.

<!--Device-typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| int32_t frameCount | Number of frames to be included in the callback. |

### OH_PhotoOutput_OnError()

```c
typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)
```

**Description**

Defines the callback defined in the [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) struct and used to report photo output errors.

<!--Device-typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)--><!--Device-typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) errorCode | Error code reported during photo output. |

**Reference**:

[CAMERA_SERVICE_FATAL_ERROR](capi-camera-h.md#camera_errorcode)


### OH_PhotoOutput_CaptureEnd()

```c
typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)
```

**Description**

Defines the callback invoked when the capture ends.

<!--Device-typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)--><!--Device-typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| int32_t frameCount | Number of frames to be included in the callback. |

### OH_PhotoOutput_CaptureStartWithInfo()

```c
typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)
```

**Description**

Defines the callback invoked when the capture starts.

<!--Device-typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)--><!--Device-typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md)\* Info | the [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md) which is delivered by the callback. |

### OH_PhotoOutput_OnFrameShutterEnd()

```c
typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)
```

**Description**

Defines the callback invoked when frame shutter ends.

<!--Device-typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [Camera_FrameShutterInfo](capi-oh-camera-camera-frameshutterinfo.md)\* Info | the [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md) which is delivered by the callback. |

### OH_PhotoOutput_CaptureReady()

```c
typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)
```

**Description**

Defines the callback invoked when the camera is ready to take photos. When the callback is received, the next capture can be performed.

<!--Device-typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)--><!--Device-typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |

### OH_PhotoOutput_EstimatedCaptureDuration()

```c
typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)
```

**Description**

Defines the callback for the estimated capture duration.

<!--Device-typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)--><!--Device-typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| int64_t duration | Estimated capture duration passed by the callback, measured in milliseconds. |

### OH_PhotoOutput_PhotoAvailable()

```c
typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)
```

**Description**

Defines the callback invoked when a high-resolution photo is available.

<!--Device-typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)--><!--Device-typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [OH_PhotoNative](capi-oh-camera-oh-photonative.md)\* photo | Pointer to OH_PhotoNative passed by the callback. |

### OH_PhotoOutput_PhotoAssetAvailable()

```c
typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)
```

**Description**

Defines the callback invoked when a photo asset is available.

<!--Device-typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)--><!--Device-typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the PhotoOutput instance that transfers the callback. |
| [OH_MediaAsset](../../apis-media-library-kit/c-apis/capi-mediaassetmanager-oh-mediaasset.md)\* photoAsset | Pointer to the media asset passed by the callback. |

### OH_PhotoOutput_RegisterCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)
```

**Description**

Registers a callback to listen for photo output events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)\* callback | Pointer to the target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)
```

**Description**

Unregisters the callback used to listen for photo output events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)\* callback | Pointer to the target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterCaptureStartWithInfoCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)
```

**Description**

Registers a callback to listen for capture start events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureStartWithInfo](capi-photo-output-h.md#oh_photooutput_capturestartwithinfo) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_GetPhotoRotation()

```c
Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)
```

**Description**

Obtains the photo rotation angle.

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| int deviceDegree | Rotation angle of the device. |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)\* imageRotation | Pointer to the rotation angle of the photo. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. **CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree()

```c
Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)
```

**Description**

Obtains the photo rotation angle.

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)\* imageRotation | Pointer to the rotation angle of the photo. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)
```

**Description**

Unregisters the callback used to listen for capture start events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureStartWithInfo](capi-photo-output-h.md#oh_photooutput_capturestartwithinfo) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterCaptureEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)
```

**Description**

Registers a callback to listen for capture end events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureEnd](capi-photo-output-h.md#oh_photooutput_captureend) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterCaptureEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)
```

**Description**

Unregisters the callback used to listen for capture end events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureEnd](capi-photo-output-h.md#oh_photooutput_captureend) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterFrameShutterEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)
```

**Description**

Registers a callback to listen for frame shutter end events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_OnFrameShutterEnd](capi-photo-output-h.md#oh_photooutput_onframeshutterend) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterFrameShutterEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)
```

**Description**

Unregisters the callback used to listen for frame shutter end events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_OnFrameShutterEnd](capi-photo-output-h.md#oh_photooutput_onframeshutterend) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterCaptureReadyCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)
```

**Description**

Registers a callback to listen for camera ready events. When the callback is received, the next capture can be performed.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureReady](capi-photo-output-h.md#oh_photooutput_captureready) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterCaptureReadyCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)
```

**Description**

Unregisters the callback used to listen for camera ready events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_CaptureReady](capi-photo-output-h.md#oh_photooutput_captureready) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)
```

**Description**

Registers a callback to listen for estimated capture duration events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_EstimatedCaptureDuration](capi-photo-output-h.md#oh_photooutput_estimatedcaptureduration) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)
```

**Description**

Unregisters the callback used to listen for estimated capture duration events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_EstimatedCaptureDuration](capi-photo-output-h.md#oh_photooutput_estimatedcaptureduration) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_RegisterPhotoAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)
```

**Description**

Registers a callback to listen for photo availability events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_PhotoAvailable](capi-photo-output-h.md#oh_photooutput_photoavailable) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_UnregisterPhotoAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)
```

**Description**

Unregisters the callback used to listen for photo availability events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_PhotoAvailable](capi-photo-output-h.md#oh_photooutput_photoavailable) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_RegisterPhotoAssetAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)
```

**Description**

Registers a callback to listen for photo asset availability events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_PhotoAssetAvailable](capi-photo-output-h.md#oh_photooutput_photoassetavailable) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)
```

**Description**

Unregisters the callback used to listen for photo asset availability events.

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_PhotoOutput_PhotoAssetAvailable](capi-photo-output-h.md#oh_photooutput_photoassetavailable) callback | Target callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_Capture()

```c
Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)
```

**Description**

Captures a photo. This function must be called in prior to [OH_PreviewOutput_Release](capi-preview-output-h.md#oh_previewoutput_release). Otherwise, photo capture fails.

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SESSION_NOT_RUNNING**: The capture session is not running. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_Capture_WithCaptureSetting()

```c
Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)
```

**Description**

Captures a photo with photographing parameters.

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [Camera_PhotoCaptureSetting](capi-oh-camera-camera-photocapturesetting.md) setting | Photographing parameters, which are defined in the [Camera_PhotoCaptureSetting](capi-oh-camera-camera-photocapturesetting.md) struct. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SESSION_NOT_RUNNING**: The capture session is not running. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_Release()

```c
Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)
```

**Description**

Releases a PhotoOutput instance.

<!--Device-Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_IsMirrorSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**Description**

Checks whether mirroring is supported.

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool\* isSupported | Pointer to the check result for the support of mirroring. **true** if supported, **false**<br>otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_EnableMirror()

```c
Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)
```

**Description**

Enables dynamic photo capture.

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool enabled | Whether to enable or disable dynamic photo capture. **true** to enable, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_GetActiveProfile()

```c
Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)
```

**Description**

Obtains the profile of a PhotoOutput instance.

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\*\* profile | Double pointer to the photo output profile obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_DeleteProfile()

```c
Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)
```

**Description**

Deletes the profile of a PhotoOutput instance.

<!--Device-Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)--><!--Device-Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\* profile | Pointer to the target PhotoOutput instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoOutput_IsMovingPhotoSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**Description**

Checks whether moving photos are supported.

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool\* isSupported | Pointer to the check result for the support of moving photos. **true** if supported, **false**<br>otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_EnableMovingPhoto()

```c
Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)
```

**Description**

Enables or disables moving photos.

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool enabled | Whether to enable moving photos. **true** to enable, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_IsPhotoQualityPrioritizationSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)
```

**Description**

Checks whether the specified photo quality prioritization strategy is supported.

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [Camera_PhotoQualityPrioritization](capi-camera-h.md#camera_photoqualityprioritization) qualityPrioritization | Photo quality prioritization strategy. |
| bool\* isSupported | Pointer to the check result for the support of the specified photo quality prioritization strategy. **true** if supported, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_SetPhotoQualityPrioritization()

```c
Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)
```

**Description**

Sets the photo quality prioritization strategy.

<!--Device-Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)--><!--Device-Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [Camera_PhotoQualityPrioritization](capi-camera-h.md#camera_photoqualityprioritization) qualityPrioritization | Photo quality prioritization strategy. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_OPERATION_NOT_ALLOWED**: The operation is not allowed. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_Capture_WithCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)
```

**Description**

Captures a photo with photo capture setting extension.

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* setting | Pointer to the target OH_Camera_PhotoCaptureSettingExt instance.. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SESSION_NOT_RUNNING**: The capture session is not running. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_CreatePhotoCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)
```

**Description**

Creates a **OH_Camera_PhotoCaptureSettingExt** instance. Release the photo capture setting ext memory by calling [OH_PhotoOutput_DestroyPhotoCaptureSettingExt](capi-photo-output-h.md#oh_photooutput_destroyphotocapturesettingext).

<!--Device-Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\*\* setting | Double pointer to the **OH_Camera_PhotoCaptureSettingExt** instance created, if the function is successfully called. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoCaptureSettingExt_SetCompressionQuality()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)
```

**Description**

Sets the image compression quality for the photo capture extension configuration.

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | Pointer to the photo capture extension settings object. |
| uint8_t compressionQuality | Image compression quality. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_PhotoCaptureSettingExt_SetImageRotation()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)
```

**Description**

Sets the image rotation for the photo capture extension configuration.

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | Pointer to the photo capture extension settings object. |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation) rotation | Image rotation, defined in the Camera_ImageRotation enumeration. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_PhotoCaptureSettingExt_SetMirror()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)
```

**Description**

Sets the image mirror for the photo capture extension configuration.

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | Pointer to the photo capture extension settings object. |
| bool mirror | The switch of the mirror effect. **true** for enabled, **false** for disabled. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_PhotoOutput_DestroyPhotoCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)
```

**Description**

Destroy the photo capture setting ext.

<!--Device-Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* setting | The target [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md) list to be destoryed if the method call succeeds. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. |

### OH_PhotoCaptureSettingExt_SetLocation()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)
```

**Description**

Sets the image location for the photo capture extension configuration.

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | Pointer to the photo capture extension settings object. |
| [Camera_Location](capi-oh-camera-camera-location.md) location | Image location, defined in the Camera_Location enumeration. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_PhotoOutput_EnableAutoExtendedGainmapDelivery()

```c
Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)
```

**Description**

Enables auto extended gainmap delivery.

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool enabled | Whether to enable or disable auto extended gainmap delivery. **true** to enable, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | **CAMERA_OK**: The operation is successful. <br>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect. <br>**CAMERA_OPERATION_NOT_ALLOWED**: The operation is not allowed. <br>**CAMERA_SESSION_NOT_CONFIG**: The capture session is not configured. <br>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal. |

### OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported()

```c
bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)
```

**Description**

Checks whether the auto extended gainmap delivery is supported.

<!--Device-bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)--><!--Device-bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | **true** if supported, **false** otherwise. |

### OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)
```

**Description**

Check if the automatic auxiliary photo delivery is supported.

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | [in] Pointer to the target PhotoOutput instance. |
| [OH_Camera_AuxiliaryPhotoType](capi-camera-h.md#oh_camera_auxiliaryphototype) auxPhotoType | [in] Target auxiliary photo type. |
| bool\* isSupported | [out] Pointer to the check result for the support of capturing auxiliary photo. **true** if supported, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> <li>**CAMERA_ERROR_PARAM_OUT_OF_RANGE**: A parameter is out of the range.</li> <li>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal.</li> </ul> |

### OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled()

```c
Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)
```

**Description**

Enable or disable auto auxiliary photo delivery.

<!--Device-Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)--><!--Device-Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | [in] Pointer to the target PhotoOutput instance. |
| [const OH_Camera_AuxiliaryPhotoType](capi-camera-h.md#oh_camera_auxiliaryphototype)\* auxPhotoTypes | [in] Pointer to the target auxiliary photo types array. |
| uint32_t size | [in] The size of the auxiliary photo types array(number of elements). |
| bool enable | [in] Whether to enable or disable auxiliary photo delivery. **true** to enable, **false** otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> <li>**CAMERA_ERROR_PARAM_OUT_OF_RANGE**: A parameter is out of the range.</li> <li>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal.</li> </ul> |

### OH_PhotoOutput_IsC2PASignatureSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**Description**

Checks whether C2PA signature is supported.

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool\* isSupported | Pointer to the check result for the support of C2PA signature. **true** if supported, **false**<br>otherwise. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK** : The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_Camera_C2PASignatureConfig_Create()

```c
OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)
```

**Description**

Creates an [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance. Release the C2PA signature configuration by calling [OH_Camera_C2PASignatureConfig_Destroy](capi-photo-output-h.md#oh_camera_c2pasignatureconfig_destroy).

<!--Device-OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)--><!--Device-OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Resource release**: OH_Camera_C2PASignatureConfig_Destroy {return};

**Returns**:

| Type | Description |
| -- | -- |
| [OH_Camera_C2PASignatureConfig\*](capi-oh-camera-oh-camera-c2pasignatureconfig.md) | Returns the pointer to the [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance created, or **NULL** if the creation fails. |

### OH_Camera_C2PASignatureConfig_Destroy()

```c
void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)
```

**Description**

Destroys an [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance.

<!--Device-void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)--><!--Device-void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | Pointer to the [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance to destroy. |

### OH_Camera_C2PASignatureConfig_SetAuthorName()

```c
Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)
```

**Description**

Sets the author name for the C2PA signature configuration.

<!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)--><!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | Pointer to the target [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance. |
| const char\* authorName | Pointer to the author name string to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK** : The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_Camera_C2PASignatureConfig_SetAuthorID()

```c
Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)
```

**Description**

Sets the author ID for the C2PA signature configuration.

<!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)--><!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | Pointer to the target [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance. |
| const char\* authorID | Pointer to the author ID string to set. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK** : The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> </ul> |

### OH_PhotoOutput_ConfigureC2PASignature()

```c
Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)
```

**Description**

Configures the C2PA signature settings. This function enables or disables C2PA signature and optionally sets the author information for the C2PA signature.<br> Before calling this function, check whether C2PA signature is supported by calling [OH_PhotoOutput_IsC2PASignatureSupported](capi-photo-output-h.md#oh_photooutput_isc2pasignaturesupported).

<!--Device-Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)--><!--Device-Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)-End-->

**System capability**: SystemCapability.Multimedia.Camera.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | Pointer to the target PhotoOutput instance. |
| bool enableC2PA | Whether to enable C2PA signature. **true** to enable, **false** to disable. |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | Pointer to the [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) instance, which includes the author name and author ID. If **NULL**, the C2PA signature will be generated without author information. |

**Returns**:

| Type | Description |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**: The operation is successful.</li> <li>**CAMERA_INVALID_ARGUMENT**: A parameter is missing or the parameter type is incorrect.</li> <li>**CAMERA_SERVICE_FATAL_ERROR**: The camera service is abnormal.</li> </ul> |


