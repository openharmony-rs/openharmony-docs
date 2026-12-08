# OH_Camera_PhysicalAperture

```c
typedef struct OH_Camera_PhysicalAperture {...} OH_Camera_PhysicalAperture
```

## 概述

物理光圈配置。

<!--Device-struct OH_Camera_PhysicalAperture {...}--><!--Device-struct OH_Camera_PhysicalAperture {...}-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 24

**相关模块：** [OH_Camera](capi-camera-kit-oh-camera.md)

**所在头文件：** [camera.h](capi-camera-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [OH_Camera_ZoomRange](capi-oh-camera-oh-camera-zoomrange.md) zoomRange | 变焦范围。<br>**起始版本：** 24<br><!--Device-OH_Camera_ZoomRange zoomRange--><!--Device-OH_Camera_ZoomRange zoomRange-End--> |
| float\* apertures | 支持的光圈值数组。<br>**起始版本：** 24<br><!--Device-float* apertures--><!--Device-float* apertures-End--> |
| size_t apertureCount | 光圈值数量。<br>**起始版本：** 24<br><!--Device-size_t apertureCount--><!--Device-size_t apertureCount-End--> |


