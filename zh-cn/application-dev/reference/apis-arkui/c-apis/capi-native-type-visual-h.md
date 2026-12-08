# native_type_visual.h

## 概述

提供NativeModule视觉相关的类型定义。

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_TranslationOptions](capi-arkui-nativemodule-arkui-translationoptions.md) | ArkUI_TranslationOptions | 定义组件转场时平移效果的配置选项，用于设置组件在转场过程中横向、纵向和深度方向的平移距离。 |
| [ArkUI_ScaleOptions](capi-arkui-nativemodule-arkui-scaleoptions.md) | ArkUI_ScaleOptions | 定义组件转场时的缩放选项。 |
| [ArkUI_RotationOptions](capi-arkui-nativemodule-arkui-rotationoptions.md) | ArkUI_RotationOptions | 定义组件转场时的旋转配置选项。 |
| [ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md) | ArkUI_PointF | 定义一个二维坐标点结构体，用于描述组件位置或偏移等坐标信息，坐标以浮点类型存储。 |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md) | ArkUI_Matrix4 | 四阶矩阵对象，用于描述UI组件的平移、旋转、缩放等矩阵变换操作，详细使用说明请参见ArkUI_NativeModule。 |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) | OH_ArkUI_ShadowOptions | 定义阴影选项，用于设置组件的阴影效果，包括阴影颜色、偏移量、模糊半径、阴影类型、是否填充等属性。 调用[OH_ArkUI_ShadowOptions_Create](capi-native-type-visual-h.md#oh_arkui_shadowoptions_create)接口创建对应的阴影选项对象。 调用[OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy)接口销毁阴影选项对象。 对象创建后，调用OH_ArkUI_ShadowOptions_SetXXX系列接口设置生效的具体样式。 例如调用[OH_ArkUI_ShadowOptions_SetRadius](capi-native-type-visual-h.md#oh_arkui_shadowoptions_setradius)设置阴影模糊半径。若创建对象失败（返回空指针），调用SetXXX系列接口将不会生效。 |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md) | ArkUI_MotionPathOptions | 定义路径动画的运动路径配置项，用于配置组件在动画过程中沿指定路径运动的轨迹及相关参数，使组件能够按照预设的运动路径进行位移动画。 |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) | ArkUI_Matrix4ScaleOptions | 定义4×4矩阵缩放变换的参数配置对象，各参数及其取值原则详见成员变量说明。 |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md) | ArkUI_Matrix4RotationOptions | 定义矩阵旋转变换的参数配置对象。 |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) | ArkUI_Matrix4TranslationOptions | 定义矩阵平移变换的参数配置对象。 |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) | OH_ArkUI_LinearGradientBlurOptions | 定义线性渐变模糊效果的选项。<br> 选项包括模糊半径、渐变停止点和方向。通过[OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_create)创建时， 默认值为：blurRadius = 0（不模糊），fractionStops = {0.0, 0.0, 0.0, 1.0}（两个停止点：位置0处模糊值为0， 位置1处模糊值为0，表示整个渐变方向上无模糊），direction = [OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection)。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_ShadowType](#arkui_shadowtype) | ArkUI_ShadowType | 定义阴影类型枚举值。 |
| [ArkUI_ShadowStyle](#arkui_shadowstyle) | ArkUI_ShadowStyle | 阴影效果枚举值。 |
| [ArkUI_AnimationCurve](#arkui_animationcurve) | ArkUI_AnimationCurve | 动画曲线枚举值。 |
| [ArkUI_AnimationPlayMode](#arkui_animationplaymode) | ArkUI_AnimationPlayMode | 定义动画播放模式。 |
| [ArkUI_BlurStyle](#arkui_blurstyle) | ArkUI_BlurStyle | 定义背景模糊样式。 |
| [ArkUI_BlurStyleActivePolicy](#arkui_blurstyleactivepolicy) | ArkUI_BlurStyleActivePolicy | 定义背景模糊激活策略。 |
| [ArkUI_BlendMode](#arkui_blendmode) | ArkUI_BlendMode | 混合模式枚举值。 |
| [ArkUI_ColorStrategy](#arkui_colorstrategy) | ArkUI_ColorStrategy | 前景和阴影颜色的枚举值。 |
| [ArkUI_MaskType](#arkui_masktype) | ArkUI_MaskType | 遮罩类型枚举。遮罩是一种用于限制组件显示区域的手段，它利用特定的形状对组件内容进行裁剪，从而实现只有遮罩区域内的内容才可见的效果。 |
| [ArkUI_ClipType](#arkui_cliptype) | ArkUI_ClipType | 裁剪类型枚举。 |
| [ArkUI_ShapeType](#arkui_shapetype) | ArkUI_ShapeType | 定义形状类型的枚举值。 |
| [ArkUI_LinearGradientDirection](#arkui_lineargradientdirection) | ArkUI_LinearGradientDirection | 定义线性渐变方向枚举。 |
| [ArkUI_TransitionEdge](#arkui_transitionedge) | ArkUI_TransitionEdge | 定义转场从边缘滑入和滑出的效果。 |
| [ArkUI_BlendApplyType](#arkui_blendapplytype) | ArkUI_BlendApplyType | 指定的混合模式应用于视图的内容选项。 |
| [ArkUI_FinishCallbackType](#arkui_finishcallbacktype) | ArkUI_FinishCallbackType | 在动画中定义[OH_ArkUI_AnimatorOption_RegisterOnFinishCallback](capi-native-animate-h.md#oh_arkui_animatoroption_registeronfinishcallback)回调的类型。 |
| [ArkUI_RenderFit](#arkui_renderfit) | ArkUI_RenderFit | 定义动画终态内容大小与位置的枚举值。 |
| [ArkUI_AnimationFillMode](#arkui_animationfillmode) | ArkUI_AnimationFillMode | 定义帧动画组件在动画开始前和结束后的状态。 |
| [ArkUI_AnimationDirection](#arkui_animationdirection) | ArkUI_AnimationDirection | 动画播放方向。 |
| [OH_ArkUI_AnimationPropertyType](#oh_arkui_animationpropertytype) | OH_ArkUI_AnimationPropertyType | 枚举属性动画、关键帧动画和路径动画的可动画属性类型。 |
| [OH_ArkUI_AnimationGroupState](#oh_arkui_animationgroupstate) | OH_ArkUI_AnimationGroupState | 枚举动画组的播放状态。 |
| [OH_ArkUI_AnimationFinishMode](#oh_arkui_animationfinishmode) | OH_ArkUI_AnimationFinishMode | 枚举动画组的结束模式。 |
| [OH_ArkUI_LinearGradientBlurDirection](#oh_arkui_lineargradientblurdirection) | OH_ArkUI_LinearGradientBlurDirection | 枚举线性渐变模糊的渐变方向。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions\* OH_ArkUI_MotionPathOptions_Create()](#oh_arkui_motionpathoptions_create) | 创建路径动画的运动路径配置项。当该对象不再使用时，请调用[OH_ArkUI_MotionPathOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_dispose)销毁。 |
| [void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions\* options)](#oh_arkui_motionpathoptions_dispose) | 销毁路径动画的运动路径配置项。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions\* options, const char\* svgPath)](#oh_arkui_motionpathoptions_setpath) | 设置路径动画的运动路径。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions\* options, char\* svgPathBuffer, const int32_t bufferSize, int32_t\* writeLength)](#oh_arkui_motionpathoptions_getpath) | 获取路径动画的运动路径配置项中存储的运动路径字符串。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions\* options, const float from)](#oh_arkui_motionpathoptions_setfrom) | 设置路径动画起点进度。进度指已移动路径长度与总路径长度的比值。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions\* options, float\* from)](#oh_arkui_motionpathoptions_getfrom) | 获取路径动画的运动路径配置项中的路径动画起点进度。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions\* options, const float to)](#oh_arkui_motionpathoptions_setto) | 设置路径动画终点进度。进度指已移动路径长度与总路径长度的比值。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions\* options, float\* to)](#oh_arkui_motionpathoptions_getto) | 获取路径动画的运动路径配置项中的路径动画终点进度。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions\* options, const bool rotatable)](#oh_arkui_motionpathoptions_setrotatable) | 设置组件是否沿运动路径旋转。 |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions\* options, bool\* rotatable)](#oh_arkui_motionpathoptions_getrotatable) | 获取组件是否沿运动路径旋转。 |
| [OH_ArkUI_ShadowOptions\* OH_ArkUI_ShadowOptions_Create()](#oh_arkui_shadowoptions_create) | 创建一个阴影选项对象。在新创建的对象中，模糊半径radius的默认值为0，阴影在x轴上的偏移量offsetX的默认值为0，阴影在y轴上的偏移量offsetY的默认值为0，阴影颜色color的默认值为0xFF000000， 阴影类型type的默认值为ARKUI_SHADOW_TYPE_COLOR，是否用阴影填充组件内部isFill的默认值为false。当该对象不再使用时，请调用[OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy) 销毁。 |
| [void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions\* options)](#oh_arkui_shadowoptions_destroy) | 销毁阴影选项对象。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions\* options, float radius)](#oh_arkui_shadowoptions_setradius) | 设置阴影选项的模糊半径。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions\* options, float\* radius)](#oh_arkui_shadowoptions_getradius) | 获取阴影选项的模糊半径。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions\* options, ArkUI_ShadowType type)](#oh_arkui_shadowoptions_settype) | 设置阴影选项的阴影类型。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions\* options, ArkUI_ShadowType\* type)](#oh_arkui_shadowoptions_gettype) | 获取阴影选项的阴影类型。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions\* options, uint32_t color)](#oh_arkui_shadowoptions_setcolor) | 设置阴影选项的阴影颜色。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions\* options, uint32_t\* color)](#oh_arkui_shadowoptions_getcolor) | 获取阴影选项的阴影颜色。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions\* options, float offsetX)](#oh_arkui_shadowoptions_setoffsetx) | 设置阴影在x轴上的偏移量。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions\* options, float\* offsetX)](#oh_arkui_shadowoptions_getoffsetx) | 获取阴影在x轴上的偏移量。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions\* options, float offsetY)](#oh_arkui_shadowoptions_setoffsety) | 设置阴影在y轴上的偏移量。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions\* options, float\* offsetY)](#oh_arkui_shadowoptions_getoffsety) | 获取阴影在y轴上的偏移量。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions\* options, bool isFill)](#oh_arkui_shadowoptions_setfill) | 设置是否用阴影填充组件内部。 |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions\* options, bool\* isFill)](#oh_arkui_shadowoptions_getfill) | 获取是否用阴影填充组件内部。 |
| [ArkUI_Matrix4ScaleOptions\* OH_ArkUI_Matrix4ScaleOptions_Create()](#oh_arkui_matrix4scaleoptions_create) | 创建指向矩阵运算的缩放参数对象的指针。在新创建的对象中，x、y和z轴方向的缩放系数默认值为1。变换中心点的x轴坐标centerX、变换中心点的y轴坐标centerY默认值为0。当该对象不再使用时，请调用 [OH_ArkUI_Matrix4ScaleOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4scaleoptions_dispose)销毁。 |
| [void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions\* options)](#oh_arkui_matrix4scaleoptions_dispose) | 销毁指向矩阵运算的缩放参数对象的指针。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions\* options, const float scaleX)](#oh_arkui_matrix4scaleoptions_setx) | 设置矩阵运算的缩放参数对象x方向的缩放因子。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleX)](#oh_arkui_matrix4scaleoptions_getx) | 获取矩阵运算的缩放参数对象x方向的缩放因子。如果从未设置x的值，则x方向的缩放因子默认值为1。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions\* options, const float scaleY)](#oh_arkui_matrix4scaleoptions_sety) | 设置矩阵运算的缩放参数对象y方向的缩放因子。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleY)](#oh_arkui_matrix4scaleoptions_gety) | 获取矩阵运算的缩放参数对象y方向的缩放因子。如果从未设置y的值，则y方向的缩放因子默认值为1。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions\* options, const float scaleZ)](#oh_arkui_matrix4scaleoptions_setz) | 设置矩阵运算的缩放参数对象z方向的缩放因子。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleZ)](#oh_arkui_matrix4scaleoptions_getz) | 获取矩阵运算的缩放参数对象z方向的缩放因子。如果从未设置z的值，则z方向的缩放因子默认值为1。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions\* options, const float centerX)](#oh_arkui_matrix4scaleoptions_setcenterx) | 设置矩阵运算的缩放参数对象变换中心点的x轴坐标。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions\* options, float\* centerX)](#oh_arkui_matrix4scaleoptions_getcenterx) | 获取矩阵运算的缩放参数对象变换中心点的x轴坐标。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions\* options, const float centerY)](#oh_arkui_matrix4scaleoptions_setcentery) | 设置矩阵运算的缩放参数对象变换中心点的y轴坐标。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions\* options, float\* centerY)](#oh_arkui_matrix4scaleoptions_getcentery) | 获取矩阵运算的缩放参数对象变换中心点的y轴坐标。 |
| [ArkUI_Matrix4RotationOptions\* OH_ArkUI_Matrix4RotationOptions_Create()](#oh_arkui_matrix4rotationoptions_create) | 创建矩阵运算的旋转参数对象的指针。在新创建的对象中，单次矩阵变换中心点相对于组件变换中心点的x轴偏移值centerX、单次矩阵变换中心点相对于组件变换中心点的y轴偏移值centerY、旋转角度angle的默认值，为0。 如果未指定x、y、z方向的方向向量中的任何一个，旋转效果等同于绕z轴旋转（即计算时方向向量取x=0、y=0、z=1）。一旦指定了x、y、z方向的方向向量中的任意一个，以指定的方向向量生效。 |
| [void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions\* options)](#oh_arkui_matrix4rotationoptions_dispose) | 销毁指向矩阵运算的旋转参数对象的指针。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions\* options, const float x)](#oh_arkui_matrix4rotationoptions_setx) | 设置矩阵运算的旋转参数对象x方向的方向向量。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions\* options, float\* x)](#oh_arkui_matrix4rotationoptions_getx) | 获取矩阵运算的旋转参数对象x方向的方向向量。如果从未设置过x值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions\* options, const float y)](#oh_arkui_matrix4rotationoptions_sety) | 设置矩阵运算的旋转参数对象y方向的方向向量。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions\* options, float\* y)](#oh_arkui_matrix4rotationoptions_gety) | 获取矩阵运算的旋转参数对象y方向的方向向量。如果从未设置过y值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions\* options, const float z)](#oh_arkui_matrix4rotationoptions_setz) | 设置矩阵运算的旋转参数对象z方向的方向向量。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions\* options, float\* z)](#oh_arkui_matrix4rotationoptions_getz) | 获取矩阵运算的旋转参数对象z方向的方向向量。如果从未设置过z值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions\* options, const float angle)](#oh_arkui_matrix4rotationoptions_setangle) | 设置矩阵运算的旋转参数对象中旋转角度的值。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions\* options, float\* angle)](#oh_arkui_matrix4rotationoptions_getangle) | 获取矩阵运算的旋转参数对象中旋转角度的值。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions\* options, const float centerX)](#oh_arkui_matrix4rotationoptions_setcenterx) | 设置单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions\* options, float\* centerX)](#oh_arkui_matrix4rotationoptions_getcenterx) | 获取单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions\* options, const float centerY)](#oh_arkui_matrix4rotationoptions_setcentery) | 设置单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions\* options, float\* centerY)](#oh_arkui_matrix4rotationoptions_getcentery) | 获取单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。 |
| [ArkUI_Matrix4TranslationOptions\* OH_ArkUI_Matrix4TranslationOptions_Create()](#oh_arkui_matrix4translationoptions_create) | 创建指向矩阵运算的平移对象的指针。在新创建的对象中，x轴的平移距离x、y轴的平移距离y和z轴的平移距离z的默认值为0。当该对象不再使用时，请调用 [OH_ArkUI_Matrix4TranslationOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4translationoptions_dispose)销毁。 |
| [void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions\* options)](#oh_arkui_matrix4translationoptions_dispose) | 销毁指向矩阵运算的平移对象的指针。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions\* options, const float x)](#oh_arkui_matrix4translationoptions_setx) | 设置矩阵运算的平移对象x轴方向的平移值，单位为px。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions\* options, float\* x)](#oh_arkui_matrix4translationoptions_getx) | 获取矩阵运算的平移对象x轴方向的平移值，单位为px。如果从未设置x的值，其默认值为0。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions\* options, const float y)](#oh_arkui_matrix4translationoptions_sety) | 设置矩阵运算的平移对象y轴方向的平移值，单位为px。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions\* options, float\* y)](#oh_arkui_matrix4translationoptions_gety) | 获取矩阵运算的平移对象y轴方向的平移值，单位为px。如果从未设置y的值，其默认值为0。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions\* options, const float z)](#oh_arkui_matrix4translationoptions_setz) | 设置矩阵运算的平移对象z轴方向的平移值，单位为px。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions\* options, float\* z)](#oh_arkui_matrix4translationoptions_getz) | 获取矩阵运算的平移对象z轴方向的平移值，单位为px。如果从未设置z的值，其默认值为0。 |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_CreateIdentity()](#oh_arkui_matrix4_createidentity) | 创建一个单位四阶矩阵对象。 |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_CreateByElements(const float\* elements)](#oh_arkui_matrix4_createbyelements) | 通过指定矩阵的每个元素来创建一个四阶矩阵对象。 |
| [void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_dispose) | 销毁矩阵对象的指针。 |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_copy) | 创建四阶矩阵对象的副本。通过复制原始矩阵，可以对其进行独立操作以获取不同矩阵变换结果。当该副本对象不再使用时，请调用[OH_ArkUI_Matrix4_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4_dispose)销毁。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_invert) | 对输入矩阵执行逆矩阵变换，变换后将修改输入的矩阵对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4\* oriMatrix, const ArkUI_Matrix4\* anotherMatrix)](#oh_arkui_matrix4_combine) | 将另一个矩阵与原始矩阵合并，并将结果矩阵存储在oriMatrix中。结果矩阵相当于先应用oriMatrix的变换，然后再应用anotherMatrix的变换。此函数将修改oriMatrix对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4TranslationOptions\* translate)](#oh_arkui_matrix4_translate) | 对原始矩阵应用平移变换以获取平移后的矩阵。每次平移变换都是在先前的矩阵上累积的。变换后将修改输入的矩阵对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4ScaleOptions\* scale)](#oh_arkui_matrix4_scale) | 对原始矩阵应用缩放变换以获取缩放后的矩阵。每次缩放变换都是在先前的矩阵上累积的。此函数将修改输入的矩阵对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4RotationOptions\* rotate)](#oh_arkui_matrix4_rotate) | 对原始矩阵应用旋转变换以获取旋转后的矩阵。每次旋转变换都是在先前的矩阵上累积的。此函数将修改输入的矩阵对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4\* matrix, const float skewX, const float skewY)](#oh_arkui_matrix4_skew) | 对原始矩阵应用倾斜变换以获取倾斜后的矩阵。每次倾斜变换都是在先前的矩阵上累积的。变换后将修改输入的矩阵对象。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4\* matrix, const ArkUI_PointF\* oriPoint, ArkUI_PointF\* result)](#oh_arkui_matrix4_transformpoint) | 计算一个点经过矩阵变换后的新坐标位置。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4\* matrix, const ArkUI_PointF\* src, const ArkUI_PointF\* dst, const uint32_t pointCount)](#oh_arkui_matrix4_setpolytopoly) | 将一个多边形的顶点坐标映射到另一个多边形的顶点坐标，并计算所需的矩阵。 |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4\* matrix, float\* result)](#oh_arkui_matrix4_getelements) | 获取四阶矩阵的16个元素。 |
| [OH_ArkUI_LinearGradientBlurOptions\* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)](#oh_arkui_nativemodule_lineargradientbluroptions_create) | 创建线性渐变模糊选项对象。 |
| [void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions \*options)](#oh_arkui_nativemodule_lineargradientbluroptions_destroy) | 销毁线性渐变模糊选项对象。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions \*options, float blurRadius)](#oh_arkui_nativemodule_lineargradientbluroptions_setblurradius) | 设置线性渐变模糊选项的模糊半径。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions \*options, float \*blurRadius)](#oh_arkui_nativemodule_lineargradientbluroptions_getblurradius) | 获取线性渐变模糊选项的模糊半径。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions \*options, const float \*fractionStops, int32_t stopsLength)](#oh_arkui_nativemodule_lineargradientbluroptions_setfractionstops) | 设置线性渐变模糊选项的渐变停止点。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions \*options, float \*fractionStops, int32_t stopsSize, int32_t \*writeLength)](#oh_arkui_nativemodule_lineargradientbluroptions_getfractionstops) | 获取线性渐变模糊选项的渐变停止点。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions \*options, OH_ArkUI_LinearGradientBlurDirection direction)](#oh_arkui_nativemodule_lineargradientbluroptions_setdirection) | 设置线性渐变模糊选项的渐变方向。 |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions \*options, OH_ArkUI_LinearGradientBlurDirection \*direction)](#oh_arkui_nativemodule_lineargradientbluroptions_getdirection) | 获取线性渐变模糊选项的渐变方向。 |

## 枚举类型说明

### ArkUI_ShadowType

```c
enum ArkUI_ShadowType
```

**描述：**

定义阴影类型枚举值。

<!--Device-enum ArkUI_ShadowType--><!--Device-enum ArkUI_ShadowType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_SHADOW_TYPE_COLOR = 0 | 彩色阴影。<br><!--Device-ARKUI_SHADOW_TYPE_COLOR = 0--><!--Device-ARKUI_SHADOW_TYPE_COLOR = 0-End--> |
| ARKUI_SHADOW_TYPE_BLUR | 模糊阴影。<br><!--Device-ARKUI_SHADOW_TYPE_BLUR--><!--Device-ARKUI_SHADOW_TYPE_BLUR-End--> |

### ArkUI_ShadowStyle

```c
enum ArkUI_ShadowStyle
```

**描述：**

阴影效果枚举值。

<!--Device-enum ArkUI_ShadowStyle--><!--Device-enum ArkUI_ShadowStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0 | 超小阴影。<br>!defaultxs<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM | 小阴影。<br>!defaultsm<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD | 中阴影。<br>!defaultmd<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG | 大阴影。<br>!defaultlg<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG-End--> |
| ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM | 浮动小阴影。<br>!floatingsm<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM--><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM-End--> |
| ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD | 浮动中阴影。<br>!floatingmd<br><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD--><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD-End--> |

### ArkUI_AnimationCurve

```c
enum ArkUI_AnimationCurve
```

**描述：**

动画曲线枚举值。

<!--Device-enum ArkUI_AnimationCurve--><!--Device-enum ArkUI_AnimationCurve-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_CURVE_LINEAR = 0 | 动画从头到尾的速度都是相同。<br><!--Device-ARKUI_CURVE_LINEAR = 0--><!--Device-ARKUI_CURVE_LINEAR = 0-End--> |
| ARKUI_CURVE_EASE | 动画以低速开始，然后加快，在结束前变慢。<br><!--Device-ARKUI_CURVE_EASE--><!--Device-ARKUI_CURVE_EASE-End--> |
| ARKUI_CURVE_EASE_IN | 动画以低速开始。<br><!--Device-ARKUI_CURVE_EASE_IN--><!--Device-ARKUI_CURVE_EASE_IN-End--> |
| ARKUI_CURVE_EASE_OUT | 动画以低速结束。<br><!--Device-ARKUI_CURVE_EASE_OUT--><!--Device-ARKUI_CURVE_EASE_OUT-End--> |
| ARKUI_CURVE_EASE_IN_OUT | 动画以低速开始和结束，提供平滑自然的动画过渡效果。<br><!--Device-ARKUI_CURVE_EASE_IN_OUT--><!--Device-ARKUI_CURVE_EASE_IN_OUT-End--> |
| ARKUI_CURVE_FAST_OUT_SLOW_IN | 动画标准曲线。<br><!--Device-ARKUI_CURVE_FAST_OUT_SLOW_IN--><!--Device-ARKUI_CURVE_FAST_OUT_SLOW_IN-End--> |
| ARKUI_CURVE_LINEAR_OUT_SLOW_IN | 动画减速曲线。<br><!--Device-ARKUI_CURVE_LINEAR_OUT_SLOW_IN--><!--Device-ARKUI_CURVE_LINEAR_OUT_SLOW_IN-End--> |
| ARKUI_CURVE_FAST_OUT_LINEAR_IN | 动画加速曲线。<br><!--Device-ARKUI_CURVE_FAST_OUT_LINEAR_IN--><!--Device-ARKUI_CURVE_FAST_OUT_LINEAR_IN-End--> |
| ARKUI_CURVE_EXTREME_DECELERATION | 动画急缓曲线。<br><!--Device-ARKUI_CURVE_EXTREME_DECELERATION--><!--Device-ARKUI_CURVE_EXTREME_DECELERATION-End--> |
| ARKUI_CURVE_SHARP | 动画锐利曲线。<br><!--Device-ARKUI_CURVE_SHARP--><!--Device-ARKUI_CURVE_SHARP-End--> |
| ARKUI_CURVE_RHYTHM | 动画节奏曲线。<br><!--Device-ARKUI_CURVE_RHYTHM--><!--Device-ARKUI_CURVE_RHYTHM-End--> |
| ARKUI_CURVE_SMOOTH | 动画平滑曲线。<br><!--Device-ARKUI_CURVE_SMOOTH--><!--Device-ARKUI_CURVE_SMOOTH-End--> |
| ARKUI_CURVE_FRICTION | 动画阻尼曲线。<br><!--Device-ARKUI_CURVE_FRICTION--><!--Device-ARKUI_CURVE_FRICTION-End--> |

### ArkUI_AnimationPlayMode

```c
enum ArkUI_AnimationPlayMode
```

**描述：**

定义动画播放模式。

<!--Device-enum ArkUI_AnimationPlayMode--><!--Device-enum ArkUI_AnimationPlayMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0 | 动画正向播放。<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0--><!--Device-ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0-End--> |
| ARKUI_ANIMATION_PLAY_MODE_REVERSE | 动画反向播放。<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_REVERSE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_REVERSE-End--> |
| ARKUI_ANIMATION_PLAY_MODE_ALTERNATE | 动画交替循环播放，在奇数次正向播放，在偶数次反向播放。<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE-End--> |
| ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE | 动画反向交替循环播放，在奇数次反向播放，在偶数次正向播放。<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE-End--> |

### ArkUI_BlurStyle

```c
enum ArkUI_BlurStyle
```

**描述：**

定义背景模糊样式。

<!--Device-enum ArkUI_BlurStyle--><!--Device-enum ArkUI_BlurStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_BLUR_STYLE_THIN = 0 | 轻薄材质模糊。<br>!thin<br><!--Device-ARKUI_BLUR_STYLE_THIN = 0--><!--Device-ARKUI_BLUR_STYLE_THIN = 0-End--> |
| ARKUI_BLUR_STYLE_REGULAR | 普通厚度材质模糊。<br>!regular<br><!--Device-ARKUI_BLUR_STYLE_REGULAR--><!--Device-ARKUI_BLUR_STYLE_REGULAR-End--> |
| ARKUI_BLUR_STYLE_THICK | 厚材质模糊。<br>!thick<br><!--Device-ARKUI_BLUR_STYLE_THICK--><!--Device-ARKUI_BLUR_STYLE_THICK-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_THIN | 近距景深模糊。<br>!backgroundthin<br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THIN--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THIN-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_REGULAR | 中距景深模糊。<br>!backgroundregular<br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_REGULAR--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_REGULAR-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_THICK | 远距景深模糊。<br>!backgroundthick<br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THICK--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THICK-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK | 超远距景深模糊。<br>!backgroundultrathick<br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK-End--> |
| ARKUI_BLUR_STYLE_NONE | 关闭模糊。<br>!none<br><!--Device-ARKUI_BLUR_STYLE_NONE--><!--Device-ARKUI_BLUR_STYLE_NONE-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN | 组件超轻薄材质模糊。<br>!componentultrathin<br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_THIN | 组件轻薄材质模糊。<br>!componentthin<br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THIN--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THIN-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_REGULAR | 组件普通材质模糊。<br>!componentregular<br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_REGULAR--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_REGULAR-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_THICK | 组件厚材质模糊。<br>!componentthick<br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THICK--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THICK-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK | 组件超厚材质模糊。<br>!componentultrathick<br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK-End--> |

### ArkUI_BlurStyleActivePolicy

```c
enum ArkUI_BlurStyleActivePolicy
```

**描述：**

定义背景模糊激活策略。

<!--Device-enum ArkUI_BlurStyleActivePolicy--><!--Device-enum ArkUI_BlurStyleActivePolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 19

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0 | 模糊效果跟随窗口焦点状态变化，非焦点不模糊，焦点模糊。<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0-End--> |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE | 一直有模糊效果。<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE-End--> |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE | 一直无模糊效果。<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE-End--> |

### ArkUI_BlendMode

```c
enum ArkUI_BlendMode
```

**描述：**

混合模式枚举值。

<!--Device-enum ArkUI_BlendMode--><!--Device-enum ArkUI_BlendMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_BLEND_MODE_NONE = 0 | 将上层图像直接覆盖到下层图像上，不进行任何混合操作。<br><!--Device-ARKUI_BLEND_MODE_NONE = 0--><!--Device-ARKUI_BLEND_MODE_NONE = 0-End--> |
| ARKUI_BLEND_MODE_CLEAR | 将源像素覆盖的目标像素清除为完全透明。<br><!--Device-ARKUI_BLEND_MODE_CLEAR--><!--Device-ARKUI_BLEND_MODE_CLEAR-End--> |
| ARKUI_BLEND_MODE_SRC | r = s，只显示源像素。<br><!--Device-ARKUI_BLEND_MODE_SRC--><!--Device-ARKUI_BLEND_MODE_SRC-End--> |
| ARKUI_BLEND_MODE_DST | r = d，只显示目标像素。<br><!--Device-ARKUI_BLEND_MODE_DST--><!--Device-ARKUI_BLEND_MODE_DST-End--> |
| ARKUI_BLEND_MODE_SRC_OVER | r = s + (1 - sa) * d，将源像素按照透明度进行混合，覆盖在目标像素上。<br><!--Device-ARKUI_BLEND_MODE_SRC_OVER--><!--Device-ARKUI_BLEND_MODE_SRC_OVER-End--> |
| ARKUI_BLEND_MODE_DST_OVER | r = d + (1 - da) * s，将目标像素按照透明度进行混合，覆盖在源像素上。<br><!--Device-ARKUI_BLEND_MODE_DST_OVER--><!--Device-ARKUI_BLEND_MODE_DST_OVER-End--> |
| ARKUI_BLEND_MODE_SRC_IN | r = s * da，只显示源像素中与目标像素重叠的部分。<br><!--Device-ARKUI_BLEND_MODE_SRC_IN--><!--Device-ARKUI_BLEND_MODE_SRC_IN-End--> |
| ARKUI_BLEND_MODE_DST_IN | r = d * sa，只显示目标像素中与源像素重叠的部分。<br><!--Device-ARKUI_BLEND_MODE_DST_IN--><!--Device-ARKUI_BLEND_MODE_DST_IN-End--> |
| ARKUI_BLEND_MODE_SRC_OUT | r = s * (1 - da)，只显示源像素中与目标像素不重叠的部分。<br><!--Device-ARKUI_BLEND_MODE_SRC_OUT--><!--Device-ARKUI_BLEND_MODE_SRC_OUT-End--> |
| ARKUI_BLEND_MODE_DST_OUT | r = d * (1 - sa)，只显示目标像素中与源像素不重叠的部分。<br><!--Device-ARKUI_BLEND_MODE_DST_OUT--><!--Device-ARKUI_BLEND_MODE_DST_OUT-End--> |
| ARKUI_BLEND_MODE_SRC_ATOP | r = s * da + d * (1 - sa)，在源像素和目标像素重叠的地方绘制源像素，在源像素和目标像素不重叠的地方绘制目标像素。<br><!--Device-ARKUI_BLEND_MODE_SRC_ATOP--><!--Device-ARKUI_BLEND_MODE_SRC_ATOP-End--> |
| ARKUI_BLEND_MODE_DST_ATOP | r = d * sa + s * (1 - da)，在源像素和目标像素重叠的地方绘制目标像素，在源像素和目标像素不重叠的地方绘制源像素。<br><!--Device-ARKUI_BLEND_MODE_DST_ATOP--><!--Device-ARKUI_BLEND_MODE_DST_ATOP-End--> |
| ARKUI_BLEND_MODE_XOR | r = s * (1 - da) + d * (1 - sa)，只显示源像素与目标像素不重叠的部分。<br><!--Device-ARKUI_BLEND_MODE_XOR--><!--Device-ARKUI_BLEND_MODE_XOR-End--> |
| ARKUI_BLEND_MODE_PLUS | r = min(s + d, 1)，将源像素值与目标像素值相加，并将结果作为新的像素值。<br><!--Device-ARKUI_BLEND_MODE_PLUS--><!--Device-ARKUI_BLEND_MODE_PLUS-End--> |
| ARKUI_BLEND_MODE_MODULATE | r = s * d，将源像素与目标像素进行乘法运算，并将结果作为新的像素值。<br><!--Device-ARKUI_BLEND_MODE_MODULATE--><!--Device-ARKUI_BLEND_MODE_MODULATE-End--> |
| ARKUI_BLEND_MODE_SCREEN | r = s + d - s * d，将两个图像的像素值相加，然后减去它们的乘积来实现混合。<br><!--Device-ARKUI_BLEND_MODE_SCREEN--><!--Device-ARKUI_BLEND_MODE_SCREEN-End--> |
| ARKUI_BLEND_MODE_OVERLAY | 根据目标像素来决定使用MULTIPLY混合模式还是SCREEN混合模式。<br><!--Device-ARKUI_BLEND_MODE_OVERLAY--><!--Device-ARKUI_BLEND_MODE_OVERLAY-End--> |
| ARKUI_BLEND_MODE_DARKEN | rc = s + d - max(s * da, d * sa), ra = kSrcOver，当两个颜色重叠时，较暗的颜色会覆盖较亮的颜色。<br><!--Device-ARKUI_BLEND_MODE_DARKEN--><!--Device-ARKUI_BLEND_MODE_DARKEN-End--> |
| ARKUI_BLEND_MODE_LIGHTEN | rc = s + d - min(s * da, d * sa), ra = kSrcOver，将源图像和目标图像中的像素进行比较，选取两者中较亮的像素作为最终的混合结果。<br><!--Device-ARKUI_BLEND_MODE_LIGHTEN--><!--Device-ARKUI_BLEND_MODE_LIGHTEN-End--> |
| ARKUI_BLEND_MODE_COLOR_DODGE | 使目标像素变得更亮来反映源像素。<br><!--Device-ARKUI_BLEND_MODE_COLOR_DODGE--><!--Device-ARKUI_BLEND_MODE_COLOR_DODGE-End--> |
| ARKUI_BLEND_MODE_COLOR_BURN | 使目标像素变得更暗来反映源像素。<br><!--Device-ARKUI_BLEND_MODE_COLOR_BURN--><!--Device-ARKUI_BLEND_MODE_COLOR_BURN-End--> |
| ARKUI_BLEND_MODE_HARD_LIGHT | 根据源像素的值来决定目标像素变得更亮或者更暗。根据源像素来决定使用MULTIPLY混合模式还是SCREEN混合模式。<br><!--Device-ARKUI_BLEND_MODE_HARD_LIGHT--><!--Device-ARKUI_BLEND_MODE_HARD_LIGHT-End--> |
| ARKUI_BLEND_MODE_SOFT_LIGHT | 根据源像素来决定使用LIGHTEN混合模式还是DARKEN混合模式。<br><!--Device-ARKUI_BLEND_MODE_SOFT_LIGHT--><!--Device-ARKUI_BLEND_MODE_SOFT_LIGHT-End--> |
| ARKUI_BLEND_MODE_DIFFERENCE | rc = s + d - 2 * (min(s * da, d * sa)), ra = kSrcOver，对比源像素和目标像素，亮度更高的像素减去亮度更低的像素，产生高对比度的效果。<br><!--Device-ARKUI_BLEND_MODE_DIFFERENCE--><!--Device-ARKUI_BLEND_MODE_DIFFERENCE-End--> |
| ARKUI_BLEND_MODE_EXCLUSION | rc = s + d - 2 * (s * d), ra = kSrcOver，对比源像素和目标像素，亮度更高的像素减去亮度更低的像素，产生柔和的效果。<br><!--Device-ARKUI_BLEND_MODE_EXCLUSION--><!--Device-ARKUI_BLEND_MODE_EXCLUSION-End--> |
| ARKUI_BLEND_MODE_MULTIPLY | r = s * (1 - da) + d * (1 - sa) + s * d，将源图像与目标图像进行乘法混合，得到一张新的图像。<br><!--Device-ARKUI_BLEND_MODE_MULTIPLY--><!--Device-ARKUI_BLEND_MODE_MULTIPLY-End--> |
| ARKUI_BLEND_MODE_HUE | 保留源图像的亮度和饱和度，但会使用目标图像的色调来替换源图像的色调。<br><!--Device-ARKUI_BLEND_MODE_HUE--><!--Device-ARKUI_BLEND_MODE_HUE-End--> |
| ARKUI_BLEND_MODE_SATURATION | 保留目标像素的亮度和色调，但会使用源像素的饱和度来替换目标像素的饱和度。<br><!--Device-ARKUI_BLEND_MODE_SATURATION--><!--Device-ARKUI_BLEND_MODE_SATURATION-End--> |
| ARKUI_BLEND_MODE_COLOR | 保留源像素的饱和度和色调，但会使用目标像素的亮度来替换源像素的亮度。<br><!--Device-ARKUI_BLEND_MODE_COLOR--><!--Device-ARKUI_BLEND_MODE_COLOR-End--> |
| ARKUI_BLEND_MODE_LUMINOSITY | 保留目标像素的色调和饱和度，但会用源像素的亮度替换目标像素的亮度。<br><!--Device-ARKUI_BLEND_MODE_LUMINOSITY--><!--Device-ARKUI_BLEND_MODE_LUMINOSITY-End--> |

### ArkUI_ColorStrategy

```c
enum ArkUI_ColorStrategy
```

**描述：**

前景和阴影颜色的枚举值。

<!--Device-enum ArkUI_ColorStrategy--><!--Device-enum ArkUI_ColorStrategy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_COLOR_STRATEGY_INVERT = 0 | 前景色为控件背景色的反色。<br><!--Device-ARKUI_COLOR_STRATEGY_INVERT = 0--><!--Device-ARKUI_COLOR_STRATEGY_INVERT = 0-End--> |
| ARKUI_COLOR_STRATEGY_AVERAGE | 控件背景阴影色为控件背景阴影区域的平均色。<br><!--Device-ARKUI_COLOR_STRATEGY_AVERAGE--><!--Device-ARKUI_COLOR_STRATEGY_AVERAGE-End--> |
| ARKUI_COLOR_STRATEGY_PRIMARY | 控件背景阴影色为控件背景阴影区域的主色。<br><!--Device-ARKUI_COLOR_STRATEGY_PRIMARY--><!--Device-ARKUI_COLOR_STRATEGY_PRIMARY-End--> |

### ArkUI_MaskType

```c
enum ArkUI_MaskType
```

**描述：**

遮罩类型枚举。遮罩是一种用于限制组件显示区域的手段，它利用特定的形状对组件内容进行裁剪，从而实现只有遮罩区域内的内容才可见的效果。

<!--Device-enum ArkUI_MaskType--><!--Device-enum ArkUI_MaskType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_MASK_TYPE_RECTANGLE = 0 | 矩形类型。<br><!--Device-ARKUI_MASK_TYPE_RECTANGLE = 0--><!--Device-ARKUI_MASK_TYPE_RECTANGLE = 0-End--> |
| ARKUI_MASK_TYPE_CIRCLE | 圆形类型。<br><!--Device-ARKUI_MASK_TYPE_CIRCLE--><!--Device-ARKUI_MASK_TYPE_CIRCLE-End--> |
| ARKUI_MASK_TYPE_ELLIPSE | 椭圆形类型。<br><!--Device-ARKUI_MASK_TYPE_ELLIPSE--><!--Device-ARKUI_MASK_TYPE_ELLIPSE-End--> |
| ARKUI_MASK_TYPE_PATH | 路径类型。<br><!--Device-ARKUI_MASK_TYPE_PATH--><!--Device-ARKUI_MASK_TYPE_PATH-End--> |
| ARKUI_MASK_TYPE_PROGRESS | 进度类型。<br><!--Device-ARKUI_MASK_TYPE_PROGRESS--><!--Device-ARKUI_MASK_TYPE_PROGRESS-End--> |

### ArkUI_ClipType

```c
enum ArkUI_ClipType
```

**描述：**

裁剪类型枚举。

<!--Device-enum ArkUI_ClipType--><!--Device-enum ArkUI_ClipType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_CLIP_TYPE_RECTANGLE = 0 | 矩形类型。<br><!--Device-ARKUI_CLIP_TYPE_RECTANGLE = 0--><!--Device-ARKUI_CLIP_TYPE_RECTANGLE = 0-End--> |
| ARKUI_CLIP_TYPE_CIRCLE | 圆形类型。<br><!--Device-ARKUI_CLIP_TYPE_CIRCLE--><!--Device-ARKUI_CLIP_TYPE_CIRCLE-End--> |
| ARKUI_CLIP_TYPE_ELLIPSE | 椭圆形类型。<br><!--Device-ARKUI_CLIP_TYPE_ELLIPSE--><!--Device-ARKUI_CLIP_TYPE_ELLIPSE-End--> |
| ARKUI_CLIP_TYPE_PATH | 路径类型。<br><!--Device-ARKUI_CLIP_TYPE_PATH--><!--Device-ARKUI_CLIP_TYPE_PATH-End--> |

### ArkUI_ShapeType

```c
enum ArkUI_ShapeType
```

**描述：**

定义形状类型的枚举值。

<!--Device-enum ArkUI_ShapeType--><!--Device-enum ArkUI_ShapeType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_SHAPE_TYPE_RECTANGLE = 0 | 矩形类型。<br><!--Device-ARKUI_SHAPE_TYPE_RECTANGLE = 0--><!--Device-ARKUI_SHAPE_TYPE_RECTANGLE = 0-End--> |
| ARKUI_SHAPE_TYPE_CIRCLE | 圆形类型。<br><!--Device-ARKUI_SHAPE_TYPE_CIRCLE--><!--Device-ARKUI_SHAPE_TYPE_CIRCLE-End--> |
| ARKUI_SHAPE_TYPE_ELLIPSE | 椭圆形类型。<br><!--Device-ARKUI_SHAPE_TYPE_ELLIPSE--><!--Device-ARKUI_SHAPE_TYPE_ELLIPSE-End--> |
| ARKUI_SHAPE_TYPE_PATH | 路径类型。<br><!--Device-ARKUI_SHAPE_TYPE_PATH--><!--Device-ARKUI_SHAPE_TYPE_PATH-End--> |

### ArkUI_LinearGradientDirection

```c
enum ArkUI_LinearGradientDirection
```

**描述：**

定义线性渐变方向枚举。

<!--Device-enum ArkUI_LinearGradientDirection--><!--Device-enum ArkUI_LinearGradientDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0 | 向左渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_TOP | 向上渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT | 向右渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM | 向下渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP | 向左上渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM | 向左下渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP | 向右上渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM | 向右下渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_NONE | 不渐变。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_NONE--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_NONE-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM | 自定义渐变方向。<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM-End--> |

### ArkUI_TransitionEdge

```c
enum ArkUI_TransitionEdge
```

**描述：**

定义转场从边缘滑入和滑出的效果。

<!--Device-enum ArkUI_TransitionEdge--><!--Device-enum ArkUI_TransitionEdge-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_TRANSITION_EDGE_TOP = 0 | 转场从窗口的上边缘滑入和滑出。<br><!--Device-ARKUI_TRANSITION_EDGE_TOP = 0--><!--Device-ARKUI_TRANSITION_EDGE_TOP = 0-End--> |
| ARKUI_TRANSITION_EDGE_BOTTOM | 转场从窗口的下边缘滑入和滑出。<br><!--Device-ARKUI_TRANSITION_EDGE_BOTTOM--><!--Device-ARKUI_TRANSITION_EDGE_BOTTOM-End--> |
| ARKUI_TRANSITION_EDGE_START | 转场从窗口的左边缘滑入和滑出。<br><!--Device-ARKUI_TRANSITION_EDGE_START--><!--Device-ARKUI_TRANSITION_EDGE_START-End--> |
| ARKUI_TRANSITION_EDGE_END | 转场从窗口的右边缘滑入和滑出。<br><!--Device-ARKUI_TRANSITION_EDGE_END--><!--Device-ARKUI_TRANSITION_EDGE_END-End--> |

### ArkUI_BlendApplyType

```c
enum ArkUI_BlendApplyType
```

**描述：**

指定的混合模式应用于视图的内容选项。

<!--Device-enum ArkUI_BlendApplyType--><!--Device-enum ArkUI_BlendApplyType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| BLEND_APPLY_TYPE_FAST = 0 | 在目标图像上按顺序混合视图的内容。<br><!--Device-BLEND_APPLY_TYPE_FAST = 0--><!--Device-BLEND_APPLY_TYPE_FAST = 0-End--> |
| BLEND_APPLY_TYPE_OFFSCREEN | 将此组件和子组件内容绘制到离屏画布上，然后整体进行混合。<br><!--Device-BLEND_APPLY_TYPE_OFFSCREEN--><!--Device-BLEND_APPLY_TYPE_OFFSCREEN-End--> |

### ArkUI_FinishCallbackType

```c
enum ArkUI_FinishCallbackType
```

**描述：**

在动画中定义[OH_ArkUI_AnimatorOption_RegisterOnFinishCallback](capi-native-animate-h.md#oh_arkui_animatoroption_registeronfinishcallback)回调的类型。

<!--Device-enum ArkUI_FinishCallbackType--><!--Device-enum ArkUI_FinishCallbackType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FINISH_CALLBACK_REMOVED = 0 | 当整个动画结束并立即删除时，将触发回调。<br><!--Device-ARKUI_FINISH_CALLBACK_REMOVED = 0--><!--Device-ARKUI_FINISH_CALLBACK_REMOVED = 0-End--> |
| ARKUI_FINISH_CALLBACK_LOGICALLY | 当动画在逻辑上已完成，但可能仍处于其长尾状态时，将触发回调。长尾状态是指动画即将完全停止前的残余变化过程，此时动画的数值变化已非常微小，接近目标值。<br><!--Device-ARKUI_FINISH_CALLBACK_LOGICALLY--><!--Device-ARKUI_FINISH_CALLBACK_LOGICALLY-End--> |

### ArkUI_RenderFit

```c
enum ArkUI_RenderFit
```

**描述：**

定义动画终态内容大小与位置的枚举值。

<!--Device-enum ArkUI_RenderFit--><!--Device-enum ArkUI_RenderFit-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_RENDER_FIT_CENTER = 0 | 保持动画终态的内容大小，并且内容始终与组件保持中心对齐。<br><!--Device-ARKUI_RENDER_FIT_CENTER = 0--><!--Device-ARKUI_RENDER_FIT_CENTER = 0-End--> |
| ARKUI_RENDER_FIT_TOP | 保持动画终态的内容大小，并且内容始终与组件保持顶部中心对齐。<br><!--Device-ARKUI_RENDER_FIT_TOP--><!--Device-ARKUI_RENDER_FIT_TOP-End--> |
| ARKUI_RENDER_FIT_BOTTOM | 保持动画终态的内容大小，并且内容始终与组件保持底部中心对齐。<br><!--Device-ARKUI_RENDER_FIT_BOTTOM--><!--Device-ARKUI_RENDER_FIT_BOTTOM-End--> |
| ARKUI_RENDER_FIT_LEFT | 保持动画终态的内容大小，并且内容始终与组件保持左侧对齐。<br><!--Device-ARKUI_RENDER_FIT_LEFT--><!--Device-ARKUI_RENDER_FIT_LEFT-End--> |
| ARKUI_RENDER_FIT_RIGHT | 保持动画终态的内容大小，并且内容始终与组件保持右侧对齐。<br><!--Device-ARKUI_RENDER_FIT_RIGHT--><!--Device-ARKUI_RENDER_FIT_RIGHT-End--> |
| ARKUI_RENDER_FIT_TOP_LEFT | 保持动画终态的内容大小，并且内容始终与组件保持左上角对齐。<br><!--Device-ARKUI_RENDER_FIT_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_TOP_RIGHT | 保持动画终态的内容大小，并且内容始终与组件保持右上角对齐。<br><!--Device-ARKUI_RENDER_FIT_TOP_RIGHT--><!--Device-ARKUI_RENDER_FIT_TOP_RIGHT-End--> |
| ARKUI_RENDER_FIT_BOTTOM_LEFT | 保持动画终态的内容大小，并且内容始终与组件保持左下角对齐。<br><!--Device-ARKUI_RENDER_FIT_BOTTOM_LEFT--><!--Device-ARKUI_RENDER_FIT_BOTTOM_LEFT-End--> |
| ARKUI_RENDER_FIT_BOTTOM_RIGHT | 保持动画终态的内容大小，并且内容始终与组件保持右下角对齐。<br><!--Device-ARKUI_RENDER_FIT_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_BOTTOM_RIGHT-End--> |
| ARKUI_RENDER_FIT_RESIZE_FILL | 不考虑动画终态内容的宽高比，并且内容始终缩放到组件的大小。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_FILL--><!--Device-ARKUI_RENDER_FIT_RESIZE_FILL-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN | 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内，且与组件保持中心对齐。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT | 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内。当组件宽方向有剩余时，内容与组件保持左侧对齐，当组件高方向有剩余时，内容与组件保持顶部对齐。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT | 保持动画终态内容的宽高比进行缩小或放大，使内容完整显示在组件内。当组件宽方向有剩余时，内容与组件保持右侧对齐，当组件高方向有剩余时，内容与组件保持底部对齐。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER | 保持动画终态内容的宽高比进行缩小或放大，使内容两边都大于或等于组件两边，且与组件保持中心对齐，显示内容的中间部分。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT | 保持动画终态内容的宽高比进行缩小或放大，使内容的两边都恰好大于或等于组件两边。当内容宽方向有剩余时，内容与组件保持左侧对齐，显示内容的左侧部分。当内容高方向有剩余时，内容与组件保持顶部对齐，显示内容的顶侧部分。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT | 保持动画终态内容的宽高比进行缩小或放大，使内容的两边都恰好大于或等于组件两边。当内容宽方向有剩余时，内容与组件保持右侧对齐，显示内容的右侧部分。当内容高方向有剩余时，内容与组件保持底部对齐，显示内容的底侧部分。<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT-End--> |

### ArkUI_AnimationFillMode

```c
enum ArkUI_AnimationFillMode
```

**描述：**

定义帧动画组件在动画开始前和结束后的状态。

<!--Device-enum ArkUI_AnimationFillMode--><!--Device-enum ArkUI_AnimationFillMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_ANIMATION_FILL_MODE_NONE | 动画未执行时不会将任何样式应用于目标，动画播放完成之后恢复初始默认状态。<br><!--Device-ARKUI_ANIMATION_FILL_MODE_NONE--><!--Device-ARKUI_ANIMATION_FILL_MODE_NONE-End--> |
| ARKUI_ANIMATION_FILL_MODE_FORWARDS | 目标将保留动画执行期间最后一个关键帧的状态。<br><!--Device-ARKUI_ANIMATION_FILL_MODE_FORWARDS--><!--Device-ARKUI_ANIMATION_FILL_MODE_FORWARDS-End--> |
| ARKUI_ANIMATION_FILL_MODE_BACKWARDS | 动画将在应用于目标时立即应用第一个关键帧中定义的值，并在delay期间保留此值。<br><!--Device-ARKUI_ANIMATION_FILL_MODE_BACKWARDS--><!--Device-ARKUI_ANIMATION_FILL_MODE_BACKWARDS-End--> |
| ARKUI_ANIMATION_FILL_MODE_BOTH | 动画将遵循[ARKUI_ANIMATION_FILL_MODE_FORWARDS](capi-native-type-visual-h.md#arkui_animationfillmode)和[ARKUI_ANIMATION_FILL_MODE_BACKWARDS](capi-native-type-visual-h.md#arkui_animationfillmode)的规则，从而在两个方向上扩展动画属性。<br><!--Device-ARKUI_ANIMATION_FILL_MODE_BOTH--><!--Device-ARKUI_ANIMATION_FILL_MODE_BOTH-End--> |

### ArkUI_AnimationDirection

```c
enum ArkUI_AnimationDirection
```

**描述：**

动画播放方向。

<!--Device-enum ArkUI_AnimationDirection--><!--Device-enum ArkUI_AnimationDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_ANIMATION_DIRECTION_NORMAL = 0 | 动画正向循环播放。<br><!--Device-ARKUI_ANIMATION_DIRECTION_NORMAL = 0--><!--Device-ARKUI_ANIMATION_DIRECTION_NORMAL = 0-End--> |
| ARKUI_ANIMATION_DIRECTION_REVERSE | 动画反向循环播放。<br><!--Device-ARKUI_ANIMATION_DIRECTION_REVERSE--><!--Device-ARKUI_ANIMATION_DIRECTION_REVERSE-End--> |
| ARKUI_ANIMATION_DIRECTION_ALTERNATE | 动画交替循环播放，在奇数次正向播放，在偶数次反向播放。<br><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE--><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE-End--> |
| ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE | 动画反向交替循环播放，在奇数次反向播放，在偶数次正向播放。<br><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE--><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE-End--> |

### OH_ArkUI_AnimationPropertyType

```c
enum OH_ArkUI_AnimationPropertyType
```

**描述：**

枚举属性动画、关键帧动画和路径动画的可动画属性类型。

<!--Device-enum OH_ArkUI_AnimationPropertyType--><!--Device-enum OH_ArkUI_AnimationPropertyType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0 | 在x和y方向上的平移。 设置或获取该属性值时，需要两个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，依次为x、y方向的平移量，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1 | 在x方向上的平移。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2 | 在y方向上的平移。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3 | 在z方向上的平移。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4 | 在x和y方向上的缩放。 设置或获取该属性值时，需要两个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，依次为x、y方向的缩放比例。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5 | 在x方向上的缩放。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6 | 在y方向上的缩放。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7 | 所有轴的旋转角度。 设置或获取该属性值时，需要三个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，依次为x、y、z轴的旋转角度，单位为度。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8 | 围绕x轴的旋转角度。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为度。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9 | 围绕y轴的旋转角度。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为度。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10 | 围绕z轴的旋转角度。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为度。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11 | 组件的不透明度。 设置或获取该属性值时，需要一个f32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素。 取值范围：[0, 1]。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12 | 边界（位置和大小）。 设置或获取该属性值时，需要四个i32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，依次为x坐标、y坐标、宽度、高度，单位为px。 其中宽度和高度的取值范围为大于等于0。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13 | 边界左上角的x坐标位置。 设置或获取该属性值时，需要一个i32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14 | 边界左上角的y坐标位置。 设置或获取该属性值时，需要一个i32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15 | 边界的宽度。 设置或获取该属性值时，需要一个i32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。取值范围为大于等于0。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16 | 边界的高度。 设置或获取该属性值时，需要一个i32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素，单位为px。取值范围为大于等于0。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17 | 组件的背景颜色。 设置或获取该属性值时，需要一个u32类型的[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)元素。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17-End--> |

### OH_ArkUI_AnimationGroupState

```c
enum OH_ArkUI_AnimationGroupState
```

**描述：**

枚举动画组的播放状态。

<!--Device-enum OH_ArkUI_AnimationGroupState--><!--Device-enum OH_ArkUI_AnimationGroupState-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0 | 动画组正在运行。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0-End--> |
| OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1 | 动画组已暂停。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1-End--> |
| OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2 | 动画组处于非活动状态，例如动画已结束或动画组处于无效状态。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2-End--> |

### OH_ArkUI_AnimationFinishMode

```c
enum OH_ArkUI_AnimationFinishMode
```

**描述：**

枚举动画组的结束模式。

<!--Device-enum OH_ArkUI_AnimationFinishMode--><!--Device-enum OH_ArkUI_AnimationFinishMode-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.0.1

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_ANIMATION_FINISH_TO_START = 0 | 结束动画组并跳转到起始状态。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_START = 0--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_START = 0-End--> |
| OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1 | 结束动画组并保持在当前值。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1-End--> |
| OH_ARKUI_ANIMATION_FINISH_TO_END = 2 | 结束动画组并跳转到结束状态。<br>**起始版本：** 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_END = 2--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_END = 2-End--> |

### OH_ArkUI_LinearGradientBlurDirection

```c
enum OH_ArkUI_LinearGradientBlurDirection
```

**描述：**

枚举线性渐变模糊的渐变方向。

<!--Device-enum OH_ArkUI_LinearGradientBlurDirection--><!--Device-enum OH_ArkUI_LinearGradientBlurDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

| 枚举项 | 描述 |
| -- | -- |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0 | 线性渐变模糊从右到左。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1 | 线性渐变模糊从下到上。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2 | 线性渐变模糊从左到右。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3 | 线性渐变模糊从上到下。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4 | 线性渐变模糊从右下到左上。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5 | 线性渐变模糊从右上到左下。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6 | 线性渐变模糊从左下到右上。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7 | 线性渐变模糊从左上到右下。<br>**起始版本：** 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7-End--> |


## 函数说明

### OH_ArkUI_MotionPathOptions_Create()

```c
ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()
```

**描述：**

创建路径动画的运动路径配置项。当该对象不再使用时，请调用[OH_ArkUI_MotionPathOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_dispose)销毁。

<!--Device-ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()--><!--Device-ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_MotionPathOptions\*](capi-arkui-nativemodule-arkui-motionpathoptions.md) | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。<br>新建的[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)对象中，路径动画的运动路径path值为空字符串，路径动画起点进度from值为0，路径动画终点进度to值为1，组件是否沿路径旋转rotatable值为false。 |

### OH_ArkUI_MotionPathOptions_Dispose()

```c
void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)
```

**描述：**

销毁路径动画的运动路径配置项。

<!--Device-void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)--><!--Device-void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |

### OH_ArkUI_MotionPathOptions_SetPath()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)
```

**描述：**

设置路径动画的运动路径。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| const char\* svgPath | 路径动画的运动路径字符串。 <br>该路径支持使用"start"和"end"作为起点和终点的占位符，例如："Mstart.x start.y L50 50 Lend.x end.y Z"。路径字符串格式请参考绘制路径。若设置为空字符串， 等效于未设置路径动画。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options为空指针或svgPath为空指针，请确保传入有效的运动路径配置项指针和路径字符串。 |

### OH_ArkUI_MotionPathOptions_GetPath()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)
```

**描述：**

获取路径动画的运动路径配置项中存储的运动路径字符串。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| char\* svgPathBuffer | 存储运动路径字符串的缓冲区指针。不能为空指针，缓冲区大小须足够容纳路径字符串。 |
| const int32_t bufferSize | svgPathBuffer参数的缓冲区大小，必须大于0。传入0或负数时返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |
| int32_t\* writeLength | 返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)时，表示实际写入缓冲区的字符串长度（含终止符）。 <br>返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)时，如果为入参异常，writeLength不会被赋值；如果为拷贝异常，writeLength为可容纳目标字符串的最小缓冲区大小。 <br>返回[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode)时，表示可容纳目标字符串的最小缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。<br>如果缓冲区大小不足，返回[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_MotionPathOptions_SetFrom()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)
```

**描述：**

设置路径动画起点进度。进度指已移动路径长度与总路径长度的比值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| const float from | 路径动画的起点进度，取值范围为[0.0, 1.0]，且需满足from小于或等于终点进度to，否则将返回[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode)错误码。 <br>to的含义参考[OH_ArkUI_MotionPathOptions_SetTo](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_setto)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。<br>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) from超出[0.0, 1.0]范围，或from大于终点进度to，请将from值设置在[0.0, 1.0]范围内且确保from不大于终点进度to。 |

### OH_ArkUI_MotionPathOptions_GetFrom()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)
```

**描述：**

获取路径动画的运动路径配置项中的路径动画起点进度。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| float\* from | 用于接收路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)中起点进度值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_MotionPathOptions_SetTo()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)
```

**描述：**

设置路径动画终点进度。进度指已移动路径长度与总路径长度的比值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| const float to | 路径动画的终点进度，取值范围为[0.0, 1.0]，且需满足to大于或等于起点进度from；否则将返回[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode)错误码。 <br>from的含义参考[OH_ArkUI_MotionPathOptions_SetFrom](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_setfrom)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。<br>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) to超出[0.0, 1.0]范围，或to小于起点进度from。 |

### OH_ArkUI_MotionPathOptions_GetTo()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)
```

**描述：**

获取路径动画的运动路径配置项中的路径动画终点进度。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| float\* to | 用于接收路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)中终点进度值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_MotionPathOptions_SetRotatable()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)
```

**描述：**

设置组件是否沿运动路径旋转。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| const bool rotatable | 组件是否沿路径旋转。true表示组件沿路径旋转；false表示组件不沿路径旋转。默认值：false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_MotionPathOptions_GetRotatable()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)
```

**描述：**

获取组件是否沿运动路径旋转。

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | 指向路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)的指针。 |
| bool\* rotatable | 用于接收路径动画的运动路径配置项[ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)中rotatable参数值的指针，表示组件是否沿路径旋转。 <br>true表示组件沿路径旋转；false表示组件不沿路径旋转。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_ShadowOptions_Create()

```c
OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()
```

**描述：**

创建一个阴影选项对象。在新创建的对象中，模糊半径radius的默认值为0，阴影在x轴上的偏移量offsetX的默认值为0，阴影在y轴上的偏移量offsetY的默认值为0，阴影颜色color的默认值为0xFF000000， 阴影类型type的默认值为ARKUI_SHADOW_TYPE_COLOR，是否用阴影填充组件内部isFill的默认值为false。当该对象不再使用时，请调用[OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy) 销毁。

<!--Device-OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()--><!--Device-OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_ShadowOptions\*](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) | 指向新创建的[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针，用于配置阴影的模糊半径、类型、颜色和偏移量等属性。 |

### OH_ArkUI_ShadowOptions_Destroy()

```c
void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)
```

**描述：**

销毁阴影选项对象。

<!--Device-void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)--><!--Device-void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向新创建的[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针，用于配置阴影的模糊半径、类型、颜色和偏移量等属性。 |

### OH_ArkUI_ShadowOptions_SetRadius()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)
```

**描述：**

设置阴影选项的模糊半径。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float radius | 阴影的模糊半径，取值范围：(-∞, +∞)，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若options为空指针，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)，请确保传入有效的阴影选项对象指针。 |

### OH_ArkUI_ShadowOptions_GetRadius()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)
```

**描述：**

获取阴影选项的模糊半径。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float\* radius | 阴影的模糊半径，单位为vp。值为0时无模糊效果。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_SetType()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)
```

**描述：**

设置阴影选项的阴影类型。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| [ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype) type | 阴影类型[ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_GetType()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)
```

**描述：**

获取阴影选项的阴影类型。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| [ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)\* type | 阴影类型[ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_SetColor()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)
```

**描述：**

设置阴影选项的阴影颜色。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| uint32_t color | 阴影颜色，0xARGB格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_GetColor()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)
```

**描述：**

获取阴影选项的阴影颜色。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| uint32_t\* color | 阴影颜色，0xARGB格式。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_SetOffsetX()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)
```

**描述：**

设置阴影在x轴上的偏移量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float offsetX | 阴影在x轴上的偏移量，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_GetOffsetX()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)
```

**描述：**

获取阴影在x轴上的偏移量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float\* offsetX | 阴影在x轴上的偏移量，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_SetOffsetY()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)
```

**描述：**

设置阴影在y轴上的偏移量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float offsetY | 阴影在y轴上的偏移量，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_GetOffsetY()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)
```

**描述：**

获取阴影在y轴上的偏移量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| float\* offsetY | 阴影在y轴上的偏移量，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_SetFill()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)
```

**描述：**

设置是否用阴影填充组件内部。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| bool isFill | 是否用阴影填充组件内部。true表示用阴影填充组件内部，false表示不用阴影填充组件内部。默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_ShadowOptions_GetFill()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)
```

**描述：**

获取是否用阴影填充组件内部。

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | 指向[OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)对象的指针。 |
| bool\* isFill | 是否用阴影填充组件内部。true表示用阴影填充组件内部，false表示不用阴影填充组件内部。默认值为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 返回结果码。<br>若操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>若参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_Create()

```c
ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()
```

**描述：**

创建指向矩阵运算的缩放参数对象的指针。在新创建的对象中，x、y和z轴方向的缩放系数默认值为1。变换中心点的x轴坐标centerX、变换中心点的y轴坐标centerY默认值为0。当该对象不再使用时，请调用 [OH_ArkUI_Matrix4ScaleOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4scaleoptions_dispose)销毁。

<!--Device-ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()--><!--Device-ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions\*](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) | 返回指向新创建的[ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)的指针，用于配置矩阵运算的缩放参数。 |

### OH_ArkUI_Matrix4ScaleOptions_Dispose()

```c
void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)
```

**描述：**

销毁指向矩阵运算的缩放参数对象的指针。

<!--Device-void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)--><!--Device-void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向要销毁的[ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)对象的指针。 |

### OH_ArkUI_Matrix4ScaleOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)
```

**描述：**

设置矩阵运算的缩放参数对象x方向的缩放因子。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| const float scaleX | x方向的缩放因子。取值范围：(-∞, +∞)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)
```

**描述：**

获取矩阵运算的缩放参数对象x方向的缩放因子。如果从未设置x的值，则x方向的缩放因子默认值为1。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| float\* scaleX | x方向的缩放因子。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)
```

**描述：**

设置矩阵运算的缩放参数对象y方向的缩放因子。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| const float scaleY | y方向的缩放因子。取值范围：(-∞, +∞)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)
```

**描述：**

获取矩阵运算的缩放参数对象y方向的缩放因子。如果从未设置y的值，则y方向的缩放因子默认值为1。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| float\* scaleY | y方向的缩放因子。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)
```

**描述：**

设置矩阵运算的缩放参数对象z方向的缩放因子。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| const float scaleZ | z方向的缩放因子。取值范围：(-∞, +∞)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)
```

**描述：**

获取矩阵运算的缩放参数对象z方向的缩放因子。如果从未设置z的值，则z方向的缩放因子默认值为1。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| float\* scaleZ | z方向的缩放因子。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_SetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)
```

**描述：**

设置矩阵运算的缩放参数对象变换中心点的x轴坐标。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| const float centerX | 变换中心点的x轴坐标。取值范围：(-∞, +∞)。0表示在变换中心基础上没有x方向偏移。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_GetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)
```

**描述：**

获取矩阵运算的缩放参数对象变换中心点的x轴坐标。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| float\* centerX | 变换中心点的x轴坐标。单位为px。默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_SetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)
```

**描述：**

设置矩阵运算的缩放参数对象变换中心点的y轴坐标。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| const float centerY | 变换中心点的y轴坐标。取值范围：(-∞, +∞)。0表示在变换中心基础上没有y方向偏移。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4ScaleOptions_GetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)
```

**描述：**

获取矩阵运算的缩放参数对象变换中心点的y轴坐标。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | 指向矩阵运算的缩放参数对象的指针。 |
| float\* centerY | 变换中心点的y轴坐标。单位为px。默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_Create()

```c
ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()
```

**描述：**

创建矩阵运算的旋转参数对象的指针。在新创建的对象中，单次矩阵变换中心点相对于组件变换中心点的x轴偏移值centerX、单次矩阵变换中心点相对于组件变换中心点的y轴偏移值centerY、旋转角度angle的默认值，为0。 如果未指定x、y、z方向的方向向量中的任何一个，旋转效果等同于绕z轴旋转（即计算时方向向量取x=0、y=0、z=1）。一旦指定了x、y、z方向的方向向量中的任意一个，以指定的方向向量生效。

<!--Device-ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()--><!--Device-ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions\*](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md) | 返回指向新创建的[ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)的指针，用于配置矩阵运算的旋转参数。 |

### OH_ArkUI_Matrix4RotationOptions_Dispose()

```c
void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)
```

**描述：**

销毁指向矩阵运算的旋转参数对象的指针。

<!--Device-void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)--><!--Device-void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |

### OH_ArkUI_Matrix4RotationOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)
```

**描述：**

设置矩阵运算的旋转参数对象x方向的方向向量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float x | x轴方向的方向向量的值。取值范围：(-∞, +∞)。与y、z方向向量共同构成旋转轴，如x=1且y=0、z=0时表示绕x轴旋转。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)
```

**描述：**

获取矩阵运算的旋转参数对象x方向的方向向量。如果从未设置过x值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* x | x轴方向的方向向量的值。如果从未设置x的值，其值将未定义。该参数与y、z方向向量共同构成旋转轴。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)
```

**描述：**

设置矩阵运算的旋转参数对象y方向的方向向量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float y | y轴方向的方向向量的值。取值范围：(-∞, +∞)。与x、z方向向量共同构成旋转轴，如y=1且x=0、z=0时表示绕y轴旋转。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)
```

**描述：**

获取矩阵运算的旋转参数对象y方向的方向向量。如果从未设置过y值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* y | y轴方向的方向向量的值。如果从未设置y的值，其值将未定义。该参数与x、z方向向量共同构成旋转轴。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)
```

**描述：**

设置矩阵运算的旋转参数对象z方向的方向向量。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float z | z轴方向的方向向量的值。取值范围：(-∞, +∞)。与x、y方向向量共同构成旋转轴，如z=1且x=0、y=0时表示绕z轴旋转（默认行为）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)
```

**描述：**

获取矩阵运算的旋转参数对象z方向的方向向量。如果从未设置过z值，其值将处于未定义状态，此时函数将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* z | z轴方向的方向向量的值。如果从未设置z的值，其值将未定义。该参数与x、y方向向量共同构成旋转轴。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_SetAngle()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)
```

**描述：**

设置矩阵运算的旋转参数对象中旋转角度的值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float angle | 旋转角度的值。取值范围：(-∞, +∞)。单位为度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetAngle()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)
```

**描述：**

获取矩阵运算的旋转参数对象中旋转角度的值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* angle | 旋转角度的值。单位为度。如果从未设置angle的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_SetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)
```

**描述：**

设置单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float centerX | 单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。取值范围：(-∞, +∞)。0表示在变换中心基础上没有x方向偏移。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)
```

