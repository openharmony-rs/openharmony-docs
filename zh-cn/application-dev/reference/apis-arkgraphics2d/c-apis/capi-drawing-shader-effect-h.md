# drawing_shader_effect.h

## 概述

声明与绘图模块中的着色器对象相关的函数，用于创建单色、线性渐变、径向渐变、扇形渐变、两点锥形渐变、 图像和像素图等类型的着色器效果，按指定混合模式叠加两个着色器生成新的着色器效果；同时提供销毁着色器对象的函数， 回收该对象占用的内存。 <br>本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

**库：** libnative_drawing.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**相关模块：** [Drawing](capi-arkgraphics2d-drawing.md)

## 汇总

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_Drawing_TileMode](#oh_drawing_tilemode) | OH_Drawing_TileMode | 着色器效果平铺模式的枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateColorShader(const uint32_t color)](#oh_drawing_shadereffectcreatecolorshader) | 创建具有单一颜色的着色器。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateLinearGradient(const OH_Drawing_Point\* startPt, const OH_Drawing_Point\* endPt, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode)](#oh_drawing_shadereffectcreatelineargradient) | 创建着色器，在两个指定点之间生成线性渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateLinearGradientWithLocalMatrix(const OH_Drawing_Point2D\* startPt, const OH_Drawing_Point2D\* endPt, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreatelineargradientwithlocalmatrix) | 创建着色器，在两个指定点之间结合矩阵变换生成线性渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateRadialGradient(const OH_Drawing_Point\* centerPt, float radius, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode)](#oh_drawing_shadereffectcreateradialgradient) | 创建着色器，在给定圆心和半径的情况下生成径向渐变。 <br>从起点到终点颜色从内到外进行圆形渐变（从圆心向边缘扩散）被称为径向渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateRadialGradientWithLocalMatrix(const OH_Drawing_Point2D\* centerPt, float radius, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreateradialgradientwithlocalmatrix) | 创建着色器，在给定圆心和半径的情况下结合矩阵变换生成径向渐变。 <br>从起点到终点颜色从内到外进行圆形渐变（从圆心向边缘扩散）被称为径向渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateSweepGradientWithLocalMatrix(const OH_Drawing_Point\* centerPt, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreatesweepgradientwithlocalmatrix) | 创建着色器，在给定圆心的情况下结合矩阵变换生成扇形渐变。 <br>颜色从0°到360°渐变被称为扇形渐变。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateSweepGradient(const OH_Drawing_Point\* centerPt, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode)](#oh_drawing_shadereffectcreatesweepgradient) | 创建着色器，在给定圆心的情况下生成扇形渐变。 <br>颜色从0°到360°渐变被称为扇形渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateImageShader(OH_Drawing_Image\* image, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions\* samplingOptions, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreateimageshader) | 创建图像着色器。此接口不建议用于录制类型的画布，会影响性能。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>image、samplingOptions任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileX、tileY任意一个不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreatePixelMapShader(OH_Drawing_PixelMap\* pixelMap, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions\* samplingOptions, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreatepixelmapshader) | 创建像素图着色器。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateTwoPointConicalGradient(const OH_Drawing_Point2D\* startPt, float startRadius, const OH_Drawing_Point2D\* endPt, float endRadius, const uint32_t\* colors, const float\* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix\* matrix)](#oh_drawing_shadereffectcreatetwopointconicalgradient) | 创建着色器，在给定两个圆之间生成锥形渐变。 <br>以两个圆为起止边界，颜色沿锥面方向进行渐变的效果被称为锥形渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [OH_Drawing_ShaderEffect\* OH_Drawing_ShaderEffectCreateCompose(OH_Drawing_ShaderEffect\* dst, OH_Drawing_ShaderEffect\* src, OH_Drawing_BlendMode mode)](#oh_drawing_shadereffectcreatecompose) | 按照指定的混合模式对两个着色器进行叠加，生成一个新的着色器。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>dst、src任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>mode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。 |
| [void OH_Drawing_ShaderEffectDestroy(OH_Drawing_ShaderEffect\* shaderEffect)](#oh_drawing_shadereffectdestroy) | 销毁着色器对象，并收回该对象占用的内存。 |

## 枚举类型说明

### OH_Drawing_TileMode

```c
enum OH_Drawing_TileMode
```

**描述：**

着色器效果平铺模式的枚举。

<!--Device-enum OH_Drawing_TileMode--><!--Device-enum OH_Drawing_TileMode-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| CLAMP | 如果着色器效果超出其原始边界，则复制边缘颜色。<br><!--Device-CLAMP--><!--Device-CLAMP-End--> |
| REPEAT | 在水平和垂直方向上重复着色器效果图像。<br><!--Device-REPEAT--><!--Device-REPEAT-End--> |
| MIRROR | 水平和垂直重复着色器效果图像，交替镜像。<br><!--Device-MIRROR--><!--Device-MIRROR-End--> |
| DECAL | 只在原始区域内绘制，其他地方返回透明黑色。<br><!--Device-DECAL--><!--Device-DECAL-End--> |


## 函数说明

### OH_Drawing_ShaderEffectCreateColorShader()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateColorShader(const uint32_t color)
```

**描述：**

创建具有单一颜色的着色器。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateColorShader(const uint32_t color)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateColorShader(const uint32_t color)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const uint32_t color | 表示着色器的ARGB格式颜色，该参数为32位无符号整数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针[OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)。如果返回NULL，表示创建失败；可能的原因是可用内存不足。 |

### OH_Drawing_ShaderEffectCreateLinearGradient()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradient(const OH_Drawing_Point* startPt, const OH_Drawing_Point* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)
```

**描述：**

创建着色器，在两个指定点之间生成线性渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradient(const OH_Drawing_Point* startPt, const OH_Drawing_Point* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradient(const OH_Drawing_Point* startPt, const OH_Drawing_Point* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* startPt | 表示渐变的起点。 |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* endPt | 表示渐变的终点。 |
| const uint32_t\* colors | 表示在两个点之间分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在起点和终点之间。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，startPt、endPt、colors中任一为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateLinearGradientWithLocalMatrix()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradientWithLocalMatrix(const OH_Drawing_Point2D* startPt, const OH_Drawing_Point2D* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建着色器，在两个指定点之间结合矩阵变换生成线性渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradientWithLocalMatrix(const OH_Drawing_Point2D* startPt, const OH_Drawing_Point2D* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateLinearGradientWithLocalMatrix(const OH_Drawing_Point2D* startPt, const OH_Drawing_Point2D* endPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* startPt | 表示渐变的起点。 |
| [const OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* endPt | 表示渐变的终点。 |
| const uint32_t\* colors | 表示在两个点之间分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在起点和终点之间。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，startPt、endPt、colors中任一为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateRadialGradient()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradient(const OH_Drawing_Point* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)
```

**描述：**

创建着色器，在给定圆心和半径的情况下生成径向渐变。 <br>从起点到终点颜色从内到外进行圆形渐变（从圆心向边缘扩散）被称为径向渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradient(const OH_Drawing_Point* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradient(const OH_Drawing_Point* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* centerPt | 表示渐变的圆心。 |
| float radius | 表示渐变的半径，需为非负数，单位为px。 |
| const uint32_t\* colors | 表示在径向上分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在径向上。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，centerPt、colors为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateRadialGradientWithLocalMatrix()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradientWithLocalMatrix(const OH_Drawing_Point2D* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建着色器，在给定圆心和半径的情况下结合矩阵变换生成径向渐变。 <br>从起点到终点颜色从内到外进行圆形渐变（从圆心向边缘扩散）被称为径向渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradientWithLocalMatrix(const OH_Drawing_Point2D* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateRadialGradientWithLocalMatrix(const OH_Drawing_Point2D* centerPt, float radius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* centerPt | 表示渐变的圆心。 |
| float radius | 表示渐变的半径，需为非负数，单位为px。 |
| const uint32_t\* colors | 表示在径向上分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在径向上。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，centerPt、colors为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateSweepGradientWithLocalMatrix()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradientWithLocalMatrix(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建着色器，在给定圆心的情况下结合矩阵变换生成扇形渐变。 <br>颜色从0°到360°渐变被称为扇形渐变。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradientWithLocalMatrix(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradientWithLocalMatrix(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* centerPt | 表示渐变的圆心。 |
| const uint32_t\* colors | 表示在0°到360°范围内分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在0°和360°之间。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，centerPt、colors为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateSweepGradient()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradient(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)
```

**描述：**

创建着色器，在给定圆心的情况下生成扇形渐变。 <br>颜色从0°到360°渐变被称为扇形渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>centerPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradient(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateSweepGradient(const OH_Drawing_Point* centerPt, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point](capi-drawing-oh-drawing-point.md)\* centerPt | 表示渐变的圆心。 |
| const uint32_t\* colors | 表示在0°到360°范围内分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在0°和360°之间。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，centerPt、colors为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateImageShader()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateImageShader(OH_Drawing_Image* image, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建图像着色器。此接口不建议用于录制类型的画布，会影响性能。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>image、samplingOptions任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileX、tileY任意一个不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateImageShader(OH_Drawing_Image* image, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateImageShader(OH_Drawing_Image* image, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_Image](capi-drawing-oh-drawing-image.md)\* image | 指向图片对象[OH_Drawing_Image](capi-drawing-oh-drawing-image.md)的指针。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileX | 水平方向着色器效果平铺模式类型。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileY | 垂直方向着色器效果平铺模式类型。 |
| [const OH_Drawing_SamplingOptions](capi-drawing-oh-drawing-samplingoptions.md)\* samplingOptions | 指向采样选项对象[OH_Drawing_SamplingOptions](capi-drawing-oh-drawing-samplingoptions.md)的指针。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，image、samplingOptions为NULL，或tileX、tileY超出枚举范围。 |

### OH_Drawing_ShaderEffectCreatePixelMapShader()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreatePixelMapShader(OH_Drawing_PixelMap* pixelMap, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建像素图着色器。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreatePixelMapShader(OH_Drawing_PixelMap* pixelMap, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreatePixelMapShader(OH_Drawing_PixelMap* pixelMap, OH_Drawing_TileMode tileX, OH_Drawing_TileMode tileY, const OH_Drawing_SamplingOptions* samplingOptions, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_PixelMap](capi-drawing-oh-drawing-pixelmap.md)\* pixelMap | 指向像素图[OH_Drawing_PixelMap](capi-drawing-oh-drawing-pixelmap.md)的指针。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileX | 水平方向着色器效果平铺模式类型。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileY | 垂直方向着色器效果平铺模式类型。 |
| [const OH_Drawing_SamplingOptions](capi-drawing-oh-drawing-samplingoptions.md)\* samplingOptions | 指向采样选项对象[OH_Drawing_SamplingOptions](capi-drawing-oh-drawing-samplingoptions.md)的指针。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，pixelMap、samplingOptions为NULL，或tileX、tileY超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateTwoPointConicalGradient()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateTwoPointConicalGradient(const OH_Drawing_Point2D* startPt, float startRadius, const OH_Drawing_Point2D* endPt, float endRadius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)
```

**描述：**

创建着色器，在给定两个圆之间生成锥形渐变。 <br>以两个圆为起止边界，颜色沿锥面方向进行渐变的效果被称为锥形渐变。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>startPt、endPt、colors任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>tileMode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateTwoPointConicalGradient(const OH_Drawing_Point2D* startPt, float startRadius, const OH_Drawing_Point2D* endPt, float endRadius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateTwoPointConicalGradient(const OH_Drawing_Point2D* startPt, float startRadius, const OH_Drawing_Point2D* endPt, float endRadius, const uint32_t* colors, const float* pos, uint32_t size, OH_Drawing_TileMode tileMode, const OH_Drawing_Matrix* matrix)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* startPt | 表示渐变的起点圆心。 |
| float startRadius | 表示渐变的起点半径，需为非负数，单位为px。 |
| [const OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)\* endPt | 表示渐变的终点圆心。 |
| float endRadius | 表示渐变的终点半径，需为非负数，单位为px。 |
| const uint32_t\* colors | 表示在两个圆之间分布的颜色。 |
| const float\* pos | 表示colors中每个对应颜色的相对位置，数组长度需和colors保持一致。如果pos为NULL，颜色均匀分布在两个圆之间。 |
| uint32_t size | 表示颜色数组的长度（即元素个数），范围为[0, 256]，长度为0时，表示无渐变效果。 |
| [OH_Drawing_TileMode](capi-drawing-shader-effect-h.md#oh_drawing_tilemode) tileMode | 着色器效果平铺模式类型。 |
| [const OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)\* matrix | 指向矩阵对象[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)的指针。如果矩阵指针为NULL，默认传入单位矩阵。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，startPt、endPt、colors为NULL，或tileMode超出枚举范围。 |

### OH_Drawing_ShaderEffectCreateCompose()

```c
OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateCompose(OH_Drawing_ShaderEffect* dst, OH_Drawing_ShaderEffect* src, OH_Drawing_BlendMode mode)
```

**描述：**

按照指定的混合模式对两个着色器进行叠加，生成一个新的着色器。 <br>本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。 <br>dst、src任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER； <br>mode不在枚举范围内时返回OH_DRAWING_ERROR_PARAMETER_OUT_OF_RANGE。

<!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateCompose(OH_Drawing_ShaderEffect* dst, OH_Drawing_ShaderEffect* src, OH_Drawing_BlendMode mode)--><!--Device-OH_Drawing_ShaderEffect* OH_Drawing_ShaderEffectCreateCompose(OH_Drawing_ShaderEffect* dst, OH_Drawing_ShaderEffect* src, OH_Drawing_BlendMode mode)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)\* dst | 在混合模式中作为目标色的着色器。 |
| [OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)\* src | 在混合模式中作为源色的着色器。 |
| [OH_Drawing_BlendMode](capi-drawing-types-h.md#oh_drawing_blendmode) mode | 混合模式[OH_Drawing_BlendMode](capi-drawing-types-h.md#oh_drawing_blendmode)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Drawing_ShaderEffect\*](capi-drawing-oh-drawing-shadereffect.md) | 返回创建的着色器对象的指针。如果返回NULL，表示创建失败；可能的原因是可用内存不足，dst、src为NULL，或mode超出枚举范围。 |

### OH_Drawing_ShaderEffectDestroy()

```c
void OH_Drawing_ShaderEffectDestroy(OH_Drawing_ShaderEffect* shaderEffect)
```

**描述：**

销毁着色器对象，并收回该对象占用的内存。

<!--Device-void OH_Drawing_ShaderEffectDestroy(OH_Drawing_ShaderEffect* shaderEffect)--><!--Device-void OH_Drawing_ShaderEffectDestroy(OH_Drawing_ShaderEffect* shaderEffect)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)\* shaderEffect | 表示指向着色器对象的指针。 |


