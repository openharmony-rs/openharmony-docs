# water_flow.h

## Overview

Defines enumerations and APIs related to **WaterFlow**.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_Margin](capi-arkui-nativemodule-arkui-margin.md) | ArkUI_Margin | Describes the margins of a component, which is used to define the blank area between the component boundary and its parent container or adjacent components, affecting the actually occupied space and position of the component in the layout. |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md) | ArkUI_WaterFlowSectionOption | Defines the water flow section configuration. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_WaterFlowLayoutMode](#arkui_waterflowlayoutmode) | ArkUI_WaterFlowLayoutMode | Enumerates the layout modes of the WaterFlow component. |

### Functions

| Name | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption\* OH_ArkUI_WaterFlowSectionOption_Create()](#oh_arkui_waterflowsectionoption_create) | Creates a water flow section configuration, with an initial array length of 1. Call [OH_ArkUI_WaterFlowSectionOption_Dispose](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_dispose) to release resources after the use. |
| [void OH_ArkUI_WaterFlowSectionOption_Dispose(ArkUI_WaterFlowSectionOption\* option)](#oh_arkui_waterflowsectionoption_dispose) | Disposes of the pointer to a water flow section configuration created by [OH_ArkUI_WaterFlowSectionOption_Create](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_create). The pointer must not be accessed after being disposed of. |
| [void OH_ArkUI_WaterFlowSectionOption_SetSize(ArkUI_WaterFlowSectionOption\* option, int32_t size)](#oh_arkui_waterflowsectionoption_setsize) | Sets the array length of a water flow section configuration. For scaling-out, the original configuration is retained and a new group configuration is added at the end of the array. When scaling-in, the configuration within the new length range is retained and the rest are deleted. |
| [int32_t OH_ArkUI_WaterFlowSectionOption_GetSize(ArkUI_WaterFlowSectionOption\* option)](#oh_arkui_waterflowsectionoption_getsize) | Obtains the length of the FlowItem section configuration array. |
| [void OH_ArkUI_WaterFlowSectionOption_SetItemCount(ArkUI_WaterFlowSectionOption\* option, int32_t index, int32_t itemCount)](#oh_arkui_waterflowsectionoption_setitemcount) | Sets the number of water flow items in the section. |
| [int32_t OH_ArkUI_WaterFlowSectionOption_GetItemCount(ArkUI_WaterFlowSectionOption\* option, int32_t index)](#oh_arkui_waterflowsectionoption_getitemcount) | Obtains the number of water flow items at the corresponding index based on the FlowItem section configuration. |
| [void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndex(ArkUI_WaterFlowSectionOption\* option, int32_t index, float (\*callback)(int32_t itemIndex))](#oh_arkui_waterflowsectionoption_registergetitemmainsizecallbackbyindex) | Registers a callback for the section at the specified index in the section configuration array to provide the main axis size of FlowItem. When **WaterFlow** lays out **FlowItem** in this section, the index of the current **FlowItem** in **WaterFlow** is passed to the callback as **itemIndex**, and the callback return value is used as the main axis size of the **FlowItem**. The main axis size is the height in vertical layout and the width in horizontal layout. To use custom data in the callback, use [OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_registergetitemmainsizecallbackbyindexwithuserdata). |
| [void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData(ArkUI_WaterFlowSectionOption\* option, int32_t index, void\* userData, float (\*callback)(int32_t itemIndex, void\* userData))](#oh_arkui_waterflowsectionoption_registergetitemmainsizecallbackbyindexwithuserdata) | Registers a callback for the section at the specified index in the section configuration array to provide the main axis size of FlowItem and saves the passed **userData**. When **WaterFlow** lays out **FlowItem** in this section, the index of the current **FlowItem** in **WaterFlow** and **userData** are passed to the callback as the first and second parameters, respectively. **userData** is only used to pass additional data to the callback, and the main axis size of the **FlowItem** is provided by the callback return value. The main axis size is the height in vertical layout and the width in horizontal layout. |
| [void OH_ArkUI_WaterFlowSectionOption_SetCrossCount(ArkUI_WaterFlowSectionOption\* option, int32_t index, int32_t crossCount)](#oh_arkui_waterflowsectionoption_setcrosscount) | Sets the number of columns (in a vertical layout) or rows (in a horizontal layout) of a water flow section. |
| [int32_t OH_ArkUI_WaterFlowSectionOption_GetCrossCount(ArkUI_WaterFlowSectionOption\* option, int32_t index)](#oh_arkui_waterflowsectionoption_getcrosscount) | Obtains the number of layout grids at the corresponding index based on the FlowItem section configuration. |
| [void OH_ArkUI_WaterFlowSectionOption_SetColumnGap(ArkUI_WaterFlowSectionOption\* option, int32_t index, float columnGap)](#oh_arkui_waterflowsectionoption_setcolumngap) | Sets the gap between columns in the specified water flow section. |
| [float OH_ArkUI_WaterFlowSectionOption_GetColumnGap(ArkUI_WaterFlowSectionOption\* option, int32_t index)](#oh_arkui_waterflowsectionoption_getcolumngap) | Obtains the gap between columns in the water flow section that matches the specified index. |
| [void OH_ArkUI_WaterFlowSectionOption_SetRowGap(ArkUI_WaterFlowSectionOption\* option, int32_t index, float rowGap)](#oh_arkui_waterflowsectionoption_setrowgap) | Sets the row spacing for the specified group. |
| [float OH_ArkUI_WaterFlowSectionOption_GetRowGap(ArkUI_WaterFlowSectionOption\* option, int32_t index)](#oh_arkui_waterflowsectionoption_getrowgap) | Obtains the gap between rows in the section at the corresponding index based on the FlowItem section configuration. |
| [void OH_ArkUI_WaterFlowSectionOption_SetMargin(ArkUI_WaterFlowSectionOption\* option, int32_t index, float marginTop, float marginRight, float marginBottom, float marginLeft)](#oh_arkui_waterflowsectionoption_setmargin) | Sets the margins for the specified water flow section. |
| [ArkUI_Margin OH_ArkUI_WaterFlowSectionOption_GetMargin(ArkUI_WaterFlowSectionOption\* option, int32_t index)](#oh_arkui_waterflowsectionoption_getmargin) | Obtains the margins of the section at the corresponding index based on the FlowItem section configuration. |

## Enum type description

### ArkUI_WaterFlowLayoutMode

```c
enum ArkUI_WaterFlowLayoutMode
```

**Description**

Enumerates the layout modes of the WaterFlow component.

<!--Device-enum ArkUI_WaterFlowLayoutMode--><!--Device-enum ArkUI_WaterFlowLayoutMode-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 18

| Enum item | Description |
| -- | -- |
| ARKUI_WATER_FLOW_LAYOUT_MODE_ALWAYS_TOP_DOWN = 0 | Layout from top to bottom. In scenarios where column switching occurs, the layout starts from the first water flow item to the currently displayed water flow item.<br><!--Device-ARKUI_WATER_FLOW_LAYOUT_MODE_ALWAYS_TOP_DOWN = 0--><!--Device-ARKUI_WATER_FLOW_LAYOUT_MODE_ALWAYS_TOP_DOWN = 0-End--> |
| ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW | Sliding window layout. In scenarios where column switching occurs, only the range of water flow items currently on display is re-laid out. As the user scrolls down with their finger, water flow items that enter the display range from above are subsequently laid out.<br><!--Device-ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW--><!--Device-ARKUI_WATER_FLOW_LAYOUT_MODE_SLIDING_WINDOW-End--> |


## Function description

### OH_ArkUI_WaterFlowSectionOption_Create()

```c
ArkUI_WaterFlowSectionOption* OH_ArkUI_WaterFlowSectionOption_Create()
```

**Description**

Creates a water flow section configuration, with an initial array length of 1. Call [OH_ArkUI_WaterFlowSectionOption_Dispose](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_dispose) to release resources after the use.

<!--Device-ArkUI_WaterFlowSectionOption* OH_ArkUI_WaterFlowSectionOption_Create()--><!--Device-ArkUI_WaterFlowSectionOption* OH_ArkUI_WaterFlowSectionOption_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption\*](capi-arkui-nativemodule-arkui-waterflowsectionoption.md) | Pointer to the FlowItem section configuration. |

### OH_ArkUI_WaterFlowSectionOption_Dispose()

```c
void OH_ArkUI_WaterFlowSectionOption_Dispose(ArkUI_WaterFlowSectionOption* option)
```

**Description**

Disposes of the pointer to a water flow section configuration created by [OH_ArkUI_WaterFlowSectionOption_Create](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_create). The pointer must not be accessed after being disposed of.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_Dispose(ArkUI_WaterFlowSectionOption* option)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_Dispose(ArkUI_WaterFlowSectionOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the water flow section configuration to dispose of. |

### OH_ArkUI_WaterFlowSectionOption_SetSize()

```c
void OH_ArkUI_WaterFlowSectionOption_SetSize(ArkUI_WaterFlowSectionOption* option, int32_t size)
```

**Description**

Sets the array length of a water flow section configuration. For scaling-out, the original configuration is retained and a new group configuration is added at the end of the array. When scaling-in, the configuration within the new length range is retained and the rest are deleted.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetSize(ArkUI_WaterFlowSectionOption* option, int32_t size)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetSize(ArkUI_WaterFlowSectionOption* option, int32_t size)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t size | Array length. The value range is greater than or equal to 0. No operation is performed when a negative number is passed in. |

### OH_ArkUI_WaterFlowSectionOption_GetSize()

```c
int32_t OH_ArkUI_WaterFlowSectionOption_GetSize(ArkUI_WaterFlowSectionOption* option)
```

**Description**

Obtains the length of the FlowItem section configuration array.

<!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetSize(ArkUI_WaterFlowSectionOption* option)--><!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetSize(ArkUI_WaterFlowSectionOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Array length. **-1** is returned if **option** is a null pointer. |

### OH_ArkUI_WaterFlowSectionOption_SetItemCount()

```c
void OH_ArkUI_WaterFlowSectionOption_SetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t itemCount)
```

**Description**

Sets the number of water flow items in the section.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t itemCount)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t itemCount)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the section configuration array. The value range is greater than or equal to 0. When the value exceeds the current array length, the array is automatically expanded to **index** + 1. |
| int32_t itemCount | Number of flow items in the section. The value range is greater than or equal to 0. No operation is performed when a negative number is passed in. |

### OH_ArkUI_WaterFlowSectionOption_GetItemCount()

```c
int32_t OH_ArkUI_WaterFlowSectionOption_GetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index)
```

**Description**

Obtains the number of water flow items at the corresponding index based on the FlowItem section configuration.

<!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index)--><!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetItemCount(ArkUI_WaterFlowSectionOption* option, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the section configuration array. The value ranges from 0 to the array length minus 1. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Number of flow items in the section. **0** is returned if the value of **index** is greater than or equal to the array length, and **-1** if **option** is a null pointer. |

### OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndex()

```c
void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndex(ArkUI_WaterFlowSectionOption* option, int32_t index, float (*callback)(int32_t itemIndex))
```

**Description**

Registers a callback for the section at the specified index in the section configuration array to provide the main axis size of FlowItem. When **WaterFlow** lays out **FlowItem** in this section, the index of the current **FlowItem** in **WaterFlow** is passed to the callback as **itemIndex**, and the callback return value is used as the main axis size of the **FlowItem**. The main axis size is the height in vertical layout and the width in horizontal layout. To use custom data in the callback, use [OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData](capi-water-flow-h.md#oh_arkui_waterflowsectionoption_registergetitemmainsizecallbackbyindexwithuserdata).

<!--Device-void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndex(ArkUI_WaterFlowSectionOption* option, int32_t index, float (*callback)(int32_t itemIndex))--><!--Device-void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndex(ArkUI_WaterFlowSectionOption* option, int32_t index, float (*callback)(int32_t itemIndex))-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the water flow section configuration. |
| int32_t index | Index of the section configuration array for which the callback is to be registered. The value range is 0 to the array length minus 1. |
| float (\*callback)(int32_t itemIndex) | Callback used to return the result. **itemIndex** indicates the index of FlowItem. |

### OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData()

```c
void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData(ArkUI_WaterFlowSectionOption* option, int32_t index, void* userData, float (*callback)(int32_t itemIndex, void* userData))
```

**Description**

Registers a callback for the section at the specified index in the section configuration array to provide the main axis size of FlowItem and saves the passed **userData**. When **WaterFlow** lays out **FlowItem** in this section, the index of the current **FlowItem** in **WaterFlow** and **userData** are passed to the callback as the first and second parameters, respectively. **userData** is only used to pass additional data to the callback, and the main axis size of the **FlowItem** is provided by the callback return value. The main axis size is the height in vertical layout and the width in horizontal layout.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData(ArkUI_WaterFlowSectionOption* option, int32_t index, void* userData, float (*callback)(int32_t itemIndex, void* userData))--><!--Device-void OH_ArkUI_WaterFlowSectionOption_RegisterGetItemMainSizeCallbackByIndexWithUserData(ArkUI_WaterFlowSectionOption* option, int32_t index, void* userData, float (*callback)(int32_t itemIndex, void* userData))-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the group configuration array for which the callback is to be registered. The value ranges from 0 to the array length minus 1. |
| void\* userData | Pointer to the additional data passed to the callback. It does not directly represent the main axis size of the **FlowItem**. During **WaterFlow** layout, this parameter is passed as the second parameter of the callback. This pointer is managed by the caller and must remain valid while the callback may be triggered. |
| float (\*callback)(int32_t itemIndex, void\* userData) | Callback used to return the result. **itemIndex**: index of the water flow item; **userData**<br>: user-defined data. |

### OH_ArkUI_WaterFlowSectionOption_SetCrossCount()

```c
void OH_ArkUI_WaterFlowSectionOption_SetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t crossCount)
```

**Description**

Sets the number of columns (in a vertical layout) or rows (in a horizontal layout) of a water flow section.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t crossCount)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index, int32_t crossCount)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t index | Index of the section configuration array. The value range is greater than or equal to 0. When the value exceeds the current array length, the array is automatically expanded to **index** + 1. |
| int32_t crossCount | Number of layout grids. In vertical layout, it indicates the number of columns; in horizontal layout, it indicates the number of rows. A value less than or equal to 0 is treated as **1**. |

### OH_ArkUI_WaterFlowSectionOption_GetCrossCount()

```c
int32_t OH_ArkUI_WaterFlowSectionOption_GetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index)
```

**Description**

Obtains the number of layout grids at the corresponding index based on the FlowItem section configuration.

<!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index)--><!--Device-int32_t OH_ArkUI_WaterFlowSectionOption_GetCrossCount(ArkUI_WaterFlowSectionOption* option, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t index | Index of the section configuration array. The value range is from 0 to the array length minus 1. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Number of layout grid columns. **0** is returned if the value of **index** is greater than or equal to the array length, and **-1** if **option** is a null pointer. |

### OH_ArkUI_WaterFlowSectionOption_SetColumnGap()

```c
void OH_ArkUI_WaterFlowSectionOption_SetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float columnGap)
```

**Description**

Sets the gap between columns in the specified water flow section.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float columnGap)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float columnGap)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t index | Index of the section configuration array. The value range is greater than or equal to 0. When the value exceeds the current array length, the array is automatically expanded to **index** + 1. |
| float columnGap | Gap between columns. Unit: vp. If a negative number is passed in, it is treated as 0. |

### OH_ArkUI_WaterFlowSectionOption_GetColumnGap()

```c
float OH_ArkUI_WaterFlowSectionOption_GetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index)
```

**Description**

Obtains the gap between columns in the water flow section that matches the specified index.

<!--Device-float OH_ArkUI_WaterFlowSectionOption_GetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index)--><!--Device-float OH_ArkUI_WaterFlowSectionOption_GetColumnGap(ArkUI_WaterFlowSectionOption* option, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t index | Index of the section configuration array. The value ranges from 0 to the array length minus 1. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Gap between columns. The unit is vp. |

### OH_ArkUI_WaterFlowSectionOption_SetRowGap()

```c
void OH_ArkUI_WaterFlowSectionOption_SetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float rowGap)
```

**Description**

Sets the row spacing for the specified group.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float rowGap)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index, float rowGap)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to a water flow section configuration. |
| int32_t index | Index of the section configuration array. The value range is greater than or equal to 0. When the value exceeds the current array length, the array is automatically expanded to **index** + 1. |
| float rowGap | Gap between rows. Unit: vp. If a negative number is passed in, it is treated as **0**. |

### OH_ArkUI_WaterFlowSectionOption_GetRowGap()

```c
float OH_ArkUI_WaterFlowSectionOption_GetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index)
```

**Description**

Obtains the gap between rows in the section at the corresponding index based on the FlowItem section configuration.

<!--Device-float OH_ArkUI_WaterFlowSectionOption_GetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index)--><!--Device-float OH_ArkUI_WaterFlowSectionOption_GetRowGap(ArkUI_WaterFlowSectionOption* option, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the section configuration array. The value range is 0 to the array length minus 1. |

**Returns**:

| Type | Description |
| -- | -- |
| float | Gap between rows. The unit is vp. |

### OH_ArkUI_WaterFlowSectionOption_SetMargin()

```c
void OH_ArkUI_WaterFlowSectionOption_SetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index, float marginTop, float marginRight, float marginBottom, float marginLeft)
```

**Description**

Sets the margins for the specified water flow section.

<!--Device-void OH_ArkUI_WaterFlowSectionOption_SetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index, float marginTop, float marginRight, float marginBottom, float marginLeft)--><!--Device-void OH_ArkUI_WaterFlowSectionOption_SetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index, float marginTop, float marginRight, float marginBottom, float marginLeft)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the section configuration array. The value range is greater than or equal to 0. When the value exceeds the current array length, the array is automatically expanded to **index** + 1. |
| float marginTop | Top margin of FlowItem. Unit: vp. |
| float marginRight | Right margin of FlowItem. Unit: vp. |
| float marginBottom | Bottom margin of FlowItem. Unit: vp. |
| float marginLeft | Left margin of FlowItem. Unit: vp. |

### OH_ArkUI_WaterFlowSectionOption_GetMargin()

```c
ArkUI_Margin OH_ArkUI_WaterFlowSectionOption_GetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index)
```

**Description**

Obtains the margins of the section at the corresponding index based on the FlowItem section configuration.

<!--Device-ArkUI_Margin OH_ArkUI_WaterFlowSectionOption_GetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index)--><!--Device-ArkUI_Margin OH_ArkUI_WaterFlowSectionOption_GetMargin(ArkUI_WaterFlowSectionOption* option, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_WaterFlowSectionOption](capi-arkui-nativemodule-arkui-waterflowsectionoption.md)\* option | Pointer to the FlowItem section configuration. |
| int32_t index | Index of the section configuration array. The value ranges from 0 to the array length minus 1. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Margin](capi-arkui-nativemodule-arkui-margin.md) | Margin. The unit is vp. |