**描述：**

获取单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* centerX | 单次矩阵变换中心点相对于组件变换中心点的x轴偏移值。单位为px。如果从未设置centerX的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_SetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)
```

**描述：**

设置单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| const float centerY | 单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。取值范围：(-∞, +∞)。0表示在变换中心基础上没有y方向偏移。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4RotationOptions_GetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)
```

**描述：**

获取单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | 指向矩阵运算的旋转参数对象的指针。 |
| float\* centerY | 单次矩阵变换中心点相对于组件变换中心点的y轴偏移值。单位为px。如果从未设置centerY的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_Create()

```c
ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()
```

**描述：**

创建指向矩阵运算的平移对象的指针。在新创建的对象中，x轴的平移距离x、y轴的平移距离y和z轴的平移距离z的默认值为0。当该对象不再使用时，请调用 [OH_ArkUI_Matrix4TranslationOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4translationoptions_dispose)销毁。

<!--Device-ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()--><!--Device-ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions\*](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) | 返回指向新创建的[ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)的指针，用于配置矩阵运算的平移参数。 |

### OH_ArkUI_Matrix4TranslationOptions_Dispose()

```c
void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)
```

**描述：**

销毁指向矩阵运算的平移对象的指针。

<!--Device-void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)--><!--Device-void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向要销毁的[ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)对象的指针。 |

