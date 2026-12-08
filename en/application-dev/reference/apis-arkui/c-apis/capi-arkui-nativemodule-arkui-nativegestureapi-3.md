# ArkUI_NativeGestureAPI_3

```c
typedef struct ArkUI_NativeGestureAPI_3 {...} ArkUI_NativeGestureAPI_3
```

## Overview

Defines a collection of gesture APIs, including gesture APIs in the [ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md) and [ArkUI_NativeGestureAPI_2](capi-arkui-nativemodule-arkui-nativegestureapi-2.md) structs as well as new gesture APIs.<br> This API collection supports setting parallel gesture event callbacks for ArkUI nodes. The callback can select, from the conflicting gesture recognizers on the response chain, the object that needs to be recognized in parallel with the current gesture. For details about the related event data, see [ArkUI_ParallelGestureEvent](capi-arkui-nativemodule-arkui-parallelgestureevent.md).

<!--Device-typedef struct ArkUI_NativeGestureAPI_3 {...} ArkUI_NativeGestureAPI_3--><!--Device-typedef struct ArkUI_NativeGestureAPI_3 {...} ArkUI_NativeGestureAPI_3-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**Header file**: [native_gesture.h](capi-native-gesture-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [ArkUI_NativeGestureAPI_2\*](capi-arkui-nativemodule-arkui-nativegestureapi-2.md) gestureApi2 | Pointer to the **ArkUI_NativeGestureAPI_2** struct.<br>**Since**: 26.0.0<br><!--Device-ArkUI_NativeGestureAPI_2* gestureApi2--><!--Device-ArkUI_NativeGestureAPI_2* gestureApi2-End--> |


### Member functions

| Name | Description |
| -- | -- |
| [ArkUI_ErrorCode (\*setGestureParallelTo)(ArkUI_NodeHandle node, void\* userData, ArkUI_GestureRecognizer\* (\*parallelGesture)(ArkUI_ParallelGestureEvent\* event))](#setgestureparallelto) | Sets the callback function for parallel gesture events. When the callback is triggered, you can return, from the conflicting gesture recognizers provided by the event, an object that needs to be recognized in parallel with the current gesture. This API applies to scenarios where your custom gesture needs to be processed in parallel with gestures of other components on the response chain. |

## Member function description

### setGestureParallelTo()

```c
ArkUI_ErrorCode (*setGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelGesture)(ArkUI_ParallelGestureEvent* event))
```

**Description**

Sets the callback function for parallel gesture events. When the callback is triggered, you can return, from the conflicting gesture recognizers provided by the event, an object that needs to be recognized in parallel with the current gesture. This API applies to scenarios where your custom gesture needs to be processed in parallel with gestures of other components on the response chain.

<!--Device-ArkUI_ErrorCode (*setGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelGesture)(ArkUI_ParallelGestureEvent* event))--><!--Device-ArkUI_ErrorCode (*setGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelGesture)(ArkUI_ParallelGestureEvent* event))-End-->

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | ArkUI node handle for which you want to set a parallel gesture event callback. |
| void\* userData | Pointer to the user-defined data, used to pass your custom context information in the parallel gesture event callback. You can pass **nullptr** when no context needs to be associated. If a non-null pointer is passed, you must ensure the security of the data lifecycle. If the data is released during the callback, the callback execution may be abnormal. |
| ArkUI_GestureRecognizer\* (\*parallelGesture)(ArkUI_ParallelGestureEvent\* event) | Pointer to the callback function for a parallel gesture event. **event** indicates the parallel gesture event object, which contains the gesture event information when this callback is triggered. **parallelGesture** returns the pointer to the recognizer for the gesture that needs to be recognized parallelly. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | ARKUI_ERROR_CODE_NO_ERROR if the operation is successful. <br>ARKUI_ERROR_CODE_PARAM_INVALID if a parameter error occurs. |


