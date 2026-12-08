# native_color_space_manager.h

## 概述

定义创建和使用色彩空间的相关函数。

**库：** libnative_color_space_manager.so

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**相关模块：** [NativeColorSpaceManager](capi-arkgraphics2d-nativecolorspacemanager.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ColorSpacePrimaries](capi-nativecolorspacemanager-colorspaceprimaries.md) | ColorSpacePrimaries | 提供色彩原色结构体声明，用于存储色彩空间的红绿蓝三原色和白点的坐标信息。 |
| [WhitePointArray](capi-nativecolorspacemanager-whitepointarray.md) | WhitePointArray | 提供白点数组结构体，白点是在当前色域中表示白色的坐标。 |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | OH_NativeColorSpaceManager | 提供OH_NativeColorSpaceManager结构体声明。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ColorSpaceName](#colorspacename) | ColorSpaceName | 色彩空间枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_NativeColorSpaceManager\* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)](#oh_nativecolorspacemanager_createfromname) | 通过colorSpaceName创建OH_NativeColorSpaceManager实例。 <br>每次调用此函数时，都会创建一个新的OH_NativeColorSpaceManager实例。 |
| [OH_NativeColorSpaceManager\* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)](#oh_nativecolorspacemanager_createfromprimariesandgamma) | 通过原色和伽马值创建OH_NativeColorSpaceManager实例。 <br>每次调用此函数时，都会创建一个新的OH_NativeColorSpaceManager实例。 |
| [void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_destroy) | 销毁OH_NativeColorSpaceManager实例。当不再需要OH_NativeColorSpaceManager实例时，需要调用此函数进行销毁以释放内存。 |
| [int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getcolorspacename) | 获取色彩空间名称。 |
| [WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getwhitepoint) | 获取白点。 |
| [float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager\* nativeColorSpaceManager)](#oh_nativecolorspacemanager_getgamma) | 获取伽马值。 |

## 枚举类型说明

### ColorSpaceName

```c
enum ColorSpaceName
```

**描述：**

色彩空间枚举。

<!--Device-enum ColorSpaceName--><!--Device-enum ColorSpaceName-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| NONE = 0 | 表示未知的色彩空间。<br><!--Device-NONE = 0--><!--Device-NONE = 0-End--> |
| ADOBE_RGB = 1 | 表示基于Adobe RGB的色彩空间。<br><!--Device-ADOBE_RGB = 1--><!--Device-ADOBE_RGB = 1-End--> |
| DCI_P3 = 2 | 表示基于SMPTE RP 431-2-2007和IEC 61966-2.1:1999的色彩空间。<br><!--Device-DCI_P3 = 2--><!--Device-DCI_P3 = 2-End--> |
| DISPLAY_P3 = 3 | 表示基于SMPTE RP 431-2-2007和IEC 61966-2.1:1999的色彩空间。<br><!--Device-DISPLAY_P3 = 3--><!--Device-DISPLAY_P3 = 3-End--> |
| SRGB = 4 | 表示基于IEC 61966-2.1:1999的标准红绿蓝（SRGB）色彩空间。<br><!--Device-SRGB = 4--><!--Device-SRGB = 4-End--> |
| BT709 = 6 | 表示基于ITU-R BT.709的色彩空间。<br><!--Device-BT709 = 6--><!--Device-BT709 = 6-End--> |
| BT601_EBU = 7 | 表示基于ITU-R BT.601的色彩空间。<br><!--Device-BT601_EBU = 7--><!--Device-BT601_EBU = 7-End--> |
| BT601_SMPTE_C = 8 | 表示基于ITU-R BT.601的色彩空间。<br><!--Device-BT601_SMPTE_C = 8--><!--Device-BT601_SMPTE_C = 8-End--> |
| BT2020_HLG = 9 | 表示基于ITU-R BT.2020的色彩空间。<br><!--Device-BT2020_HLG = 9--><!--Device-BT2020_HLG = 9-End--> |
| BT2020_PQ = 10 | 表示基于ITU-R BT.2020的色彩空间。<br><!--Device-BT2020_PQ = 10--><!--Device-BT2020_PQ = 10-End--> |
| P3_HLG = 11 | 表示色彩原色为P3_D65，传输特性为HLG，色彩范围为Full的色彩空间。<br><!--Device-P3_HLG = 11--><!--Device-P3_HLG = 11-End--> |
| P3_PQ = 12 | 表示色彩原色为P3_D65，传输特性为PQ，色彩范围为Full的色彩空间。<br><!--Device-P3_PQ = 12--><!--Device-P3_PQ = 12-End--> |
| ADOBE_RGB_LIMIT = 13 | 表示色彩原色为ADOBE_RGB，传输特性为ADOBE_RGB，色彩范围为LIMIT的色彩空间。<br><!--Device-ADOBE_RGB_LIMIT = 13--><!--Device-ADOBE_RGB_LIMIT = 13-End--> |
| DISPLAY_P3_LIMIT = 14 | 表示色彩原色为P3_D65，传输特性为SRGB，色彩范围为LIMIT的色彩空间。<br><!--Device-DISPLAY_P3_LIMIT = 14--><!--Device-DISPLAY_P3_LIMIT = 14-End--> |
| SRGB_LIMIT = 15 | 表示色彩原色为SRGB，传输特性为SRGB，色彩范围为LIMIT的色彩空间。<br><!--Device-SRGB_LIMIT = 15--><!--Device-SRGB_LIMIT = 15-End--> |
| BT709_LIMIT = 16 | 表示色彩原色为BT709，传输特性为BT709，色彩范围为LIMIT的色彩空间。<br><!--Device-BT709_LIMIT = 16--><!--Device-BT709_LIMIT = 16-End--> |
| BT601_EBU_LIMIT = 17 | 表示色彩原色为BT601_P，传输特性为BT709，色彩范围为LIMIT的色彩空间。<br><!--Device-BT601_EBU_LIMIT = 17--><!--Device-BT601_EBU_LIMIT = 17-End--> |
| BT601_SMPTE_C_LIMIT = 18 | 表示色彩原色为BT601_N，传输特性为BT709，色彩范围为LIMIT的色彩空间。<br><!--Device-BT601_SMPTE_C_LIMIT = 18--><!--Device-BT601_SMPTE_C_LIMIT = 18-End--> |
| BT2020_HLG_LIMIT = 19 | 表示色彩原色为BT2020，传输特性为HLG，色彩范围为LIMIT的色彩空间。<br><!--Device-BT2020_HLG_LIMIT = 19--><!--Device-BT2020_HLG_LIMIT = 19-End--> |
| BT2020_PQ_LIMIT = 20 | 表示色彩原色为BT2020，传输特性为PQ，色彩范围为LIMIT的色彩空间。<br><!--Device-BT2020_PQ_LIMIT = 20--><!--Device-BT2020_PQ_LIMIT = 20-End--> |
| P3_HLG_LIMIT = 21 | 表示色彩原色为P3_D65，传输特性为HLG，色彩范围为LIMIT的色彩空间。<br><!--Device-P3_HLG_LIMIT = 21--><!--Device-P3_HLG_LIMIT = 21-End--> |
| P3_PQ_LIMIT = 22 | 表示色彩原色为P3_D65，传输特性为PQ，色彩范围为LIMIT的色彩空间。<br><!--Device-P3_PQ_LIMIT = 22--><!--Device-P3_PQ_LIMIT = 22-End--> |
| LINEAR_P3 = 23 | 表示色彩原色为P3_D65，传输特性为LINEAR的色彩空间。<br><!--Device-LINEAR_P3 = 23--><!--Device-LINEAR_P3 = 23-End--> |
| LINEAR_SRGB = 24 | 表示色彩原色为SRGB，传输特性为LINEAR的色彩空间。<br><!--Device-LINEAR_SRGB = 24--><!--Device-LINEAR_SRGB = 24-End--> |
| LINEAR_BT709 = LINEAR_SRGB | 表示色彩原色为BT709，传输特性为LINEAR的色彩空间。<br><!--Device-LINEAR_BT709 = LINEAR_SRGB--><!--Device-LINEAR_BT709 = LINEAR_SRGB-End--> |
| LINEAR_BT2020 = 25 | 表示色彩原色为BT2020，传输特性为LINEAR的色彩空间。<br><!--Device-LINEAR_BT2020 = 25--><!--Device-LINEAR_BT2020 = 25-End--> |
| DISPLAY_SRGB = SRGB | 表示色彩原色为SRGB，传输特性为SRGB，色彩范围为Full的色彩空间。<br><!--Device-DISPLAY_SRGB = SRGB--><!--Device-DISPLAY_SRGB = SRGB-End--> |
| DISPLAY_P3_SRGB = DISPLAY_P3 | 表示色彩原色为P3_D65，传输特性为SRGB，色彩范围为Full的色彩空间。<br><!--Device-DISPLAY_P3_SRGB = DISPLAY_P3--><!--Device-DISPLAY_P3_SRGB = DISPLAY_P3-End--> |
| DISPLAY_P3_HLG = P3_HLG | 表示色彩原色为P3_D65，传输特性为HLG，色彩范围为Full的色彩空间。<br><!--Device-DISPLAY_P3_HLG = P3_HLG--><!--Device-DISPLAY_P3_HLG = P3_HLG-End--> |
| DISPLAY_P3_PQ = P3_PQ | 表示色彩原色为P3_D65，传输特性为PQ，色彩范围为Full的色彩空间。<br><!--Device-DISPLAY_P3_PQ = P3_PQ--><!--Device-DISPLAY_P3_PQ = P3_PQ-End--> |
| BT2020_LOG_FULL = 27 | 表示色彩原色为BT2020，传输特性为PRIV_LOG，色彩范围为Full的色彩空间。<br>**起始版本：** 26.0.0<br><!--Device-BT2020_LOG_FULL = 27--><!--Device-BT2020_LOG_FULL = 27-End--> |
| BT2020_LOG_LIMIT = 28 | 表示色彩原色为BT2020，传输特性为PRIV_LOG，色彩范围为LIMIT的色彩空间。<br>**起始版本：** 26.0.0<br><!--Device-BT2020_LOG_LIMIT = 28--><!--Device-BT2020_LOG_LIMIT = 28-End--> |
| CUSTOM = 5 | 表示自定义色彩空间。<br><!--Device-CUSTOM = 5--><!--Device-CUSTOM = 5-End--> |


## 函数说明

### OH_NativeColorSpaceManager_CreateFromName()

```c
OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)
```

**描述：**

通过colorSpaceName创建OH_NativeColorSpaceManager实例。 <br>每次调用此函数时，都会创建一个新的OH_NativeColorSpaceManager实例。

<!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)--><!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromName(ColorSpaceName colorSpaceName)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ColorSpaceName](capi-native-color-space-manager-h.md#colorspacename) colorSpaceName | 表示创建[OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)的色彩空间名称。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeColorSpaceManager\*](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | 返回一个指向[OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)实例的指针。内存不足时，会导致创建OH_NativeColorSpaceManager实例失败。 |

### OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma()

```c
OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)
```

**描述：**

通过原色和伽马值创建OH_NativeColorSpaceManager实例。 <br>每次调用此函数时，都会创建一个新的OH_NativeColorSpaceManager实例。

<!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)--><!--Device-OH_NativeColorSpaceManager* OH_NativeColorSpaceManager_CreateFromPrimariesAndGamma(ColorSpacePrimaries primaries, float gamma)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ColorSpacePrimaries](capi-nativecolorspacemanager-colorspaceprimaries.md) primaries | 表示创建[OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)的色彩原色。 |
| float gamma | 表示创建[OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)的伽马值，伽马值为一个浮点数，用于校正亮度范围。 <br>伽马值通常为正值，负值会使弱光区域更亮，强光区域变暗，伽马值为1.0表示线性色彩空间。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeColorSpaceManager\*](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md) | 返回一个指向[OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)实例的指针。<br>内存不足时，会导致创建OH_NativeColorSpaceManager实例失败。 |