### OH_ArkUI_Matrix4TranslationOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)
```

**描述：**

设置矩阵运算的平移对象x轴方向的平移值，单位为px。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| const float x | x轴方向的平移值。取值范围：(-∞, +∞)。单位为px。如果从未设置x的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)
```

**描述：**

获取矩阵运算的平移对象x轴方向的平移值，单位为px。如果从未设置x的值，其默认值为0。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| float\* x | x轴方向的平移值。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)
```

**描述：**

设置矩阵运算的平移对象y轴方向的平移值，单位为px。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| const float y | y轴方向的平移值。取值范围：(-∞, +∞)。单位为px。如果从未设置y的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)
```

**描述：**

获取矩阵运算的平移对象y轴方向的平移值，单位为px。如果从未设置y的值，其默认值为0。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| float\* y | y轴方向的平移值。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)
```

**描述：**

设置矩阵运算的平移对象z轴方向的平移值，单位为px。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| const float z | z轴方向的平移值。取值范围：(-∞, +∞)。单位为px。如果从未设置z的值，其默认值为0。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4TranslationOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)
```

**描述：**

获取矩阵运算的平移对象z轴方向的平移值，单位为px。如果从未设置z的值，其默认值为0。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | 指向矩阵运算的平移参数对象的指针。 |
| float\* z | z轴方向的平移值。单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_CreateIdentity()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()
```

**描述：**

创建一个单位四阶矩阵对象。

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | 返回指向创建的单位四阶矩阵对象的指针。 |

### OH_ArkUI_Matrix4_CreateByElements()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)
```

