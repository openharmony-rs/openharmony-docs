---
kits: ["Image Kit / 图片处理服务"]
description: "介绍图片旋转角度（Exif Orientation）的含义及读取方法，解答旋转角度为空、Exif数据丢失等常见问题，说明编码时保存Exif数据的配置方式。"
keywords: [旋转角度, Exif Orientation, 图片方向, Exif数据丢失, needsPackProperties, 旋转信息, 图片显示方向]
doctype: faq
status: active
---

# 如何获取图片的旋转角度信息
<!--Kit: Image Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @aulight02-->
<!--Designer: @XiaoYao555-->
<!--Tester: @xchaosioda-->
<!--Adviser: @w_Machine_cc-->

## 图片旋转角度介绍

在数码摄影中，拍摄设备（如手机、相机）会将图片的旋转角度（方向）信息保存在图片的Exif（Exchangeable image file format）数据的Orientation字段。

该信息不会直接改变图片的像素内容，但会告诉图像查看器如何正确地显示图像方向。

Exif标准中定义了8个Orientation值和它们的字符串表示。

要将图片正确显示需要执行与之对应的特定的操作，如下表所示：

| 值     | 字符串表示      | 要将图片正确显示需要执行的操作    |
|--------|----------------|--------------------------------|
| 1      | "Top-left"     | 正常方向（无需旋转）。           |
| 2      | "Top-right"    | 水平镜像翻转。                   |
| 3      | "Bottom-right" | 旋转180°。                      |
| 4      | "Bottom-left"  | 垂直镜像翻转。                   |
| 5      | "Left-top"     | 先水平镜像翻转，再顺时针旋转270°。|
| 6      | "Right-top"    | 顺时针旋转90°。                 |
| 7      | "Right-bottom" | 先水平镜像翻转，再顺时针旋转90°。 |
| 8      | "Left-bottom"  | 顺时针旋转270°。                |

ArkTS场景下读取和编辑图片的旋转角度信息，可参考：[读取和编辑图片Exif信息](../image-tool.md)，对应的propertyKey需要设置为：ORIENTATION。

C/C++场景下读取和编辑图片的旋转角度信息，可参考：[使用Image_NativeModule读取和编辑图片Exif信息](../image-tool-c.md)，对应的key需要设置为：OHOS_IMAGE_PROPERTY_ORIENTATION。

## 常见问题

### 读取图片旋转角度为空怎么办

部分图片可能没有Exif数据，或者Exif数据中没有写入Orientation字段，这些图片无需旋转（与Orientation值为1的情况保持一致）。

### 为什么会出现Exif数据丢失

与图片来源有关，网络传输的图片可能进行了二次编码，在编码时未保存Exif数据，导致无法获取旋转角度。

### 图片编码时，如何保存Exif数据

在调用图片编码接口时，需要设置[packingOption](../../../reference/apis-image-kit/arkts-apis-image-i.md#packingoption)的needsPackProperties属性为true（该属性的默认值为false）。
