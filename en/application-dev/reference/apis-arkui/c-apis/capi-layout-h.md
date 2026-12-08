# layout.h

## Overview

Defines the layout-related types for the native module.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Related module**: [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md) | ArkUI_PixelRoundPolicy | Defines the PixelRound policy of a component's four edges. |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md) | ArkUI_PositionEdges | Define the Edges describing the position of a component by distances to the container's four edges. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_Alignment](#arkui_alignment) | ArkUI_Alignment | Enumerates the alignment modes. |
| [ArkUI_ItemAlignment](#arkui_itemalignment) | ArkUI_ItemAlignment | Enumerates the modes in which components are laid out along the cross axis of the container. |
| [ArkUI_FlexAlignment](#arkui_flexalignment) | ArkUI_FlexAlignment | Enumerates the vertical alignment modes. |
| [ArkUI_FlexDirection](#arkui_flexdirection) | ArkUI_FlexDirection | Enumerates the directions of the main axis in the flex container. |
| [ArkUI_FlexWrap](#arkui_flexwrap) | ArkUI_FlexWrap | Defines whether the flex container has a single line or multiple lines. |
| [ArkUI_Direction](#arkui_direction) | ArkUI_Direction | Enumerates the modes in which components are laid out along the main axis of the container. |
| [ArkUI_Axis](#arkui_axis) | ArkUI_Axis | Enumerates the scroll directions for the <b><List></b> component. |
| [ArkUI_VerticalAlignment](#arkui_verticalalignment) | ArkUI_VerticalAlignment | Enumerates the vertical alignment modes. |
| [ArkUI_HorizontalAlignment](#arkui_horizontalalignment) | ArkUI_HorizontalAlignment | Enumerates the alignment mode in the horizontal direction. |
| [ArkUI_BarrierDirection](#arkui_barrierdirection) | ArkUI_BarrierDirection | defines the direction of the barrier line. |
| [ArkUI_RelativeLayoutChainStyle](#arkui_relativelayoutchainstyle) | ArkUI_RelativeLayoutChainStyle | defines the style of the chain. |
| [ArkUI_SafeAreaEdge](#arkui_safeareaedge) | ArkUI_SafeAreaEdge | defines the enumerated value of the direction of the extended security zone. |
| [ArkUI_LayoutSafeAreaType](#arkui_layoutsafeareatype) | ArkUI_LayoutSafeAreaType | Define the types for expanding the safe area in layout. |
| [ArkUI_LayoutSafeAreaEdge](#arkui_layoutsafeareaedge) | ArkUI_LayoutSafeAreaEdge | Define the edges for expanding the safe area in layout. |
| [ArkUI_LocalizedAlignment](#arkui_localizedalignment) | ArkUI_LocalizedAlignment | Enumerates the localizedAlignment modes. |
| [ArkUI_LayoutPolicy](#arkui_layoutpolicy) | ArkUI_LayoutPolicy | Enumerates the LayoutPolicy. |
| [ArkUI_PixelRoundCalcPolicy](#arkui_pixelroundcalcpolicy) | ArkUI_PixelRoundCalcPolicy | Enumerates the PixelRoundPolicy. |

### Functions

| Name | Description |
| -- | -- |
| [ArkUI_GuidelineOption\* OH_ArkUI_GuidelineOption_Create(int32_t size)](#oh_arkui_guidelineoption_create) | Create auxiliary line information in the RelativeContaine container. |
| [void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption\* guideline)](#oh_arkui_guidelineoption_dispose) | Destroy auxiliary line information. |
| [void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption\* guideline, const char\* value, int32_t index)](#oh_arkui_guidelineoption_setid) | Set the Id of the auxiliary line. |
| [void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption\* guideline, ArkUI_Axis value, int32_t index)](#oh_arkui_guidelineoption_setdirection) | Set the direction of the auxiliary line. |
| [void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption\* guideline, float value, int32_t index)](#oh_arkui_guidelineoption_setpositionstart) | Set the distance from the left or top of the container. |
| [void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption\* guideline, float value, int32_t index)](#oh_arkui_guidelineoption_setpositionend) | Set the distance from the right or bottom of the container. |
| [const char\* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getid) | Get the Id of the auxiliary line. |
| [ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getdirection) | Get the direction of the auxiliary line. |
| [float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getpositionstart) | Get the distance from the left or top of the container. |
| [float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getpositionend) | Get the distance from the right side or bottom of the container. |
| [ArkUI_BarrierOption\* OH_ArkUI_BarrierOption_Create(int32_t size)](#oh_arkui_barrieroption_create) | creates barrier information within the RelativeContaine container. |
| [void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption\* barrierStyle)](#oh_arkui_barrieroption_dispose) | Destroy barrier information. |
| [void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption\* barrierStyle, const char\* value, int32_t index)](#oh_arkui_barrieroption_setid) | Set the Id of the barrier. |
| [void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption\* barrierStyle, ArkUI_BarrierDirection value, int32_t index)](#oh_arkui_barrieroption_setdirection) | Set the direction of the barrier. |
| [void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption\* barrierStyle, const char\* value, int32_t index)](#oh_arkui_barrieroption_setreferencedid) | Sets the dependent component of the barrier. |
| [const char\* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getid) | Get the Id of the barrier. |
| [ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getdirection) | Gets the direction of the barrier. |
| [const char\* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption\* barrierStyle, int32_t index, int32_t referencedIndex)](#oh_arkui_barrieroption_getreferencedid) | Get the dependent components of the barrier. |
| [int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getreferencedidsize) | Gets the number of dependent components of the barrier. |
| [ArkUI_AlignmentRuleOption\* OH_ArkUI_AlignmentRuleOption_Create()](#oh_arkui_alignmentruleoption_create) | creates alignment rule information for subcomponents in relative containers. |
| [void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_dispose) | Destroys the alignment rule information of subcomponents in relative containers. |
| [void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setstart) | Set the start alignment parameter. |
| [void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setend) | Set the end alignment parameter. |
| [void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setcenterhorizontal) | Set the parameters for horizontal center alignment. |
| [void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_settop) | Set the parameters for top alignment. |
| [void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_setbottom) | Set the bottom alignment parameters. |
| [void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_setcentervertical) | Set the parameters for vertical center alignment. |
| [void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption\* option, float horizontal)](#oh_arkui_alignmentruleoption_setbiashorizontal) | Sets the horizontal offset parameter of the component under the anchor point constraint. |
| [void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption\* option, float vertical)](#oh_arkui_alignmentruleoption_setbiasvertical) | Set the vertical offset parameter of the component under the anchor point constraint. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getstartid) | Get the Id of the start-aligned parameter. |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getstartalignment) | Gets the alignment of the start-aligned parameter. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getendid) | Get the end alignment parameter. |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getendalignment) | Get the end alignment parameter. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteridhorizontal) | Gets the parameters of horizontal center alignment. |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteralignmenthorizontal) | Gets the parameters of horizontal center alignment. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_gettopid) | Get the top-aligned parameters. |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_gettopalignment) | Get the top-aligned parameters. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbottomid) | Get the bottom alignment parameters. |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbottomalignment) | Get the bottom alignment parameters. |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteridvertical) | Gets the parameters of vertical center alignment. |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteralignmentvertical) | Gets the parameters of vertical center alignment. |
| [float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbiashorizontal) | Get the bias value in the horizontal direction. |
| [float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbiasvertical) | Get the bias value in the vertical direction. |
| [ArkUI_PositionEdges\* OH_ArkUI_PositionEdges_Create()](#oh_arkui_positionedges_create) | Create an edge object for position attribute. |
| [ArkUI_PositionEdges\* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges\* edges)](#oh_arkui_positionedges_copy) | Creates a deep copy of an edge object for position attribute. |
| [void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges\* edges)](#oh_arkui_positionedges_dispose) | Dispose an edge object for position attribute. |
| [void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_settop) | Sets the top edge of an edge object for position attribute. |
| [int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_gettop) | Gets the top edge of an edge object for position attribute. |
| [void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setleft) | Sets the left edge of an edge object for position attribute. |
| [int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getleft) | Gets the left edge of an edge object for position attribute. |
| [void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setbottom) | Sets the bottom edge of an edge object for position attribute. |
| [int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getbottom) | Gets the bottom edge of an edge object for position attribute. |
| [void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setright) | Sets the right edge of an edge object for position attribute. |
| [int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getright) | Gets the right edge of an edge object for position attribute. |
| [ArkUI_PixelRoundPolicy\* OH_ArkUI_PixelRoundPolicy_Create()](#oh_arkui_pixelroundpolicy_create) | Create a policy object for PixelRound attribute. |
| [void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy\* policy)](#oh_arkui_pixelroundpolicy_dispose) | Dispose a policy object for PixelRound attribute. |
| [void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_settop) | Sets the top edge of a policy object for PixelRound attribute. |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_gettop) | Gets the top edge of a policy object for PixelRound attribute. |
| [void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setstart) | Sets the start edge of a policy object for PixelRound attribute. |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getstart) | Gets the start edge of a policy object for PixelRound attribute. |
| [void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setbottom) | Sets the bottom edge of a policy object for PixelRound attribute. |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getbottom) | Gets the bottom edge of a policy object for PixelRound attribute. |
| [void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setend) | Sets the end edge of a policy object for PixelRound attribute. |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getend) | Gets the end edge of a policy object for PixelRound attribute. |

## Enum type description

### ArkUI_Alignment

```c
enum ArkUI_Alignment
```

**Description**

Enumerates the alignment modes.

<!--Device-enum ArkUI_Alignment--><!--Device-enum ArkUI_Alignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ALIGNMENT_TOP_START = 0 | Top start.<br><!--Device-ARKUI_ALIGNMENT_TOP_START = 0--><!--Device-ARKUI_ALIGNMENT_TOP_START = 0-End--> |
| ARKUI_ALIGNMENT_TOP | Top center.<br><!--Device-ARKUI_ALIGNMENT_TOP--><!--Device-ARKUI_ALIGNMENT_TOP-End--> |
| ARKUI_ALIGNMENT_TOP_END | Top end.<br><!--Device-ARKUI_ALIGNMENT_TOP_END--><!--Device-ARKUI_ALIGNMENT_TOP_END-End--> |
| ARKUI_ALIGNMENT_START | Vertically centered start.<br><!--Device-ARKUI_ALIGNMENT_START--><!--Device-ARKUI_ALIGNMENT_START-End--> |
| ARKUI_ALIGNMENT_CENTER | Horizontally and vertically centered.<br><!--Device-ARKUI_ALIGNMENT_CENTER--><!--Device-ARKUI_ALIGNMENT_CENTER-End--> |
| ARKUI_ALIGNMENT_END | Vertically centered end.<br><!--Device-ARKUI_ALIGNMENT_END--><!--Device-ARKUI_ALIGNMENT_END-End--> |
| ARKUI_ALIGNMENT_BOTTOM_START | Bottom start.<br><!--Device-ARKUI_ALIGNMENT_BOTTOM_START--><!--Device-ARKUI_ALIGNMENT_BOTTOM_START-End--> |
| ARKUI_ALIGNMENT_BOTTOM | Horizontally centered on the bottom.<br><!--Device-ARKUI_ALIGNMENT_BOTTOM--><!--Device-ARKUI_ALIGNMENT_BOTTOM-End--> |
| ARKUI_ALIGNMENT_BOTTOM_END | Bottom end.<br><!--Device-ARKUI_ALIGNMENT_BOTTOM_END--><!--Device-ARKUI_ALIGNMENT_BOTTOM_END-End--> |

### ArkUI_ItemAlignment

```c
enum ArkUI_ItemAlignment
```

**Description**

Enumerates the modes in which components are laid out along the cross axis of the container.

<!--Device-enum ArkUI_ItemAlignment--><!--Device-enum ArkUI_ItemAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_ITEM_ALIGNMENT_AUTO = 0 | The default configuration in the container is used.<br><!--Device-ARKUI_ITEM_ALIGNMENT_AUTO = 0--><!--Device-ARKUI_ITEM_ALIGNMENT_AUTO = 0-End--> |
| ARKUI_ITEM_ALIGNMENT_START | The items in the container are aligned with the cross-start edge.<br><!--Device-ARKUI_ITEM_ALIGNMENT_START--><!--Device-ARKUI_ITEM_ALIGNMENT_START-End--> |
| ARKUI_ITEM_ALIGNMENT_CENTER | The items in the container are centered along the cross axis.<br><!--Device-ARKUI_ITEM_ALIGNMENT_CENTER--><!--Device-ARKUI_ITEM_ALIGNMENT_CENTER-End--> |
| ARKUI_ITEM_ALIGNMENT_END | The items in the container are aligned with the cross-end edge.<br><!--Device-ARKUI_ITEM_ALIGNMENT_END--><!--Device-ARKUI_ITEM_ALIGNMENT_END-End--> |
| ARKUI_ITEM_ALIGNMENT_STRETCH | The items in the container are stretched and padded along the cross axis.<br><!--Device-ARKUI_ITEM_ALIGNMENT_STRETCH--><!--Device-ARKUI_ITEM_ALIGNMENT_STRETCH-End--> |
| ARKUI_ITEM_ALIGNMENT_BASELINE | The items in the container are aligned in such a manner that their text baselines are aligned along the cross axis.<br><!--Device-ARKUI_ITEM_ALIGNMENT_BASELINE--><!--Device-ARKUI_ITEM_ALIGNMENT_BASELINE-End--> |

### ArkUI_FlexAlignment

```c
enum ArkUI_FlexAlignment
```

**Description**

Enumerates the vertical alignment modes.

<!--Device-enum ArkUI_FlexAlignment--><!--Device-enum ArkUI_FlexAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_FLEX_ALIGNMENT_START = 1 | The child components are aligned with the start edge of the main axis.<br><!--Device-ARKUI_FLEX_ALIGNMENT_START = 1--><!--Device-ARKUI_FLEX_ALIGNMENT_START = 1-End--> |
| ARKUI_FLEX_ALIGNMENT_CENTER = 2 | The child components are aligned in the center of the main axis.<br><!--Device-ARKUI_FLEX_ALIGNMENT_CENTER = 2--><!--Device-ARKUI_FLEX_ALIGNMENT_CENTER = 2-End--> |
| ARKUI_FLEX_ALIGNMENT_END = 3 | The child components are aligned with the end edge of the main axis.<br><!--Device-ARKUI_FLEX_ALIGNMENT_END = 3--><!--Device-ARKUI_FLEX_ALIGNMENT_END = 3-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6 | The child components are evenly distributed along the main axis. The space between any two adjacent components is the same. The first component is aligned with the main-start, and the last component is aligned with the main-end.<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7 | The child components are evenly distributed along the main axis. The space between any two adjacent components is the same. The space between the first component and main-start, and that between the last component and cross-main are both half the size of the space between two adjacent components.<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8 | The child components are evenly distributed along the main axis. The space between the first component and main-start, the space between the last component and main-end, and the space between any two adjacent components are the same.<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8-End--> |

### ArkUI_FlexDirection

```c
enum ArkUI_FlexDirection
```

**Description**

Enumerates the directions of the main axis in the flex container.

<!--Device-enum ArkUI_FlexDirection--><!--Device-enum ArkUI_FlexDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_FLEX_DIRECTION_ROW = 0 | The child components are arranged in the same direction as the main axis runs along the rows.<br><!--Device-ARKUI_FLEX_DIRECTION_ROW = 0--><!--Device-ARKUI_FLEX_DIRECTION_ROW = 0-End--> |
| ARKUI_FLEX_DIRECTION_COLUMN | The child components are arranged in the same direction as the main axis runs down the columns.<br><!--Device-ARKUI_FLEX_DIRECTION_COLUMN--><!--Device-ARKUI_FLEX_DIRECTION_COLUMN-End--> |
| ARKUI_FLEX_DIRECTION_ROW_REVERSE | The child components are arranged opposite to the <b>ROW</b> direction.<br><!--Device-ARKUI_FLEX_DIRECTION_ROW_REVERSE--><!--Device-ARKUI_FLEX_DIRECTION_ROW_REVERSE-End--> |
| ARKUI_FLEX_DIRECTION_COLUMN_REVERSE | The child components are arranged opposite to the <b>COLUMN</b> direction.<br><!--Device-ARKUI_FLEX_DIRECTION_COLUMN_REVERSE--><!--Device-ARKUI_FLEX_DIRECTION_COLUMN_REVERSE-End--> |

### ArkUI_FlexWrap

```c
enum ArkUI_FlexWrap
```

**Description**

Defines whether the flex container has a single line or multiple lines.

<!--Device-enum ArkUI_FlexWrap--><!--Device-enum ArkUI_FlexWrap-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_FLEX_WRAP_NO_WRAP = 0 | The child components in the flex container are arranged in a single line, and they cannot overflow.<br><!--Device-ARKUI_FLEX_WRAP_NO_WRAP = 0--><!--Device-ARKUI_FLEX_WRAP_NO_WRAP = 0-End--> |
| ARKUI_FLEX_WRAP_WRAP | The child components in the flex container are arranged in multiple lines, and they may overflow.<br><!--Device-ARKUI_FLEX_WRAP_WRAP--><!--Device-ARKUI_FLEX_WRAP_WRAP-End--> |
| ARKUI_FLEX_WRAP_WRAP_REVERSE | The child components in the flex container are reversely arranged in multiple lines, and they may overflow.<br><!--Device-ARKUI_FLEX_WRAP_WRAP_REVERSE--><!--Device-ARKUI_FLEX_WRAP_WRAP_REVERSE-End--> |

### ArkUI_Direction

```c
enum ArkUI_Direction
```

**Description**

Enumerates the modes in which components are laid out along the main axis of the container.

<!--Device-enum ArkUI_Direction--><!--Device-enum ArkUI_Direction-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_DIRECTION_LTR = 0 | Components are arranged from left to right.<br><!--Device-ARKUI_DIRECTION_LTR = 0--><!--Device-ARKUI_DIRECTION_LTR = 0-End--> |
| ARKUI_DIRECTION_RTL | Components are arranged from right to left.<br><!--Device-ARKUI_DIRECTION_RTL--><!--Device-ARKUI_DIRECTION_RTL-End--> |
| ARKUI_DIRECTION_AUTO = 3 | The default layout direction is used.<br><!--Device-ARKUI_DIRECTION_AUTO = 3--><!--Device-ARKUI_DIRECTION_AUTO = 3-End--> |

### ArkUI_Axis

```c
enum ArkUI_Axis
```

**Description**

Enumerates the scroll directions for the <b><List></b> component.

<!--Device-enum ArkUI_Axis--><!--Device-enum ArkUI_Axis-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_AXIS_VERTICAL = 0 | Only vertical scrolling is supported.<br><!--Device-ARKUI_AXIS_VERTICAL = 0--><!--Device-ARKUI_AXIS_VERTICAL = 0-End--> |
| ARKUI_AXIS_HORIZONTAL | Only horizontal scrolling is supported.<br><!--Device-ARKUI_AXIS_HORIZONTAL--><!--Device-ARKUI_AXIS_HORIZONTAL-End--> |

### ArkUI_VerticalAlignment

```c
enum ArkUI_VerticalAlignment
```

**Description**

Enumerates the vertical alignment modes.

<!--Device-enum ArkUI_VerticalAlignment--><!--Device-enum ArkUI_VerticalAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_VERTICAL_ALIGNMENT_TOP = 0 | Top aligned.<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_TOP = 0--><!--Device-ARKUI_VERTICAL_ALIGNMENT_TOP = 0-End--> |
| ARKUI_VERTICAL_ALIGNMENT_CENTER | Center aligned. This is the default alignment mode.<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_CENTER--><!--Device-ARKUI_VERTICAL_ALIGNMENT_CENTER-End--> |
| ARKUI_VERTICAL_ALIGNMENT_BOTTOM | Bottom aligned.<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_BOTTOM--><!--Device-ARKUI_VERTICAL_ALIGNMENT_BOTTOM-End--> |

### ArkUI_HorizontalAlignment

```c
enum ArkUI_HorizontalAlignment
```

**Description**

Enumerates the alignment mode in the horizontal direction.

<!--Device-enum ArkUI_HorizontalAlignment--><!--Device-enum ArkUI_HorizontalAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_HORIZONTAL_ALIGNMENT_START = 0 | Aligned with the start edge in the same direction as the language in use.<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_START = 0--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_START = 0-End--> |
| ARKUI_HORIZONTAL_ALIGNMENT_CENTER | Center aligned. This is the default alignment mode.<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_CENTER--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_CENTER-End--> |
| ARKUI_HORIZONTAL_ALIGNMENT_END | Aligned with the end edge in the same direction as the language in use.<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_END--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_END-End--> |

### ArkUI_BarrierDirection

```c
enum ArkUI_BarrierDirection
```

**Description**

defines the direction of the barrier line.

<!--Device-enum ArkUI_BarrierDirection--><!--Device-enum ArkUI_BarrierDirection-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_BARRIER_DIRECTION_START = 0 | The barrier is the leftmost of all its referencedIds.<br><!--Device-ARKUI_BARRIER_DIRECTION_START = 0--><!--Device-ARKUI_BARRIER_DIRECTION_START = 0-End--> |
| ARKUI_BARRIER_DIRECTION_END | The barrier is on the rightmost side of all its referencedIds.<br><!--Device-ARKUI_BARRIER_DIRECTION_END--><!--Device-ARKUI_BARRIER_DIRECTION_END-End--> |
| ARKUI_BARRIER_DIRECTION_TOP | The barrier is at the top of all its referencedIds.<br><!--Device-ARKUI_BARRIER_DIRECTION_TOP--><!--Device-ARKUI_BARRIER_DIRECTION_TOP-End--> |
| ARKUI_BARRIER_DIRECTION_BOTTOM | The barrier is at the bottom of all its referencedIds.<br><!--Device-ARKUI_BARRIER_DIRECTION_BOTTOM--><!--Device-ARKUI_BARRIER_DIRECTION_BOTTOM-End--> |

### ArkUI_RelativeLayoutChainStyle

```c
enum ArkUI_RelativeLayoutChainStyle
```

**Description**

defines the style of the chain.

<!--Device-enum ArkUI_RelativeLayoutChainStyle--><!--Device-enum ArkUI_RelativeLayoutChainStyle-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0 | Components are evenly distributed among constraint anchor points.<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0-End--> |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE | Except for the first and last two sub-components, other components are evenly distributed between the constraint anchor points.<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE-End--> |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED | No gaps in subcomponents within the chain.<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED-End--> |

### ArkUI_SafeAreaEdge

```c
enum ArkUI_SafeAreaEdge
```

**Description**

defines the enumerated value of the direction of the extended security zone.

<!--Device-enum ArkUI_SafeAreaEdge--><!--Device-enum ArkUI_SafeAreaEdge-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

| Enum item | Description |
| -- | -- |
| ARKUI_SAFE_AREA_EDGE_TOP = 1 | Upper area.<br><!--Device-ARKUI_SAFE_AREA_EDGE_TOP = 1--><!--Device-ARKUI_SAFE_AREA_EDGE_TOP = 1-End--> |
| ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1 | Lower area.<br><!--Device-ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1--><!--Device-ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1-End--> |
| ARKUI_SAFE_AREA_EDGE_START = 1 << 2 | Front area.<br><!--Device-ARKUI_SAFE_AREA_EDGE_START = 1 << 2--><!--Device-ARKUI_SAFE_AREA_EDGE_START = 1 << 2-End--> |
| ARKUI_SAFE_AREA_EDGE_END = 1 << 3 | Tail area.<br><!--Device-ARKUI_SAFE_AREA_EDGE_END = 1 << 3--><!--Device-ARKUI_SAFE_AREA_EDGE_END = 1 << 3-End--> |

### ArkUI_LayoutSafeAreaType

```c
enum ArkUI_LayoutSafeAreaType
```

**Description**

Define the types for expanding the safe area in layout.

<!--Device-enum ArkUI_LayoutSafeAreaType--><!--Device-enum ArkUI_LayoutSafeAreaType-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

| Enum item | Description |
| -- | -- |
| ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1 | Default non-safe area of the system, including the status bar and navigation bar.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1-End--> |

### ArkUI_LayoutSafeAreaEdge

```c
enum ArkUI_LayoutSafeAreaEdge
```

**Description**

Define the edges for expanding the safe area in layout.

<!--Device-enum ArkUI_LayoutSafeAreaEdge--><!--Device-enum ArkUI_LayoutSafeAreaEdge-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

| Enum item | Description |
| -- | -- |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1 | Top edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1 | Bottom edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2 | Start edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3 | End edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM | Vertical edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END | Horizontal edge of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL | All edges of the safe area.<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL-End--> |

### ArkUI_LocalizedAlignment

```c
enum ArkUI_LocalizedAlignment
```

**Description**

Enumerates the localizedAlignment modes.

<!--Device-enum ArkUI_LocalizedAlignment--><!--Device-enum ArkUI_LocalizedAlignment-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 23

| Enum item | Description |
| -- | -- |
| ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0 | Top start.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_TOP | Top center.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_TOP_END | Top end.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_END-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_START | Vertically centered start.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_START--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_START-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_CENTER | Horizontally and vertically centered.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_CENTER--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_CENTER-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_END | Vertically centered end.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_END-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START | Bottom start.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM | Horizontally centered on the bottom.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END | Bottom end.<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END-End--> |

### ArkUI_LayoutPolicy

```c
enum ArkUI_LayoutPolicy
```

**Description**

Enumerates the LayoutPolicy.

<!--Device-enum ArkUI_LayoutPolicy--><!--Device-enum ArkUI_LayoutPolicy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

| Enum item | Description |
| -- | -- |
| ARKUI_LAYOUTPOLICY_MATCHPARENT = 0 | The component fills its parent, which means its size is as large as its parent<br><!--Device-ARKUI_LAYOUTPOLICY_MATCHPARENT = 0--><!--Device-ARKUI_LAYOUTPOLICY_MATCHPARENT = 0-End--> |
| ARKUI_LAYOUTPOLICY_WRAPCONTENT | The component fills its content, which means its size is as large as its children but it is constrained by its parent.<br><!--Device-ARKUI_LAYOUTPOLICY_WRAPCONTENT--><!--Device-ARKUI_LAYOUTPOLICY_WRAPCONTENT-End--> |
| ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE | The component fills its content which means its size is as large as its children.<br><!--Device-ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE--><!--Device-ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE-End--> |

### ArkUI_PixelRoundCalcPolicy

```c
enum ArkUI_PixelRoundCalcPolicy
```

**Description**

Enumerates the PixelRoundPolicy.

<!--Device-enum ArkUI_PixelRoundCalcPolicy--><!--Device-enum ArkUI_PixelRoundCalcPolicy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

| Enum item | Description |
| -- | -- |
| ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0 | No Force round the component boundary coordinates to integer pixel.<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0-End--> |
| ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL | Force ceil the component boundary coordinates to integer pixel.<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL-End--> |
| ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR | Force floor the component boundary coordinates to integer pixel.<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR-End--> |


## Function description

### OH_ArkUI_GuidelineOption_Create()

```c
ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)
```

**Description**

Create auxiliary line information in the RelativeContaine container.

<!--Device-ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)--><!--Device-ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t size | The number of auxiliary lines. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_GuidelineOption\* | auxiliary line information. |

### OH_ArkUI_GuidelineOption_Dispose()

```c
void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)
```

**Description**

Destroy auxiliary line information.

<!--Device-void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)--><!--Device-void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |

### OH_ArkUI_GuidelineOption_SetId()

```c
void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)
```

**Description**

Set the Id of the auxiliary line.

<!--Device-void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| const char\* value | id, must be unique and cannot have the same name as the component in the container. |
| int32_t index | auxiliary line index value. |

### OH_ArkUI_GuidelineOption_SetDirection()

```c
void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)
```

**Description**

Set the direction of the auxiliary line.

<!--Device-void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| [ArkUI_Axis](capi-layout-h.md#arkui_axis) value | direction. |
| int32_t index | auxiliary line index value. |

### OH_ArkUI_GuidelineOption_SetPositionStart()

```c
void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)
```

**Description**

Set the distance from the left or top of the container.

<!--Device-void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| float value | The distance from the left or top of the container. |
| int32_t index | auxiliary line index value. |

### OH_ArkUI_GuidelineOption_SetPositionEnd()

```c
void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)
```

**Description**

Set the distance from the right or bottom of the container.

<!--Device-void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| float value | The distance from the right side or bottom of the container. |
| int32_t index | auxiliary line index value. |

### OH_ArkUI_GuidelineOption_GetId()

```c
const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)
```

**Description**

Get the Id of the auxiliary line.

<!--Device-const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Id. |

### OH_ArkUI_GuidelineOption_GetDirection()

```c
ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)
```

**Description**

Get the direction of the auxiliary line.

<!--Device-ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Axis](capi-layout-h.md#arkui_axis) | direction. |

### OH_ArkUI_GuidelineOption_GetPositionStart()

```c
float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)
```

**Description**

Get the distance from the left or top of the container.

<!--Device-float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| float | The distance from the left or top of the container. |

### OH_ArkUI_GuidelineOption_GetPositionEnd()

```c
float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)
```

**Description**

Get the distance from the right side or bottom of the container.

<!--Device-float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| float | The distance from the right side or bottom of the container. |

### OH_ArkUI_BarrierOption_Create()

```c
ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)
```

**Description**

creates barrier information within the RelativeContaine container.

<!--Device-ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)--><!--Device-ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t size | Number of barriers. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_BarrierOption\* | barrier information. |

### OH_ArkUI_BarrierOption_Dispose()

```c
void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)
```

**Description**

Destroy barrier information.

<!--Device-void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)--><!--Device-void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | barrier information. |

### OH_ArkUI_BarrierOption_SetId()

```c
void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)
```

**Description**

Set the Id of the barrier.

<!--Device-void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | barrier information. |
| const char\* value | id, must be unique and cannot have the same name as the component in the container. |
| int32_t index | Barrier index value. |

### OH_ArkUI_BarrierOption_SetDirection()

```c
void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)
```

**Description**

Set the direction of the barrier.

<!--Device-void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | barrier information. |
| [ArkUI_BarrierDirection](capi-layout-h.md#arkui_barrierdirection) value | direction. |
| int32_t index | Barrier index value. |

### OH_ArkUI_BarrierOption_SetReferencedId()

```c
void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)
```

**Description**

Sets the dependent component of the barrier.

<!--Device-void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | barrier information. |
| const char\* value | The ID of the dependent component. |
| int32_t index | Barrier index value. |

### OH_ArkUI_BarrierOption_GetId()

```c
const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**Description**

Get the Id of the barrier.

<!--Device-const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The Id of the barrier. |

### OH_ArkUI_BarrierOption_GetDirection()

```c
ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**Description**

Gets the direction of the barrier.

<!--Device-ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_BarrierDirection](capi-layout-h.md#arkui_barrierdirection) | The direction of the barrier. |

### OH_ArkUI_BarrierOption_GetReferencedId()

```c
const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)
```

**Description**

Get the dependent components of the barrier.

<!--Device-const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)--><!--Device-const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | auxiliary line information. |
| int32_t index | auxiliary line index value. |
| int32_t referencedIndex | dependent component Id index value. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The barrier's dependent components. |

### OH_ArkUI_BarrierOption_GetReferencedIdSize()

```c
int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**Description**

Gets the number of dependent components of the barrier.

<!--Device-int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | auxiliary line information. |
| int32_t index | auxiliary line index value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | The number of dependent components of the barrier. |

### OH_ArkUI_AlignmentRuleOption_Create()

```c
ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()
```

**Description**

creates alignment rule information for subcomponents in relative containers.

<!--Device-ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()--><!--Device-ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* | Alignment rule information. |

### OH_ArkUI_AlignmentRuleOption_Dispose()

```c
void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)
```

**Description**

Destroys the alignment rule information of subcomponents in relative containers.

<!--Device-void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)--><!--Device-void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

### OH_ArkUI_AlignmentRuleOption_SetStart()

```c
void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**Description**

Set the start alignment parameter.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | Alignment relative to the anchor component. |

### OH_ArkUI_AlignmentRuleOption_SetEnd()

```c
void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**Description**

Set the end alignment parameter.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | Alignment relative to the anchor component. |

### OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal()

```c
void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**Description**

Set the parameters for horizontal center alignment.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | Alignment relative to anchor component |

### OH_ArkUI_AlignmentRuleOption_SetTop()

```c
void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**Description**

Set the parameters for top alignment.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | Alignment relative to anchor component |

### OH_ArkUI_AlignmentRuleOption_SetBottom()

```c
void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**Description**

Set the bottom alignment parameters.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | Alignment relative to anchor component |

### OH_ArkUI_AlignmentRuleOption_SetCenterVertical()

```c
void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**Description**

Set the parameters for vertical center alignment.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| const char\* id | The id value of the anchor component. |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | Alignment relative to the anchor component. |

### OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal()

```c
void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)
```

**Description**

Sets the horizontal offset parameter of the component under the anchor point constraint.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| float horizontal | bias value in the horizontal direction. |

### OH_ArkUI_AlignmentRuleOption_SetBiasVertical()

```c
void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)
```

**Description**

Set the vertical offset parameter of the component under the anchor point constraint.

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |
| float vertical | bias value in the vertical direction. |

### OH_ArkUI_AlignmentRuleOption_GetStartId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the Id of the start-aligned parameter.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The id value of the anchor component. |

### OH_ArkUI_AlignmentRuleOption_GetStartAlignment()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)
```

**Description**

Gets the alignment of the start-aligned parameter.

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | The alignment of the parameters. |

### OH_ArkUI_AlignmentRuleOption_GetEndId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the end alignment parameter.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | End-aligned parameter id. |

### OH_ArkUI_AlignmentRuleOption_GetEndAlignment()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the end alignment parameter.

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | The alignment of the end-aligned parameter. |

### OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)
```

**Description**

Gets the parameters of horizontal center alignment.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The id of the parameter of horizontal center alignment. |

### OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)
```

**Description**

Gets the parameters of horizontal center alignment.

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | The alignment of the horizontally centered alignment parameter. |

### OH_ArkUI_AlignmentRuleOption_GetTopId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the top-aligned parameters.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Top aligned parameter id. |

### OH_ArkUI_AlignmentRuleOption_GetTopAlignment()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the top-aligned parameters.

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | The alignment of the top-aligned parameter. |

### OH_ArkUI_AlignmentRuleOption_GetBottomId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the bottom alignment parameters.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The id of the bottom-aligned parameter. |

### OH_ArkUI_AlignmentRuleOption_GetBottomAlignment()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the bottom alignment parameters.

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | The alignment of the bottom-aligned parameter. |

### OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)
```

**Description**

Gets the parameters of vertical center alignment.

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | The id of the vertical center alignment parameter. |

### OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)
```

**Description**

Gets the parameters of vertical center alignment.

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | The alignment of the vertical center alignment parameter. |

### OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal()

```c
float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the bias value in the horizontal direction.

<!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| float | The bias value in the horizontal direction. |

### OH_ArkUI_AlignmentRuleOption_GetBiasVertical()

```c
float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)
```

**Description**

Get the bias value in the vertical direction.

<!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | Alignment rule information of subcomponents in the relative container. |

**Returns**:

| Type | Description |
| -- | -- |
| float | bias value in vertical direction. |

### OH_ArkUI_PositionEdges_Create()

```c
ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()
```

**Description**

Create an edge object for position attribute.

<!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()--><!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_PositionEdges\*](capi-arkui-nativemodule-arkui-positionedges.md) | A pointer to the edge object. |

### OH_ArkUI_PositionEdges_Copy()

```c
ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)
```

**Description**

Creates a deep copy of an edge object for position attribute.

<!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)--><!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | A pointer to an edge object. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_PositionEdges\*](capi-arkui-nativemodule-arkui-positionedges.md) | A pointer to the new edge object. |

### OH_ArkUI_PositionEdges_Dispose()

```c
void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)
```

**Description**

Dispose an edge object for position attribute.

<!--Device-void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)--><!--Device-void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object to be disposed. |

### OH_ArkUI_PositionEdges_SetTop()

```c
void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)
```

**Description**

Sets the top edge of an edge object for position attribute.

<!--Device-void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float value | The distance of top edge to the corresponding edge of parent container, in vp. |

### OH_ArkUI_PositionEdges_GetTop()

```c
int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)
```

**Description**

Gets the top edge of an edge object for position attribute.

<!--Device-int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float\* value | The distance of top edge to the corresponding edge of parent container, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PositionEdges_SetLeft()

```c
void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)
```

**Description**

Sets the left edge of an edge object for position attribute.

<!--Device-void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float value | The distance of left edge to the corresponding edge of parent container, in vp. |

### OH_ArkUI_PositionEdges_GetLeft()

```c
int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)
```

**Description**

Gets the left edge of an edge object for position attribute.

<!--Device-int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float\* value | The distance of left edge to the corresponding edge of parent container, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PositionEdges_SetBottom()

```c
void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)
```

**Description**

Sets the bottom edge of an edge object for position attribute.

<!--Device-void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float value | The distance of bottom edge to the corresponding edge of parent container, in vp. |

### OH_ArkUI_PositionEdges_GetBottom()

```c
int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)
```

**Description**

Gets the bottom edge of an edge object for position attribute.

<!--Device-int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float\* value | The distance of bottom edge to the corresponding edge of parent container, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PositionEdges_SetRight()

```c
void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)
```

**Description**

Sets the right edge of an edge object for position attribute.

<!--Device-void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float value | The distance of right edge to the corresponding edge of parent container, in vp. |

### OH_ArkUI_PositionEdges_GetRight()

```c
int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)
```

**Description**

Gets the right edge of an edge object for position attribute.

<!--Device-int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | Pointer to the edge object. |
| float\* value | The distance of right edge to the corresponding edge of parent container, in vp. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PixelRoundPolicy_Create()

```c
ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()
```

**Description**

Create a policy object for PixelRound attribute.

<!--Device-ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()--><!--Device-ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy\*](capi-arkui-nativemodule-arkui-pixelroundpolicy.md) | A pointer to the policy object. |

### OH_ArkUI_PixelRoundPolicy_Dispose()

```c
void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)
```

**Description**

Dispose a policy object for PixelRound attribute.

<!--Device-void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)--><!--Device-void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object to be disposed. |

### OH_ArkUI_PixelRoundPolicy_SetTop()

```c
void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**Description**