**描述：**

通过指定矩阵的每个元素来创建一个四阶矩阵对象。

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const float\* elements | 指向预期矩阵元素数据的数组指针。数组长度应大于或等于16，若不足16可能导致未定义行为。该参数不可为空指针，若为空指针函数将返回空值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | 返回通过指定矩阵元素创建的四阶矩阵对象。如果elements指针为空，函数将返回NULL。 |

### OH_ArkUI_Matrix4_Dispose()

```c
void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)
```

**描述：**

销毁矩阵对象的指针。

<!--Device-void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)--><!--Device-void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向要销毁的四阶矩阵对象的指针。 |

### OH_ArkUI_Matrix4_Copy()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)
```

**描述：**

创建四阶矩阵对象的副本。通过复制原始矩阵，可以对其进行独立操作以获取不同矩阵变换结果。当该副本对象不再使用时，请调用[OH_ArkUI_Matrix4_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4_dispose)销毁。

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向原始四阶矩阵对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | 返回四阶矩阵对象的副本对象。 |

### OH_ArkUI_Matrix4_Invert()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)
```

**描述：**

对输入矩阵执行逆矩阵变换，变换后将修改输入的矩阵对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向要逆矩阵变换的四阶矩阵对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常（如传入空指针），返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_Combine()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)
```

**描述：**

将另一个矩阵与原始矩阵合并，并将结果矩阵存储在oriMatrix中。结果矩阵相当于先应用oriMatrix的变换，然后再应用anotherMatrix的变换。此函数将修改oriMatrix对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* oriMatrix | 指向原始四阶矩阵对象的指针。 |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* anotherMatrix | 指向要合并的另一个矩阵对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果oriMatrix或anotherMatrix为空指针，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_Translate()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)
```

