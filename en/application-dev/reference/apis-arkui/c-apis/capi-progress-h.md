# progress.h

## Overview

Defines enumerations and APIs related to **Progress**, supporting multiple progress indicator types such as linear, ring, eclipse, and capsule, and providing customization capabilities for linear progress indicator style options (smooth animation, scan effect, width, and corner radius). It is suitable for scenarios such as displaying task progress and loading states, helping you quickly implement diverse progress displays and interactive feedback.

**File to Include**: <arkui/progress.h>

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md) | ArkUI_ProgressLinearStyleOption | Defines the style option of a linear progress indicator. It is applicable to scenarios where the display style of a linear progress indicator needs to be customized. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_ProgressType](#arkui_progresstype) | ArkUI_ProgressType | Enumerates progress indicator types. |

### Functions

| Name | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption\* OH_ArkUI_ProgressLinearStyleOption_Create(void)](#oh_arkui_progresslinearstyleoption_create) | Creates a **ProgressLinearStyleOption** instance. After use, you must call [OH_ArkUI_ProgressLinearStyleOption_Destroy](capi-progress-h.md#oh_arkui_progresslinearstyleoption_destroy) to release resources to avoid memory leaks. |
| [void OH_ArkUI_ProgressLinearStyleOption_Destroy(ArkUI_ProgressLinearStyleOption\* option)](#oh_arkui_progresslinearstyleoption_destroy) | Destroys a **ProgressLinearStyleOption** instance. This API must be used in pair with [OH_ArkUI_ProgressLinearStyleOption_Create](capi-progress-h.md#oh_arkui_progresslinearstyleoption_create). The **option** parameter should be obtained through **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**, and the object should not be used after **<br>OH_ArkUI_ProgressLinearStyleOption_Destroy()** is called. |
| [void OH_ArkUI_ProgressLinearStyleOption_SetScanEffectEnabled(ArkUI_ProgressLinearStyleOption\* option, bool enabled)](#oh_arkui_progresslinearstyleoption_setscaneffectenabled) | Sets whether to enable the scan effect. It is suitable for loading scenarios that require enhanced visual feedback of the progress indicator, such as data loading and file upload. The scan effect refers to the dynamic visual effect of a light beam scanning across the progress indicator. |
| [void OH_ArkUI_ProgressLinearStyleOption_SetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption\* option, bool enabled)](#oh_arkui_progresslinearstyleoption_setsmootheffectenabled) | Sets whether to enable the smooth effect. |
| [void OH_ArkUI_ProgressLinearStyleOption_SetStrokeWidth(ArkUI_ProgressLinearStyleOption\* option, float strokeWidth)](#oh_arkui_progresslinearstyleoption_setstrokewidth) | Sets the stroke width for a progress indicator. |
| [void OH_ArkUI_ProgressLinearStyleOption_SetStrokeRadius(ArkUI_ProgressLinearStyleOption\* option, float strokeRadius)](#oh_arkui_progresslinearstyleoption_setstrokeradius) | Sets the corner radius for a progress indicator. |
| [bool OH_ArkUI_ProgressLinearStyleOption_GetScanEffectEnabled(ArkUI_ProgressLinearStyleOption\* option)](#oh_arkui_progresslinearstyleoption_getscaneffectenabled) | Obtains the enabled status of the scan effect. |
| [bool OH_ArkUI_ProgressLinearStyleOption_GetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption\* option)](#oh_arkui_progresslinearstyleoption_getsmootheffectenabled) | Obtains the enabled status of the smooth effect. |
| [float OH_ArkUI_ProgressLinearStyleOption_GetStrokeWidth(ArkUI_ProgressLinearStyleOption\* option)](#oh_arkui_progresslinearstyleoption_getstrokewidth) | Obtains the stroke width of the progress indicator. |
| [float OH_ArkUI_ProgressLinearStyleOption_GetStrokeRadius(ArkUI_ProgressLinearStyleOption\* option)](#oh_arkui_progresslinearstyleoption_getstrokeradius) | Obtains the corner radius of the progress indicator. |

## Enum type description

### ArkUI_ProgressType

```c
enum ArkUI_ProgressType
```

**Description**

Enumerates progress indicator types.

<!--Device-enum ArkUI_ProgressType--><!--Device-enum ArkUI_ProgressType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_PROGRESS_TYPE_LINEAR = 0 | Linear style.<br><!--Device-ARKUI_PROGRESS_TYPE_LINEAR = 0--><!--Device-ARKUI_PROGRESS_TYPE_LINEAR = 0-End--> |
| ARKUI_PROGRESS_TYPE_RING | Indeterminate ring style.<br><!--Device-ARKUI_PROGRESS_TYPE_RING--><!--Device-ARKUI_PROGRESS_TYPE_RING-End--> |
| ARKUI_PROGRESS_TYPE_ECLIPSE | Eclipse style.<br><!--Device-ARKUI_PROGRESS_TYPE_ECLIPSE--><!--Device-ARKUI_PROGRESS_TYPE_ECLIPSE-End--> |
| ARKUI_PROGRESS_TYPE_SCALE_RING | Determinate ring style.<br><!--Device-ARKUI_PROGRESS_TYPE_SCALE_RING--><!--Device-ARKUI_PROGRESS_TYPE_SCALE_RING-End--> |
| ARKUI_PROGRESS_TYPE_CAPSULE | Capsule style.<br><!--Device-ARKUI_PROGRESS_TYPE_CAPSULE--><!--Device-ARKUI_PROGRESS_TYPE_CAPSULE-End--> |


## Function description

### OH_ArkUI_ProgressLinearStyleOption_Create()

```c
ArkUI_ProgressLinearStyleOption* OH_ArkUI_ProgressLinearStyleOption_Create(void)
```

**Description**

Creates a **ProgressLinearStyleOption** instance. After use, you must call [OH_ArkUI_ProgressLinearStyleOption_Destroy](capi-progress-h.md#oh_arkui_progresslinearstyleoption_destroy) to release resources to avoid memory leaks.

<!--Device-ArkUI_ProgressLinearStyleOption* OH_ArkUI_ProgressLinearStyleOption_Create(void)--><!--Device-ArkUI_ProgressLinearStyleOption* OH_ArkUI_ProgressLinearStyleOption_Create(void)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption\*](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md) | Pointer to the **ArkUI_ProgressLinearStyleOption** instance, which can be used to configure display styles such as smooth animation, scan effect, width, and corner radius of a linear progress indicator. <br>If a null pointer is returned, the memory may be insufficient. |

### OH_ArkUI_ProgressLinearStyleOption_Destroy()

```c
void OH_ArkUI_ProgressLinearStyleOption_Destroy(ArkUI_ProgressLinearStyleOption* option)
```

**Description**

Destroys a **ProgressLinearStyleOption** instance. This API must be used in pair with [OH_ArkUI_ProgressLinearStyleOption_Create](capi-progress-h.md#oh_arkui_progresslinearstyleoption_create). The **option** parameter should be obtained through **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**, and the object should not be used after **<br>OH_ArkUI_ProgressLinearStyleOption_Destroy()** is called.

<!--Device-void OH_ArkUI_ProgressLinearStyleOption_Destroy(ArkUI_ProgressLinearStyleOption* option)--><!--Device-void OH_ArkUI_ProgressLinearStyleOption_Destroy(ArkUI_ProgressLinearStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance, which is obtained through **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |

### OH_ArkUI_ProgressLinearStyleOption_SetScanEffectEnabled()

```c
void OH_ArkUI_ProgressLinearStyleOption_SetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)
```

**Description**

Sets whether to enable the scan effect. It is suitable for loading scenarios that require enhanced visual feedback of the progress indicator, such as data loading and file upload. The scan effect refers to the dynamic visual effect of a light beam scanning across the progress indicator.

<!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)--><!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |
| bool enabled | Whether to enable the scan effect. <br>**true**: Enable the scan effect. <br>**false**: Disable the scan effect. <br>Default value: **false**. |

### OH_ArkUI_ProgressLinearStyleOption_SetSmoothEffectEnabled()

```c
void OH_ArkUI_ProgressLinearStyleOption_SetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)
```

**Description**

Sets whether to enable the smooth effect.

<!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)--><!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option, bool enabled)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |
| bool enabled | Whether to enable the smooth effect. When this effect is enabled, the progress changes smoothly from the current value to the target value. When this effect is disabled, the progress changes abruptly to the target value. <br>**true**: Enable the smooth effect. <br>**false**: Disable the smooth effect. <br>Default value: **true**. |

### OH_ArkUI_ProgressLinearStyleOption_SetStrokeWidth()

```c
void OH_ArkUI_ProgressLinearStyleOption_SetStrokeWidth(ArkUI_ProgressLinearStyleOption* option, float strokeWidth)
```

**Description**

Sets the stroke width for a progress indicator.

<!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetStrokeWidth(ArkUI_ProgressLinearStyleOption* option, float strokeWidth)--><!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetStrokeWidth(ArkUI_ProgressLinearStyleOption* option, float strokeWidth)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |
| float strokeWidth | Stroke width of the progress indicator, in vp.  Percentage values are not supported. The value must be greater than 0. If an invalid value is passed, the default value is used. Default value: **4.0vp**. Setting **strokeWidth** affects the value range of **strokeRadius**, which is [0, strokeWidth/2]. |

### OH_ArkUI_ProgressLinearStyleOption_SetStrokeRadius()

```c
void OH_ArkUI_ProgressLinearStyleOption_SetStrokeRadius(ArkUI_ProgressLinearStyleOption* option, float strokeRadius)
```

**Description**

Sets the corner radius for a progress indicator.

<!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetStrokeRadius(ArkUI_ProgressLinearStyleOption* option, float strokeRadius)--><!--Device-void OH_ArkUI_ProgressLinearStyleOption_SetStrokeRadius(ArkUI_ProgressLinearStyleOption* option, float strokeRadius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |
| float strokeRadius | Corner radius of the progress indicator, in vp. The value range is [0, strokeWidth/2]. The value **0** indicates a right-angle corner. A larger value indicates a more obvious corner radius effect. The maximum value indicates a fully rounded corner. If the value is out of range, it is automatically corrected to the boundary value. Default value: **strokeWidth/2**. |

### OH_ArkUI_ProgressLinearStyleOption_GetScanEffectEnabled()

```c
bool OH_ArkUI_ProgressLinearStyleOption_GetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option)
```

**Description**

Obtains the enabled status of the scan effect.

<!--Device-bool OH_ArkUI_ProgressLinearStyleOption_GetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option)--><!--Device-bool OH_ArkUI_ProgressLinearStyleOption_GetScanEffectEnabled(ArkUI_ProgressLinearStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the scan effect is enabled. **true**: The scan effect is enabled. **false**: The scan effect is disabled. The default value is **false**. |

### OH_ArkUI_ProgressLinearStyleOption_GetSmoothEffectEnabled()

```c
bool OH_ArkUI_ProgressLinearStyleOption_GetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option)
```

**Description**

Obtains the enabled status of the smooth effect.

<!--Device-bool OH_ArkUI_ProgressLinearStyleOption_GetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option)--><!--Device-bool OH_ArkUI_ProgressLinearStyleOption_GetSmoothEffectEnabled(ArkUI_ProgressLinearStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Whether the smooth effect is enabled. **true**: The smooth effect is enabled. **false**: The smooth effect is disabled. The default value is **true**. |

### OH_ArkUI_ProgressLinearStyleOption_GetStrokeWidth()

```c
float OH_ArkUI_ProgressLinearStyleOption_GetStrokeWidth(ArkUI_ProgressLinearStyleOption* option)
```

**Description**

Obtains the stroke width of the progress indicator.

<!--Device-float OH_ArkUI_ProgressLinearStyleOption_GetStrokeWidth(ArkUI_ProgressLinearStyleOption* option)--><!--Device-float OH_ArkUI_ProgressLinearStyleOption_GetStrokeWidth(ArkUI_ProgressLinearStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Stroke width of the progress indicator, in vp. |

### OH_ArkUI_ProgressLinearStyleOption_GetStrokeRadius()

```c
float OH_ArkUI_ProgressLinearStyleOption_GetStrokeRadius(ArkUI_ProgressLinearStyleOption* option)
```

**Description**

Obtains the corner radius of the progress indicator.

<!--Device-float OH_ArkUI_ProgressLinearStyleOption_GetStrokeRadius(ArkUI_ProgressLinearStyleOption* option)--><!--Device-float OH_ArkUI_ProgressLinearStyleOption_GetStrokeRadius(ArkUI_ProgressLinearStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ProgressLinearStyleOption](capi-arkui-nativemodule-arkui-progresslinearstyleoption.md)\* option | Pointer to the **ProgressLinearStyleOption** instance. It should be created using **<br>OH_ArkUI_ProgressLinearStyleOption_Create()**. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Corner radius of the progress indicator, in vp. |


