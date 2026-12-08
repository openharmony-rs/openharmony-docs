# photo_output.h

## 概述

声明拍照输出概念。

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**相关模块：** [OH_Camera](capi-camera-kit-oh-camera.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md) | PhotoOutput_Callbacks | 拍照输出的回调。 |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md) | Camera_PhotoOutput | 拍照输出对象。<br> 可以使用[OH_CameraManager_CreatePhotoOutput](capi-camera-manager-h.md#oh_cameramanager_createphotooutput)方法创建指针。 |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md) | OH_Camera_PhotoCaptureSettingExt | 扩展拍照设置对象（提供镜像、旋转等基础拍照配置，支持连续调节图片压缩质量）。 |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md) | OH_Camera_C2PASignatureConfig | C2PA（Coalition for Content Provenance and Authenticity）签名配置。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_onframestart) | OH_PhotoOutput_OnFrameStart | 在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧启动回调。 |
| [typedef void (\*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput\* photoOutput, Camera_FrameShutterInfo\* info)](#oh_photooutput_onframeshutter) | OH_PhotoOutput_OnFrameShutter | 在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧快门回调。 |
| [typedef void (\*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput\* photoOutput, int32_t frameCount)](#oh_photooutput_onframeend) | OH_PhotoOutput_OnFrameEnd | 在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧结束回调。 |
| [typedef void (\*OH_PhotoOutput_OnError)(Camera_PhotoOutput\* photoOutput, Camera_ErrorCode errorCode)](#oh_photooutput_onerror) | OH_PhotoOutput_OnError | 在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出错误回调。 |
| [typedef void (\*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput\* photoOutput, int32_t frameCount)](#oh_photooutput_captureend) | OH_PhotoOutput_CaptureEnd | 拍照结束回调。 |
| [typedef void (\*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput\* photoOutput, Camera_CaptureStartInfo\* Info)](#oh_photooutput_capturestartwithinfo) | OH_PhotoOutput_CaptureStartWithInfo | 拍照开始回调。 |
| [typedef void (\*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput\* photoOutput, Camera_FrameShutterInfo\* Info)](#oh_photooutput_onframeshutterend) | OH_PhotoOutput_OnFrameShutterEnd | 拍照曝光结束回调。 |
| [typedef void (\*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_captureready) | OH_PhotoOutput_CaptureReady | 拍照准备就绪回调。收到回调后，可以继续进行下一次拍照。 |
| [typedef void (\*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput\* photoOutput, int64_t duration)](#oh_photooutput_estimatedcaptureduration) | OH_PhotoOutput_EstimatedCaptureDuration | 预计拍照时间回调。 |
| [typedef void (\*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput\* photoOutput, OH_PhotoNative\* photo)](#oh_photooutput_photoavailable) | OH_PhotoOutput_PhotoAvailable | 照片输出可用高分辨率图像回调。 |
| [typedef void (\*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput\* photoOutput, OH_MediaAsset\* photoAsset)](#oh_photooutput_photoassetavailable) | OH_PhotoOutput_PhotoAssetAvailable | 输出照片资源可用回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput\* photoOutput, PhotoOutput_Callbacks\* callback)](#oh_photooutput_registercallback) | - | 注册拍照输出更改事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput\* photoOutput, PhotoOutput_Callbacks\* callback)](#oh_photooutput_unregistercallback) | - | 注销拍照输出更改事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)](#oh_photooutput_registercapturestartwithinfocallback) | - | 注册拍照开始事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput\* photoOutput, int deviceDegree, Camera_ImageRotation\* imageRotation)](#oh_photooutput_getphotorotation) | - | 获取照片旋转角度。 |
| [Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput\* photoOutput, Camera_ImageRotation\* imageRotation)](#oh_photooutput_getphotorotationwithoutdevicedegree) | - | 获取照片旋转角度。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)](#oh_photooutput_unregistercapturestartwithinfocallback) | - | 注销拍照开始事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureEnd callback)](#oh_photooutput_registercaptureendcallback) | - | 注册拍照结束事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureEnd callback)](#oh_photooutput_unregistercaptureendcallback) | - | 注销拍照结束事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)](#oh_photooutput_registerframeshutterendcallback) | - | 注册拍照曝光结束事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)](#oh_photooutput_unregisterframeshutterendcallback) | - | 注销拍照曝光结束事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureReady callback)](#oh_photooutput_registercapturereadycallback) | - | 注册拍照就绪事件回调。收到回调后，可以继续进行下一次拍照。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_CaptureReady callback)](#oh_photooutput_unregistercapturereadycallback) | - | 注销拍照就绪事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)](#oh_photooutput_registerestimatedcapturedurationcallback) | - | 注册预计拍照时间事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)](#oh_photooutput_unregisterestimatedcapturedurationcallback) | - | 注销预计拍照时间事件回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAvailable callback)](#oh_photooutput_registerphotoavailablecallback) | - | 注册输出照片可用回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAvailable callback)](#oh_photooutput_unregisterphotoavailablecallback) | - | 注销输出照片可用回调。 |
| [Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)](#oh_photooutput_registerphotoassetavailablecallback) | - | 注册输出照片资源可用回调。 |
| [Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput\* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)](#oh_photooutput_unregisterphotoassetavailablecallback) | - | 注销输出照片资源可用回调。 |
| [Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_capture) | - | 拍摄照片。 <br>必须在[OH_PreviewOutput_Release](capi-preview-output-h.md#oh_previewoutput_release)之前调用，否则会导致无法拍照。 |
| [Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput\* photoOutput, Camera_PhotoCaptureSetting setting)](#oh_photooutput_capture_withcapturesetting) | - | 使用捕获设置捕获拍照。 |
| [Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput\* photoOutput)](#oh_photooutput_release) | - | 释放拍照输出。 |
| [Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_ismirrorsupported) | - | 检查是否支持镜像拍照。 |
| [Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enablemirror) | - | 是否启用动态照片镜像拍照。 |
| [Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput\* photoOutput, Camera_Profile\*\* profile)](#oh_photooutput_getactiveprofile) | - | 获取当前照片输出配置文件。 |
| [Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile\* profile)](#oh_photooutput_deleteprofile) | - | 删除照片配置文件实例。 |
| [Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_ismovingphotosupported) | - | 检查是否支持动态照片。 |
| [Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enablemovingphoto) | - | 是否启用动态照片。 |
| [Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput\* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool\* isSupported)](#oh_photooutput_isphotoqualityprioritizationsupported) | - | 检查是否支持指定的拍照画质优先策略。 |
| [Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput\* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)](#oh_photooutput_setphotoqualityprioritization) | - | 设置拍照画质优先策略。 |
| [Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput\* photoOutput, OH_Camera_PhotoCaptureSettingExt\* setting)](#oh_photooutput_capture_withcapturesettingext) | - | 使用扩展拍照设置执行拍照操作。 |
| [Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput\* photoOutput, OH_Camera_PhotoCaptureSettingExt\*\* setting)](#oh_photooutput_createphotocapturesettingext) | - | 创建拍照扩展设置实例。 |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, uint8_t compressionQuality)](#oh_photocapturesettingext_setcompressionquality) | - | 拍照扩展设置中的图片压缩质量。 |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, Camera_ImageRotation rotation)](#oh_photocapturesettingext_setimagerotation) | - | 拍照扩展设置中的图像旋转角度。 |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, bool mirror)](#oh_photocapturesettingext_setmirror) | - | 拍照扩展设置中的镜像效果。 |
| [Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt\* setting)](#oh_photooutput_destroyphotocapturesettingext) | - | 销毁拍照扩展设置对象的实例。 |
| [Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt\* photoCaptureSettingExt, Camera_Location location)](#oh_photocapturesettingext_setlocation) | - | 拍照扩展设置中的图片位置信息。 |
| [Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput\* photoOutput, bool enabled)](#oh_photooutput_enableautoextendedgainmapdelivery) | - | 是否启用自动扩展增益图（Gainmap）的输出。 |
| [bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput\* photoOutput)](#oh_photooutput_isautoextendedgainmapdeliverysupported) | - | 检查是否支持自动扩展增益图（Gainmap）的输出。 |
| [Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput\* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool\* isSupported)](#oh_photooutput_isautoauxiliaryphotodeliverysupported) | - | 检查设备是否支持拍照自动输出辅助图。 |
| [Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput\* photoOutput, const OH_Camera_AuxiliaryPhotoType\* auxPhotoTypes, uint32_t size, bool enable)](#oh_photooutput_setautoauxiliaryphotosdeliveryenabled) | - | 启用或禁用拍照自动回传指定类型的辅助图。 |
| [Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput\* photoOutput, bool\* isSupported)](#oh_photooutput_isc2pasignaturesupported) | - | 检查是否支持C2PA签名。 |
| [OH_Camera_C2PASignatureConfig\* OH_Camera_C2PASignatureConfig_Create(void)](#oh_camera_c2pasignatureconfig_create) | - | 创建[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例。 通过调用[OH_Camera_C2PASignatureConfig_Destroy](capi-photo-output-h.md#oh_camera_c2pasignatureconfig_destroy)销毁C2PA签名配置。 |
| [void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig\* config)](#oh_camera_c2pasignatureconfig_destroy) | - | 销毁[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例。 |
| [Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig\* config, const char\* authorName)](#oh_camera_c2pasignatureconfig_setauthorname) | - | 设置C2PA签名配置中的作者名称。 |
| [Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig\* config, const char\* authorID)](#oh_camera_c2pasignatureconfig_setauthorid) | - | 设置C2PA签名配置中的作者ID。 |
| [Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput\* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig\* config)](#oh_photooutput_configurec2pasignature) | - | 配置C2PA签名设置。该函数用于启用或禁用C2PA签名，并可选地设置C2PA签名的作者信息。<br> 调用该函数前，需先通过[OH_PhotoOutput_IsC2PASignatureSupported](capi-photo-output-h.md#oh_photooutput_isc2pasignaturesupported)检查是否支持C2PA签名。 |

## 函数说明

### OH_PhotoOutput_OnFrameStart()

```c
typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)
```

**描述：**

在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧启动回调。

<!--Device-typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameStart)(Camera_PhotoOutput* photoOutput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |

### OH_PhotoOutput_OnFrameShutter()

```c
typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)
```

**描述：**

在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧快门回调。

<!--Device-typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameShutter)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* info)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [Camera_FrameShutterInfo](capi-oh-camera-camera-frameshutterinfo.md)\* info | 回调传递的帧快门回调信息。 |

### OH_PhotoOutput_OnFrameEnd()

```c
typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)
```

**描述：**

在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出帧结束回调。

<!--Device-typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| int32_t frameCount | 回调传递的帧计数。 |

### OH_PhotoOutput_OnError()

```c
typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)
```

**描述：**

在[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)中被调用的拍照输出错误回调。

<!--Device-typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)--><!--Device-typedef void (*OH_PhotoOutput_OnError)(Camera_PhotoOutput* photoOutput, Camera_ErrorCode errorCode)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) errorCode | 拍照输出的错误码。 |

**参考：**

[CAMERA_SERVICE_FATAL_ERROR](capi-camera-h.md#camera_errorcode)


### OH_PhotoOutput_CaptureEnd()

```c
typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)
```

**描述：**

拍照结束回调。

<!--Device-typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)--><!--Device-typedef void (*OH_PhotoOutput_CaptureEnd)(Camera_PhotoOutput* photoOutput, int32_t frameCount)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| int32_t frameCount | 回调传递的帧数。 |

### OH_PhotoOutput_CaptureStartWithInfo()

```c
typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)
```

**描述：**

拍照开始回调。

<!--Device-typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)--><!--Device-typedef void (*OH_PhotoOutput_CaptureStartWithInfo)(Camera_PhotoOutput* photoOutput, Camera_CaptureStartInfo* Info)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md)\* Info | the [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md) which is delivered by the callback. |

### OH_PhotoOutput_OnFrameShutterEnd()

```c
typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)
```

**描述：**

拍照曝光结束回调。

<!--Device-typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)--><!--Device-typedef void (*OH_PhotoOutput_OnFrameShutterEnd)(Camera_PhotoOutput* photoOutput, Camera_FrameShutterInfo* Info)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [Camera_FrameShutterInfo](capi-oh-camera-camera-frameshutterinfo.md)\* Info | the [Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md) which is delivered by the callback. |

### OH_PhotoOutput_CaptureReady()

```c
typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)
```

**描述：**

拍照准备就绪回调。收到回调后，可以继续进行下一次拍照。

<!--Device-typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)--><!--Device-typedef void (*OH_PhotoOutput_CaptureReady)(Camera_PhotoOutput* photoOutput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |

### OH_PhotoOutput_EstimatedCaptureDuration()

```c
typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)
```

**描述：**

预计拍照时间回调。

<!--Device-typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)--><!--Device-typedef void (*OH_PhotoOutput_EstimatedCaptureDuration)(Camera_PhotoOutput* photoOutput, int64_t duration)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| int64_t duration | 回调传递的预计拍照时间，单位毫秒。 |

### OH_PhotoOutput_PhotoAvailable()

```c
typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)
```

**描述：**

照片输出可用高分辨率图像回调。

<!--Device-typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)--><!--Device-typedef void (*OH_PhotoOutput_PhotoAvailable)(Camera_PhotoOutput* photoOutput, OH_PhotoNative* photo)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [OH_PhotoNative](capi-oh-camera-oh-photonative.md)\* photo | 回调传递的OH_PhotoNative。 |

### OH_PhotoOutput_PhotoAssetAvailable()

```c
typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)
```

**描述：**

输出照片资源可用回调。

<!--Device-typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)--><!--Device-typedef void (*OH_PhotoOutput_PhotoAssetAvailable)(Camera_PhotoOutput* photoOutput, OH_MediaAsset* photoAsset)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递回调的拍照输出实例。 |
| [OH_MediaAsset](../../apis-media-library-kit/c-apis/capi-mediaassetmanager-oh-mediaasset.md)\* photoAsset | 回调传递的媒体资源。 |

### OH_PhotoOutput_RegisterCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)
```

**描述：**

注册拍照输出更改事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)\* callback | 要注册的拍照输出更改事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)
```

**描述：**

注销拍照输出更改事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCallback(Camera_PhotoOutput* photoOutput, PhotoOutput_Callbacks* callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)\* callback | 要注销的拍照输出更改事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterCaptureStartWithInfoCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)
```

**描述：**

注册拍照开始事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureStartWithInfo](capi-photo-output-h.md#oh_photooutput_capturestartwithinfo) callback | 要注册的拍照开始事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_GetPhotoRotation()

```c
Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)
```

**描述：**

获取照片旋转角度。

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotation(Camera_PhotoOutput* photoOutput, int deviceDegree, Camera_ImageRotation* imageRotation)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于获取照片旋转角度的拍照输出实例。 |
| int deviceDegree | 当前设备旋转角度。 |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)\* imageRotation | 照片旋转角度的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree()

```c
Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)
```

**描述：**

获取照片旋转角度。

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetPhotoRotationWithoutDeviceDegree(Camera_PhotoOutput* photoOutput, Camera_ImageRotation* imageRotation)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于获取照片旋转角度的拍照输出实例。 |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)\* imageRotation | 照片旋转角度的结果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)
```