**描述：**

对原始矩阵应用平移变换以获取平移后的矩阵。每次平移变换都是在先前的矩阵上累积的。变换后将修改输入的矩阵对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向待平移四阶矩阵对象的指针。 |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* translate | 指向平移对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果matrix或translate为空指针，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_Scale()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)
```

**描述：**

对原始矩阵应用缩放变换以获取缩放后的矩阵。每次缩放变换都是在先前的矩阵上累积的。此函数将修改输入的矩阵对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向待缩放四阶矩阵对象的指针。 |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* scale | 指向缩放对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果options为空指针，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)，请确保传入有效的缩放参数对象指针。 |

### OH_ArkUI_Matrix4_Rotate()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)
```

**描述：**

对原始矩阵应用旋转变换以获取旋转后的矩阵。每次旋转变换都是在先前的矩阵上累积的。此函数将修改输入的矩阵对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向待旋转四阶矩阵对象的指针。 |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* rotate | 指向旋转对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果matrix或rotate为空指针，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)，请确保传入有效的对象指针。 |

### OH_ArkUI_Matrix4_Skew()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)
```

**描述：**

对原始矩阵应用倾斜变换以获取倾斜后的矩阵。每次倾斜变换都是在先前的矩阵上累积的。变换后将修改输入的矩阵对象。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向待倾斜四阶矩阵对象的指针。 |
| const float skewX | x方向的倾斜系数。取值范围：(-∞, +∞)。0表示无倾斜，正值使内容沿x方向正向倾斜，负值使内容沿x方向负向倾斜。 |
| const float skewY | y方向的倾斜系数。取值范围：(-∞, +∞)。0表示无倾斜，正值使内容沿y方向正向倾斜，负值使内容沿y方向负向倾斜。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_TransformPoint()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)
```

