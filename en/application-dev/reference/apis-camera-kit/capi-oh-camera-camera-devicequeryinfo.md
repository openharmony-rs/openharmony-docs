# Camera_DeviceQueryInfo
<!--Kit: Camera Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @qano-->
<!--Designer: @leo_ysl-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=c363c4134c11bcec868cc8b279dc8af0b7551cf3 translatedAt=2026-12-03T11:21:12.586Z pushedAt=2026-12-04T04:54:23.253Z nl=1 -->

```c
typedef struct Camera_DeviceQueryInfo {...} Camera_DeviceQueryInfo
```

## Overview

Camera device query information.

**Since**: 23

**Related module**: [OH_Camera](capi-oh-camera.md)

**Header file**: [camera.h](capi-camera-h.md)

## Summary

### Member Variables

| Name| Description|
| -- | -- |
| Camera_Type* cameraType | List of camera types.|
| uint32_t cameraTypeSize | Size of the camera type list.|
| [Camera_Position](capi-camera-h.md#camera_position) cameraPosition | Camera position.|
| [Camera_Connection](capi-camera-h.md#camera_connection) connectionType | Camera connection type.|