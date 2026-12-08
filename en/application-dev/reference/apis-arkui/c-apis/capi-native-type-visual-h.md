# native_type_visual.h

## Overview

Defines the visual types for the native module.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_TranslationOptions](capi-arkui-nativemodule-arkui-translationoptions.md) | ArkUI_TranslationOptions | Defines the translation options for component transition, used to set the translation distance of a component in the x, y, and z directions during the transition. |
| [ArkUI_ScaleOptions](capi-arkui-nativemodule-arkui-scaleoptions.md) | ArkUI_ScaleOptions | Defines the scale options for component transition. |
| [ArkUI_RotationOptions](capi-arkui-nativemodule-arkui-rotationoptions.md) | ArkUI_RotationOptions | Defines the rotation options for component transition. |
| [ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md) | ArkUI_PointF | Defines a two-dimensional coordinate point, used to describe coordinate information such as the component position or offset. The coordinates are stored as floating-point numbers. |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md) | ArkUI_Matrix4 | Defines a fourth-order matrix object used to describe matrix transformation operations such as translation, rotation, and scaling of UI components. For details, see ArkUI_NativeModule. |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) | OH_ArkUI_ShadowOptions | Defines shadow options for setting the shadow effect of a component, including attributes such as the shadow color, offset, blur radius, shadow type, and whether to fill.<br> Call [OH_ArkUI_ShadowOptions_Create](capi-native-type-visual-h.md#oh_arkui_shadowoptions_create) to create the corresponding shadow option object.<br> Call [OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy) to destroy the shadow option object.<br> After the object is created, call the <b>OH_ArkUI_ShadowOptions_SetXXX</b> series APIs to set the specific styles to take effect, for example, call [OH_ArkUI_ShadowOptions_SetRadius](capi-native-type-visual-h.md#oh_arkui_shadowoptions_setradius) to set the shadow blur radius. If the object fails to be created (a null pointer is returned), calling the <b>SetXXX</b> series APIs will not take effect. |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md) | ArkUI_MotionPathOptions | Defines the motion path configuration options of path animation, which are used to set the trajectory and related parameters of a component moving along a specified path during animation, so that the component can perform displacement animation along the preset motion path. |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) | ArkUI_Matrix4ScaleOptions | Defines the configuration options for 4 × 4 matrix scaling. For details about the parameters and their value principles, see member variable descriptions. |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md) | ArkUI_Matrix4RotationOptions | Defines matrix rotation options. |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) | ArkUI_Matrix4TranslationOptions | Defines the configuration options for matrix translation. |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) | OH_ArkUI_LinearGradientBlurOptions | Defines the options for the linear gradient blur effect.<br> The options include the blur radius, fraction stops, and direction. When created by [OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_create), the default values are: blurRadius = 0 (no blur), fractionStops = {0.0, 0.0, 0.0, 1.0} (two stops: blur value 0 at position 0 and blur value 0 at position 1, meaning no blur across the entire gradient), direction = [OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection). |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_ShadowType](#arkui_shadowtype) | ArkUI_ShadowType | Enumerates shadow types. |
| [ArkUI_ShadowStyle](#arkui_shadowstyle) | ArkUI_ShadowStyle | Enumerates shadow styles. |
| [ArkUI_AnimationCurve](#arkui_animationcurve) | ArkUI_AnimationCurve | Enumerates animation curves. |
| [ArkUI_AnimationPlayMode](#arkui_animationplaymode) | ArkUI_AnimationPlayMode | Enumerates animation playback modes. |
| [ArkUI_BlurStyle](#arkui_blurstyle) | ArkUI_BlurStyle | Enumerates blur styles. |
| [ArkUI_BlurStyleActivePolicy](#arkui_blurstyleactivepolicy) | ArkUI_BlurStyleActivePolicy | Enumerates the activation policies for the background blur effect. |
| [ArkUI_BlendMode](#arkui_blendmode) | ArkUI_BlendMode | Enumerates blend modes. |
| [ArkUI_ColorStrategy](#arkui_colorstrategy) | ArkUI_ColorStrategy | Enumerates foreground and shadow colors. |
| [ArkUI_MaskType](#arkui_masktype) | ArkUI_MaskType | Enumerates mask types. A mask is a means to limit the display area of a component. It uses a specific shape to crop the component content so that only the content in the mask area is visible. |
| [ArkUI_ClipType](#arkui_cliptype) | ArkUI_ClipType | Enumerates clipping region types. |
| [ArkUI_ShapeType](#arkui_shapetype) | ArkUI_ShapeType | Enumerates shape types. |
| [ArkUI_LinearGradientDirection](#arkui_lineargradientdirection) | ArkUI_LinearGradientDirection | Enumerates linear gradient directions. |
| [ArkUI_TransitionEdge](#arkui_transitionedge) | ArkUI_TransitionEdge | Enumerates the slide-in and slide-out positions of the component from the screen edge during transition. |
| [ArkUI_BlendApplyType](#arkui_blendapplytype) | ArkUI_BlendApplyType | Defines how the specified blend mode is applied. |
| [ArkUI_FinishCallbackType](#arkui_finishcallbacktype) | ArkUI_FinishCallbackType | Enumerates the callback types for [OH_ArkUI_AnimatorOption_RegisterOnFinishCallback](capi-native-animate-h.md#oh_arkui_animatoroption_registeronfinishcallback) in an animation. |
| [ArkUI_RenderFit](#arkui_renderfit) | ArkUI_RenderFit | Enumerates the sizing and positioning behaviors of animated content in its final state. |
| [ArkUI_AnimationFillMode](#arkui_animationfillmode) | ArkUI_AnimationFillMode | Enumerates the states before and after execution of the frame-by-frame animation. |
| [ArkUI_AnimationDirection](#arkui_animationdirection) | ArkUI_AnimationDirection | Enumerates animation playback directions. |
| [OH_ArkUI_AnimationPropertyType](#oh_arkui_animationpropertytype) | OH_ArkUI_AnimationPropertyType | Enumerates the animatable property types for property animations, keyframe animations, and path animations. |
| [OH_ArkUI_AnimationGroupState](#oh_arkui_animationgroupstate) | OH_ArkUI_AnimationGroupState | Enumerates the playback states of an animation group. |
| [OH_ArkUI_AnimationFinishMode](#oh_arkui_animationfinishmode) | OH_ArkUI_AnimationFinishMode | Enumerates the finish modes of an animation group. |
| [OH_ArkUI_LinearGradientBlurDirection](#oh_arkui_lineargradientblurdirection) | OH_ArkUI_LinearGradientBlurDirection | Enumerates the gradient directions for linear gradient blur. |

### Functions

| Name | Description |
| -- | -- |
| [ArkUI_MotionPathOptions\* OH_ArkUI_MotionPathOptions_Create()](#oh_arkui_motionpathoptions_create) | Create a motion path option for path animation. When the object is no longer used, call [OH_ArkUI_MotionPathOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_dispose) to dispose of it. |
| [void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions\* options)](#oh_arkui_motionpathoptions_dispose) | Disposes of a motion path option of path animation. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions\* options, const char\* svgPath)](#oh_arkui_motionpathoptions_setpath) | Sets the motion path of path animation. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions\* options, char\* svgPathBuffer, const int32_t bufferSize, int32_t\* writeLength)](#oh_arkui_motionpathoptions_getpath) | Obtains the motion path string stored in the motion path configuration item of the path animation. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions\* options, const float from)](#oh_arkui_motionpathoptions_setfrom) | Sets the start progress of the path animation. The progress refers to the ratio of the distance already moved along the path to the total path length. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions\* options, float\* from)](#oh_arkui_motionpathoptions_getfrom) | Obtains the start progress of the path animation. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions\* options, const float to)](#oh_arkui_motionpathoptions_setto) | Sets the end progress of the path animation. The progress refers to the ratio of the distance already moved along the path to the total path length. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions\* options, float\* to)](#oh_arkui_motionpathoptions_getto) | Obtains the end progress of the path animation. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions\* options, const bool rotatable)](#oh_arkui_motionpathoptions_setrotatable) | Sets whether a component rotates along the motion path. |
| [ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions\* options, bool\* rotatable)](#oh_arkui_motionpathoptions_getrotatable) | Obtains whether a component rotates along the motion path. |
| [OH_ArkUI_ShadowOptions\* OH_ArkUI_ShadowOptions_Create()](#oh_arkui_shadowoptions_create) | Creates a shadow option object. In the newly created object, the default value of the blur radius (**radius**) is **0**, the default value of the shadow offset on the x-axis (**offsetX**) is **0**, the default value of the shadow offset on the y-axis (**offsetY**) is **0**, the default value of the shadow color (**color**) is **<br>0xFF000000**, the default value of the shadow type (**type**) is **ARKUI_SHADOW_TYPE_COLOR**, and the default value of whether to fill the component with shadow (**isFill**) is **false**. If the object is no longer used, call [OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy) to destroy it. |
| [void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions\* options)](#oh_arkui_shadowoptions_destroy) | Destroys the shadow option object. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions\* options, float radius)](#oh_arkui_shadowoptions_setradius) | Sets the blur radius for the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions\* options, float\* radius)](#oh_arkui_shadowoptions_getradius) | Obtains the blur radius for the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions\* options, ArkUI_ShadowType type)](#oh_arkui_shadowoptions_settype) | Sets the shadow type for the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions\* options, ArkUI_ShadowType\* type)](#oh_arkui_shadowoptions_gettype) | Obtains the shadow type for the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions\* options, uint32_t color)](#oh_arkui_shadowoptions_setcolor) | Sets the shadow color for the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions\* options, uint32_t\* color)](#oh_arkui_shadowoptions_getcolor) | Obtains the shadow color of the shadow options. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions\* options, float offsetX)](#oh_arkui_shadowoptions_setoffsetx) | Sets the shadow offset on the x-axis. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions\* options, float\* offsetX)](#oh_arkui_shadowoptions_getoffsetx) | Obtains the shadow offset on the x-axis. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions\* options, float offsetY)](#oh_arkui_shadowoptions_setoffsety) | Sets the shadow offset on the y-axis. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions\* options, float\* offsetY)](#oh_arkui_shadowoptions_getoffsety) | Obtains the shadow offset on the y-axis. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions\* options, bool isFill)](#oh_arkui_shadowoptions_setfill) | Sets whether to fill a component with a shadow. |
| [ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions\* options, bool\* isFill)](#oh_arkui_shadowoptions_getfill) | Obtains whether a component is filled with a shadow. |
| [ArkUI_Matrix4ScaleOptions\* OH_ArkUI_Matrix4ScaleOptions_Create()](#oh_arkui_matrix4scaleoptions_create) | Creates a pointer to the scaling parameter object for matrix operations. In the newly created object, the default scaling coefficients in the x, y, and z directions are 1. The default values of **centerX** and **centerY**<br>of the transformation center point are 0. When the object is no longer used, call [OH_ArkUI_Matrix4ScaleOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4scaleoptions_dispose) to destroy it. |
| [void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions\* options)](#oh_arkui_matrix4scaleoptions_dispose) | Disposes of the pointer to the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions\* options, const float scaleX)](#oh_arkui_matrix4scaleoptions_setx) | Sets the scaling factor in the x direction of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleX)](#oh_arkui_matrix4scaleoptions_getx) | Obtains the scaling factor in the x direction of the scaling parameter object for matrix operations. If the value of **x** is not set, the default value of the scaling factor in the x direction is 1. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions\* options, const float scaleY)](#oh_arkui_matrix4scaleoptions_sety) | Sets the scaling factor in the y direction of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleY)](#oh_arkui_matrix4scaleoptions_gety) | Obtains the scaling factor in the y direction of the scaling parameter object for matrix operations. If the value of **y** is not set, the default value of the scaling factor in the y direction is 1. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions\* options, const float scaleZ)](#oh_arkui_matrix4scaleoptions_setz) | Sets the scaling factor in the z direction of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions\* options, float\* scaleZ)](#oh_arkui_matrix4scaleoptions_getz) | Obtains the scaling factor in the z direction of the scaling parameter object for matrix operations. If the value of **z** is not set, the default value of the scaling factor in the z direction is 1. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions\* options, const float centerX)](#oh_arkui_matrix4scaleoptions_setcenterx) | Sets the x coordinate of the transformation center point of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions\* options, float\* centerX)](#oh_arkui_matrix4scaleoptions_getcenterx) | Obtains the x coordinate of the transformation center point of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions\* options, const float centerY)](#oh_arkui_matrix4scaleoptions_setcentery) | Sets the y coordinate of the transformation center point of the scaling parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions\* options, float\* centerY)](#oh_arkui_matrix4scaleoptions_getcentery) | Obtains the y coordinate of the transformation center point of the scaling parameter object for matrix operations. |
| [ArkUI_Matrix4RotationOptions\* OH_ArkUI_Matrix4RotationOptions_Create()](#oh_arkui_matrix4rotationoptions_create) | Creates a pointer to the rotation parameter object for matrix operations. In the newly created object, the default value of an x-axis offset (**centerX**) of a single matrix transformation center point relative to a component transformation center point, the default value of a y-axis offset (**centerY**) of the single matrix transformation center point relative to the component transformation center point, and the default value of a rotation angle (**angle**) are 0. If any one of the vectors in the x, y, and z directions is not specified, the rotate effect is equivalent to rotating around the z axis (that is, the direction vectors are x=0, y=0, and z=1 during calculation). Once any of the vectors in the x, y, and z directions is specified, the specified vector takes effect. |
| [void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions\* options)](#oh_arkui_matrix4rotationoptions_dispose) | Disposes of the pointer to the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions\* options, const float x)](#oh_arkui_matrix4rotationoptions_setx) | Sets the direction vector in the x direction of the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions\* options, float\* x)](#oh_arkui_matrix4rotationoptions_getx) | Obtains the direction vector in the x direction of the rotation parameter object for matrix operations. If the value of **x** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions\* options, const float y)](#oh_arkui_matrix4rotationoptions_sety) | Sets the direction vector in the y direction of the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions\* options, float\* y)](#oh_arkui_matrix4rotationoptions_gety) | Obtains the direction vector in the y direction of the rotation parameter object for matrix operations. If the value of **y** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions\* options, const float z)](#oh_arkui_matrix4rotationoptions_setz) | Sets the direction vector in the z direction of the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions\* options, float\* z)](#oh_arkui_matrix4rotationoptions_getz) | Obtains the direction vector in the z direction of the rotation parameter object for matrix operations. If the value of **z** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions\* options, const float angle)](#oh_arkui_matrix4rotationoptions_setangle) | Sets the rotation angle in the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions\* options, float\* angle)](#oh_arkui_matrix4rotationoptions_getangle) | Obtains the rotation angle in the rotation parameter object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions\* options, const float centerX)](#oh_arkui_matrix4rotationoptions_setcenterx) | Sets the x-axis offset of a single matrix transformation center point relative to a component transformation center point. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions\* options, float\* centerX)](#oh_arkui_matrix4rotationoptions_getcenterx) | Obtains the x-axis offset of a single matrix transformation center point relative to a component transformation center point. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions\* options, const float centerY)](#oh_arkui_matrix4rotationoptions_setcentery) | Sets the y-axis offset of a single matrix transformation center point relative to a component transformation center point. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions\* options, float\* centerY)](#oh_arkui_matrix4rotationoptions_getcentery) | Obtains the y-axis offset of a single matrix transformation center point relative to a component transformation center point. |
| [ArkUI_Matrix4TranslationOptions\* OH_ArkUI_Matrix4TranslationOptions_Create()](#oh_arkui_matrix4translationoptions_create) | Creates a pointer to a translation object for matrix operations. In the newly created object, the default translation distances on the x, y, and z axes are 0. When the object is no longer used, call [OH_ArkUI_Matrix4TranslationOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4translationoptions_dispose) to destroy it. |
| [void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions\* options)](#oh_arkui_matrix4translationoptions_dispose) | Disposes of the pointer to the translation object for matrix operations. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions\* options, const float x)](#oh_arkui_matrix4translationoptions_setx) | Sets the translation value of a translation object on the x-axis for matrix operations, in px. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions\* options, float\* x)](#oh_arkui_matrix4translationoptions_getx) | Obtains the translation value of a translation object on the x-axis for matrix operations, in px. If the value of **x** has never been set, the default value is **0**. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions\* options, const float y)](#oh_arkui_matrix4translationoptions_sety) | Sets the translation value of a translation object on the y-axis for matrix operations, in px. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions\* options, float\* y)](#oh_arkui_matrix4translationoptions_gety) | Obtains the translation value of a translation object on the y-axis for matrix operations, in px. If the value of **y** has never been set, the default value is **0**. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions\* options, const float z)](#oh_arkui_matrix4translationoptions_setz) | Sets the translation value of a translation object on the z-axis for matrix operations, in px. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions\* options, float\* z)](#oh_arkui_matrix4translationoptions_getz) | Obtains the translation value of a translation object on the z-axis for matrix operations, in px. If the value of **z** has never been set, the default value is **0**. |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_CreateIdentity()](#oh_arkui_matrix4_createidentity) | Creates a fourth-order identity matrix object. |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_CreateByElements(const float\* elements)](#oh_arkui_matrix4_createbyelements) | Creates a fourth-order matrix object by specifying each element of the matrix. |
| [void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_dispose) | Disposes of the pointer to the matrix object. |
| [ArkUI_Matrix4\* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_copy) | Creates a copy of a fourth-order matrix object. By copying the original matrix, you can perform operations on it independently to obtain different matrix transformation results. When the copy object is no longer used, call [OH_ArkUI_Matrix4_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4_dispose) to dispose of it. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4\* matrix)](#oh_arkui_matrix4_invert) | Performs an inverse matrix transformation on the input matrix. The input matrix object will be modified after the transformation. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4\* oriMatrix, const ArkUI_Matrix4\* anotherMatrix)](#oh_arkui_matrix4_combine) | Combines another matrix with the original matrix and stores the result matrix in **oriMatrix**. In this case, the result matrix applies the transformation of **oriMatrix** and then applies the transformation of **anotherMatrix**. This API will modify the **oriMatrix** object. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4TranslationOptions\* translate)](#oh_arkui_matrix4_translate) | Applies translation transformation to the original matrix to obtain the translated matrix. Each translation transformation is accumulated on the previous matrix. The input matrix object will be modified after the transformation. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4ScaleOptions\* scale)](#oh_arkui_matrix4_scale) | Applies scaling transformation to the original matrix to obtain the scaled matrix. Each scaling transformation is accumulated on the previous matrix. This API will modify the input matrix object. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4\* matrix, const ArkUI_Matrix4RotationOptions\* rotate)](#oh_arkui_matrix4_rotate) | Applies rotation transformation to the original matrix to obtain the rotated matrix. Each rotation transformation is accumulated on the previous matrix. This API will modify the input matrix object. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4\* matrix, const float skewX, const float skewY)](#oh_arkui_matrix4_skew) | Applies skew transformation to the original matrix to obtain the skewed matrix. Each skew transformation is accumulated on the previous matrix. The input matrix object will be modified after the transformation. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4\* matrix, const ArkUI_PointF\* oriPoint, ArkUI_PointF\* result)](#oh_arkui_matrix4_transformpoint) | Calculates the new coordinate position of a point after it is transformed by a matrix. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4\* matrix, const ArkUI_PointF\* src, const ArkUI_PointF\* dst, const uint32_t pointCount)](#oh_arkui_matrix4_setpolytopoly) | Maps the vertex coordinates of one polygon to the vertex coordinates of another polygon and calculates the required matrix. |
| [ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4\* matrix, float\* result)](#oh_arkui_matrix4_getelements) | Obtains the 16 elements of the fourth-order matrix. |
| [OH_ArkUI_LinearGradientBlurOptions\* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)](#oh_arkui_nativemodule_lineargradientbluroptions_create) | Creates a linear gradient blur options object. |
| [void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions \*options)](#oh_arkui_nativemodule_lineargradientbluroptions_destroy) | Destroys a linear gradient blur options object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions \*options, float blurRadius)](#oh_arkui_nativemodule_lineargradientbluroptions_setblurradius) | Sets the blur radius for the linear gradient blur options. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions \*options, float \*blurRadius)](#oh_arkui_nativemodule_lineargradientbluroptions_getblurradius) | Obtains the blur radius of linear gradient blur options. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions \*options, const float \*fractionStops, int32_t stopsLength)](#oh_arkui_nativemodule_lineargradientbluroptions_setfractionstops) | Sets the fraction stops for the linear gradient blur options. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions \*options, float \*fractionStops, int32_t stopsSize, int32_t \*writeLength)](#oh_arkui_nativemodule_lineargradientbluroptions_getfractionstops) | Obtains the fraction stops of linear gradient blur options. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions \*options, OH_ArkUI_LinearGradientBlurDirection direction)](#oh_arkui_nativemodule_lineargradientbluroptions_setdirection) | Sets the gradient blur direction for the linear gradient blur options. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions \*options, OH_ArkUI_LinearGradientBlurDirection \*direction)](#oh_arkui_nativemodule_lineargradientbluroptions_getdirection) | Obtains the gradient blur direction of linear gradient blur options. |

## Enum type description

### ArkUI_ShadowType

```c
enum ArkUI_ShadowType
```

**Description**

Enumerates shadow types.

<!--Device-enum ArkUI_ShadowType--><!--Device-enum ArkUI_ShadowType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SHADOW_TYPE_COLOR = 0 | Color shadow.<br><!--Device-ARKUI_SHADOW_TYPE_COLOR = 0--><!--Device-ARKUI_SHADOW_TYPE_COLOR = 0-End--> |
| ARKUI_SHADOW_TYPE_BLUR | Blur shadow.<br><!--Device-ARKUI_SHADOW_TYPE_BLUR--><!--Device-ARKUI_SHADOW_TYPE_BLUR-End--> |

### ArkUI_ShadowStyle

```c
enum ArkUI_ShadowStyle
```

**Description**

Enumerates shadow styles.

<!--Device-enum ArkUI_ShadowStyle--><!--Device-enum ArkUI_ShadowStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0 | Mini shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_XS = 0-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM | Small shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_SM-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD | Medium shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_MD-End--> |
| ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG | Large shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG--><!--Device-ARKUI_SHADOW_STYLE_OUTER_DEFAULT_LG-End--> |
| ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM | Floating small shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM--><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_SM-End--> |
| ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD | Floating medium shadow.<br><br><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD--><!--Device-ARKUI_SHADOW_STYLE_OUTER_FLOATING_MD-End--> |

### ArkUI_AnimationCurve

```c
enum ArkUI_AnimationCurve
```

**Description**

Enumerates animation curves.

<!--Device-enum ArkUI_AnimationCurve--><!--Device-enum ArkUI_AnimationCurve-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_CURVE_LINEAR = 0 | The animation speed keeps unchanged.<br><!--Device-ARKUI_CURVE_LINEAR = 0--><!--Device-ARKUI_CURVE_LINEAR = 0-End--> |
| ARKUI_CURVE_EASE | The animation starts slowly, accelerates, and then slows down towards the end.<br><!--Device-ARKUI_CURVE_EASE--><!--Device-ARKUI_CURVE_EASE-End--> |
| ARKUI_CURVE_EASE_IN | The animation starts at a low speed and then picks up speed until the end.<br><!--Device-ARKUI_CURVE_EASE_IN--><!--Device-ARKUI_CURVE_EASE_IN-End--> |
| ARKUI_CURVE_EASE_OUT | The animation ends at a low speed.<br><!--Device-ARKUI_CURVE_EASE_OUT--><!--Device-ARKUI_CURVE_EASE_OUT-End--> |
| ARKUI_CURVE_EASE_IN_OUT | The animation starts and ends at a low speed, providing a smooth and natural transition.<br><!--Device-ARKUI_CURVE_EASE_IN_OUT--><!--Device-ARKUI_CURVE_EASE_IN_OUT-End--> |
| ARKUI_CURVE_FAST_OUT_SLOW_IN | The animation uses the standard curve<br><!--Device-ARKUI_CURVE_FAST_OUT_SLOW_IN--><!--Device-ARKUI_CURVE_FAST_OUT_SLOW_IN-End--> |
| ARKUI_CURVE_LINEAR_OUT_SLOW_IN | The animation uses the deceleration curve.<br><!--Device-ARKUI_CURVE_LINEAR_OUT_SLOW_IN--><!--Device-ARKUI_CURVE_LINEAR_OUT_SLOW_IN-End--> |
| ARKUI_CURVE_FAST_OUT_LINEAR_IN | The animation uses the acceleration curve.<br><!--Device-ARKUI_CURVE_FAST_OUT_LINEAR_IN--><!--Device-ARKUI_CURVE_FAST_OUT_LINEAR_IN-End--> |
| ARKUI_CURVE_EXTREME_DECELERATION | The animation uses the extreme deceleration curve.<br><!--Device-ARKUI_CURVE_EXTREME_DECELERATION--><!--Device-ARKUI_CURVE_EXTREME_DECELERATION-End--> |
| ARKUI_CURVE_SHARP | The animation uses the sharp curve.<br><!--Device-ARKUI_CURVE_SHARP--><!--Device-ARKUI_CURVE_SHARP-End--> |
| ARKUI_CURVE_RHYTHM | The animation uses the rhythm curve.<br><!--Device-ARKUI_CURVE_RHYTHM--><!--Device-ARKUI_CURVE_RHYTHM-End--> |
| ARKUI_CURVE_SMOOTH | The animation uses the smooth curve.<br><!--Device-ARKUI_CURVE_SMOOTH--><!--Device-ARKUI_CURVE_SMOOTH-End--> |
| ARKUI_CURVE_FRICTION | The animation uses the friction curve<br><!--Device-ARKUI_CURVE_FRICTION--><!--Device-ARKUI_CURVE_FRICTION-End--> |

### ArkUI_AnimationPlayMode

```c
enum ArkUI_AnimationPlayMode
```

**Description**

Enumerates animation playback modes.

<!--Device-enum ArkUI_AnimationPlayMode--><!--Device-enum ArkUI_AnimationPlayMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0 | The animation is played forwards.<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0--><!--Device-ARKUI_ANIMATION_PLAY_MODE_NORMAL = 0-End--> |
| ARKUI_ANIMATION_PLAY_MODE_REVERSE | The animation is played backwards.<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_REVERSE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_REVERSE-End--> |
| ARKUI_ANIMATION_PLAY_MODE_ALTERNATE | The animation plays in alternating loop mode. When the animation is played for an odd number of times, the playback is in forward direction. When the animation is played for an even number of times, the playback is in reverse direction.<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE-End--> |
| ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE | The animation plays in reverse alternating loop mode. When the animation is played for an odd number of times, the playback is in reverse direction. When the animation is played for an even number of times, the playback is in forward direction.<br><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE--><!--Device-ARKUI_ANIMATION_PLAY_MODE_ALTERNATE_REVERSE-End--> |

### ArkUI_BlurStyle

```c
enum ArkUI_BlurStyle
```

**Description**

Enumerates blur styles.

<!--Device-enum ArkUI_BlurStyle--><!--Device-enum ArkUI_BlurStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_BLUR_STYLE_THIN = 0 | Thin material.<br><br><!--Device-ARKUI_BLUR_STYLE_THIN = 0--><!--Device-ARKUI_BLUR_STYLE_THIN = 0-End--> |
| ARKUI_BLUR_STYLE_REGULAR | Regular material.<br><br><!--Device-ARKUI_BLUR_STYLE_REGULAR--><!--Device-ARKUI_BLUR_STYLE_REGULAR-End--> |
| ARKUI_BLUR_STYLE_THICK | Thick material.<br><br><!--Device-ARKUI_BLUR_STYLE_THICK--><!--Device-ARKUI_BLUR_STYLE_THICK-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_THIN | Material that creates the minimum depth of field effect.<br><br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THIN--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THIN-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_REGULAR | Material that creates a medium shallow depth of field effect.<br><br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_REGULAR--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_REGULAR-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_THICK | Material that creates a high shallow depth of field effect.<br><br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THICK--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_THICK-End--> |
| ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK | Material that creates the maximum depth of field effect.<br><br><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK--><!--Device-ARKUI_BLUR_STYLE_BACKGROUND_ULTRA_THICK-End--> |
| ARKUI_BLUR_STYLE_NONE | No blur.<br><br><!--Device-ARKUI_BLUR_STYLE_NONE--><!--Device-ARKUI_BLUR_STYLE_NONE-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN | Component ultra-thin material.<br><br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THIN-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_THIN | Component thin material.<br><br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THIN--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THIN-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_REGULAR | Component regular material.<br><br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_REGULAR--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_REGULAR-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_THICK | Component thick material.<br><br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THICK--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_THICK-End--> |
| ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK | Component ultra-thick material.<br><br><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK--><!--Device-ARKUI_BLUR_STYLE_COMPONENT_ULTRA_THICK-End--> |

### ArkUI_BlurStyleActivePolicy

```c
enum ArkUI_BlurStyleActivePolicy
```

**Description**

Enumerates the activation policies for the background blur effect.

<!--Device-enum ArkUI_BlurStyleActivePolicy--><!--Device-enum ArkUI_BlurStyleActivePolicy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 19

| Enum item | Description |
| -- | -- |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0 | The blur effect changes according to the window's focus state; it is inactive when the window is not in focus and active when the window is in focus.<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_FOLLOWS_WINDOW_ACTIVE_STATE = 0-End--> |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE | The blur effect is always active.<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_ACTIVE-End--> |
| ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE | The blur effect is always inactive.<br><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE--><!--Device-ARKUI_BLUR_STYLE_ACTIVE_POLICY_ALWAYS_INACTIVE-End--> |

### ArkUI_BlendMode

```c
enum ArkUI_BlendMode
```

**Description**

Enumerates blend modes.

<!--Device-enum ArkUI_BlendMode--><!--Device-enum ArkUI_BlendMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_BLEND_MODE_NONE = 0 | The top image is superimposed on the bottom image without any blending.<br><!--Device-ARKUI_BLEND_MODE_NONE = 0--><!--Device-ARKUI_BLEND_MODE_NONE = 0-End--> |
| ARKUI_BLEND_MODE_CLEAR | The target pixels covered by the source pixels are erased by being turned to completely transparent.<br><!--Device-ARKUI_BLEND_MODE_CLEAR--><!--Device-ARKUI_BLEND_MODE_CLEAR-End--> |
| ARKUI_BLEND_MODE_SRC | r = s: Only the source pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_SRC--><!--Device-ARKUI_BLEND_MODE_SRC-End--> |
| ARKUI_BLEND_MODE_DST | r = d: Only the target pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_DST--><!--Device-ARKUI_BLEND_MODE_DST-End--> |
| ARKUI_BLEND_MODE_SRC_OVER | r = s + (1 - sa) * d: The source pixels are blended based on opacity and cover the target pixels.<br><!--Device-ARKUI_BLEND_MODE_SRC_OVER--><!--Device-ARKUI_BLEND_MODE_SRC_OVER-End--> |
| ARKUI_BLEND_MODE_DST_OVER | r = d + (1 - da) * s: The target pixels are blended based on opacity and cover on the source pixels.<br><!--Device-ARKUI_BLEND_MODE_DST_OVER--><!--Device-ARKUI_BLEND_MODE_DST_OVER-End--> |
| ARKUI_BLEND_MODE_SRC_IN | r = s * da: Only the part of the source pixels that overlap with the target pixels is displayed.<br><!--Device-ARKUI_BLEND_MODE_SRC_IN--><!--Device-ARKUI_BLEND_MODE_SRC_IN-End--> |
| ARKUI_BLEND_MODE_DST_IN | r = d * sa: Only the part of the target pixels that overlap with the source pixels is displayed.<br><!--Device-ARKUI_BLEND_MODE_DST_IN--><!--Device-ARKUI_BLEND_MODE_DST_IN-End--> |
| ARKUI_BLEND_MODE_SRC_OUT | r = s * (1 - da): Only the part of the source pixels that do not overlap with the target pixels is displayed.<br><!--Device-ARKUI_BLEND_MODE_SRC_OUT--><!--Device-ARKUI_BLEND_MODE_SRC_OUT-End--> |
| ARKUI_BLEND_MODE_DST_OUT | r = d * (1 - sa): Only the part of the target pixels that do not overlap with the source pixels is displayed.<br><!--Device-ARKUI_BLEND_MODE_DST_OUT--><!--Device-ARKUI_BLEND_MODE_DST_OUT-End--> |
| ARKUI_BLEND_MODE_SRC_ATOP | r = s * da + d * (1 - sa): The part of the source pixels that overlap with the target pixels is displayed and the part of the target pixels that do not overlap with the source pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_SRC_ATOP--><!--Device-ARKUI_BLEND_MODE_SRC_ATOP-End--> |
| ARKUI_BLEND_MODE_DST_ATOP | r = d * sa + s * (1 - da): The part of the target pixels that overlap with the source pixels and the part of the source pixels that do not overlap with the target pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_DST_ATOP--><!--Device-ARKUI_BLEND_MODE_DST_ATOP-End--> |
| ARKUI_BLEND_MODE_XOR | r = s * (1 - da) + d * (1 - sa): Only the non-overlapping part between the source pixels and the target pixels is displayed.<br><!--Device-ARKUI_BLEND_MODE_XOR--><!--Device-ARKUI_BLEND_MODE_XOR-End--> |
| ARKUI_BLEND_MODE_PLUS | r = min(s + d, 1): New pixels resulting from adding the source pixels to the target pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_PLUS--><!--Device-ARKUI_BLEND_MODE_PLUS-End--> |
| ARKUI_BLEND_MODE_MODULATE | r = s * d: New pixels resulting from multiplying the source pixels with the target pixels are displayed.<br><!--Device-ARKUI_BLEND_MODE_MODULATE--><!--Device-ARKUI_BLEND_MODE_MODULATE-End--> |
| ARKUI_BLEND_MODE_SCREEN | r = s + d - s * d: Pixels are blended by adding the source pixels to the target pixels and subtracting the product of their multiplication.<br><!--Device-ARKUI_BLEND_MODE_SCREEN--><!--Device-ARKUI_BLEND_MODE_SCREEN-End--> |
| ARKUI_BLEND_MODE_OVERLAY | The MULTIPLY or SCREEN mode is used based on the target pixels.<br><!--Device-ARKUI_BLEND_MODE_OVERLAY--><!--Device-ARKUI_BLEND_MODE_OVERLAY-End--> |
| ARKUI_BLEND_MODE_DARKEN | rc = s + d - max(s * da, d * sa), ra = kSrcOver: When two colors overlap, whichever is darker is used.<br><!--Device-ARKUI_BLEND_MODE_DARKEN--><!--Device-ARKUI_BLEND_MODE_DARKEN-End--> |
| ARKUI_BLEND_MODE_LIGHTEN | rc = s + d - min(s * da, d * sa), ra = kSrcOver: The final pixels are composed of the lightest values of pixels.<br><!--Device-ARKUI_BLEND_MODE_LIGHTEN--><!--Device-ARKUI_BLEND_MODE_LIGHTEN-End--> |
| ARKUI_BLEND_MODE_COLOR_DODGE | The colors of the target pixels are lightened to reflect the source pixels.<br><!--Device-ARKUI_BLEND_MODE_COLOR_DODGE--><!--Device-ARKUI_BLEND_MODE_COLOR_DODGE-End--> |
| ARKUI_BLEND_MODE_COLOR_BURN | The colors of the target pixels are darkened to reflect the source pixels.<br><!--Device-ARKUI_BLEND_MODE_COLOR_BURN--><!--Device-ARKUI_BLEND_MODE_COLOR_BURN-End--> |
| ARKUI_BLEND_MODE_HARD_LIGHT | The MULTIPLY or SCREEN mode is used, depending on the source pixels.<br><!--Device-ARKUI_BLEND_MODE_HARD_LIGHT--><!--Device-ARKUI_BLEND_MODE_HARD_LIGHT-End--> |
| ARKUI_BLEND_MODE_SOFT_LIGHT | The LIGHTEN or DARKEN mode is used, depending on the source pixels.<br><!--Device-ARKUI_BLEND_MODE_SOFT_LIGHT--><!--Device-ARKUI_BLEND_MODE_SOFT_LIGHT-End--> |
| ARKUI_BLEND_MODE_DIFFERENCE | rc = s + d - 2 * (min(s * da, d * sa)), ra = kSrcOver: The final pixel is the result of subtracting the darker of the two pixels (source and target) from the lighter one.<br><!--Device-ARKUI_BLEND_MODE_DIFFERENCE--><!--Device-ARKUI_BLEND_MODE_DIFFERENCE-End--> |
| ARKUI_BLEND_MODE_EXCLUSION | rc = s + d - two(s * d), ra = kSrcOver: The final pixel is similar to <b>DIFFERENCE</b>, but with less contrast.<br><!--Device-ARKUI_BLEND_MODE_EXCLUSION--><!--Device-ARKUI_BLEND_MODE_EXCLUSION-End--> |
| ARKUI_BLEND_MODE_MULTIPLY | r = s * (1 - da) + d * (1 - sa) + s * d: The final pixel is the result of multiplying the source pixel by the target pixel.<br><!--Device-ARKUI_BLEND_MODE_MULTIPLY--><!--Device-ARKUI_BLEND_MODE_MULTIPLY-End--> |
| ARKUI_BLEND_MODE_HUE | The resultant image is created with the luminance and saturation of the source image and the hue of the target image.<br><!--Device-ARKUI_BLEND_MODE_HUE--><!--Device-ARKUI_BLEND_MODE_HUE-End--> |
| ARKUI_BLEND_MODE_SATURATION | The resultant image is created with the luminance and hue of the target image and the saturation of the source image.<br><!--Device-ARKUI_BLEND_MODE_SATURATION--><!--Device-ARKUI_BLEND_MODE_SATURATION-End--> |
| ARKUI_BLEND_MODE_COLOR | The resultant image is created with the saturation and hue of the source image and the luminance of the target image.<br><!--Device-ARKUI_BLEND_MODE_COLOR--><!--Device-ARKUI_BLEND_MODE_COLOR-End--> |
| ARKUI_BLEND_MODE_LUMINOSITY | The resultant image is created with the saturation and hue of the target image and the luminance of the source image.<br><!--Device-ARKUI_BLEND_MODE_LUMINOSITY--><!--Device-ARKUI_BLEND_MODE_LUMINOSITY-End--> |

### ArkUI_ColorStrategy

```c
enum ArkUI_ColorStrategy
```

**Description**

Enumerates foreground and shadow colors.

<!--Device-enum ArkUI_ColorStrategy--><!--Device-enum ArkUI_ColorStrategy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_COLOR_STRATEGY_INVERT = 0 | The foreground colors are the inverse of the component background colors.<br><!--Device-ARKUI_COLOR_STRATEGY_INVERT = 0--><!--Device-ARKUI_COLOR_STRATEGY_INVERT = 0-End--> |
| ARKUI_COLOR_STRATEGY_AVERAGE | The shadow colors of the component are the average color obtained from the component background shadow area.<br><!--Device-ARKUI_COLOR_STRATEGY_AVERAGE--><!--Device-ARKUI_COLOR_STRATEGY_AVERAGE-End--> |
| ARKUI_COLOR_STRATEGY_PRIMARY | The shadow colors of the component are the primary color obtained from the component background shadow area.<br><!--Device-ARKUI_COLOR_STRATEGY_PRIMARY--><!--Device-ARKUI_COLOR_STRATEGY_PRIMARY-End--> |

### ArkUI_MaskType

```c
enum ArkUI_MaskType
```

**Description**

Enumerates mask types. A mask is a means to limit the display area of a component. It uses a specific shape to crop the component content so that only the content in the mask area is visible.

<!--Device-enum ArkUI_MaskType--><!--Device-enum ArkUI_MaskType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_MASK_TYPE_RECTANGLE = 0 | Rectangle.<br><!--Device-ARKUI_MASK_TYPE_RECTANGLE = 0--><!--Device-ARKUI_MASK_TYPE_RECTANGLE = 0-End--> |
| ARKUI_MASK_TYPE_CIRCLE | Circle.<br><!--Device-ARKUI_MASK_TYPE_CIRCLE--><!--Device-ARKUI_MASK_TYPE_CIRCLE-End--> |
| ARKUI_MASK_TYPE_ELLIPSE | Ellipse.<br><!--Device-ARKUI_MASK_TYPE_ELLIPSE--><!--Device-ARKUI_MASK_TYPE_ELLIPSE-End--> |
| ARKUI_MASK_TYPE_PATH | Path.<br><!--Device-ARKUI_MASK_TYPE_PATH--><!--Device-ARKUI_MASK_TYPE_PATH-End--> |
| ARKUI_MASK_TYPE_PROGRESS | Progress indicator.<br><!--Device-ARKUI_MASK_TYPE_PROGRESS--><!--Device-ARKUI_MASK_TYPE_PROGRESS-End--> |

### ArkUI_ClipType

```c
enum ArkUI_ClipType
```

**Description**

Enumerates clipping region types.

<!--Device-enum ArkUI_ClipType--><!--Device-enum ArkUI_ClipType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_CLIP_TYPE_RECTANGLE = 0 | Rectangle.<br><!--Device-ARKUI_CLIP_TYPE_RECTANGLE = 0--><!--Device-ARKUI_CLIP_TYPE_RECTANGLE = 0-End--> |
| ARKUI_CLIP_TYPE_CIRCLE | Circle.<br><!--Device-ARKUI_CLIP_TYPE_CIRCLE--><!--Device-ARKUI_CLIP_TYPE_CIRCLE-End--> |
| ARKUI_CLIP_TYPE_ELLIPSE | Ellipse.<br><!--Device-ARKUI_CLIP_TYPE_ELLIPSE--><!--Device-ARKUI_CLIP_TYPE_ELLIPSE-End--> |
| ARKUI_CLIP_TYPE_PATH | Path.<br><!--Device-ARKUI_CLIP_TYPE_PATH--><!--Device-ARKUI_CLIP_TYPE_PATH-End--> |

### ArkUI_ShapeType

```c
enum ArkUI_ShapeType
```

**Description**

Enumerates shape types.

<!--Device-enum ArkUI_ShapeType--><!--Device-enum ArkUI_ShapeType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SHAPE_TYPE_RECTANGLE = 0 | Rectangle.<br><!--Device-ARKUI_SHAPE_TYPE_RECTANGLE = 0--><!--Device-ARKUI_SHAPE_TYPE_RECTANGLE = 0-End--> |
| ARKUI_SHAPE_TYPE_CIRCLE | Circle.<br><!--Device-ARKUI_SHAPE_TYPE_CIRCLE--><!--Device-ARKUI_SHAPE_TYPE_CIRCLE-End--> |
| ARKUI_SHAPE_TYPE_ELLIPSE | Ellipse.<br><!--Device-ARKUI_SHAPE_TYPE_ELLIPSE--><!--Device-ARKUI_SHAPE_TYPE_ELLIPSE-End--> |
| ARKUI_SHAPE_TYPE_PATH | Path.<br><!--Device-ARKUI_SHAPE_TYPE_PATH--><!--Device-ARKUI_SHAPE_TYPE_PATH-End--> |

### ArkUI_LinearGradientDirection

```c
enum ArkUI_LinearGradientDirection
```

**Description**

Enumerates linear gradient directions.

<!--Device-enum ArkUI_LinearGradientDirection--><!--Device-enum ArkUI_LinearGradientDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0 | From right to left.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT = 0-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_TOP | From bottom to top.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT | From left to right.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM | From top to bottom.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP | From lower right to upper left.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM | From upper right to lower left.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_LEFT_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP | From lower left to upper right.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_TOP-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM | From upper left to lower right.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_RIGHT_BOTTOM-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_NONE | No gradient.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_NONE--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_NONE-End--> |
| ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM | Custom direction.<br><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM--><!--Device-ARKUI_LINEAR_GRADIENT_DIRECTION_CUSTOM-End--> |

### ArkUI_TransitionEdge

```c
enum ArkUI_TransitionEdge
```

**Description**

Enumerates the slide-in and slide-out positions of the component from the screen edge during transition.

<!--Device-enum ArkUI_TransitionEdge--><!--Device-enum ArkUI_TransitionEdge-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_TRANSITION_EDGE_TOP = 0 | Top edge of the window.<br><!--Device-ARKUI_TRANSITION_EDGE_TOP = 0--><!--Device-ARKUI_TRANSITION_EDGE_TOP = 0-End--> |
| ARKUI_TRANSITION_EDGE_BOTTOM | Bottom edge of the window.<br><!--Device-ARKUI_TRANSITION_EDGE_BOTTOM--><!--Device-ARKUI_TRANSITION_EDGE_BOTTOM-End--> |
| ARKUI_TRANSITION_EDGE_START | Left edge of the window.<br><!--Device-ARKUI_TRANSITION_EDGE_START--><!--Device-ARKUI_TRANSITION_EDGE_START-End--> |
| ARKUI_TRANSITION_EDGE_END | Right edge of the window.<br><!--Device-ARKUI_TRANSITION_EDGE_END--><!--Device-ARKUI_TRANSITION_EDGE_END-End--> |

### ArkUI_BlendApplyType

```c
enum ArkUI_BlendApplyType
```

**Description**

Defines how the specified blend mode is applied.

<!--Device-enum ArkUI_BlendApplyType--><!--Device-enum ArkUI_BlendApplyType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| BLEND_APPLY_TYPE_FAST = 0 | The content of the view is blended in sequence on the target image.<br><!--Device-BLEND_APPLY_TYPE_FAST = 0--><!--Device-BLEND_APPLY_TYPE_FAST = 0-End--> |
| BLEND_APPLY_TYPE_OFFSCREEN | The content of the component and its child components are drawn on the offscreen canvas, and then blended with the existing content on the canvas.<br><!--Device-BLEND_APPLY_TYPE_OFFSCREEN--><!--Device-BLEND_APPLY_TYPE_OFFSCREEN-End--> |

### ArkUI_FinishCallbackType

```c
enum ArkUI_FinishCallbackType
```

**Description**

Enumerates the callback types for [OH_ArkUI_AnimatorOption_RegisterOnFinishCallback](capi-native-animate-h.md#oh_arkui_animatoroption_registeronfinishcallback) in an animation.

<!--Device-enum ArkUI_FinishCallbackType--><!--Device-enum ArkUI_FinishCallbackType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_FINISH_CALLBACK_REMOVED = 0 | The callback is invoked when the entire animation is removed once it has finished.<br><!--Device-ARKUI_FINISH_CALLBACK_REMOVED = 0--><!--Device-ARKUI_FINISH_CALLBACK_REMOVED = 0-End--> |
| ARKUI_FINISH_CALLBACK_LOGICALLY | The callback is invoked when the animation logically enters the falling state, though it may still be in its long tail state.<br><!--Device-ARKUI_FINISH_CALLBACK_LOGICALLY--><!--Device-ARKUI_FINISH_CALLBACK_LOGICALLY-End--> |

### ArkUI_RenderFit

```c
enum ArkUI_RenderFit
```

**Description**

Enumerates the sizing and positioning behaviors of animated content in its final state.

<!--Device-enum ArkUI_RenderFit--><!--Device-enum ArkUI_RenderFit-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_RENDER_FIT_CENTER = 0 | Maintains the content size of the animation's final state, and the content is always centered with the component.<br><!--Device-ARKUI_RENDER_FIT_CENTER = 0--><!--Device-ARKUI_RENDER_FIT_CENTER = 0-End--> |
| ARKUI_RENDER_FIT_TOP | Maintains the content size of the animation's final state, and the content is always aligned with the top center of the component.<br><!--Device-ARKUI_RENDER_FIT_TOP--><!--Device-ARKUI_RENDER_FIT_TOP-End--> |
| ARKUI_RENDER_FIT_BOTTOM | Maintains the content size of the animation's final state, and the content is always aligned with the bottom center of the component.<br><!--Device-ARKUI_RENDER_FIT_BOTTOM--><!--Device-ARKUI_RENDER_FIT_BOTTOM-End--> |
| ARKUI_RENDER_FIT_LEFT | Maintains the content size of the animation's final state, and the content is always aligned to the left of the component.<br><!--Device-ARKUI_RENDER_FIT_LEFT--><!--Device-ARKUI_RENDER_FIT_LEFT-End--> |
| ARKUI_RENDER_FIT_RIGHT | Maintains the content size of the animation's final state, and the content is always right-aligned with the component.<br><!--Device-ARKUI_RENDER_FIT_RIGHT--><!--Device-ARKUI_RENDER_FIT_RIGHT-End--> |
| ARKUI_RENDER_FIT_TOP_LEFT | Maintains the content size of the animation's final state, and the content is always aligned with the top left corner of the component.<br><!--Device-ARKUI_RENDER_FIT_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_TOP_RIGHT | Keep the content size of the animation final state, and the content is always aligned with the upper right corner of the component.<br><!--Device-ARKUI_RENDER_FIT_TOP_RIGHT--><!--Device-ARKUI_RENDER_FIT_TOP_RIGHT-End--> |
| ARKUI_RENDER_FIT_BOTTOM_LEFT | Keep the content size of the animation final state, and the content always aligns with the lower-left corner of the component.<br><!--Device-ARKUI_RENDER_FIT_BOTTOM_LEFT--><!--Device-ARKUI_RENDER_FIT_BOTTOM_LEFT-End--> |
| ARKUI_RENDER_FIT_BOTTOM_RIGHT | Keep the content size of the animation final state, and the content always aligns with the lower-right corner of the component.<br><!--Device-ARKUI_RENDER_FIT_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_BOTTOM_RIGHT-End--> |
| ARKUI_RENDER_FIT_RESIZE_FILL | The aspect ratio of the animation's final state content is not considered, and the content is always scaled to the size of the component.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_FILL--><!--Device-ARKUI_RENDER_FIT_RESIZE_FILL-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN | Reduce or enlarge the aspect ratio of the animation final state content, so that the content is fully displayed in the component, and keep the center aligned with the component.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT | Keep the aspect ratio of the animation final state content to reduce or enlarge, so that the content is fully displayed in the component. When there is left over in the broad direction of the component, the content is aligned to the left of the component, and when there is left over in the high direction of the component, the content is aligned to the top of the component.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT | Keep the aspect ratio of the animation final state content to reduce or enlarge, so that the content is fully displayed in the component. When there is left in the wide direction of the component, the content is aligned with the component on the right. When there is left in the high direction of the component, the content is aligned with the component on the bottom.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_RESIZE_CONTAIN_BOTTOM_RIGHT-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER | Keep the aspect ratio of the animation final state content reduced or enlarged, so that both sides of the content are greater than or equal to both sides of the component, and keep the center aligned with the component to display the middle part of the content.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT | Keep the aspect ratio of the final content of the animation reduced or enlarged so that both sides of the content are exactly greater than or equal to both sides of the component. When the content width is left, the content is aligned to the left of the component, and the left portion of the content is displayed. When the content is left in the high direction, the content and the component remain top aligned, showing the top side of the content.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_TOP_LEFT-End--> |
| ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT | Keep the aspect ratio of the final content of the animation reduced or enlarged so that both sides of the content are exactly greater than or equal to both sides of the component. When the content width is left, the content and the component remain right aligned, and the right part of the content is displayed. When the content is left in the high direction, the content and the component remain aligned at the bottom, and the bottom part of the content is displayed.<br><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT--><!--Device-ARKUI_RENDER_FIT_RESIZE_COVER_BOTTOM_RIGHT-End--> |

### ArkUI_AnimationFillMode

```c
enum ArkUI_AnimationFillMode
```

**Description**

Enumerates the states before and after execution of the frame-by-frame animation.

<!--Device-enum ArkUI_AnimationFillMode--><!--Device-enum ArkUI_AnimationFillMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ANIMATION_FILL_MODE_NONE | Before execution, the animation does not apply any styles to the target component. After execution, the animation restores the target component to its default state.<br><!--Device-ARKUI_ANIMATION_FILL_MODE_NONE--><!--Device-ARKUI_ANIMATION_FILL_MODE_NONE-End--> |
| ARKUI_ANIMATION_FILL_MODE_FORWARDS | The target component retains the state set by the last keyframe encountered during execution of the animation.<br><!--Device-ARKUI_ANIMATION_FILL_MODE_FORWARDS--><!--Device-ARKUI_ANIMATION_FILL_MODE_FORWARDS-End--> |
| ARKUI_ANIMATION_FILL_MODE_BACKWARDS | The animation applies the values defined in the first relevant keyframe once it is applied to the target component, and retains the values during the period set by delay.<br><!--Device-ARKUI_ANIMATION_FILL_MODE_BACKWARDS--><!--Device-ARKUI_ANIMATION_FILL_MODE_BACKWARDS-End--> |
| ARKUI_ANIMATION_FILL_MODE_BOTH | The animation follows the rules for both Forwards and Backwards, extending the animation attributes in both directions.<br><!--Device-ARKUI_ANIMATION_FILL_MODE_BOTH--><!--Device-ARKUI_ANIMATION_FILL_MODE_BOTH-End--> |

### ArkUI_AnimationDirection

```c
enum ArkUI_AnimationDirection
```

**Description**

Enumerates animation playback directions.

<!--Device-enum ArkUI_AnimationDirection--><!--Device-enum ArkUI_AnimationDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ANIMATION_DIRECTION_NORMAL = 0 | The animation plays in forward loop mode.<br><!--Device-ARKUI_ANIMATION_DIRECTION_NORMAL = 0--><!--Device-ARKUI_ANIMATION_DIRECTION_NORMAL = 0-End--> |
| ARKUI_ANIMATION_DIRECTION_REVERSE | The animation plays in reverse loop mode.<br><!--Device-ARKUI_ANIMATION_DIRECTION_REVERSE--><!--Device-ARKUI_ANIMATION_DIRECTION_REVERSE-End--> |
| ARKUI_ANIMATION_DIRECTION_ALTERNATE | The animation plays in alternating loop mode. When the animation is played for an odd number of times, the playback is in forward direction. When the animation is played for an even number of times, the playback is in reverse direction.<br><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE--><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE-End--> |
| ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE | The animation plays in reverse alternating loop mode. When the animation is played for an odd number of times, the playback is in reverse direction. When the animation is played for an even number of times, the playback is in forward direction.<br><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE--><!--Device-ARKUI_ANIMATION_DIRECTION_ALTERNATE_REVERSE-End--> |

### OH_ArkUI_AnimationPropertyType

```c
enum OH_ArkUI_AnimationPropertyType
```

**Description**

Enumerates the animatable property types for property animations, keyframe animations, and path animations.

<!--Device-enum OH_ArkUI_AnimationPropertyType--><!--Device-enum OH_ArkUI_AnimationPropertyType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0 | Translation in both x and y directions. When setting or getting this property value, requires two f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) elements, for the x and y translation amounts respectively, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION = 0-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1 | Translation in the x direction. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_X = 1-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2 | Translation in the y direction. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Y = 2-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3 | Translation in the z direction. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_TRANSLATION_Z = 3-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4 | Scale in both x and y directions. When setting or getting this property value, requires two f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) elements, for the x and y scale ratios respectively.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE = 4-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5 | Scale in the x direction. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_X = 5-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6 | Scale in the y direction. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_SCALE_Y = 6-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7 | Rotation angle for all axes. When setting or getting this property value, requires three f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) elements, for the x, y, and z axis rotation angles respectively, in degrees.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION = 7-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8 | Rotation angle around the x-axis. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in degrees.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_X = 8-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9 | Rotation angle around the y-axis. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in degrees.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Y = 9-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10 | Rotation angle around the z-axis. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in degrees.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_ROTATION_Z = 10-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11 | Opacity of the component. When setting or getting this property value, requires one f32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element. Value range: [0, 1].<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_OPACITY = 11-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12 | Bounds (position and size). When setting or getting this property value, requires four i32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) elements, for the x coordinate, y coordinate, width, and height respectively, in px. Value range of width and height: greater than or equal to 0.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS = 12-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13 | Position x within bounds. When setting or getting this property value, requires one i32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_X = 13-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14 | Position y within bounds. When setting or getting this property value, requires one i32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_Y = 14-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15 | Width of the bounds. When setting or getting this property value, requires one i32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px. Value range: greater than or equal to 0.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_WIDTH = 15-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16 | Height of the bounds. When setting or getting this property value, requires one i32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element, in px. Value range: greater than or equal to 0.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BOUNDS_HEIGHT = 16-End--> |
| OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17 | Background color of the component. When setting or getting this property value, requires one u32 [ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md) element.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17--><!--Device-OH_ARKUI_ANIMATION_PROPERTY_BACKGROUND_COLOR = 17-End--> |

### OH_ArkUI_AnimationGroupState

```c
enum OH_ArkUI_AnimationGroupState
```

**Description**

Enumerates the playback states of an animation group.

<!--Device-enum OH_ArkUI_AnimationGroupState--><!--Device-enum OH_ArkUI_AnimationGroupState-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0 | The animation group is running.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_RUNNING = 0-End--> |
| OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1 | The animation group is paused.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_PAUSED = 1-End--> |
| OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2 | The animation group is inactive, for example, when the animation has finished or when the group is in an invalid state.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2--><!--Device-OH_ARKUI_ANIMATION_GROUP_STATE_INACTIVE = 2-End--> |

### OH_ArkUI_AnimationFinishMode

```c
enum OH_ArkUI_AnimationFinishMode
```

**Description**

Enumerates the finish modes of an animation group.

<!--Device-enum OH_ArkUI_AnimationFinishMode--><!--Device-enum OH_ArkUI_AnimationFinishMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_ARKUI_ANIMATION_FINISH_TO_START = 0 | Finishes the animation group and jumps to the start state.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_START = 0--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_START = 0-End--> |
| OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1 | Finishes the animation group and stays at the current value.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_CURRENT = 1-End--> |
| OH_ARKUI_ANIMATION_FINISH_TO_END = 2 | Finishes the animation group and jumps to the end state.<br>**Since**: 26.0.1<br><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_END = 2--><!--Device-OH_ARKUI_ANIMATION_FINISH_TO_END = 2-End--> |

### OH_ArkUI_LinearGradientBlurDirection

```c
enum OH_ArkUI_LinearGradientBlurDirection
```

**Description**

Enumerates the gradient directions for linear gradient blur.

<!--Device-enum OH_ArkUI_LinearGradientBlurDirection--><!--Device-enum OH_ArkUI_LinearGradientBlurDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0 | Linear gradient blur from right to left.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT = 0-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1 | Linear gradient blur from bottom to top.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_TOP = 1-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2 | Linear gradient blur from left to right.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT = 2-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3 | Linear gradient blur from top to bottom.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_BOTTOM = 3-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4 | Linear gradient blur from lower right to upper left.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_TOP = 4-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5 | Linear gradient blur from upper right to lower left.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_LEFT_BOTTOM = 5-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6 | Linear gradient blur from lower left to upper right.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_TOP = 6-End--> |
| OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7 | Linear gradient blur from upper left to lower right.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7--><!--Device-OH_ARKUI_LINEAR_GRADIENT_BLUR_DIRECTION_RIGHT_BOTTOM = 7-End--> |


## Function description

### OH_ArkUI_MotionPathOptions_Create()

```c
ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()
```

**Description**

Create a motion path option for path animation. When the object is no longer used, call [OH_ArkUI_MotionPathOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_dispose) to dispose of it.

<!--Device-ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()--><!--Device-ArkUI_MotionPathOptions* OH_ArkUI_MotionPathOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_MotionPathOptions\*](capi-arkui-nativemodule-arkui-motionpathoptions.md) | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). <br>In the newly created [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md) object, **path** (motion path) is an empty string, **from** ( start progress) is **0**, **to** (end progress) is **1**, and **rotatable** (whether the component rotates along the path) is **false**. |

### OH_ArkUI_MotionPathOptions_Dispose()

```c
void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)
```

**Description**

Disposes of a motion path option of path animation.

<!--Device-void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)--><!--Device-void OH_ArkUI_MotionPathOptions_Dispose(ArkUI_MotionPathOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |

### OH_ArkUI_MotionPathOptions_SetPath()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)
```

**Description**

Sets the motion path of path animation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetPath(ArkUI_MotionPathOptions* options, const char* svgPath)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| const char\* svgPath | Pointer to the motion path string of path animation. The path supports "start" and "end" as placeholders for the start and end points, for example, "Mstart.x start.y L50 50 Lend.x end.y Z". For details about the path string format, see Path Drawing. Setting this to an empty string is equivalent to not setting a motion path. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_MotionPathOptions_GetPath()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)
```

**Description**

Obtains the motion path string stored in the motion path configuration item of the path animation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetPath(const ArkUI_MotionPathOptions* options, char* svgPathBuffer, const int32_t bufferSize, int32_t* writeLength)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| char\* svgPathBuffer | Pointer to the buffer for storing the motion path string. The pointer cannot be null. The buffer size must be sufficient to accommodate the path string. |
| const int32_t bufferSize | Size of the buffer specified by the **svgPathBuffer** parameter. The value must be greater than 0. If 0 or a negative number is passed, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| int32_t\* writeLength | Pointer to the length of the string (including the terminator) actually written to the buffer if [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) is returned. When [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned due to an input parameter error, **writeLength** is not assigned. If the error is due to a copy exception, **writeLength** indicates the minimum buffer size required to hold the target string. When [ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) is returned, it indicates the minimum buffer size required to hold the target string. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> . <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) if the buffer size is less than the minimum buffer size.</li> </ul> |

### OH_ArkUI_MotionPathOptions_SetFrom()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)
```

**Description**

Sets the start progress of the path animation. The progress refers to the ratio of the distance already moved along the path to the total path length.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetFrom(ArkUI_MotionPathOptions* options, const float from)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| const float from | Start progress of the path animation, ranging from 0.0 to 1.0. This value must be less than or equal to the end progress specified by **to**. Otherwise, the error [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) will be returned. For details about **to**, see [OH_ArkUI_MotionPathOptions_SetTo](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_setto). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if **from** is out of the range [0.0, 1.0] or **from** is greater than **to**.</li> </ul> |

### OH_ArkUI_MotionPathOptions_GetFrom()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)
```

**Description**

Obtains the start progress of the path animation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetFrom(const ArkUI_MotionPathOptions* options, float* from)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| float\* from | Pointer to the start progress in [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_MotionPathOptions_SetTo()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)
```

**Description**

Sets the end progress of the path animation. The progress refers to the ratio of the distance already moved along the path to the total path length.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetTo(ArkUI_MotionPathOptions* options, const float to)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| const float to | End progress of the path animation, ranging from 0.0 to 1.0. This value must be greater than or equal to the start progress specified by **from**. Otherwise, the error [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) will be returned. For details about the meaning of **from**, see [OH_ArkUI_MotionPathOptions_SetFrom](capi-native-type-visual-h.md#oh_arkui_motionpathoptions_setfrom). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul>. <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if **to** is out of the range [0.0, 1.0] or **to** is less than **from**.</li> </ul> |

### OH_ArkUI_MotionPathOptions_GetTo()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)
```

**Description**

Obtains the end progress of the path animation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetTo(const ArkUI_MotionPathOptions* options, float* to)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| float\* to | Pointer to the end progress in [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_MotionPathOptions_SetRotatable()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)
```

**Description**

Sets whether a component rotates along the motion path.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_SetRotatable(ArkUI_MotionPathOptions* options, const bool rotatable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| const bool rotatable | Whether the component rotates along the path. **true**: The component rotates along the path. **false**: The component does not rotate along the path. The default value is **false**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_MotionPathOptions_GetRotatable()

```c
ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)
```

**Description**

Obtains whether a component rotates along the motion path.

<!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)--><!--Device-ArkUI_ErrorCode OH_ArkUI_MotionPathOptions_GetRotatable(const ArkUI_MotionPathOptions* options, bool* rotatable)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md)\* options | Pointer to [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md). |
| bool\* rotatable | Pointer to the **rotatable** parameter value in [ArkUI_MotionPathOptions](capi-arkui-nativemodule-arkui-motionpathoptions.md), indicating whether the component rotates along the path. **true**: The component rotates along the path. **false**: The component does not rotate along the path. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_Create()

```c
OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()
```

**Description**

Creates a shadow option object. In the newly created object, the default value of the blur radius (**radius**) is **0**, the default value of the shadow offset on the x-axis (**offsetX**) is **0**, the default value of the shadow offset on the y-axis (**offsetY**) is **0**, the default value of the shadow color (**color**) is **<br>0xFF000000**, the default value of the shadow type (**type**) is **ARKUI_SHADOW_TYPE_COLOR**, and the default value of whether to fill the component with shadow (**isFill**) is **false**. If the object is no longer used, call [OH_ArkUI_ShadowOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_shadowoptions_destroy) to destroy it.

<!--Device-OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()--><!--Device-OH_ArkUI_ShadowOptions* OH_ArkUI_ShadowOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions\*](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) | Pointer to the newly created [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object, which is used to set the blur radius, type, color, and offset of the shadow. |

### OH_ArkUI_ShadowOptions_Destroy()

```c
void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)
```

**Description**

Destroys the shadow option object.

<!--Device-void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)--><!--Device-void OH_ArkUI_ShadowOptions_Destroy(OH_ArkUI_ShadowOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |

### OH_ArkUI_ShadowOptions_SetRadius()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)
```

**Description**

Sets the blur radius for the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetRadius(OH_ArkUI_ShadowOptions* options, float radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float radius | Blur radius of the shadow, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetRadius()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)
```

**Description**

Obtains the blur radius for the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetRadius(OH_ArkUI_ShadowOptions* options, float* radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float\* radius | Pointer to the blur radius of the shadow, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_SetType()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)
```

**Description**

Sets the shadow type for the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType type)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| [ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype) type | Shadow type ([ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetType()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)
```

**Description**

Obtains the shadow type for the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetType(OH_ArkUI_ShadowOptions* options, ArkUI_ShadowType* type)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| [ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)\* type | Shadow type ([ArkUI_ShadowType](capi-native-type-visual-h.md#arkui_shadowtype)). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_SetColor()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)
```

**Description**

Sets the shadow color for the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetColor(OH_ArkUI_ShadowOptions* options, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| uint32_t color | Shadow color, in 0xARGB format. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetColor()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)
```

**Description**

Obtains the shadow color of the shadow options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetColor(OH_ArkUI_ShadowOptions* options, uint32_t* color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| uint32_t\* color | Pointer to the shadow color, in 0xARGB format. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_SetOffsetX()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)
```

**Description**

Sets the shadow offset on the x-axis.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetX(OH_ArkUI_ShadowOptions* options, float offsetX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float offsetX | Shadow offset on the x-axis, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetOffsetX()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)
```

**Description**

Obtains the shadow offset on the x-axis.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetX(OH_ArkUI_ShadowOptions* options, float* offsetX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float\* offsetX | Pointer to the shadow offset on the x-axis, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_SetOffsetY()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)
```

**Description**

Sets the shadow offset on the y-axis.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetOffsetY(OH_ArkUI_ShadowOptions* options, float offsetY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float offsetY | Shadow offset on the y-axis, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetOffsetY()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)
```

**Description**

Obtains the shadow offset on the y-axis.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetOffsetY(OH_ArkUI_ShadowOptions* options, float* offsetY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| float\* offsetY | Pointer to the shadow offset on the y-axis, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_SetFill()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)
```

**Description**

Sets whether to fill a component with a shadow.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_SetFill(OH_ArkUI_ShadowOptions* options, bool isFill)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| bool isFill | Whether to fill a component with a shadow. **true** means to fill a component with a shadow, and **false** means the opposite. The default value is **false**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_ShadowOptions_GetFill()

```c
ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)
```

**Description**

Obtains whether a component is filled with a shadow.

<!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)--><!--Device-ArkUI_ErrorCode OH_ArkUI_ShadowOptions_GetFill(OH_ArkUI_ShadowOptions* options, bool* isFill)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md)\* options | Pointer to the [OH_ArkUI_ShadowOptions](capi-arkui-nativemodule-oh-arkui-shadowoptions.md) object. |
| bool\* isFill | Pointer to the **isFill** parameter indicating whether a component is filled with a shadow. **true**<br>means a component is filled with a shadow, and **false** means the opposite. The default value is **false**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_Create()

```c
ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()
```

**Description**

Creates a pointer to the scaling parameter object for matrix operations. In the newly created object, the default scaling coefficients in the x, y, and z directions are 1. The default values of **centerX** and **centerY**<br>of the transformation center point are 0. When the object is no longer used, call [OH_ArkUI_Matrix4ScaleOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4scaleoptions_dispose) to destroy it.

<!--Device-ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()--><!--Device-ArkUI_Matrix4ScaleOptions* OH_ArkUI_Matrix4ScaleOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions\*](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) | Pointer to the newly created [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) object, which is used to set the scaling parameters for matrix operations. |

### OH_ArkUI_Matrix4ScaleOptions_Dispose()

```c
void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)
```

**Description**

Disposes of the pointer to the scaling parameter object for matrix operations.

<!--Device-void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)--><!--Device-void OH_ArkUI_Matrix4ScaleOptions_Dispose(ArkUI_Matrix4ScaleOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md) object to be disposed of. |

### OH_ArkUI_Matrix4ScaleOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)
```

**Description**

Sets the scaling factor in the x direction of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetX(ArkUI_Matrix4ScaleOptions* options, const float scaleX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| const float scaleX | Scaling factor in the x direction. The value range is (-∞, +∞). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)
```

**Description**

Obtains the scaling factor in the x direction of the scaling parameter object for matrix operations. If the value of **x** is not set, the default value of the scaling factor in the x direction is 1.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetX(const ArkUI_Matrix4ScaleOptions* options, float* scaleX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| float\* scaleX | Pointer to the scaling factor in the x direction. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)
```

**Description**

Sets the scaling factor in the y direction of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetY(ArkUI_Matrix4ScaleOptions* options, const float scaleY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| const float scaleY | Scaling factor in the y direction. The value range is (-∞, +∞). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)
```

**Description**

Obtains the scaling factor in the y direction of the scaling parameter object for matrix operations. If the value of **y** is not set, the default value of the scaling factor in the y direction is 1.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetY(const ArkUI_Matrix4ScaleOptions* options, float* scaleY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| float\* scaleY | Pointer to the scaling factor in the y direction. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)
```

**Description**

Sets the scaling factor in the z direction of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetZ(ArkUI_Matrix4ScaleOptions* options, const float scaleZ)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| const float scaleZ | Scaling factor in the z direction. The value range is (-∞, +∞). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)
```

**Description**

Obtains the scaling factor in the z direction of the scaling parameter object for matrix operations. If the value of **z** is not set, the default value of the scaling factor in the z direction is 1.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetZ(const ArkUI_Matrix4ScaleOptions* options, float* scaleZ)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| float\* scaleZ | Pointer to the scaling factor in the z direction. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_SetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)
```

**Description**

Sets the x coordinate of the transformation center point of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterX(ArkUI_Matrix4ScaleOptions* options, const float centerX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| const float centerX | X-coordinate of the transformation center point. The value range is (-∞, +∞). **0** indicates that there is no x-axis offset based on the transformation center. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_GetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)
```

**Description**

Obtains the x coordinate of the transformation center point of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterX(const ArkUI_Matrix4ScaleOptions* options, float* centerX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| float\* centerX | Pointer to the X-coordinate of the transformation center point. The unit is px. The default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_SetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)
```

**Description**

Sets the y coordinate of the transformation center point of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_SetCenterY(ArkUI_Matrix4ScaleOptions* options, const float centerY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| const float centerY | Y-coordinate of the transformation center point. The value range is (-∞, +∞). **0** indicates that there is no y-axis offset based on the transformation center. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4ScaleOptions_GetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)
```

**Description**

Obtains the y coordinate of the transformation center point of the scaling parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4ScaleOptions_GetCenterY(const ArkUI_Matrix4ScaleOptions* options, float* centerY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* options | Pointer to the scaling parameter object for matrix operations. |
| float\* centerY | Pointer to the Y-coordinate of the transformation center point. The unit is px. The default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_Create()

```c
ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()
```

**Description**

Creates a pointer to the rotation parameter object for matrix operations. In the newly created object, the default value of an x-axis offset (**centerX**) of a single matrix transformation center point relative to a component transformation center point, the default value of a y-axis offset (**centerY**) of the single matrix transformation center point relative to the component transformation center point, and the default value of a rotation angle (**angle**) are 0. If any one of the vectors in the x, y, and z directions is not specified, the rotate effect is equivalent to rotating around the z axis (that is, the direction vectors are x=0, y=0, and z=1 during calculation). Once any of the vectors in the x, y, and z directions is specified, the specified vector takes effect.

<!--Device-ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()--><!--Device-ArkUI_Matrix4RotationOptions* OH_ArkUI_Matrix4RotationOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions\*](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md) | Pointer to the newly created [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md) object, which is used to set the rotation parameters for matrix operations. |

### OH_ArkUI_Matrix4RotationOptions_Dispose()

```c
void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)
```

**Description**

Disposes of the pointer to the rotation parameter object for matrix operations.

<!--Device-void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)--><!--Device-void OH_ArkUI_Matrix4RotationOptions_Dispose(ArkUI_Matrix4RotationOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |

### OH_ArkUI_Matrix4RotationOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)
```

**Description**

Sets the direction vector in the x direction of the rotation parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetX(ArkUI_Matrix4RotationOptions* options, const float x)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float x | Value of the direction vector in the x direction. The value range is (-∞, +∞). It forms the rotation axis together with the vectors in the y and z directions. For example, if x=1, y=0, and z=0, the rotation is around the x axis. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)
```

**Description**

Obtains the direction vector in the x direction of the rotation parameter object for matrix operations. If the value of **x** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetX(const ArkUI_Matrix4RotationOptions* options, float* x)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* x | Pointer to the value of the direction vector in the x direction. If the value of **x** has never been set, the value is undefined. This parameter, together with the y and z direction vectors, forms the rotation axis. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)
```

**Description**

Sets the direction vector in the y direction of the rotation parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetY(ArkUI_Matrix4RotationOptions* options, const float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float y | Value of the direction vector in the y direction. The value range is (-∞, +∞). It forms the rotation axis together with the vectors in the x and z directions. For example, if y=1, x=0, and z=0, the rotation is around the y axis. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)
```

**Description**

Obtains the direction vector in the y direction of the rotation parameter object for matrix operations. If the value of **y** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetY(const ArkUI_Matrix4RotationOptions* options, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* y | Pointer to the value of the direction vector in the y direction. If the value of **y** has never been set, the value is undefined. This parameter, together with the x and z direction vectors, forms the rotation axis. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)
```

**Description**

Sets the direction vector in the z direction of the rotation parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetZ(ArkUI_Matrix4RotationOptions* options, const float z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float z | Value of the direction vector in the z direction. The value range is (-∞, +∞). It forms the rotation axis together with the vectors in the x and y directions. For example, if z=1, x=0, and y=0, the rotation is around the z axis (default behavior). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)
```

**Description**

Obtains the direction vector in the z direction of the rotation parameter object for matrix operations. If the value of **z** has never been set, the value is undefined. In this case, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetZ(const ArkUI_Matrix4RotationOptions* options, float* z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* z | Pointer to the value of the direction vector in the z direction. If the value of **z** has never been set, the value is undefined. This parameter, together with the x and y direction vectors, forms the rotation axis. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_SetAngle()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)
```

**Description**

Sets the rotation angle in the rotation parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetAngle(ArkUI_Matrix4RotationOptions* options, const float angle)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float angle | Value of the rotation angle. The value range is (-∞, +∞). The unit is degree. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetAngle()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)
```

**Description**

Obtains the rotation angle in the rotation parameter object for matrix operations.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetAngle(const ArkUI_Matrix4RotationOptions* options, float* angle)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* angle | Pointer to the value of the rotation angle. The unit is degree. If the angle has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_SetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)
```

**Description**

Sets the x-axis offset of a single matrix transformation center point relative to a component transformation center point.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterX(ArkUI_Matrix4RotationOptions* options, const float centerX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float centerX | X-axis offset of a single matrix transformation center point relative to a component transformation center point. The value range is (-∞, +∞). **0** indicates that there is no x-axis offset based on the transformation center. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetCenterX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)
```

**Description**

Obtains the x-axis offset of a single matrix transformation center point relative to a component transformation center point.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterX(const ArkUI_Matrix4RotationOptions* options, float* centerX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* centerX | Pointer to the x-axis offset of a single matrix transformation center point relative to a component transformation center point. The unit is px. If **centerX** has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_SetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)
```

**Description**

Sets the y-axis offset of a single matrix transformation center point relative to a component transformation center point.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_SetCenterY(ArkUI_Matrix4RotationOptions* options, const float centerY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| const float centerY | Y-axis offset of a single matrix transformation center point relative to a component transformation center point. The value range is (-∞, +∞). **0** indicates that there is no y-axis offset based on the transformation center. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4RotationOptions_GetCenterY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)
```

**Description**

Obtains the y-axis offset of a single matrix transformation center point relative to a component transformation center point.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4RotationOptions_GetCenterY(const ArkUI_Matrix4RotationOptions* options, float* centerY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* options | Pointer to the rotation parameter object for matrix operations. |
| float\* centerY | Pointer to the y-axis offset of a single matrix transformation center point relative to a component transformation center point. The unit is px. If **centerY** has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul>curs. |

### OH_ArkUI_Matrix4TranslationOptions_Create()

```c
ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()
```

**Description**

Creates a pointer to a translation object for matrix operations. In the newly created object, the default translation distances on the x, y, and z axes are 0. When the object is no longer used, call [OH_ArkUI_Matrix4TranslationOptions_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4translationoptions_dispose) to destroy it.

<!--Device-ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()--><!--Device-ArkUI_Matrix4TranslationOptions* OH_ArkUI_Matrix4TranslationOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions\*](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) | Pointer to the newly created [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) object, which is used to set the translation parameters for matrix operations. |

### OH_ArkUI_Matrix4TranslationOptions_Dispose()

```c
void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)
```

**Description**

Disposes of the pointer to the translation object for matrix operations.

<!--Device-void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)--><!--Device-void OH_ArkUI_Matrix4TranslationOptions_Dispose(ArkUI_Matrix4TranslationOptions* options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md) object to be disposed of. |

### OH_ArkUI_Matrix4TranslationOptions_SetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)
```

**Description**

Sets the translation value of a translation object on the x-axis for matrix operations, in px.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetX(ArkUI_Matrix4TranslationOptions* options, const float x)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| const float x | Translation value on the x-axis. The value range is (-∞, +∞). The unit is px. If the value of **x** has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4TranslationOptions_GetX()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)
```

**Description**

Obtains the translation value of a translation object on the x-axis for matrix operations, in px. If the value of **x** has never been set, the default value is **0**.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetX(const ArkUI_Matrix4TranslationOptions* options, float* x)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| float\* x | Pointer to the translation value on the x-axis. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4TranslationOptions_SetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)
```

**Description**

Sets the translation value of a translation object on the y-axis for matrix operations, in px.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetY(ArkUI_Matrix4TranslationOptions* options, const float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| const float y | Translation value on the y-axis. The value range is (-∞, +∞). The unit is px. If the value of **y** has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4TranslationOptions_GetY()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)
```

**Description**

Obtains the translation value of a translation object on the y-axis for matrix operations, in px. If the value of **y** has never been set, the default value is **0**.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetY(const ArkUI_Matrix4TranslationOptions* options, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| float\* y | Pointer to the translation value on the y-axis. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4TranslationOptions_SetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)
```

**Description**

Sets the translation value of a translation object on the z-axis for matrix operations, in px.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_SetZ(ArkUI_Matrix4TranslationOptions* options, const float z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| const float z | Translation value on the z-axis. The value range is (-∞, +∞). The unit is px. If the value of **z** has never been set, the default value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul>. |

### OH_ArkUI_Matrix4TranslationOptions_GetZ()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)
```

**Description**

Obtains the translation value of a translation object on the z-axis for matrix operations, in px. If the value of **z** has never been set, the default value is **0**.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4TranslationOptions_GetZ(const ArkUI_Matrix4TranslationOptions* options, float* z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* options | Pointer to the translation parameter object for matrix operations. |
| float\* z | Pointer to the translation value on the z-axis. The unit is px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_CreateIdentity()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()
```

**Description**

Creates a fourth-order identity matrix object.

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateIdentity()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | Pointer to the created fourth-order identity matrix object. |

### OH_ArkUI_Matrix4_CreateByElements()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)
```

**Description**

Creates a fourth-order matrix object by specifying each element of the matrix.

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_CreateByElements(const float* elements)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| const float\* elements | Pointer to the array of expected matrix element data. The array length must be greater than or equal to 16. If the length is less than 16, undefined behavior may occur. This parameter cannot be a null pointer. If it is a null pointer, the API returns a null value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | Pointer to the fourth-order matrix object created using the specified matrix elements. If the **elements** pointer is null, **NULL** is returned. |

### OH_ArkUI_Matrix4_Dispose()

```c
void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)
```

**Description**

Disposes of the pointer to the matrix object.

<!--Device-void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)--><!--Device-void OH_ArkUI_Matrix4_Dispose(ArkUI_Matrix4* matrix)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object to be disposed of. |

### OH_ArkUI_Matrix4_Copy()

```c
ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)
```

**Description**

Creates a copy of a fourth-order matrix object. By copying the original matrix, you can perform operations on it independently to obtain different matrix transformation results. When the copy object is no longer used, call [OH_ArkUI_Matrix4_Dispose](capi-native-type-visual-h.md#oh_arkui_matrix4_dispose) to dispose of it.

<!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)--><!--Device-ArkUI_Matrix4* OH_ArkUI_Matrix4_Copy(const ArkUI_Matrix4* matrix)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the original fourth-order matrix object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Matrix4\*](capi-arkui-nativemodule-arkui-matrix4.md) | Pointer to the copy of the fourth-order matrix object. |

### OH_ArkUI_Matrix4_Invert()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)
```

**Description**

Performs an inverse matrix transformation on the input matrix. The input matrix object will be modified after the transformation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Invert(ArkUI_Matrix4* matrix)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object for which inverse matrix transformation is to be performed. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_Combine()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)
```

**Description**

Combines another matrix with the original matrix and stores the result matrix in **oriMatrix**. In this case, the result matrix applies the transformation of **oriMatrix** and then applies the transformation of **anotherMatrix**. This API will modify the **oriMatrix** object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Combine(ArkUI_Matrix4* oriMatrix, const ArkUI_Matrix4* anotherMatrix)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* oriMatrix | Pointer to the original fourth-order matrix object. |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* anotherMatrix | Pointer to another matrix object to be combined. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_Translate()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)
```

**Description**

Applies translation transformation to the original matrix to obtain the translated matrix. Each translation transformation is accumulated on the previous matrix. The input matrix object will be modified after the transformation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Translate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4TranslationOptions* translate)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object to be translated. |
| [const ArkUI_Matrix4TranslationOptions](capi-arkui-nativemodule-arkui-matrix4translationoptions.md)\* translate | Pointer to the translation object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_Scale()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)
```

**Description**

Applies scaling transformation to the original matrix to obtain the scaled matrix. Each scaling transformation is accumulated on the previous matrix. This API will modify the input matrix object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Scale(ArkUI_Matrix4* matrix, const ArkUI_Matrix4ScaleOptions* scale)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object to be scaled. |
| [const ArkUI_Matrix4ScaleOptions](capi-arkui-nativemodule-arkui-matrix4scaleoptions.md)\* scale | Pointer to the scaling object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_Rotate()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)
```

**Description**

Applies rotation transformation to the original matrix to obtain the rotated matrix. Each rotation transformation is accumulated on the previous matrix. This API will modify the input matrix object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Rotate(ArkUI_Matrix4* matrix, const ArkUI_Matrix4RotationOptions* rotate)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object to be rotated. |
| [const ArkUI_Matrix4RotationOptions](capi-arkui-nativemodule-arkui-matrix4rotationoptions.md)\* rotate | Pointer to the rotation object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_Skew()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)
```

**Description**

Applies skew transformation to the original matrix to obtain the skewed matrix. Each skew transformation is accumulated on the previous matrix. The input matrix object will be modified after the transformation.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_Skew(ArkUI_Matrix4* matrix, const float skewX, const float skewY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object to be skewed. |
| const float skewX | Skew coefficient in the x direction. The value range is (-∞, +∞). The value **0** indicates no skew. A positive value skews the content forward in the x direction, and a negative value skews the content backward in the x direction. |
| const float skewY | Skew coefficient in the y direction. The value range is (-∞, +∞). The value **0** indicates no skew. A positive value skews the content forward in the y direction, and a negative value skews the content backward in the y direction. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_TransformPoint()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)
```

**Description**

Calculates the new coordinate position of a point after it is transformed by a matrix.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_TransformPoint(const ArkUI_Matrix4* matrix, const ArkUI_PointF* oriPoint, ArkUI_PointF* result)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object. |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* oriPoint | Pointer to the original coordinate point. |
| [ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* result | Pointer to the result point. This parameter cannot be set to a null pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_SetPolyToPoly()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)
```

**Description**

Maps the vertex coordinates of one polygon to the vertex coordinates of another polygon and calculates the required matrix.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_SetPolyToPoly(ArkUI_Matrix4* matrix, const ArkUI_PointF* src, const ArkUI_PointF* dst, const uint32_t pointCount)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object, which is used to store the result matrix. |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* src | Pointer to the array of original polygon coordinate points. The array length must be at least **pointCount**. |
| [const ArkUI_PointF](capi-arkui-nativemodule-arkui-pointf.md)\* dst | Pointer to the array of mapped polygon coordinate points. The array length must be at least **pointCount**. |
| const uint32_t pointCount | Number of polygon points, which must be one of the values 0, 1, 2, 3, or 4. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_Matrix4_GetElements()

```c
ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)
```

**Description**

Obtains the 16 elements of the fourth-order matrix.

<!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)--><!--Device-ArkUI_ErrorCode OH_ArkUI_Matrix4_GetElements(const ArkUI_Matrix4* matrix, float* result)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_Matrix4](capi-arkui-nativemodule-arkui-matrix4.md)\* matrix | Pointer to the fourth-order matrix object. |
| float\* result | Pointer to an array that can hold 16 floating-point numbers. This parameter cannot be set to a null pointer. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create()

```c
OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)
```

**Description**

Creates a linear gradient blur options object.

<!--Device-OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)--><!--Device-OH_ArkUI_LinearGradientBlurOptions* OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create(void)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Resource release**: [OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy](#oh_arkui_nativemodule_lineargradientbluroptions_destroy)

**Returns**:

| Type | Description |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions\*](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) | Returns the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. The caller owns the returned object and must release it with [OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_destroy). |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy()

```c
void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)
```

**Description**

Destroys a linear gradient blur options object.

<!--Device-void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)--><!--Device-void OH_ArkUI_NativeModule_LinearGradientBlurOptions_Destroy(OH_ArkUI_LinearGradientBlurOptions *options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object returned by [OH_ArkUI_NativeModule_LinearGradientBlurOptions_Create](capi-native-type-visual-h.md#oh_arkui_nativemodule_lineargradientbluroptions_create). Passing <b>NULL</b> has no effect. After this function returns for a non-NULL handle, the handle is invalid, is not reference-counted, and must not be used or destroyed again. |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)
```

**Description**

Sets the blur radius for the linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetBlurRadius(OH_ArkUI_LinearGradientBlurOptions *options, float blurRadius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| float blurRadius | [in] Indicates the blur radius, in px. A larger value indicates a higher blur degree. If the value is <b>0</b>, the content is not blurred. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if options is null, blurRadius is negative, or blurRadius is NaN.</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)
```

**Description**

Obtains the blur radius of linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetBlurRadius(const OH_ArkUI_LinearGradientBlurOptions *options, float *blurRadius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| float \*blurRadius | [out] Indicates the pointer to the blur radius, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if options or blurRadius is null.</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)
```

**Description**

Sets the fraction stops for the linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetFractionStops(OH_ArkUI_LinearGradientBlurOptions *options, const float *fractionStops, int32_t stopsLength)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| const float \*fractionStops | [in] Indicates the flat float array of (blur value, position) pairs. Each pair (fractionStops[i], fractionStops[i+1]) represents one fraction stop. The blur value (fractionStops[i]) indicates the fraction of the blur radius applied at this position, where 0.0 means no blur and 1.0 means full blur as defined by blurRadius. The position (fractionStops[i+1]) indicates the relative position along the gradient direction, where 0.0 is the start and 1.0 is the end. Position values must be strictly monotonically increasing. Each element must not be NaN and must be in the range [0.0, 1.0]. |
| int32_t stopsLength | [in] Indicates the number of float elements in the fractionStops array. Must be even and >= 4. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if options or fractionStops is null, stopsLength is odd, stopsLength is less than 4, positions are not strictly monotonically increasing, or any element in fractionStops is NaN or is outside the range [0.0, 1.0].</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)
```

**Description**

Obtains the fraction stops of linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetFractionStops(const OH_ArkUI_LinearGradientBlurOptions *options, float *fractionStops, int32_t stopsSize, int32_t *writeLength)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| float \*fractionStops | [out] Indicates the buffer pointer to the flat float array of (blur value, position) pairs. |
| int32_t stopsSize | [in] Indicates the buffer size (number of float elements) allocated by the caller for the fractionStops array. If the buffer is not large enough to hold all fraction stops data, the operation returns [ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) and sets writeLength to the required size. |
| int32_t \*writeLength | [out] Indicates the number of float elements actually written to the fractionStops buffer when returning [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode). Indicates the minimum buffer size required to accommodate the fractionStops when returning [ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) if stopsSize is less than the actual fractionStops count.</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)
```

**Description**

Sets the gradient blur direction for the linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_SetDirection(OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| [OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection) direction | [in] Indicates the direction of the linear gradient blur. The parameter type is [OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection). |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if options is null or direction is not a valid enum value.</li> </ul> |

### OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)
```

**Description**

Obtains the gradient blur direction of linear gradient blur options.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LinearGradientBlurOptions_GetDirection(const OH_ArkUI_LinearGradientBlurOptions *options, OH_ArkUI_LinearGradientBlurDirection *direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) \*options | [in] Indicates the pointer to the [OH_ArkUI_LinearGradientBlurOptions](capi-arkui-nativemodule-oh-arkui-lineargradientbluroptions.md) object. |
| [OH_ArkUI_LinearGradientBlurDirection](capi-native-type-visual-h.md#oh_arkui_lineargradientblurdirection) \*direction | [out] Indicates the pointer to the direction of the linear gradient blur. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ErrorCode](capi-error-code-h.md#arkui_errorcode) | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if options or direction is null.</li> </ul> |