**描述：**

计算一个点经过矩阵变换后的新坐标位置。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向四阶矩阵对象的指针。不能为空。 |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* oriPoint | 指向原始坐标点的指针。不能为空。 |
| [ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* result | 指向结果点的指针。不能为空。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_SetPolyToPoly()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)
```

**描述：**

将一个多边形的顶点坐标映射到另一个多边形的顶点坐标，并计算所需的矩阵。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向四阶矩阵对象的指针，用于存放结果矩阵。 |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* src | 指向原始多边形坐标点数组的指针。数组长度应至少为pointCount，否则将导致未定义行为。 |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* dst | 指向映射后多边形坐标点数组的指针。数组长度应至少为pointCount，否则将导致未定义行为。 |
| const uint32_t pointCount | 多边形点的数量，必须是0、1、2、3或4中的一个值。传入其他值时将返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_Matrix4_GetElements()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)
```

**描述：**

获取四阶矩阵的16个元素。

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | 指向四阶矩阵对象的指针。 |
| float\* result | 指向可容纳16个浮点数的数组的指针。不能为空。若缓冲区容量不足16个浮点数，可能导致未定义行为。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。<br>如果操作成功，返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)。<br>如果发生参数异常，返回[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create()

```c
OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)
```

**描述：**

创建线性渐变模糊选项对象。

<!--Device-OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)--><!--Device-OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**资源释放：** 调用者不再使用该对象时，需要调用[OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_destroy)释放该对象。

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions\*](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) | 返回指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。调用者拥有返回的对象，不再使用时需要调用[OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_destroy)释放该对象。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy()