**描述：**

注销拍照开始事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureStartWithInfoCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureStartWithInfo callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureStartWithInfo](capi-photo-output-h.md#oh_photooutput_capturestartwithinfo) callback | 要注销的拍照开始事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterCaptureEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)
```

**描述：**

注册拍照结束事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureEnd](capi-photo-output-h.md#oh_photooutput_captureend) callback | 要注册的拍照结束事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterCaptureEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)
```

**描述：**

注销拍照结束事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureEnd callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureEnd](capi-photo-output-h.md#oh_photooutput_captureend) callback | 要注销的拍照结束事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterFrameShutterEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)
```

**描述：**

注册拍照曝光结束事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_OnFrameShutterEnd](capi-photo-output-h.md#oh_photooutput_onframeshutterend) callback | 要注册的拍照曝光结束事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterFrameShutterEndCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)
```

**描述：**

注销拍照曝光结束事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterFrameShutterEndCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_OnFrameShutterEnd callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_OnFrameShutterEnd](capi-photo-output-h.md#oh_photooutput_onframeshutterend) callback | 要注销的拍照曝光结束事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterCaptureReadyCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)
```

**描述：**

注册拍照就绪事件回调。收到回调后，可以继续进行下一次拍照。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureReady](capi-photo-output-h.md#oh_photooutput_captureready) callback | 要注册的拍照就绪事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterCaptureReadyCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)
```

**描述：**

注销拍照就绪事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterCaptureReadyCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_CaptureReady callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_CaptureReady](capi-photo-output-h.md#oh_photooutput_captureready) callback | 要注销的拍照就绪事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)
```

**描述：**

注册预计拍照时间事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_EstimatedCaptureDuration](capi-photo-output-h.md#oh_photooutput_estimatedcaptureduration) callback | 要注册的预计拍照时间事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)
```

**描述：**

注销预计拍照时间事件回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterEstimatedCaptureDurationCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_EstimatedCaptureDuration callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_EstimatedCaptureDuration](capi-photo-output-h.md#oh_photooutput_estimatedcaptureduration) callback | 要注销的预计拍照时间事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_RegisterPhotoAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)
```

**描述：**

注册输出照片可用回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_PhotoAvailable](capi-photo-output-h.md#oh_photooutput_photoavailable) callback | 要注册的输出照片可用回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_UnregisterPhotoAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)
```

**描述：**

注销输出照片可用回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAvailable callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_PhotoAvailable](capi-photo-output-h.md#oh_photooutput_photoavailable) callback | 要注销的输出照片可用回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_RegisterPhotoAssetAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)
```

**描述：**

注册输出照片资源可用回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_RegisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_PhotoAssetAvailable](capi-photo-output-h.md#oh_photooutput_photoassetavailable) callback | 要注册的输出照片资源可用回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback()

```c
Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)
```

**描述：**

注销输出照片资源可用回调。

<!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)--><!--Device-Camera_ErrorCode OH_PhotoOutput_UnregisterPhotoAssetAvailableCallback(Camera_PhotoOutput* photoOutput, OH_PhotoOutput_PhotoAssetAvailable callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_PhotoOutput_PhotoAssetAvailable](capi-photo-output-h.md#oh_photooutput_photoassetavailable) callback | 要注销的输出照片资源可用回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_Capture()

```c
Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)
```

**描述：**

拍摄照片。 <br>必须在[OH_PreviewOutput_Release](capi-preview-output-h.md#oh_previewoutput_release)之前调用，否则会导致无法拍照。

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture(Camera_PhotoOutput* photoOutput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于捕获拍照的拍照输出实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SESSION_NOT_RUNNING：捕获会话未运行。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_Capture_WithCaptureSetting()

```c
Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)
```

**描述：**

使用捕获设置捕获拍照。

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSetting(Camera_PhotoOutput* photoOutput, Camera_PhotoCaptureSetting setting)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于捕获拍照的拍照输出实例。 |
| [Camera_PhotoCaptureSetting](capi-oh-camera-camera-photocapturesetting.md) setting | 用于捕获拍照的[Camera_PhotoCaptureSetting](capi-oh-camera-camera-photocapturesetting.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SESSION_NOT_RUNNING：捕获会话未运行。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_Release()

```c
Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)
```

**描述：**

释放拍照输出。

<!--Device-Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Release(Camera_PhotoOutput* photoOutput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 要释放的拍照输出实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_IsMirrorSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**描述：**

检查是否支持镜像拍照。

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsMirrorSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例，用于检查是否支持镜像。 |
| bool\* isSupported | 是否支持镜像的结果。true表示支持镜像，false表示不支持。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_EnableMirror()

```c
Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)
```

**描述：**

是否启用动态照片镜像拍照。

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMirror(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例，用于确认是否启用镜像拍照。 |
| bool enabled | 是否启用动态照片镜像拍照的结果，true为开启动态照片镜像拍照，false为关闭动态照片镜像拍照。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_GetActiveProfile()

```c
Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)
```

**描述：**

获取当前照片输出配置文件。

<!--Device-Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)--><!--Device-Camera_ErrorCode OH_PhotoOutput_GetActiveProfile(Camera_PhotoOutput* photoOutput, Camera_Profile** profile)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 传递当前配置文件的拍照输出实例。 |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\*\* profile | 如果方法调用成功，将记录照片输出配置文件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_DeleteProfile()

```c
Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)
```

**描述：**

删除照片配置文件实例。

<!--Device-Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)--><!--Device-Camera_ErrorCode OH_PhotoOutput_DeleteProfile(Camera_Profile* profile)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\* profile | 要被删除的照片配置文件实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoOutput_IsMovingPhotoSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**描述：**

检查是否支持动态照片。

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsMovingPhotoSupported(Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于检查是否支持动态照片的拍照输出实例。 |
| bool\* isSupported | 是否支持动态照片的结果。true表示支持动态照片，false表示不支持。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_EnableMovingPhoto()

```c
Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)
```

**描述：**

是否启用动态照片。

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableMovingPhoto(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于启用或禁用动态照片的拍照输出实例。 |
| bool enabled | 是否启用动态照片。true表示启用动态照片，false表示不启用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_IsPhotoQualityPrioritizationSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)
```

