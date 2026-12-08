# camera_input.h

## 概述

声明相机输入概念。

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**相关模块：** [OH_Camera](capi-camera-kit-oh-camera.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md) | CameraInput_Callbacks | 相机输入错误事件的回调。 |
| [Camera_Input](capi-oh-camera-camera-input.md) | Camera_Input | 相机输入对象。可以使用[OH_CameraManager_CreateCameraInput](capi-camera-manager-h.md#oh_cameramanager_createcamerainput)方法创建指针。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_CameraInput_OnError)(const Camera_Input\* cameraInput, Camera_ErrorCode errorCode)](#oh_camerainput_onerror) | OH_CameraInput_OnError | 在[CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md)中被调用的相机输入错误回调。 |
| [Camera_ErrorCode OH_CameraInput_RegisterCallback(Camera_Input\* cameraInput, CameraInput_Callbacks\* callback)](#oh_camerainput_registercallback) | - | 注册相机输入更改事件回调。 |
| [Camera_ErrorCode OH_CameraInput_UnregisterCallback(Camera_Input\* cameraInput, CameraInput_Callbacks\* callback)](#oh_camerainput_unregistercallback) | - | 注销相机输入更改事件回调。 |
| [Camera_ErrorCode OH_CameraInput_Open(Camera_Input\* cameraInput)](#oh_camerainput_open) | - | 打开相机。 |
| [Camera_ErrorCode OH_CameraInput_OpenSecureCamera(Camera_Input\* cameraInput, uint64_t\* secureSeqId)](#oh_camerainput_opensecurecamera) | - | 打开安全相机。 |
| [Camera_ErrorCode OH_CameraInput_Close(Camera_Input\* cameraInput)](#oh_camerainput_close) | - | 关闭相机。 |
| [Camera_ErrorCode OH_CameraInput_Release(Camera_Input\* cameraInput)](#oh_camerainput_release) | - | 释放相机输入实例。 <br>和[OH_CameraInput_Close](capi-camera-input-h.md#oh_camerainput_close)只需要调用其中一个，调用之后无须再调用[OH_CameraInput_Close](capi-camera-input-h.md#oh_camerainput_close)。 |
| [Camera_ErrorCode OH_CameraInput_IsPhysicalCameraOrientationVariable(Camera_Input\* cameraInput, bool\* isVariable)](#oh_camerainput_isphysicalcameraorientationvariable) | - | 查询设备不同折叠状态下，相机物理镜头角度是否可变。 |
| [Camera_ErrorCode OH_CameraInput_GetPhysicalCameraOrientation(Camera_Input\* cameraInput, uint32_t\* orientation)](#oh_camerainput_getphysicalcameraorientation) | - | 获取设备当前折叠状态下的物理镜头角度。 |
| [Camera_ErrorCode OH_CameraInput_UsePhysicalCameraOrientation(Camera_Input\* cameraInput, bool isUsed)](#oh_camerainput_usephysicalcameraorientation) | - | 选择是否使用物理镜头角度。 |
| [typedef void (\*OH_CameraInput_OnOcclusionDetectionCallback)(const Camera_Input\* cameraInput, Camera_OcclusionDetectionResult occlusionDetectionResult)](#oh_camerainput_onocclusiondetectioncallback) | OH_CameraInput_OnOcclusionDetectionCallback | 相机镜头遮挡、脏污检测结果回调。 |
| [Camera_ErrorCode OH_CameraInput_RegisterOcclusionDetectionCallback(Camera_Input\* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)](#oh_camerainput_registerocclusiondetectioncallback) | - | 注册相机镜头遮挡、脏污检测事件回调。 |
| [Camera_ErrorCode OH_CameraInput_UnregisterOcclusionDetectionCallback(Camera_Input\* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)](#oh_camerainput_unregisterocclusiondetectioncallback) | - | 注销相机镜头遮挡、脏污检测事件回调。 |
| [Camera_ErrorCode OH_CameraInput_OpenConcurrentCameras(Camera_Input\* cameraInput, Camera_ConcurrentType type)](#oh_camerainput_openconcurrentcameras) | - | 根据指定并发类型打开相机。 |

## 函数说明

### OH_CameraInput_OnError()

```c
typedef void (*OH_CameraInput_OnError)(const Camera_Input* cameraInput, Camera_ErrorCode errorCode)
```

**描述：**

在[CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md)中被调用的相机输入错误回调。

<!--Device-typedef void (*OH_CameraInput_OnError)(const Camera_Input* cameraInput, Camera_ErrorCode errorCode)--><!--Device-typedef void (*OH_CameraInput_OnError)(const Camera_Input* cameraInput, Camera_ErrorCode errorCode)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 传递回调的Camera_Input。 |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) errorCode | 相机输入的Camera_ErrorCode。 |

**参考：**

[CAMERA_CONFLICT_CAMERA](capi-camera-h.md#camera_errorcode)
[CAMERA_DEVICE_DISABLED](capi-camera-h.md#camera_errorcode)
[CAMERA_DEVICE_PREEMPTED](capi-camera-h.md#camera_errorcode)
[CAMERA_SERVICE_FATAL_ERROR](capi-camera-h.md#camera_errorcode)


### OH_CameraInput_RegisterCallback()

```c
Camera_ErrorCode OH_CameraInput_RegisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)
```

**描述：**

注册相机输入更改事件回调。

<!--Device-Camera_ErrorCode OH_CameraInput_RegisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_CameraInput_RegisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| [CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md)\* callback | 要注册的相机输入更改事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_UnregisterCallback()

```c
Camera_ErrorCode OH_CameraInput_UnregisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)
```

**描述：**

注销相机输入更改事件回调。

<!--Device-Camera_ErrorCode OH_CameraInput_UnregisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)--><!--Device-Camera_ErrorCode OH_CameraInput_UnregisterCallback(Camera_Input* cameraInput, CameraInput_Callbacks* callback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| [CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md)\* callback | 要注销的相机输入更改事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_Open()

```c
Camera_ErrorCode OH_CameraInput_Open(Camera_Input* cameraInput)
```

**描述：**

打开相机。

<!--Device-Camera_ErrorCode OH_CameraInput_Open(Camera_Input* cameraInput)--><!--Device-Camera_ErrorCode OH_CameraInput_Open(Camera_Input* cameraInput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 要打开的Camera_Input实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_CONFLICT_CAMERA：因冲突而无法使用相机。<br>CAMERA_DEVICE_DISABLED：由于安全原因禁用了相机。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_CameraInput_OpenSecureCamera()

```c
Camera_ErrorCode OH_CameraInput_OpenSecureCamera(Camera_Input* cameraInput, uint64_t* secureSeqId)
```

**描述：**

打开安全相机。

<!--Device-Camera_ErrorCode OH_CameraInput_OpenSecureCamera(Camera_Input* cameraInput, uint64_t* secureSeqId)--><!--Device-Camera_ErrorCode OH_CameraInput_OpenSecureCamera(Camera_Input* cameraInput, uint64_t* secureSeqId)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 要打开的Camera_Input实例。 |
| uint64_t\* secureSeqId | 表示安全摄像头的序列值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_CONFLICT_CAMERA：因冲突而无法使用相机。<br>CAMERA_DEVICE_DISABLED：由于安全原因禁用了相机。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_CameraInput_Close()

```c
Camera_ErrorCode OH_CameraInput_Close(Camera_Input* cameraInput)
```

**描述：**

关闭相机。

<!--Device-Camera_ErrorCode OH_CameraInput_Close(Camera_Input* cameraInput)--><!--Device-Camera_ErrorCode OH_CameraInput_Close(Camera_Input* cameraInput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 要关闭的Camera_Input实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_CameraInput_Release()

```c
Camera_ErrorCode OH_CameraInput_Release(Camera_Input* cameraInput)
```

**描述：**

释放相机输入实例。 <br>和[OH_CameraInput_Close](capi-camera-input-h.md#oh_camerainput_close)只需要调用其中一个，调用之后无须再调用[OH_CameraInput_Close](capi-camera-input-h.md#oh_camerainput_close)。

<!--Device-Camera_ErrorCode OH_CameraInput_Release(Camera_Input* cameraInput)--><!--Device-Camera_ErrorCode OH_CameraInput_Release(Camera_Input* cameraInput)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 要释放的Camera_Input实例。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_CameraInput_IsPhysicalCameraOrientationVariable()

```c
Camera_ErrorCode OH_CameraInput_IsPhysicalCameraOrientationVariable(Camera_Input* cameraInput, bool* isVariable)
```

**描述：**

查询设备不同折叠状态下，相机物理镜头角度是否可变。

<!--Device-Camera_ErrorCode OH_CameraInput_IsPhysicalCameraOrientationVariable(Camera_Input* cameraInput, bool* isVariable)--><!--Device-Camera_ErrorCode OH_CameraInput_IsPhysicalCameraOrientationVariable(Camera_Input* cameraInput, bool* isVariable)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | the [Camera_Input](capi-oh-camera-camera-input.md) instance. |
| bool\* isVariable | the result of whether physical camera orientation is variable. |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_GetPhysicalCameraOrientation()

```c
Camera_ErrorCode OH_CameraInput_GetPhysicalCameraOrientation(Camera_Input* cameraInput, uint32_t* orientation)
```

**描述：**

获取设备当前折叠状态下的物理镜头角度。

<!--Device-Camera_ErrorCode OH_CameraInput_GetPhysicalCameraOrientation(Camera_Input* cameraInput, uint32_t* orientation)--><!--Device-Camera_ErrorCode OH_CameraInput_GetPhysicalCameraOrientation(Camera_Input* cameraInput, uint32_t* orientation)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| uint32_t\* orientation | 如果方法调用成功，将返回设备当前折叠状态下的物理镜头角度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_UsePhysicalCameraOrientation()

```c
Camera_ErrorCode OH_CameraInput_UsePhysicalCameraOrientation(Camera_Input* cameraInput, bool isUsed)
```

**描述：**

选择是否使用物理镜头角度。

<!--Device-Camera_ErrorCode OH_CameraInput_UsePhysicalCameraOrientation(Camera_Input* cameraInput, bool isUsed)--><!--Device-Camera_ErrorCode OH_CameraInput_UsePhysicalCameraOrientation(Camera_Input* cameraInput, bool isUsed)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| bool isUsed | 选择是否使用物理镜头角度。true表示使用，false表示不使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_OPERATION_NOT_ALLOWED：操作不允许。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |

### OH_CameraInput_OnOcclusionDetectionCallback()

```c
typedef void (*OH_CameraInput_OnOcclusionDetectionCallback)(const Camera_Input* cameraInput, Camera_OcclusionDetectionResult occlusionDetectionResult)
```

**描述：**

相机镜头遮挡、脏污检测结果回调。

<!--Device-typedef void (*OH_CameraInput_OnOcclusionDetectionCallback)(const Camera_Input* cameraInput, Camera_OcclusionDetectionResult occlusionDetectionResult)--><!--Device-typedef void (*OH_CameraInput_OnOcclusionDetectionCallback)(const Camera_Input* cameraInput, Camera_OcclusionDetectionResult occlusionDetectionResult)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 传递回调的Camera_Input。 |
| [Camera_OcclusionDetectionResult](capi-oh-camera-camera-occlusiondetectionresult.md) occlusionDetectionResult | 相机镜头遮挡、脏污检测结果。 |

### OH_CameraInput_RegisterOcclusionDetectionCallback()

```c
Camera_ErrorCode OH_CameraInput_RegisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)
```

**描述：**

注册相机镜头遮挡、脏污检测事件回调。

<!--Device-Camera_ErrorCode OH_CameraInput_RegisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)--><!--Device-Camera_ErrorCode OH_CameraInput_RegisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| [OH_CameraInput_OnOcclusionDetectionCallback](capi-camera-input-h.md#oh_camerainput_onocclusiondetectioncallback) occlusionDetectionCallback | 要注册的相机镜头遮挡、脏污检测事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_UnregisterOcclusionDetectionCallback()

```c
Camera_ErrorCode OH_CameraInput_UnregisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)
```

**描述：**

注销相机镜头遮挡、脏污检测事件回调。

<!--Device-Camera_ErrorCode OH_CameraInput_UnregisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)--><!--Device-Camera_ErrorCode OH_CameraInput_UnregisterOcclusionDetectionCallback(Camera_Input* cameraInput, OH_CameraInput_OnOcclusionDetectionCallback occlusionDetectionCallback)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | Camera_Input实例。 |
| [OH_CameraInput_OnOcclusionDetectionCallback](capi-camera-input-h.md#oh_camerainput_onocclusiondetectioncallback) occlusionDetectionCallback | 要注销的相机镜头遮挡、脏污检测事件回调。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_CameraInput_OpenConcurrentCameras()

```c
Camera_ErrorCode OH_CameraInput_OpenConcurrentCameras(Camera_Input* cameraInput, Camera_ConcurrentType type)
```

**描述：**

根据指定并发类型打开相机。

<!--Device-Camera_ErrorCode OH_CameraInput_OpenConcurrentCameras(Camera_Input* cameraInput, Camera_ConcurrentType type)--><!--Device-Camera_ErrorCode OH_CameraInput_OpenConcurrentCameras(Camera_Input* cameraInput, Camera_ConcurrentType type)-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [Camera_Input](capi-oh-camera-camera-input.md)\* cameraInput | 要打开的Camera_Input实例。 |
| [Camera_ConcurrentType](capi-camera-h.md#camera_concurrenttype) type | 指定并发类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。<br>CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。<br>CAMERA_CONFLICT_CAMERA：因冲突而无法使用相机。<br>CAMERA_DEVICE_DISABLED：由于安全原因禁用了相机。<br>CAMERA_SERVICE_FATAL_ERROR：相机服务异常。 |


