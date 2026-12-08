# drawing_filter.h

## 概述

声明与绘图模块中的滤波器对象相关的函数。 <br>本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

**库：** libnative_drawing.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**相关模块：** [Drawing](capi-arkgraphics2d-drawing.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Drawing_Filter\* OH_Drawing_FilterCreate(void)](#oh_drawing_filtercreate) | 创建一个滤波器对象。 |
| [void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter\* filter, OH_Drawing_ImageFilter\* imageFilter)](#oh_drawing_filtersetimagefilter) | 为滤波器对象设置图像滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter\* filter, OH_Drawing_MaskFilter\* maskFilter)](#oh_drawing_filtersetmaskfilter) | 为滤波器对象设置蒙版滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter\* filter, OH_Drawing_ColorFilter\* colorFilter)](#oh_drawing_filtersetcolorfilter) | 为滤波器对象设置颜色滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter\* filter, OH_Drawing_ColorFilter\* colorFilter)](#oh_drawing_filtergetcolorfilter) | 从滤波器对象获取颜色滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter、colorFilter任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterDestroy(OH_Drawing_Filter\* filter)](#oh_drawing_filterdestroy) | 销毁滤波器对象，并收回该对象占用的内存。 |

## 函数说明

### OH_Drawing_FilterCreate()

```c
OH_Drawing_Filter* OH_Drawing_FilterCreate(void)
```

**描述：**

创建一个滤波器对象。

<!--Device-OH_Drawing_Filter* OH_Drawing_FilterCreate(void)--><!--Device-OH_Drawing_Filter* OH_Drawing_FilterCreate(void)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_Filter\*](capi-drawing-oh-drawing-filter.md) | 返回创建的滤波器对象的指针。 |

### OH_Drawing_FilterSetImageFilter()

```c
void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter* filter, OH_Drawing_ImageFilter* imageFilter)
```

**描述：**

为滤波器对象设置图像滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

<!--Device-void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter* filter, OH_Drawing_ImageFilter* imageFilter)--><!--Device-void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter* filter, OH_Drawing_ImageFilter* imageFilter)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ImageFilter](capi-drawing-oh-drawing-imagefilter.md)\* imageFilter | 指示指向图像滤波器[OH_Drawing_ImageFilter](capi-drawing-oh-drawing-imagefilter.md)对象的指针，为NULL表示清空滤波器对象中的图像滤波器效果。 |

### OH_Drawing_FilterSetMaskFilter()

```c
void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter* filter, OH_Drawing_MaskFilter* maskFilter)
```

**描述：**

为滤波器对象设置蒙版滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

<!--Device-void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter* filter, OH_Drawing_MaskFilter* maskFilter)--><!--Device-void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter* filter, OH_Drawing_MaskFilter* maskFilter)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_MaskFilter](capi-drawing-oh-drawing-maskfilter.md)\* maskFilter | 指示指向蒙版滤波器对象[OH_Drawing_MaskFilter](capi-drawing-oh-drawing-maskfilter.md)的指针，为NULL表示清空滤波器对象中的蒙版滤波器效果。 |

### OH_Drawing_FilterSetColorFilter()

```c
void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)
```

**描述：**

为滤波器对象设置颜色滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

<!--Device-void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)--><!--Device-void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)\* colorFilter | 指示指向颜色滤波器对象[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)的指针，为NULL表示清空滤波器对象中的颜色滤波器效果。 |

### OH_Drawing_FilterGetColorFilter()

```c
void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)
```

**描述：**

从滤波器对象获取颜色滤波器对象。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>filter、colorFilter任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

<!--Device-void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)--><!--Device-void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)\* colorFilter | 指示指向颜色滤波器对象[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)的指针。 |

### OH_Drawing_FilterDestroy()

```c
void OH_Drawing_FilterDestroy(OH_Drawing_Filter* filter)
```

**描述：**

销毁滤波器对象，并收回该对象占用的内存。

<!--Device-void OH_Drawing_FilterDestroy(OH_Drawing_Filter* filter)--><!--Device-void OH_Drawing_FilterDestroy(OH_Drawing_Filter* filter)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |


