# grid.h

## 概述

定义Grid组件相关的枚举和接口。

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_GridItemSize](capi-arkui-nativemodule-arkui-griditemsize.md) | ArkUI_GridItemSize | 定义Grid布局选项[OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetirregularsizebyindexcallback)回调返回值结构体， 用于通过GridItem索引指定不规则GridItem占用的行数和列数。 |
| [ArkUI_GridItemRect](capi-arkui-nativemodule-arkui-griditemrect.md) | ArkUI_GridItemRect | 定义Grid布局选项[OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback](capi-grid-h.md#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback)回调返回值结构体， 用于通过GridItem索引指定该GridItem在Grid中的起始行列位置和占用的行列数。 |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md) | ArkUI_GridLayoutOptions | 定义Grid（网格）布局选项，用于配置Grid组件中不规则GridItem的布局参数，包括不规则项索引和布局回调。不规则GridItem是指在网格布局中跨行跨列或尺寸不同的网格项。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_GridItemAlignment](#arkui_griditemalignment) | ArkUI_GridItemAlignment | GridItem对齐方式枚举。 |
| [ArkUI_GridItemStyle](#arkui_griditemstyle) | ArkUI_GridItemStyle | GridItem样式枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions\* OH_ArkUI_GridLayoutOptions_Create()](#oh_arkui_gridlayoutoptions_create) | 创建Grid布局选项。使用完毕后调用OH_ArkUI_GridLayoutOptions_Dispose销毁。 |
| [void OH_ArkUI_GridLayoutOptions_Dispose(ArkUI_GridLayoutOptions\* option)](#oh_arkui_gridlayoutoptions_dispose) | 销毁Grid布局选项并释放资源。 |
| [int32_t OH_ArkUI_GridLayoutOptions_SetIrregularIndexes(ArkUI_GridLayoutOptions\* option, uint32_t\* irregularIndexes, int32_t size)](#oh_arkui_gridlayoutoptions_setirregularindexes) | 设置Grid中不规则GridItem的索引数组。 |
| [int32_t OH_ArkUI_GridLayoutOptions_GetIrregularIndexes(ArkUI_GridLayoutOptions\* option, uint32_t\* irregularIndexes, int32_t\* size)](#oh_arkui_gridlayoutoptions_getirregularindexes) | 获取Grid中不规则GridItem的索引数组。当不设置OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback时， irregularIndexes中GridItem的默认大小为垂直滚动Grid的一整行或水平滚动Grid的一整列。 |
| [void OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback(ArkUI_GridLayoutOptions\* option, void\* userData, ArkUI_GridItemSize (\*callback)(int32_t itemIndex, void\* userData))](#oh_arkui_gridlayoutoptions_registergetirregularsizebyindexcallback) | Grid布局选项通过GridItem索引获取指定Item占用的行列数。 |
| [void OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback(ArkUI_GridLayoutOptions\* option, void\* userData, ArkUI_GridItemRect (\*callback)(int32_t itemIndex, void\* userData))](#oh_arkui_gridlayoutoptions_registergetrectbyindexcallback) | Grid布局选项通过GridItem索引获取指定Item的起始行列和占用的行列数。 |

## 枚举类型说明

### ArkUI_GridItemAlignment

```c
enum ArkUI_GridItemAlignment
```

**描述：**

GridItem对齐方式枚举。

<!--Device-enum ArkUI_GridItemAlignment--><!--Device-enum ArkUI_GridItemAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| GRID_ITEM_ALIGNMENT_DEFAULT = 0 | Grid的默认对齐方式。<br><!--Device-GRID_ITEM_ALIGNMENT_DEFAULT = 0--><!--Device-GRID_ITEM_ALIGNMENT_DEFAULT = 0-End--> |
| GRID_ITEM_ALIGNMENT_STRETCH = 1 | 以一行中的最高的GridItem作为其他GridItem的高度。<br><!--Device-GRID_ITEM_ALIGNMENT_STRETCH = 1--><!--Device-GRID_ITEM_ALIGNMENT_STRETCH = 1-End--> |

### ArkUI_GridItemStyle

```c
enum ArkUI_GridItemStyle
```

**描述：**

GridItem样式枚举。

<!--Device-enum ArkUI_GridItemStyle--><!--Device-enum ArkUI_GridItemStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

| 枚举项 | 描述 |
| -- | -- |
| GRID_ITEM_STYLE_NONE = 0 | 无样式。<br><!--Device-GRID_ITEM_STYLE_NONE = 0--><!--Device-GRID_ITEM_STYLE_NONE = 0-End--> |
| GRID_ITEM_STYLE_PLAIN = 1 | 显示Hover、Press态样式。<br><!--Device-GRID_ITEM_STYLE_PLAIN = 1--><!--Device-GRID_ITEM_STYLE_PLAIN = 1-End--> |


## 函数说明

### OH_ArkUI_GridLayoutOptions_Create()

```c
ArkUI_GridLayoutOptions* OH_ArkUI_GridLayoutOptions_Create()
```

**描述：**

创建Grid布局选项。使用完毕后调用OH_ArkUI_GridLayoutOptions_Dispose销毁。

<!--Device-ArkUI_GridLayoutOptions* OH_ArkUI_GridLayoutOptions_Create()--><!--Device-ArkUI_GridLayoutOptions* OH_ArkUI_GridLayoutOptions_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GridLayoutOptions\*](capi-arkui-nativemodule-arkui-gridlayoutoptions.md) | 创建的Grid布局选项。 |

### OH_ArkUI_GridLayoutOptions_Dispose()

```c
void OH_ArkUI_GridLayoutOptions_Dispose(ArkUI_GridLayoutOptions* option)
```

**描述：**

销毁Grid布局选项并释放资源。

<!--Device-void OH_ArkUI_GridLayoutOptions_Dispose(ArkUI_GridLayoutOptions* option)--><!--Device-void OH_ArkUI_GridLayoutOptions_Dispose(ArkUI_GridLayoutOptions* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md)\* option | 待销毁的Grid布局选项。 |

### OH_ArkUI_GridLayoutOptions_SetIrregularIndexes()

```c
int32_t OH_ArkUI_GridLayoutOptions_SetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t size)
```

**描述：**

设置Grid中不规则GridItem的索引数组。

<!--Device-int32_t OH_ArkUI_GridLayoutOptions_SetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t size)--><!--Device-int32_t OH_ArkUI_GridLayoutOptions_SetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md)\* option | 待设置的Grid布局选项。 |
| uint32_t\* irregularIndexes | 用于设置Grid布局选项的不规则GridItem索引数组。 |
| int32_t size | irregularIndexes数组元素个数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode)  函数参数异常。<br>异常原因：传入参数验证失败，参数不能为空。 |

### OH_ArkUI_GridLayoutOptions_GetIrregularIndexes()

```c
int32_t OH_ArkUI_GridLayoutOptions_GetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t* size)
```

**描述：**

获取Grid中不规则GridItem的索引数组。当不设置OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback时， irregularIndexes中GridItem的默认大小为垂直滚动Grid的一整行或水平滚动Grid的一整列。

<!--Device-int32_t OH_ArkUI_GridLayoutOptions_GetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t* size)--><!--Device-int32_t OH_ArkUI_GridLayoutOptions_GetIrregularIndexes(ArkUI_GridLayoutOptions* option, uint32_t* irregularIndexes, int32_t* size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md)\* option | 待获取的Grid布局选项。 |
| uint32_t\* irregularIndexes | 用于接收不规则GridItem索引数组的缓冲区。 |
| int32_t\* size | irregularIndexes缓冲区可容纳的元素个数。调用前传入缓冲区容量，调用成功后更新为实际写入的索引数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 函数参数异常。<br>[ARKUI_ERROR_CODE_BUFFER_SIZE_ERROR](capi-error-code-h.md#arkui_errorcode) 数组大小不够。<br>异常原因：传入参数验证失败，参数不能为空。 |

### OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback()

```c
void OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemSize (*callback)(int32_t itemIndex, void* userData))
```

**描述：**

Grid布局选项通过GridItem索引获取指定Item占用的行列数。

<!--Device-void OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemSize (*callback)(int32_t itemIndex, void* userData))--><!--Device-void OH_ArkUI_GridLayoutOptions_RegisterGetIrregularSizeByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemSize (*callback)(int32_t itemIndex, void* userData))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md)\* option | Grid布局选项。 |
| void\* userData | 用户自定义数据。 |
| ArkUI_GridItemSize (\*callback)(int32_t itemIndex, void\* userData) | 根据index获取指定Item占用的行列数。itemIndex: GridItem索引值，取值范围来自 [OH_ArkUI_GridLayoutOptions_SetIrregularIndexes](capi-grid-h.md#oh_arkui_gridlayoutoptions_setirregularindexes). |

### OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback()

```c
void OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemRect (*callback)(int32_t itemIndex, void* userData))
```

**描述：**

Grid布局选项通过GridItem索引获取指定Item的起始行列和占用的行列数。

<!--Device-void OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemRect (*callback)(int32_t itemIndex, void* userData))--><!--Device-void OH_ArkUI_GridLayoutOptions_RegisterGetRectByIndexCallback(ArkUI_GridLayoutOptions* option, void* userData, ArkUI_GridItemRect (*callback)(int32_t itemIndex, void* userData))-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 22

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GridLayoutOptions](capi-arkui-nativemodule-arkui-gridlayoutoptions.md)\* option | Grid布局选项。 |
| void\* userData | 用户自定义数据。 |
| ArkUI_GridItemRect (\*callback)(int32_t itemIndex, void\* userData) | Grid布局选项通过GridItem索引获取指定Item的起始行列和占用的行列数。 |