### OH_NativeColorSpaceManager_Destroy()

```c
void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**描述：**

销毁OH_NativeColorSpaceManager实例。当不再需要OH_NativeColorSpaceManager实例时，需要调用此函数进行销毁以释放内存。

<!--Device-void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-void OH_NativeColorSpaceManager_Destroy(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | 表示指向OH_NativeColorSpaceManager实例的指针。 |

### OH_NativeColorSpaceManager_GetColorSpaceName()

```c
int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**描述：**

获取色彩空间名称。

<!--Device-int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-int OH_NativeColorSpaceManager_GetColorSpaceName(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | 表示指向OH_NativeColorSpaceManager实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回色彩空间枚举[ColorSpaceName](capi-native-color-space-manager-h.md#colorspacename)对应的值。其中，当返回值为0时，表示接口操作失败。可能的失败原因：nativeColorSpaceManager参数为空指针。处理建议：检查参数是否为有效指针。 |

### OH_NativeColorSpaceManager_GetWhitePoint()

```c
WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**描述：**

获取白点。

<!--Device-WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-WhitePointArray OH_NativeColorSpaceManager_GetWhitePoint(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | 表示指向OH_NativeColorSpaceManager实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [WhitePointArray](capi-nativecolorspacemanager-whitepointarray.md) | 返回值为float数组，返回值为<0.0, 0.0>表示接口操作失败，其余返回值表示操作成功。可能的失败原因：nativeColorSpaceManager参数为空指针。处理建议：检查参数是否为有效指针。 |

### OH_NativeColorSpaceManager_GetGamma()

```c
float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)
```

**描述：**

获取伽马值。

<!--Device-float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)--><!--Device-float OH_NativeColorSpaceManager_GetGamma(OH_NativeColorSpaceManager* nativeColorSpaceManager)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeColorSpaceManager](capi-nativecolorspacemanager-oh-nativecolorspacemanager.md)\* nativeColorSpaceManager | 表示指向OH_NativeColorSpaceManager实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 返回值为float类型，返回值为0.0表示接口操作失败，其余返回值表示操作成功。可能的失败原因：nativeColorSpaceManager参数为空指针。处理建议：检查参数是否为有效指针。 |