**描述：**

检查是否支持指定的拍照画质优先策略。

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsPhotoQualityPrioritizationSupported(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization, bool* isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于获取是否支持拍照画质优先策略的拍照输出实例。 |
| [Camera_PhotoQualityPrioritization](capi-camera-h.md#camera_photoqualityprioritization) qualityPrioritization | 要检查的拍照画质优先策略。 |
| bool\* isSupported | 是否支持指定的拍照画质优先策略。true表示支持，false表示不支持。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_SetPhotoQualityPrioritization()

```c
Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)
```

**描述：**

设置拍照画质优先策略。

<!--Device-Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)--><!--Device-Camera_ErrorCode OH_PhotoOutput_SetPhotoQualityPrioritization(Camera_PhotoOutput* photoOutput, Camera_PhotoQualityPrioritization qualityPrioritization)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于设置拍照画质优先策略的拍照输出实例。 |
| [Camera_PhotoQualityPrioritization](capi-camera-h.md#camera_photoqualityprioritization) qualityPrioritization | 要设置的拍照画质优先策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_Capture_WithCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)
```

**描述：**

使用扩展拍照设置执行拍照操作。

<!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_Capture_WithCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt* setting)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 拍照输出实例。 |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* setting | 指向扩展拍照设置实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SESSION_NOT_RUNNING：捕获会话未运行。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoOutput_CreatePhotoCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)
```

**描述：**

创建拍照扩展设置实例。

<!--Device-Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_CreatePhotoCaptureSettingExt(Camera_PhotoOutput* photoOutput, OH_Camera_PhotoCaptureSettingExt** setting)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | photoOutput 拍照输出实例。 |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\*\* setting | 如果方法调用成功，setting指向创建的OH_Camera_PhotoCaptureSettingExt实例指针的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_PhotoCaptureSettingExt_SetCompressionQuality()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)
```

**描述：**

拍照扩展设置中的图片压缩质量。

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetCompressionQuality(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, uint8_t compressionQuality)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | 指向扩展拍照设置实例的指针。 |
| uint8_t compressionQuality | 图片压缩质量，取值范围（1, 100），取值越大生成的图片质量越高，1 为最低质量，100 为最高质量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。 |

### OH_PhotoCaptureSettingExt_SetImageRotation()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)
```

**描述：**

拍照扩展设置中的图像旋转角度。

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetImageRotation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_ImageRotation rotation)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | 指向扩展拍照设置实例的指针。 |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation) rotation | 图像旋转角度，定义在[Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)枚举中。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。 |

