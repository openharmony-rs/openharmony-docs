# native_material.h

## Overview

Provides immersive material types and API declarations for ArkUI on the native side, to implement immersive UI effects such as the blurred background in semi-transparent mode and light sensing interaction feedback.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_ImmersiveMaterial](capi-arkui-nativemodule-arkui-immersivematerial.md) | ArkUI_ImmersiveMaterial | Defines an immersive material object on the native side, which provides adaptive visual effects based on the device computing power level. |
| [ArkUI_ImmersiveMaterial\*](capi-arkui-nativemodule-arkui-immersivematerial8h.md) | ArkUI_ImmersiveMaterialHandle | Defines the pointer to an immersive material object, which is used to implement immersive visual effects. |
| [ArkUI_LightEffectOptions](capi-arkui-nativemodule-arkui-lighteffectoptions.md) | ArkUI_LightEffectOptions | Defines a light sensing interaction effect configuration object for immersive materials, which is used to configure the light sensing response effect generated when users interact with immersive materials. For details about the design logic, see [native_material.h](capi-native-material-h.md). An immersive material is a visual material style with a sense of depth and layering, and the light sensing interaction effect refers to the light and shadow visual feedback generated when users interact with components. After creation, the configuration object must be set to the immersive material object through [OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_setlighteffect) to take effect. |
| [ArkUI_LightEffectOptions\*](capi-arkui-nativemodule-arkui-lighteffectoptions8h.md) | ArkUI_LightEffectOptionsHandle | Defines the pointer to the light effect options. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_ImmersiveStyle](#arkui_immersivestyle) | ArkUI_ImmersiveStyle | Enumerates the immersive material styles. Different styles correspond to different material parameters, which affect the thickness of the material. |
| [ArkUI_MaterialLevel](#arkui_materiallevel) | ArkUI_MaterialLevel | Enumerates the material levels, which indicate the computing power level of the device. Use [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device. |

### Macros

| Name | Description |
| -- | -- |
| ARKUI_NATIVE_MATERIAL_H | Provides immersive material types and API declarations for ArkUI on the native side, to implement immersive UI effects such as the blurred background in semi-transparent mode and light sensing interaction feedback.<br>**Since**: 26.0.0<br>**System capability**: SystemCapability.ArkUI.ArkUI.Full |

### Functions

| Name | Description |
| -- | -- |
| [bool OH_ArkUI_NativeModule_GetSystemMaterialSupported()](#oh_arkui_nativemodule_getsystemmaterialsupported) | Checks whether the current device supports system materials (that is, the built-in material rendering capability of the device system). |
| [ArkUI_MaterialLevel OH_ArkUI_NativeModule_GetGlobalMaterialLevel()](#oh_arkui_nativemodule_getglobalmateriallevel) | Obtains the global material level, which is related to the device computing power. This configuration item is defined by the device and cannot be modified. |
| [ArkUI_ImmersiveMaterialHandle OH_ArkUI_NativeModule_ImmersiveMaterial_Create(ArkUI_ImmersiveStyle style)](#oh_arkui_nativemodule_immersivematerial_create) | Creates an immersive material object with a specified style. The material level of the created object follows the global material level, which can be obtained through [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel). |
| [void OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy(ArkUI_ImmersiveMaterialHandle material)](#oh_arkui_nativemodule_immersivematerial_destroy) | Destroys the immersive material object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle style)](#oh_arkui_nativemodule_immersivematerial_setstyle) | Sets a style for an immersive material object. This attribute is valid only for display effects of devices with high- and mid-level computing power. It does not take effect for devices with low-level computing power, but no error is reported. You can call [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device to determine whether this attribute takes effect. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle\* style)](#oh_arkui_nativemodule_immersivematerial_getstyle) | Obtains the style of an immersive material object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t color)](#oh_arkui_nativemodule_immersivematerial_setmaterialcolor) | Sets a material color for an immersive material object. This attribute is valid for the display effects on devices with all computing power levels. You can call [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device to determine whether this attribute takes effect. If this parameter is not set, the default value **0** is used, indicating the transparent color. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t\* color)](#oh_arkui_nativemodule_immersivematerial_getmaterialcolor) | Obtains the material color of an immersive material object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode colorMode)](#oh_arkui_nativemodule_immersivematerial_setcolormode) | Sets the color mode for immersive material objects. The color mode fixes the dark light color mode of the material object, which takes precedence over withTheme, colorInvert, and system dark light color themes. This setting affects only material effects, not subassemblies and other properties. If this parameter is not set, the default value is [ARKUI_COLOR_MODE_SYSTEM](capi-native-type-h.md#arkui_colormode). |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode \*colorMode)](#oh_arkui_nativemodule_immersivematerial_getcolormode) | Gets the color mode of the immersive material object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool applyShadow)](#oh_arkui_nativemodule_immersivematerial_setapplyshadow) | Sets whether to apply a shadow to an immersive material object. This parameter takes effect for materials of all levels. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool\* applyShadow)](#oh_arkui_nativemodule_immersivematerial_getapplyshadow) | Obtains whether a shadow is applied to an immersive material object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive(ArkUI_ImmersiveMaterialHandle material, bool interactive)](#oh_arkui_nativemodule_immersivematerial_setinteractive) | Sets whether an immersive material object can be interactively deformed. That is, whether the material generates a visual deformation response during user interaction (such as touch and press). This parameter takes effect for materials of all levels. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetInteractive(ArkUI_ImmersiveMaterialHandle material, bool\* interactive)](#oh_arkui_nativemodule_immersivematerial_getinteractive) | Obtains whether an immersive material object can be interactively deformed. You are advised to call [OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_setinteractive) to set this attribute before calling this API. If this attribute has never been set, [ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) will be returned. |
| [ArkUI_LightEffectOptionsHandle OH_ArkUI_NativeModule_LightEffectOptions_Create()](#oh_arkui_nativemodule_lighteffectoptions_create) | Creates a light sensing interaction effect configuration object, which is used to configure the effect of highlighted feedback upon touch for an immersive material. The default color is white (0xffffffff). After the creation is complete, you need to call [OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_setlighteffect) to set the configuration object to the immersive material object for the configuration to take effect. |
| [void OH_ArkUI_NativeModule_LightEffectOptions_Destroy(ArkUI_LightEffectOptionsHandle options)](#oh_arkui_nativemodule_lighteffectoptions_destroy) | Destroys the light sensing interaction effect configuration object. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_LightEffectOptions_SetColor(ArkUI_LightEffectOptionsHandle options, uint32_t color)](#oh_arkui_nativemodule_lighteffectoptions_setcolor) | Sets a color for the light sensing interaction effect. If this parameter is not set, the default color is white (0xffffffff). |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect(ArkUI_ImmersiveMaterialHandle material, const ArkUI_LightEffectOptionsHandle options)](#oh_arkui_nativemodule_immersivematerial_setlighteffect) | Sets the light sensing interaction effect for an immersive material object, that is, the light reflection on the material surface that dynamically changes with user interaction. This parameter takes effect for materials of all levels. |
| [ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetLightEffectColor(ArkUI_ImmersiveMaterialHandle material, uint32_t\* color)](#oh_arkui_nativemodule_immersivematerial_getlighteffectcolor) | Obtains the color of the light sensing interaction effect for an immersive material object. |

### Variables

| Name | Description |
| -- | -- |
| ArkUI_LightEffectOptions\* ArkUI_LightEffectOptionsHandle | Defines the pointer to the light effect options.<br>**Since**: 26.0.0<br>**System capability**: SystemCapability.ArkUI.ArkUI.Full<br><!--Device-ArkUI_LightEffectOptions* ArkUI_LightEffectOptionsHandle--><!--Device-ArkUI_LightEffectOptions* ArkUI_LightEffectOptionsHandle-End--> |

## Enum type description

### ArkUI_ImmersiveStyle

```c
enum ArkUI_ImmersiveStyle
```

**Description**

Enumerates the immersive material styles. Different styles correspond to different material parameters, which affect the thickness of the material.

<!--Device-enum ArkUI_ImmersiveStyle--><!--Device-enum ArkUI_ImmersiveStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| ARKUI_IMMERSIVE_STYLE_ULTRA_THIN = 0 | Ultra thin style. The material layer is ultra thin, with a very strong transparency effect.<br>**Since**: 26.0.0<br><!--Device-ARKUI_IMMERSIVE_STYLE_ULTRA_THIN = 0--><!--Device-ARKUI_IMMERSIVE_STYLE_ULTRA_THIN = 0-End--> |
| ARKUI_IMMERSIVE_STYLE_THIN | Thin style. The material layer is thin, with a strong transparency effect.<br>**Since**: 26.0.0<br><!--Device-ARKUI_IMMERSIVE_STYLE_THIN--><!--Device-ARKUI_IMMERSIVE_STYLE_THIN-End--> |
| ARKUI_IMMERSIVE_STYLE_REGULAR | Regular style. The material layer has a standard thickness with balanced visual effect.<br>**Since**: 26.0.0<br><!--Device-ARKUI_IMMERSIVE_STYLE_REGULAR--><!--Device-ARKUI_IMMERSIVE_STYLE_REGULAR-End--> |
| ARKUI_IMMERSIVE_STYLE_THICK | Thick style. The blur effect is strong.<br>**Since**: 26.0.0<br><!--Device-ARKUI_IMMERSIVE_STYLE_THICK--><!--Device-ARKUI_IMMERSIVE_STYLE_THICK-End--> |
| ARKUI_IMMERSIVE_STYLE_ULTRA_THICK | Ultra thick style.<br>**Since**: 26.0.0<br><!--Device-ARKUI_IMMERSIVE_STYLE_ULTRA_THICK--><!--Device-ARKUI_IMMERSIVE_STYLE_ULTRA_THICK-End--> |

### ArkUI_MaterialLevel

```c
enum ArkUI_MaterialLevel
```

**Description**

Enumerates the material levels, which indicate the computing power level of the device. Use [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device.

<!--Device-enum ArkUI_MaterialLevel--><!--Device-enum ArkUI_MaterialLevel-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

| Enum item | Description |
| -- | -- |
| ARKUI_MATERIAL_LEVEL_EXQUISITE = 0 | Exquisite level. The effect is exquisite and is suitable for high-end computing device.<br>**Since**: 26.0.0<br><!--Device-ARKUI_MATERIAL_LEVEL_EXQUISITE = 0--><!--Device-ARKUI_MATERIAL_LEVEL_EXQUISITE = 0-End--> |
| ARKUI_MATERIAL_LEVEL_GENTLE | Gentle level. The effect is gentle and is suitable for mid-range computing device.<br>**Since**: 26.0.0<br><!--Device-ARKUI_MATERIAL_LEVEL_GENTLE--><!--Device-ARKUI_MATERIAL_LEVEL_GENTLE-End--> |
| ARKUI_MATERIAL_LEVEL_SMOOTH | Smooth level. The effect is smooth and is suitable for low-end computing device.<br>**Since**: 26.0.0<br><!--Device-ARKUI_MATERIAL_LEVEL_SMOOTH--><!--Device-ARKUI_MATERIAL_LEVEL_SMOOTH-End--> |


## Function description

### OH_ArkUI_NativeModule_GetSystemMaterialSupported()

```c
bool OH_ArkUI_NativeModule_GetSystemMaterialSupported()
```

**Description**

Checks whether the current device supports system materials (that is, the built-in material rendering capability of the device system).

<!--Device-bool OH_ArkUI_NativeModule_GetSystemMaterialSupported()--><!--Device-bool OH_ArkUI_NativeModule_GetSystemMaterialSupported()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the current device supports system materials. The value **true** indicates that the current device supports system materials, and **false** indicates the opposite. |

### OH_ArkUI_NativeModule_GetGlobalMaterialLevel()

```c
ArkUI_MaterialLevel OH_ArkUI_NativeModule_GetGlobalMaterialLevel()
```

**Description**

Obtains the global material level, which is related to the device computing power. This configuration item is defined by the device and cannot be modified.

<!--Device-ArkUI_MaterialLevel OH_ArkUI_NativeModule_GetGlobalMaterialLevel()--><!--Device-ArkUI_MaterialLevel OH_ArkUI_NativeModule_GetGlobalMaterialLevel()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_MaterialLevel](capi-native-material-h.md#arkui_materiallevel) | Material level of the device. <ul> <li>[ARKUI_MATERIAL_LEVEL_EXQUISITE](capi-native-material-h.md#arkui_materiallevel) (0): material level for devices with high-level computing power.</li> <li>[ARKUI_MATERIAL_LEVEL_GENTLE](capi-native-material-h.md#arkui_materiallevel) (1): material level for devices with medium-level computing power.</li> <li>[ARKUI_MATERIAL_LEVEL_SMOOTH](capi-native-material-h.md#arkui_materiallevel) (2): material level for devices with low-level computing power.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_Create()

```c
ArkUI_ImmersiveMaterialHandle OH_ArkUI_NativeModule_ImmersiveMaterial_Create(ArkUI_ImmersiveStyle style)
```

**Description**

Creates an immersive material object with a specified style. The material level of the created object follows the global material level, which can be obtained through [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel).

<!--Device-ArkUI_ImmersiveMaterialHandle OH_ArkUI_NativeModule_ImmersiveMaterial_Create(ArkUI_ImmersiveStyle style)--><!--Device-ArkUI_ImmersiveMaterialHandle OH_ArkUI_NativeModule_ImmersiveMaterial_Create(ArkUI_ImmersiveStyle style)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Resource release**: [OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy](#oh_arkui_nativemodule_immersivematerial_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveStyle](capi-native-material-h.md#arkui_immersivestyle) style | Material style. Passing an invalid style will cause the setting failure, and the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) will be returned. This style is effective only for the display effect on devices with high- and mid-level computing power, and has no effect on devices with low-level computing power but no error will be reported. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) | Pointer to the created immersive material object. If the creation fails or the material style is invalid, null is returned. The returned object must be released by calling [OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_destroy) after being used. |

### OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy()

```c
void OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy(ArkUI_ImmersiveMaterialHandle material)
```

**Description**

Destroys the immersive material object.

<!--Device-void OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy(ArkUI_ImmersiveMaterialHandle material)--><!--Device-void OH_ArkUI_NativeModule_ImmersiveMaterial_Destroy(ArkUI_ImmersiveMaterialHandle material)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetStyle()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle style)
```

**Description**

Sets a style for an immersive material object. This attribute is valid only for display effects of devices with high- and mid-level computing power. It does not take effect for devices with low-level computing power, but no error is reported. You can call [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device to determine whether this attribute takes effect.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle style)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle style)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. If **material** is **NULL**, the API returns the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). |
| [ArkUI_ImmersiveStyle](capi-native-material-h.md#arkui_immersivestyle) style | Material style. Passing an invalid style will cause the setting failure, and the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) will be returned. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetStyle()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle* style)
```

**Description**

Obtains the style of an immersive material object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle* style)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetStyle(ArkUI_ImmersiveMaterialHandle material, ArkUI_ImmersiveStyle* style)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| [ArkUI_ImmersiveStyle](capi-native-material-h.md#arkui_immersivestyle)\* style | Pointer to the variable used to receive the material style. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetMaterialColor()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t color)
```

**Description**

Sets a material color for an immersive material object. This attribute is valid for the display effects on devices with all computing power levels. You can call [OH_ArkUI_NativeModule_GetGlobalMaterialLevel](capi-native-material-h.md#oh_arkui_nativemodule_getglobalmateriallevel) to obtain the material level of the current device to determine whether this attribute takes effect. If this parameter is not set, the default value **0** is used, indicating the transparent color.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. If **material** is **NULL**, the API returns the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). |
| uint32_t color | Material color, in 0xAARRGGBB format, which takes effect on the display effects of devices with all computing power levels. The value **0** indicates transparent (default value). |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetMaterialColor()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)
```

**Description**

Obtains the material color of an immersive material object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetMaterialColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| uint32_t\* color | Pointer to the variable used to receive the material color in 0xAARRGGBB format. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) if the value is never set.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetColorMode()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode colorMode)
```

**Description**

Sets the color mode for immersive material objects. The color mode fixes the dark light color mode of the material object, which takes precedence over withTheme, colorInvert, and system dark light color themes. This setting affects only material effects, not subassemblies and other properties. If this parameter is not set, the default value is [ARKUI_COLOR_MODE_SYSTEM](capi-native-type-h.md#arkui_colormode).

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode colorMode)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode colorMode)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | [Input parameter] Pointer to a material object. The type is [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md). |
| [ArkUI_ColorMode](capi-native-type-h.md#arkui_colormode) colorMode | [Input parameter] Theme color mode of the material. The default value is [ARKUI_COLOR_MODE_SYSTEM](capi-native-type-h.md#arkui_colormode). |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Return result code. <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode): Operation succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode): The parameter is abnormal. </li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetColorMode()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode *colorMode)
```

**Description**

Gets the color mode of the immersive material object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode *colorMode)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetColorMode(ArkUI_ImmersiveMaterialHandle material, ArkUI_ColorMode *colorMode)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | [Input parameter] Pointer to a material object. The type is [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md). |
| [ArkUI_ColorMode](capi-native-type-h.md#arkui_colormode) \*colorMode | [Output parameter] Pointer to the variable that receives the theme color mode. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Return result code. <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode): Operation succeeded. </li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode): The parameter is abnormal. </li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetApplyShadow()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool applyShadow)
```

**Description**

Sets whether to apply a shadow to an immersive material object. This parameter takes effect for materials of all levels.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool applyShadow)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool applyShadow)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| bool applyShadow | Whether to apply a shadow to the material. The value **true** indicates that the material shadow takes effect and takes precedence over the common shadow attribute. The value **false** indicates that the material shadow is not added and the common shadow attribute takes effect. The default value is **true**. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetApplyShadow()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool* applyShadow)
```

**Description**

Obtains whether a shadow is applied to an immersive material object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool* applyShadow)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetApplyShadow(ArkUI_ImmersiveMaterialHandle material, bool* applyShadow)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| bool\* applyShadow | Pointer to the variable used to receive whether the shadow is applied. If never explicitly set, this pointer receives the default value **true**. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive(ArkUI_ImmersiveMaterialHandle material, bool interactive)
```

**Description**

Sets whether an immersive material object can be interactively deformed. That is, whether the material generates a visual deformation response during user interaction (such as touch and press). This parameter takes effect for materials of all levels.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive(ArkUI_ImmersiveMaterialHandle material, bool interactive)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive(ArkUI_ImmersiveMaterialHandle material, bool interactive)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| bool interactive | Whether interactive deformation can be performed for a material. The value **true** indicates that interactive deformation can be performed for a material, and **false** indicates the opposite. If this parameter is not set, the component behavior is followed. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetInteractive()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetInteractive(ArkUI_ImmersiveMaterialHandle material, bool* interactive)
```

**Description**

Obtains whether an immersive material object can be interactively deformed. You are advised to call [OH_ArkUI_NativeModule_ImmersiveMaterial_SetInteractive](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_setinteractive) to set this attribute before calling this API. If this attribute has never been set, [ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) will be returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetInteractive(ArkUI_ImmersiveMaterialHandle material, bool* interactive)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetInteractive(ArkUI_ImmersiveMaterialHandle material, bool* interactive)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. If **material** is **NULL**, the API returns the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). |
| bool\* interactive | Pointer to the variable used to receive whether the material supports interactive deformation. If **interactive** is **NULL**, the API returns the error code [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode). |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) if the value is never set.</li> </ul> |

### OH_ArkUI_NativeModule_LightEffectOptions_Create()

```c
ArkUI_LightEffectOptionsHandle OH_ArkUI_NativeModule_LightEffectOptions_Create()
```

**Description**

Creates a light sensing interaction effect configuration object, which is used to configure the effect of highlighted feedback upon touch for an immersive material. The default color is white (0xffffffff). After the creation is complete, you need to call [OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect](capi-native-material-h.md#oh_arkui_nativemodule_immersivematerial_setlighteffect) to set the configuration object to the immersive material object for the configuration to take effect.

<!--Device-ArkUI_LightEffectOptionsHandle OH_ArkUI_NativeModule_LightEffectOptions_Create()--><!--Device-ArkUI_LightEffectOptionsHandle OH_ArkUI_NativeModule_LightEffectOptions_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Resource release**: [OH_ArkUI_NativeModule_LightEffectOptions_Destroy](#oh_arkui_nativemodule_lighteffectoptions_destroy)

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_LightEffectOptionsHandle | Pointer to the created light sensing interaction effect configuration object. The returned object must be released by calling [OH_ArkUI_NativeModule_LightEffectOptions_Destroy](capi-native-material-h.md#oh_arkui_nativemodule_lighteffectoptions_destroy) after being used. |

### OH_ArkUI_NativeModule_LightEffectOptions_Destroy()

```c
void OH_ArkUI_NativeModule_LightEffectOptions_Destroy(ArkUI_LightEffectOptionsHandle options)
```

**Description**

Destroys the light sensing interaction effect configuration object.

<!--Device-void OH_ArkUI_NativeModule_LightEffectOptions_Destroy(ArkUI_LightEffectOptionsHandle options)--><!--Device-void OH_ArkUI_NativeModule_LightEffectOptions_Destroy(ArkUI_LightEffectOptionsHandle options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_LightEffectOptionsHandle options | Pointer to the light sensing interaction effect configuration object. |

### OH_ArkUI_NativeModule_LightEffectOptions_SetColor()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_LightEffectOptions_SetColor(ArkUI_LightEffectOptionsHandle options, uint32_t color)
```

**Description**

Sets a color for the light sensing interaction effect. If this parameter is not set, the default color is white (0xffffffff).

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LightEffectOptions_SetColor(ArkUI_LightEffectOptionsHandle options, uint32_t color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_LightEffectOptions_SetColor(ArkUI_LightEffectOptionsHandle options, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_LightEffectOptionsHandle options | Pointer to the light sensing interaction effect configuration object. |
| uint32_t color | Color of the light sensing interaction effect, in 0xAARRGGBB format. If this parameter is not set, the default color is white (0xffffffff). |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect(ArkUI_ImmersiveMaterialHandle material, const ArkUI_LightEffectOptionsHandle options)
```

**Description**

Sets the light sensing interaction effect for an immersive material object, that is, the light reflection on the material surface that dynamically changes with user interaction. This parameter takes effect for materials of all levels.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect(ArkUI_ImmersiveMaterialHandle material, const ArkUI_LightEffectOptionsHandle options)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_SetLightEffect(ArkUI_ImmersiveMaterialHandle material, const ArkUI_LightEffectOptionsHandle options)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| const ArkUI_LightEffectOptionsHandle options | Pointer to the light sensing interaction effect configuration object. A null pointer disables the light sensing interaction effect, and a non-null enables it. A non-null pointer must be created through [OH_ArkUI_NativeModule_LightEffectOptions_Create](capi-native-material-h.md#oh_arkui_nativemodule_lighteffectoptions_create). |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> </ul> |

### OH_ArkUI_NativeModule_ImmersiveMaterial_GetLightEffectColor()

```c
ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetLightEffectColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)
```

**Description**

Obtains the color of the light sensing interaction effect for an immersive material object.

<!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetLightEffectColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)--><!--Device-ArkUI_ErrorCode OH_ArkUI_NativeModule_ImmersiveMaterial_GetLightEffectColor(ArkUI_ImmersiveMaterialHandle material, uint32_t* color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ImmersiveMaterialHandle](capi-arkui-nativemodule-arkui-immersivematerial8h.md) material | Pointer to the immersive material object. |
| uint32_t\* color | Pointer to the variable used to receive the light sensing interaction effect color in 0xAARRGGBB format. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | <ul> <li>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter exception occurs.</li> <li>[ARKUI_ERROR_CODE_PARAM_ERROR](capi-error-code-h.md#arkui_errorcode) if lightEffect is never set or disabled.</li> </ul> |


