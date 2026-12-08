# Camera_MetadataObject

```c
typedef struct Camera_MetadataObject {...} Camera_MetadataObject
```

## 概述

元数据对象基础。

<!--Device-struct Camera_MetadataObject {...}--><!--Device-struct Camera_MetadataObject {...}-End-->

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**相关模块：** [OH_Camera](capi-camera-kit-oh-camera.md)

**所在头文件：** [camera.h](capi-camera-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [Camera_MetadataObjectType](capi-camera-h.md#camera_metadataobjecttype) type | 元数据对象类型。<br><!--Device-Camera_MetadataObjectType type--><!--Device-Camera_MetadataObjectType type-End--> |
| int64_t timestamp | 元数据对象时间戳，单位为纳秒（ns）。<br><!--Device-int64_t timestamp--><!--Device-int64_t timestamp-End--> |
| [Camera_Rect\*](capi-oh-camera-camera-rect.md) boundingBox | 检测到的元数据对象的轴对齐边界框。<br><!--Device-Camera_Rect* boundingBox--><!--Device-Camera_Rect* boundingBox-End--> |