### OH_PhotoCaptureSettingExt_SetMirror()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)
```

**描述：**

拍照扩展设置中的镜像效果。

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetMirror(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, bool mirror)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | 指向扩展拍照设置实例的指针。 |
| bool mirror | 镜像效果开关。true表示启用，false表示禁用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。 |

### OH_PhotoOutput_DestroyPhotoCaptureSettingExt()

```c
Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)
```

**描述：**

销毁拍照扩展设置对象的实例。

<!--Device-Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)--><!--Device-Camera_ErrorCode OH_PhotoOutput_DestroyPhotoCaptureSettingExt(OH_Camera_PhotoCaptureSettingExt* setting)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* setting | 指向扩展拍照设置实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoCaptureSettingExt_SetLocation()

```c
Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)
```

**描述：**

拍照扩展设置中的图片位置信息。

<!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)--><!--Device-Camera_ErrorCode OH_PhotoCaptureSettingExt_SetLocation(OH_Camera_PhotoCaptureSettingExt* photoCaptureSettingExt, Camera_Location location)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_PhotoCaptureSettingExt](capi-oh-camera-oh-camera-photocapturesettingext.md)\* photoCaptureSettingExt | 指向扩展拍照设置实例的指针。 |
| [Camera_Location](capi-oh-camera-camera-location.md) location | 图片位置，定义在[Camera_Location](capi-oh-camera-camera-location.md)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。 |

### OH_PhotoOutput_EnableAutoExtendedGainmapDelivery()

```c
Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)
```

**描述：**

是否启用自动扩展增益图（Gainmap）的输出。

<!--Device-Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)--><!--Device-Camera_ErrorCode OH_PhotoOutput_EnableAutoExtendedGainmapDelivery(Camera_PhotoOutput* photoOutput, bool enabled)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于启用或禁用自动扩展增益图（Gainmap）的输出的拍照输出实例。 |
| bool enabled | 是否启用自动扩展增益图（Gainmap）的输出的结果。true表示启用，false表示不启用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <br><li>CAMERA_OK：方法调用成功。</li> <br><li>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。</li> <br><li>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。</li> <br><li>CAMERA_SESSION_NOT_CONFIG：会话未配置。</li> <br><li>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。</li> <br></ul> |

### OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported()

```c
bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)
```

**描述：**

检查是否支持自动扩展增益图（Gainmap）的输出。

<!--Device-bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)--><!--Device-bool OH_PhotoOutput_IsAutoExtendedGainmapDeliverySupported(const Camera_PhotoOutput* photoOutput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 用于检查是否支持自动扩展增益图（Gainmap）的输出的拍照输出实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 是否支持自动扩展增益图（Gainmap）的输出的结果。true表示支持，false表示不支持。 |

### OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)
```