```c
void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)
```

**描述：**

销毁线性渐变模糊选项对象。

<!--Device-void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)--><!--Device-void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示由[OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_create)返回的 [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象指针。传入<b>NULL</b>无效果。 该函数对非NULL句柄返回后，句柄即失效，不得再次使用或销毁。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)
```

**描述：**

设置线性渐变模糊选项的模糊半径。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| float blurRadius | [in] 表示模糊半径，单位为px。值越大模糊程度越高。值为<b>0</b>时表示不模糊。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options为空、blurRadius为负数或blurRadius为NaN。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)
```

**描述：**

获取线性渐变模糊选项的模糊半径。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| float \*blurRadius | [out] 表示用于接收模糊半径的指针，单位为px。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options或blurRadius为空。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)
```

**描述：**

设置线性渐变模糊选项的渐变停止点。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| const float \*fractionStops | [in] 表示(模糊值, 位置)对的扁平float数组。 每两个元素一组(fractionStops[i], fractionStops[i+1])表示一个停止点。 模糊值(fractionStops[i])表示该位置处应用的模糊半径比例，0.0表示不模糊，1.0表示按blurRadius完全模糊。 位置(fractionStops[i+1])表示沿渐变方向的相对位置，0.0表示起点，1.0表示终点。 位置值必须严格单调递增。每个元素不能为NaN，且必须在[0.0, 1.0]范围内。 |
| int32_t stopsLength | [in] 表示fractionStops数组中的float元素个数。必须为偶数且不小于4。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options或fractionStops为空、stopsLength为奇数、stopsLength小于4、位置未严格单调递增、或fractionStops中存在NaN或超出[0.0, 1.0]范围的元素。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)
```

**描述：**

获取线性渐变模糊选项的渐变停止点。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| float \*fractionStops | [out] 表示用于接收(模糊值, 位置)对的扁平float数组的缓冲区指针。 |
| int32_t stopsSize | [in] 表示调用者为fractionStops数组分配的缓冲区大小（float元素个数）。若缓冲区不足以容纳所有渐变停止点数据， 则返回[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode)，并将writeLength设为所需大小。 |
| int32_t \*writeLength | [out] 表示返回[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode)时实际写入fractionStops缓冲区的float元素个数； 返回[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode)时表示容纳fractionStops所需的最小缓冲区大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) stopsSize小于实际fractionStops数量。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)
```

**描述：**

设置线性渐变模糊选项的渐变方向。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| [OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection) direction | [in] 表示线性渐变模糊的方向。参数类型为[OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection)。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options为空或direction不是有效的枚举值。 |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)
```

**描述：**

获取线性渐变模糊选项的渐变方向。

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] 表示指向[OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md)对象的指针。 |
| [OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection) \*direction | [out] 表示用于接收线性渐变模糊方向的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | 错误码。[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) options或direction为空。 |


