# Camera Device Management (C/C++)
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=dadb1ec2eb867c7065108991b014600cf1f6a4cc translatedAt=2026-12-08T02:45:57.498Z nl=1 -->

Before developing a camera application, you must call the camera APIs to create an independent camera device.

## How to Develop

For detailed API descriptions, see [OH_Camera](../../reference/apis-camera-kit/capi-oh-camera.md).

1. Import the NDK.  

   ```c++
   // Include the NDK header files.
   #include "hilog/log.h"
   #include "ohcamera/camera.h"
   #include "ohcamera/camera_input.h"
   #include "ohcamera/capture_session.h"
   #include "ohcamera/photo_output.h"
   #include "ohcamera/preview_output.h"
   #include "ohcamera/video_output.h"
   #include "ohcamera/camera_manager.h"
   ```

2. Link the dynamic library in the CMake script.

   ```txt
   target_link_libraries(entry PUBLIC
       libace_napi.z.so
       libohcamera.so
       libhilog_ndk.z.so
   )
   ```

3. Call [OH_Camera_GetCameraManager()](../../reference/apis-camera-kit/capi-camera-h.md#oh_camera_getcameramanager) to obtain a cameraManager object.

   <!-- @[get_camera_manager](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/NDKPhotoVideoSample/entry/src/main/cpp/camera_manager.cpp) --> 

   ``` C++
   Camera_ErrorCode NDKCamera::CreateCameraManager(Camera_Manager** cameraManager)
   {
       // Create a CameraManager object.
       Camera_ErrorCode ret = OH_Camera_GetCameraManager(cameraManager);
       if (*cameraManager == nullptr || ret != CAMERA_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_Camera_GetCameraManager failed.");
       }
       return ret;
   }
   ```

   > **NOTE**
   >
   > If obtaining the object fails, the camera device may be occupied or unusable. If it is occupied, wait until it is released.

4. Obtain the camera list.

   Method 1: Obtain logical cameras. Call [OH_CameraManager_GetSupportedCameras()](../../reference/apis-camera-kit/capi-camera-manager-h.md#oh_cameramanager_getsupportedcameras) to obtain the cameras supported by the current device. The list contains all supported camera IDs. If the list is not empty, each ID can be used to create a camera object independently. If it is empty, the device has no available cameras and you cannot continue.

   > **NOTE**
   >
   > A logical camera is a system-defined virtual camera that consists of multiple physical cameras. The system handles switching between the physical cameras internally, so your application does not need to track these changes. When obtaining the camera list with [OH_CameraManager_GetSupportedCameras()](../../reference/apis-camera-kit/capi-camera-manager-h.md#oh_cameramanager_getsupportedcameras), use [Camera_Position](../../reference/apis-camera-kit/capi-camera-h.md#camera_position) to distinguish the front and rear cameras.

   <!-- @[get_supported_cameras](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/NDKPhotoVideoSample/entry/src/main/cpp/camera_manager.cpp) --> 

   ``` C++
   Camera_ErrorCode NDKCamera::GetSupportedCameras(Camera_Manager* cameraManager, Camera_Device** cameras, uint32_t &size)
   {
       // Obtain the camera list.
       Camera_ErrorCode ret = OH_CameraManager_GetSupportedCameras(cameraManager, cameras, &size);
       if (*cameras == nullptr || size == 0 || ret != CAMERA_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_CameraManager_GetSupportedCameras failed.");
           return ret;
       }
       // When cameras are no longer in use, call OH_CameraManager_DeleteSupportedCameras() to release the camera list and set the pointer to null to prevent memory leaks.
       for (uint32_t index = 0; index < size; index++) {
           OH_LOG_INFO(LOG_APP, "cameraId  =  %{public}s ", (*cameras)[index].cameraId);              // Obtain the camera ID.
           OH_LOG_INFO(LOG_APP, "cameraPosition  =  %{public}d ", (*cameras)[index].cameraPosition);  // Obtain the camera position.
           OH_LOG_INFO(LOG_APP, "cameraType  =  %{public}d ", (*cameras)[index].cameraType);          // Obtain the camera type.
           OH_LOG_INFO(LOG_APP, "connectionType  =  %{public}d ", (*cameras)[index].connectionType);  // Obtain the camera connection type.
       }
       return ret;
   }
   ```

   Method 2: Obtain physical cameras. Call [OH_CameraManager_GetCameraDevices](../../reference/apis-camera-kit/capi-camera-manager-h.md#oh_cameramanager_getcameradevices) to obtain the cameras supported by the current device. Then use [OH_CameraDevice_IsLogicalCamera](../../reference/apis-camera-kit/capi-camera-device-h.md#oh_cameradevice_islogicalcamera) to identify physical cameras.

   Use [Camera_Type](../../reference/apis-camera-kit/capi-camera-h.md#camera_type) to distinguish the types of physical cameras. Select a camera that meets your capture requirements.

   <!-- @[get_camera_devices](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/NDKPhotoVideoSample/entry/src/main/cpp/camera_manager.cpp) -->

   ``` C++
   Camera_ErrorCode NDKCamera::GetCameraDevices(Camera_Manager* cameraManager, Camera_Device** cameras, uint32_t &size)
   {
       // Obtain the camera list.
       Camera_Type type[5] = {
           Camera_Type::CAMERA_TYPE_DEFAULT,
           Camera_Type::CAMERA_TYPE_TELEPHOTO,
           Camera_Type::CAMERA_TYPE_TRUE_DEPTH,
           Camera_Type::CAMERA_TYPE_ULTRA_WIDE,
           Camera_Type::CAMERA_TYPE_WIDE_ANGLE};
       Camera_DeviceQueryInfo deviceInfo = {};
       deviceInfo.cameraType = type;
       deviceInfo.cameraTypeSize = sizeof(type) / sizeof(type[0]);
       deviceInfo.cameraPosition = Camera_Position::CAMERA_POSITION_BACK;
       deviceInfo.connectionType = Camera_Connection::CAMERA_CONNECTION_BUILT_IN;
       Camera_ErrorCode ret = OH_CameraManager_GetCameraDevices(cameraManager, &deviceInfo, &size, cameras);
       if (*cameras == nullptr || size == 0 || ret != CAMERA_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_CameraManager_GetCameraDevices failed.");
           return ret;
       }
       // When cameras are no longer in use, call OH_CameraManager_DeleteSupportedCameras() to release the camera list and set the pointer to null to prevent memory leaks.
       for (uint32_t index = 0; index < size; index++) {
           OH_LOG_INFO(LOG_APP, "cameraId = %{public}s ", (*cameras)[index].cameraId);              // Obtain the camera ID.
           OH_LOG_INFO(LOG_APP, "cameraPosition = %{public}d ", (*cameras)[index].cameraPosition);  // Obtain the camera position.
           OH_LOG_INFO(LOG_APP, "cameraType = %{public}d ", (*cameras)[index].cameraType);          // Obtain the camera type.
           OH_LOG_INFO(LOG_APP, "connectionType = %{public}d ", (*cameras)[index].connectionType);  // Obtain the camera connection type.
           bool isLogical = false;
           ret = OH_CameraDevice_IsLogicalCamera(&(*cameras)[index], &isLogical);
           if (ret != CAMERA_OK) {
               OH_LOG_ERROR(LOG_APP, "OH_CameraDevice_IsLogicalCamera failed.");
               continue;
           }
           OH_LOG_INFO(LOG_APP, "cameraId: %{public}s is logical: %{public}d.", (*cameras)[index].cameraId, isLogical);
       }
       return CAMERA_OK;
   }
   ```

## Status Listening

During camera application development, you can listen for the camera status, including the appearance of a new camera, removal of a camera, and availability of a camera. The camera ID and camera status are included in the callback function. When a new camera appears, the new camera can be added to the supported camera list.

  Call [OH_CameraManager_RegisterCallback()](../../reference/apis-camera-kit/capi-camera-manager-h.md#oh_cameramanager_registercallback) to register the **'cameraStatus'** event and return the listening result through a callback, which carries the **Camera_StatusInfo** parameter. For details about the parameter, see [Camera_StatusInfo](../../reference/apis-camera-kit/capi-oh-camera-camera-statusinfo.md).

  <!-- @[register_camera_status_callback](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/Camera/NDKPhotoVideoSample/entry/src/main/cpp/camera_manager.cpp) --> 

  ``` C++
  void CameraStatusCallback(Camera_Manager* cameraManager, Camera_StatusInfo* status)
  {
      OH_LOG_INFO(LOG_APP, "CameraStatusCallback is called");
  }
  CameraManager_Callbacks* GetCameraManagerListener()
  {
      static CameraManager_Callbacks cameraManagerListener = {.onCameraStatus = CameraStatusCallback};
      return &cameraManagerListener;
  }
  
  Camera_ErrorCode NDKCamera::RegisterCameraStatusCallback(Camera_Manager &cameraManager)
  {
      Camera_ErrorCode ret = OH_CameraManager_RegisterCallback(&cameraManager, GetCameraManagerListener());
      if (ret != CAMERA_OK) {
          OH_LOG_ERROR(LOG_APP, "OH_CameraManager_RegisterCallback failed.");
      }
      return ret;
  }
  ```