**描述：**

检查设备是否支持拍照自动输出辅助图。

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsAutoAuxiliaryPhotoDeliverySupported(const Camera_PhotoOutput* photoOutput, OH_Camera_AuxiliaryPhotoType auxPhotoType, bool* isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 指向目标PhotoOutput实例的指针。 |
| [OH_Camera_AuxiliaryPhotoType](capi-camera-h.md#oh_camera_auxiliaryphototype) auxPhotoType | 目标辅助图类型。 |
| bool\* isSupported | 指向检查结果的指针，表示是否支持自动输出辅助图。true表示支持，false表示不支持。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <br><li>CAMERA_OK: 操作成功。</li> <br><li>CAMERA_INVALID_ARGUMENT: 缺少参数或参数类型不正确。</li> <br><li>CAMERA_ERROR_PARAM_OUT_OF_RANGE: 参数超出范围。</li> <br><li>CAMERA_SERVICE_FATAL_ERROR: 相机服务异常。</li> <br></ul> |

### OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled()

```c
Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)
```

**描述：**

启用或禁用拍照自动回传指定类型的辅助图。

<!--Device-Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)--><!--Device-Camera_ErrorCode OH_PhotoOutput_SetAutoAuxiliaryPhotosDeliveryEnabled(Camera_PhotoOutput* photoOutput, const OH_Camera_AuxiliaryPhotoType* auxPhotoTypes, uint32_t size, bool enable)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 指向目标PhotoOutput实例的指针。 |
| [const OH_Camera_AuxiliaryPhotoType](capi-camera-h.md#oh_camera_auxiliaryphototype)\* auxPhotoTypes | 指向目标辅助图类型数组的指针。 |
| uint32_t size | 辅助图类型数组的大小（元素个数）。 |
| bool enable | 表示是否启用拍照自动回传指定类型的辅助图。true表示启用，false表示禁用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <br><li>CAMERA_OK: 操作成功。</li> <br><li>CAMERA_INVALID_ARGUMENT: 缺少参数或参数类型不正确。</li> <br><li>CAMERA_ERROR_PARAM_OUT_OF_RANGE: 参数超出范围。</li> <br><li>CAMERA_SERVICE_FATAL_ERROR: 相机服务异常。</li> <br></ul> |

### OH_PhotoOutput_IsC2PASignatureSupported()

```c
Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)
```

**描述：**

检查是否支持C2PA签名。

<!--Device-Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)--><!--Device-Camera_ErrorCode OH_PhotoOutput_IsC2PASignatureSupported(const Camera_PhotoOutput* photoOutput, bool* isSupported)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 目标PhotoOutput实例的指针。 |
| bool\* isSupported | C2PA签名是否支持的检查结果的指针。**true**表示支持，**false**表示不支持。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**：操作成功。</li> <li>**CAMERA_INVALID_ARGUMENT**：参数缺失或参数类型不正确。</li> </ul> |

### OH_Camera_C2PASignatureConfig_Create()

```c
OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)
```

**描述：**

创建[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例。 通过调用[OH_Camera_C2PASignatureConfig_Destroy](capi-photo-output-h.md#oh_camera_c2pasignatureconfig_destroy)销毁C2PA签名配置。

<!--Device-OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)--><!--Device-OH_Camera_C2PASignatureConfig* OH_Camera_C2PASignatureConfig_Create(void)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**资源释放：** OH_Camera_C2PASignatureConfig_Destroy {return};

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Camera_C2PASignatureConfig\*](capi-oh-camera-oh-camera-c2pasignatureconfig.md) | 返回指向已创建的[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例的指针，如果创建失败则返回**NULL**。 |

### OH_Camera_C2PASignatureConfig_Destroy()

```c
void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)
```

**描述：**

销毁[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例。

<!--Device-void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)--><!--Device-void OH_Camera_C2PASignatureConfig_Destroy(OH_Camera_C2PASignatureConfig* config)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | 指向待销毁的[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例的指针。 |

### OH_Camera_C2PASignatureConfig_SetAuthorName()

```c
Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)
```

**描述：**

设置C2PA签名配置中的作者名称。

<!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)--><!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorName(OH_Camera_C2PASignatureConfig* config, const char* authorName)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | 目标[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例的指针。 |
| const char\* authorName | 指向待设置的作者名称字符串的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**：操作成功。</li> <li>**CAMERA_INVALID_ARGUMENT**：参数缺失或参数类型不正确。</li> </ul> |

### OH_Camera_C2PASignatureConfig_SetAuthorID()

```c
Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)
```

**描述：**

设置C2PA签名配置中的作者ID。

<!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)--><!--Device-Camera_ErrorCode OH_Camera_C2PASignatureConfig_SetAuthorID(OH_Camera_C2PASignatureConfig* config, const char* authorID)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | 目标[OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例的指针。 |
| const char\* authorID | 指向待设置的作者ID字符串的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**：操作成功。</li> <li>**CAMERA_INVALID_ARGUMENT**：参数缺失或参数类型不正确。</li> </ul> |

### OH_PhotoOutput_ConfigureC2PASignature()

```c
Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)
```

**描述：**

配置C2PA签名设置。该函数用于启用或禁用C2PA签名，并可选地设置C2PA签名的作者信息。<br> 调用该函数前，需先通过[OH_PhotoOutput_IsC2PASignatureSupported](capi-photo-output-h.md#oh_photooutput_isc2pasignaturesupported)检查是否支持C2PA签名。

<!--Device-Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)--><!--Device-Camera_ErrorCode OH_PhotoOutput_ConfigureC2PASignature(Camera_PhotoOutput* photoOutput, bool enableC2PA, OH_Camera_C2PASignatureConfig* config)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)\* photoOutput | 目标PhotoOutput实例的指针。 |
| bool enableC2PA | 是否启用C2PA签名。**true**表示启用，**false**表示禁用。 |
| [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)\* config | [OH_Camera_C2PASignatureConfig](capi-oh-camera-oh-camera-c2pasignatureconfig.md)实例的指针，包含作者名称和作者ID。如果为**NULL**，生成的C2PA签名将不包含作者信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | <ul> <li>**CAMERA_OK**：操作成功。</li> <li>**CAMERA_INVALID_ARGUMENT**：参数缺失或参数类型不正确。</li> <li>**CAMERA_SERVICE_FATAL_ERROR**：相机服务异常。</li> </ul> |