Sets the top edge of a policy object for PixelRound attribute.

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | The CalcPolicy of top edge. |

### OH_ArkUI_PixelRoundPolicy_GetTop()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**Description**

Gets the top edge of a policy object for PixelRound attribute.

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | The CalcPolicy of top edge. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PixelRoundPolicy_SetStart()

```c
void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**Description**

Sets the start edge of a policy object for PixelRound attribute.

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | The CalcPolicy of start edge. |

### OH_ArkUI_PixelRoundPolicy_GetStart()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**Description**

Gets the start edge of a policy object for PixelRound attribute.

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | The CalcPolicy of start edge. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PixelRoundPolicy_SetBottom()

```c
void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**Description**

Sets the bottom edge of a policy object for PixelRound attribute.

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | The CalcPolicy of bottom edge. |

### OH_ArkUI_PixelRoundPolicy_GetBottom()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**Description**

Gets the bottom edge of a policy object for PixelRound attribute.

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | The CalcPolicy of bottom edge. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |

### OH_ArkUI_PixelRoundPolicy_SetEnd()

```c
void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**Description**

Sets the end edge of a policy object for PixelRound attribute.

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | The CalcPolicy of end edge. |

### OH_ArkUI_PixelRoundPolicy_GetEnd()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**Description**

Gets the end edge of a policy object for PixelRound attribute.

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | Pointer to the policy object. |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | The CalcPolicy of end edge. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Returns the result code. Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if the parameter is invalid. |


