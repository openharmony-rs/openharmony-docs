# native_color_space_manager.h

## Overview

This file declares the functions for creating and using a color space.

**Library**: libnative_color_space_manager.so

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Related module**: [NativeColorSpaceManager](capi-arkgraphics2d-nativecolorspacemanager.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ColorSpacePrimaries](capi-nativecolorspacemanager-colorspaceprimaries.md) | ColorSpacePrimaries | Provides the declaration for the color primary structure, which is used to store the coordinates of the red, green, and blue primary colors and white point in the color space. |
| [WhitePointArray](capi-nativecolorspacemanager-whitepointarray.md) | WhitePointArray | Provides a white point array structure. The white point is the coordinate that represents white in the current color space. |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | OH_NativeColorSpaceManager | Provides the declaration of an **OH_NativeColorSpaceManager** struct. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ColorSpaceName](#colorspacename) | ColorSpaceName | Defines an enum for the color space names. |

### Functions

| Name | Description |
| -- | -- |
| [OH_NativeColorSpaceManager\* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)](#oh_nativecolorspacemanager_createfromname) | Creates an **OH_NativeColorSpaceManager** instance based on a color space name. <br>A new **OH_NativeColorSpaceManager** instance is created each time this function is called. |
| [OH_NativeColorSpaceManager\* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)](#oh_nativecolorspacemanager_createfromprimariesandgamma) | Creates an **OH_NativeColorSpaceManager** instance based on the color primaries and gamma value. <br>A new **OH_NativeColorSpaceManager** instance is created each time this function is called. |
| [void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_destroy) | Destroys an **OH_NativeColorSpaceManager** instance. When the OH_NativeColorSpaceManager instance is no longer needed, you need to call this function to destroy the instance to release the memory. |
| [int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getcolorspacename) | Obtains the color space name. |
| [WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getwhitepoint) | Obtains the white points. |
| [float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getgamma) | Obtains the gamma value. |

## Enum type description

### ColorSpaceName

```c
enum ColorSpaceName
```

**Description**

Defines an enum for the color space names.

<!--Device-enum ColorSpaceName--><!--Device-enum ColorSpaceName-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

| Enum item | Description |
| -- | -- |
| NONE = 0 | Unknown color space.<br><!--Device-NONE = 0--><!--Device-NONE = 0-End--> |
| ADOBE_RGB = 1 | Color space based on Adobe RGB.<br><!--Device-ADOBE_RGB = 1--><!--Device-ADOBE_RGB = 1-End--> |
| DCI_P3 = 2 | Color space based on SMPTE RP 431-2-2007 and IEC 61966-2.1:1999.<br><!--Device-DCI_P3 = 2--><!--Device-DCI_P3 = 2-End--> |
| DISPLAY_P3 = 3 | Color space based on SMPTE RP 431-2-2007 and IEC 61966-2.1:1999.<br><!--Device-DISPLAY_P3 = 3--><!--Device-DISPLAY_P3 = 3-End--> |
| SRGB = 4 | Standard Red Green Blue (SRGB) color space based on IEC 61966-2.1:1999.<br><!--Device-SRGB = 4--><!--Device-SRGB = 4-End--> |
| BT709 = 6 | Color space based on ITU-R BT.709.<br><!--Device-BT709 = 6--><!--Device-BT709 = 6-End--> |
| BT601_EBU = 7 | Color space based on ITU-R BT.601.<br><!--Device-BT601_EBU = 7--><!--Device-BT601_EBU = 7-End--> |
| BT601_SMPTE_C = 8 | Color space based on ITU-R BT.601.<br><!--Device-BT601_SMPTE_C = 8--><!--Device-BT601_SMPTE_C = 8-End--> |
| BT2020_HLG = 9 | Color space based on ITU-R BT.2020.<br><!--Device-BT2020_HLG = 9--><!--Device-BT2020_HLG = 9-End--> |
| BT2020_PQ = 10 | Color space based on ITU-R BT.2020.<br><!--Device-BT2020_PQ = 10--><!--Device-BT2020_PQ = 10-End--> |
| P3_HLG = 11 | Color space with the color primaries of P3_D65, the transfer characteristics of HLG, and the color range of Full.<br><!--Device-P3_HLG = 11--><!--Device-P3_HLG = 11-End--> |
| P3_PQ = 12 | Color space with the color primaries of P3_D65, the transfer characteristics of PQ, and the color range of Full.<br><!--Device-P3_PQ = 12--><!--Device-P3_PQ = 12-End--> |
| ADOBE_RGB_LIMIT = 13 | Color space with the color primaries of ADOBE_RGB, the transfer characteristics of ADOBE_RGB, and the color range of LIMIT.<br><!--Device-ADOBE_RGB_LIMIT = 13--><!--Device-ADOBE_RGB_LIMIT = 13-End--> |
| DISPLAY_P3_LIMIT = 14 | Color space with the color primaries of P3_D65, the transfer characteristics of SRGB, and the color range of LIMIT.<br><!--Device-DISPLAY_P3_LIMIT = 14--><!--Device-DISPLAY_P3_LIMIT = 14-End--> |
| SRGB_LIMIT = 15 | Color space with the color primaries of SRGB, the transfer characteristics of SRGB, and the color range of LIMIT.<br><!--Device-SRGB_LIMIT = 15--><!--Device-SRGB_LIMIT = 15-End--> |
| BT709_LIMIT = 16 | Color space with the color primaries of BT.709, the transfer characteristics of BT.709, and the color range of LIMIT.<br><!--Device-BT709_LIMIT = 16--><!--Device-BT709_LIMIT = 16-End--> |
| BT601_EBU_LIMIT = 17 | Color space with the color primaries of BT.601_P, the transfer characteristics of BT.709, and the color range of LIMIT.<br><!--Device-BT601_EBU_LIMIT = 17--><!--Device-BT601_EBU_LIMIT = 17-End--> |
| BT601_SMPTE_C_LIMIT = 18 | Color space with the color primaries of BT.601_N, the transfer characteristics of BT.709, and the color range of LIMIT.<br><!--Device-BT601_SMPTE_C_LIMIT = 18--><!--Device-BT601_SMPTE_C_LIMIT = 18-End--> |
| BT2020_HLG_LIMIT = 19 | Color space with the color primaries of BT.2020, the transfer characteristics of HLG, and the color range of LIMIT.<br><!--Device-BT2020_HLG_LIMIT = 19--><!--Device-BT2020_HLG_LIMIT = 19-End--> |
| BT2020_PQ_LIMIT = 20 | Color space with the color primaries of BT.2020, the transfer characteristics of PQ, and the color range of LIMIT.<br><!--Device-BT2020_PQ_LIMIT = 20--><!--Device-BT2020_PQ_LIMIT = 20-End--> |
| P3_HLG_LIMIT = 21 | Color space with the color primaries of P3_D65, the transfer characteristics of HLG, and the color range of LIMIT.<br><!--Device-P3_HLG_LIMIT = 21--><!--Device-P3_HLG_LIMIT = 21-End--> |
| P3_PQ_LIMIT = 22 | Color space with the color primaries of P3_D65, the transfer characteristics of PQ, and the color range of LIMIT.<br><!--Device-P3_PQ_LIMIT = 22--><!--Device-P3_PQ_LIMIT = 22-End--> |
| LINEAR_P3 = 23 | Color space with the color primaries of P3_D65 and the transfer characteristic of LINEAR.<br><!--Device-LINEAR_P3 = 23--><!--Device-LINEAR_P3 = 23-End--> |
| LINEAR_SRGB = 24 | Color space with the color primaries of SRGB and the transfer characteristic of LINEAR.<br><!--Device-LINEAR_SRGB = 24--><!--Device-LINEAR_SRGB = 24-End--> |
| LINEAR_BT709 = LINEAR_SRGB | Color space with the color primaries of BT.709 and the transfer characteristic of LINEAR.<br><!--Device-LINEAR_BT709 = LINEAR_SRGB--><!--Device-LINEAR_BT709 = LINEAR_SRGB-End--> |
| LINEAR_BT2020 = 25 | Color space with the color primaries of BT.2020 and the transfer characteristic of LINEAR.<br><!--Device-LINEAR_BT2020 = 25--><!--Device-LINEAR_BT2020 = 25-End--> |
| DISPLAY_SRGB = SRGB | Color space with the color primaries of SRGB, the transfer characteristics of SRGB, and the color range of Full.<br><!--Device-DISPLAY_SRGB = SRGB--><!--Device-DISPLAY_SRGB = SRGB-End--> |
| DISPLAY_P3_SRGB = DISPLAY_P3 | Color space with the color primaries of P3_D65, the transfer characteristics of SRGB, and the color range of Full.<br><!--Device-DISPLAY_P3_SRGB = DISPLAY_P3--><!--Device-DISPLAY_P3_SRGB = DISPLAY_P3-End--> |
| DISPLAY_P3_HLG = P3_HLG | Color space with the color primaries of P3_D65, the transfer characteristics of HLG, and the color range of Full.<br><!--Device-DISPLAY_P3_HLG = P3_HLG--><!--Device-DISPLAY_P3_HLG = P3_HLG-End--> |
| DISPLAY_P3_PQ = P3_PQ | Color space with the color primaries of P3_D65, the transfer characteristics of PQ, and the color range of Full.<br><!--Device-DISPLAY_P3_PQ = P3_PQ--><!--Device-DISPLAY_P3_PQ = P3_PQ-End--> |
| BT2020_LOG_FULL = 27 | Color space with the color primaries of BT2020, the transfer characteristics of PRIV_LOG, and the color range of Full.<br>**Since**: 26.0.0<br><!--Device-BT2020_LOG_FULL = 27--><!--Device-BT2020_LOG_FULL = 27-End--> |
| BT2020_LOG_LIMIT = 28 | Color space with the color primaries of BT2020, the transfer characteristics of PRIV_LOG, and the color range of LIMIT.<br>**Since**: 26.0.0<br><!--Device-BT2020_LOG_LIMIT = 28--><!--Device-BT2020_LOG_LIMIT = 28-End--> |
| CUSTOM = 5 | Custom color space.<br><!--Device-CUSTOM = 5--><!--Device-CUSTOM = 5-End--> |


## Function description

### OH_NativeColorSpaceManager_CreateFromName()

```c
OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)
```

**Description**

Creates an **OH_NativeColorSpaceManager** instance based on a color space name. <br>A new **OH_NativeColorSpaceManager** instance is created each time this function is called.

<!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)--><!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ColorSpaceName](capi-native-color-space-manager-h.md#colorspacename) colorSpaceName | Color space name of the created [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeColorSpaceManager\*](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | Returns a pointer to the [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) instance. If the memory is insufficient, the ** OH_NativeColorSpaceManager** instance fails to be created. |

### OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma()

```c
OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)
```

**Description**

Creates an **OH_NativeColorSpaceManager** instance based on the color primaries and gamma value. <br>A new **OH_NativeColorSpaceManager** instance is created each time this function is called.

<!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)--><!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ColorSpacePrimaries](capi-nativecolorspacemanager-colorspaceprimaries.md) primaries | Primary color of the created [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) instance. |
| float gamma | Gamma value of the created [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) instance. The gamma value is a floating point number used to correct the brightness range. <br>Gamma values are usually positive. Negative values brighten dark areas and dim bright areas. A gamma value of **1.0** represents a linear color space. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_NativeColorSpaceManager\*](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | Returns a pointer to the [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) instance. <br>If the memory is insufficient, the **OH_NativeColorSpaceManager** instance fails to be created. |

### OH_NativeColorSpaceManager_Destroy()

```c
void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**Description**

Destroys an **OH_NativeColorSpaceManager** instance. When the OH_NativeColorSpaceManager instance is no longer needed, you need to call this function to destroy the instance to release the memory.

<!--Device-void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | Pointer to an **OH_NativeColorSpaceManager** instance. |

### OH_NativeColorSpaceManager_GetColorSpaceName()

```c
int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**Description**

Obtains the color space name.

<!--Device-int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | Pointer to an **OH_NativeColorSpaceManager** instance. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Value corresponding to the color space enum [ColorSpaceName](capi-native-color-space-manager-h.md#colorspacename). A return value of 0 indicates that the API operation failed. Possible failure cause: the nativeColorSpaceManager parameter is a null pointer. Suggestion: check whether the parameter is a valid pointer. |

### OH_NativeColorSpaceManager_GetWhitePoint()

```c
WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**Description**

Obtains the white points.

<!--Device-WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | Pointer to an **OH_NativeColorSpaceManager** instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [WhitePointArray](capi-nativecolorspacemanager-whitepointarray.md) | Return value is a float array. Return value <0.0, 0.0> indicates that the API operation failed, and other return values indicate that the operation is successful. Possible failure cause: The nativeColorSpaceManager parameter is a null pointer. Suggestion: Check whether the parameter is a valid pointer. |

### OH_NativeColorSpaceManager_GetGamma()

```c
float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**Description**

Obtains the gamma value.

<!--Device-float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**System capability**: SystemCapability.Graphic.Graphic2D.ColorManager.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | Pointer to an **OH_NativeColorSpaceManager** instance. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Value of the float type. 0.0 indicates that the API operation failed, and other return values indicate success. Possible failure cause: The nativeColorSpaceManager parameter is a null pointer. Suggestion: Check whether the parameter is a valid pointer. |


