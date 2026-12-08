# layout.h

## 概述

定义布局相关的枚举和接口。

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md) | ArkUI_PixelRoundPolicy | 定义组件的像素取整策略结构体。 |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md) | ArkUI_PositionEdges | 相对容器内容区边界的位置参数。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [ArkUI_Alignment](#arkui_alignment) | ArkUI_Alignment | 定义布局对齐枚举值。 |
| [ArkUI_ItemAlignment](#arkui_itemalignment) | ArkUI_ItemAlignment | 设置子组件在父容器交叉轴的对齐格式枚举值。 |
| [ArkUI_FlexAlignment](#arkui_flexalignment) | ArkUI_FlexAlignment | 定义垂直方向对齐方式。 |
| [ArkUI_FlexDirection](#arkui_flexdirection) | ArkUI_FlexDirection | 定义Flex容器的主轴方向。 |
| [ArkUI_FlexWrap](#arkui_flexwrap) | ArkUI_FlexWrap | 定义Flex行列布局模式。 |
| [ArkUI_Direction](#arkui_direction) | ArkUI_Direction | 设置容器元素内主轴方向上的布局枚举值。 |
| [ArkUI_Axis](#arkui_axis) | ArkUI_Axis | 定义方向或List组件排列方向枚举值。 |
| [ArkUI_VerticalAlignment](#arkui_verticalalignment) | ArkUI_VerticalAlignment | 定义垂直对齐方式。 |
| [ArkUI_HorizontalAlignment](#arkui_horizontalalignment) | ArkUI_HorizontalAlignment | 定义语言方向对齐方式。 |
| [ArkUI_BarrierDirection](#arkui_barrierdirection) | ArkUI_BarrierDirection | 定义屏障线的方向。 |
| [ArkUI_RelativeLayoutChainStyle](#arkui_relativelayoutchainstyle) | ArkUI_RelativeLayoutChainStyle | 定义链的风格。 |
| [ArkUI_SafeAreaEdge](#arkui_safeareaedge) | ArkUI_SafeAreaEdge | 定义扩展安全区域的方向的枚举值。 |
| [ArkUI_LayoutSafeAreaType](#arkui_layoutsafeareatype) | ArkUI_LayoutSafeAreaType | 定义扩展安全区域的枚举值。 |
| [ArkUI_LayoutSafeAreaEdge](#arkui_layoutsafeareaedge) | ArkUI_LayoutSafeAreaEdge | 定义扩展安全区域的方向的枚举值。 |
| [ArkUI_LocalizedAlignment](#arkui_localizedalignment) | ArkUI_LocalizedAlignment | 定义Stack容器中子组件的对齐规则。 |
| [ArkUI_LayoutPolicy](#arkui_layoutpolicy) | ArkUI_LayoutPolicy | 布局策略枚举。 |
| [ArkUI_PixelRoundCalcPolicy](#arkui_pixelroundcalcpolicy) | ArkUI_PixelRoundCalcPolicy | 定义像素取整计算策略枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_GuidelineOption\* OH_ArkUI_GuidelineOption_Create(int32_t size)](#oh_arkui_guidelineoption_create) | 创建RelativeContainer容器内的辅助线信息。 |
| [void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption\* guideline)](#oh_arkui_guidelineoption_dispose) | 销毁辅助线信息。 |
| [void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption\* guideline, const char\* value, int32_t index)](#oh_arkui_guidelineoption_setid) | 设置辅助线的Id。 |
| [void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption\* guideline, ArkUI_Axis value, int32_t index)](#oh_arkui_guidelineoption_setdirection) | 设置辅助线的方向。 |
| [void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption\* guideline, float value, int32_t index)](#oh_arkui_guidelineoption_setpositionstart) | 设置距离容器左侧或者顶部的距离。 |
| [void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption\* guideline, float value, int32_t index)](#oh_arkui_guidelineoption_setpositionend) | 设置距离容器右侧或者底部的距离。 |
| [const char\* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getid) | 获取辅助线的Id。 |
| [ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getdirection) | 获取辅助线的方向。 |
| [float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getpositionstart) | 获取辅助线距离容器左侧或者顶部的距离。 |
| [float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption\* guideline, int32_t index)](#oh_arkui_guidelineoption_getpositionend) | 获取辅助线距离容器右侧或者底部的距离。 |
| [ArkUI_BarrierOption\* OH_ArkUI_BarrierOption_Create(int32_t size)](#oh_arkui_barrieroption_create) | 创建RelativeContainer容器内的屏障信息。 |
| [void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption\* barrierStyle)](#oh_arkui_barrieroption_dispose) | 销毁屏障信息。 |
| [void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption\* barrierStyle, const char\* value, int32_t index)](#oh_arkui_barrieroption_setid) | 设置屏障的Id。 |
| [void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption\* barrierStyle, ArkUI_BarrierDirection value, int32_t index)](#oh_arkui_barrieroption_setdirection) | 设置屏障的方向。 |
| [void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption\* barrierStyle, const char\* value, int32_t index)](#oh_arkui_barrieroption_setreferencedid) | 设置屏障的依赖的组件。 |
| [const char\* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getid) | 获取屏障的Id。 |
| [ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getdirection) | 获取屏障的方向。 |
| [const char\* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption\* barrierStyle, int32_t index, int32_t referencedIndex)](#oh_arkui_barrieroption_getreferencedid) | 获取屏障的依赖的组件。 |
| [int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption\* barrierStyle, int32_t index)](#oh_arkui_barrieroption_getreferencedidsize) | 获取屏障的依赖的组件的个数。 |
| [ArkUI_AlignmentRuleOption\* OH_ArkUI_AlignmentRuleOption_Create()](#oh_arkui_alignmentruleoption_create) | 创建相对容器中子组件的对齐规则信息。 |
| [void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_dispose) | 销毁相对容器中子组件的对齐规则信息。 |
| [void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setstart) | 设置相对布局的左对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setend) | 设置相对布局的右对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_HorizontalAlignment alignment)](#oh_arkui_alignmentruleoption_setcenterhorizontal) | 设置相对布局的横向居中对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_settop) | 设置相对布局的顶部对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_setbottom) | 设置相对布局的底部对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption\* option, const char\* id, ArkUI_VerticalAlignment alignment)](#oh_arkui_alignmentruleoption_setcentervertical) | 设置相对布局的纵向居中对齐方式。 |
| [void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption\* option, float horizontal)](#oh_arkui_alignmentruleoption_setbiashorizontal) | 设置组件在锚点约束下的水平方向上偏移参数。 |
| [void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption\* option, float vertical)](#oh_arkui_alignmentruleoption_setbiasvertical) | 设置组件在锚点约束下的垂直方向上偏移参数。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getstartid) | 获取左对齐参数的Id。 |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getstartalignment) | 获取左对齐参数的对齐方式。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getendid) | 获取右对齐参数。 |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getendalignment) | 获取右对齐参数。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteridhorizontal) | 获取横向居中对齐方式的参数。 |
| [ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteralignmenthorizontal) | 获取横向居中对齐方式的参数。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_gettopid) | 获取顶部对齐的参数。 |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_gettopalignment) | 获取顶部对齐的参数。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbottomid) | 获取底部对齐的参数。 |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbottomalignment) | 获取底部对齐的参数。 |
| [const char\* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteridvertical) | 获取纵向居中对齐方式的参数。 |
| [ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getcenteralignmentvertical) | 获取纵向居中对齐方式的参数。 |
| [float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbiashorizontal) | 获取水平方向上的bias值。 |
| [float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption\* option)](#oh_arkui_alignmentruleoption_getbiasvertical) | 获取垂直方向上的bias值。 |
| [ArkUI_PositionEdges\* OH_ArkUI_PositionEdges_Create()](#oh_arkui_positionedges_create) | 创建PositionEdges属性对象。 |
| [ArkUI_PositionEdges\* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges\* edges)](#oh_arkui_positionedges_copy) | 深拷贝PositionEdges属性对象。 |
| [void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges\* edges)](#oh_arkui_positionedges_dispose) | 销毁PositionEdges属性对象。 |
| [void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_settop) | 设置PositionEdges属性对象的上方向值。 |
| [int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_gettop) | 获取PositionEdges属性对象的上方向值。 |
| [void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setleft) | 设置PositionEdges属性对象的左方向值。 |
| [int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getleft) | 获取PositionEdges属性对象的左方向值。 |
| [void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setbottom) | 设置PositionEdges属性对象的下方向值。 |
| [int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getbottom) | 获取PositionEdges属性对象的下方向值。 |
| [void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges\* edges, float value)](#oh_arkui_positionedges_setright) | 设置PositionEdges属性对象的右方向值。 |
| [int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges\* edges, float\* value)](#oh_arkui_positionedges_getright) | 获取PositionEdges属性对象的右方向值。 |
| [ArkUI_PixelRoundPolicy\* OH_ArkUI_PixelRoundPolicy_Create()](#oh_arkui_pixelroundpolicy_create) | 创建PixelRoundPolicy属性对象。 |
| [void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy\* policy)](#oh_arkui_pixelroundpolicy_dispose) | 释放PixelRoundPolicy属性对象。 |
| [void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_settop) | 设置PixelRoundPolicy属性对象的上部方向值。 |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_gettop) | 获取PixelRoundPolicy属性对象的上部方向值。 |
| [void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setstart) | 设置PixelRoundPolicy属性对象的前部方向值。 |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getstart) | 获取PixelRoundPolicy属性对象的前部方向值。 |
| [void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setbottom) | 设置PixelRoundPolicy属性对象的下部方向值。 |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getbottom) | 获取PixelRoundPolicy属性对象的下部方向值。 |
| [void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy value)](#oh_arkui_pixelroundpolicy_setend) | 设置PixelRoundPolicy属性对象的尾部方向值。 |
| [int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy\* policy, ArkUI_PixelRoundCalcPolicy\* value)](#oh_arkui_pixelroundpolicy_getend) | 获取PixelRoundPolicy属性对象的尾部方向值。 |

## 枚举类型说明

### ArkUI_Alignment

```c
enum ArkUI_Alignment
```

**描述：**

定义布局对齐枚举值。

<!--Device-enum ArkUI_Alignment--><!--Device-enum ArkUI_Alignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_ALIGNMENT_TOP_START = 0 | 顶部起始，该值为默认值。<br><!--Device-ARKUI_ALIGNMENT_TOP_START = 0--><!--Device-ARKUI_ALIGNMENT_TOP_START = 0-End--> |
| ARKUI_ALIGNMENT_TOP | 顶部居中。<br><!--Device-ARKUI_ALIGNMENT_TOP--><!--Device-ARKUI_ALIGNMENT_TOP-End--> |
| ARKUI_ALIGNMENT_TOP_END | 顶部尾端。<br><!--Device-ARKUI_ALIGNMENT_TOP_END--><!--Device-ARKUI_ALIGNMENT_TOP_END-End--> |
| ARKUI_ALIGNMENT_START | 起始端纵向居中。<br><!--Device-ARKUI_ALIGNMENT_START--><!--Device-ARKUI_ALIGNMENT_START-End--> |
| ARKUI_ALIGNMENT_CENTER | 横向和纵向居中。<br><!--Device-ARKUI_ALIGNMENT_CENTER--><!--Device-ARKUI_ALIGNMENT_CENTER-End--> |
| ARKUI_ALIGNMENT_END | 尾端纵向居中。<br><!--Device-ARKUI_ALIGNMENT_END--><!--Device-ARKUI_ALIGNMENT_END-End--> |
| ARKUI_ALIGNMENT_BOTTOM_START | 底部起始端。<br><!--Device-ARKUI_ALIGNMENT_BOTTOM_START--><!--Device-ARKUI_ALIGNMENT_BOTTOM_START-End--> |
| ARKUI_ALIGNMENT_BOTTOM | 底部横向居中。<br><!--Device-ARKUI_ALIGNMENT_BOTTOM--><!--Device-ARKUI_ALIGNMENT_BOTTOM-End--> |
| ARKUI_ALIGNMENT_BOTTOM_END | 底部尾端。<br><!--Device-ARKUI_ALIGNMENT_BOTTOM_END--><!--Device-ARKUI_ALIGNMENT_BOTTOM_END-End--> |

### ArkUI_ItemAlignment

```c
enum ArkUI_ItemAlignment
```

**描述：**

设置子组件在父容器交叉轴的对齐格式枚举值。

<!--Device-enum ArkUI_ItemAlignment--><!--Device-enum ArkUI_ItemAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_ITEM_ALIGNMENT_AUTO = 0 | 使用Flex容器中默认配置，该值为默认值。<br><!--Device-ARKUI_ITEM_ALIGNMENT_AUTO = 0--><!--Device-ARKUI_ITEM_ALIGNMENT_AUTO = 0-End--> |
| ARKUI_ITEM_ALIGNMENT_START | 元素在Flex容器中，交叉轴方向首部对齐。<br><!--Device-ARKUI_ITEM_ALIGNMENT_START--><!--Device-ARKUI_ITEM_ALIGNMENT_START-End--> |
| ARKUI_ITEM_ALIGNMENT_CENTER | 元素在Flex容器中，交叉轴方向居中对齐。<br><!--Device-ARKUI_ITEM_ALIGNMENT_CENTER--><!--Device-ARKUI_ITEM_ALIGNMENT_CENTER-End--> |
| ARKUI_ITEM_ALIGNMENT_END | 元素在Flex容器中，交叉轴方向底部对齐。<br><!--Device-ARKUI_ITEM_ALIGNMENT_END--><!--Device-ARKUI_ITEM_ALIGNMENT_END-End--> |
| ARKUI_ITEM_ALIGNMENT_STRETCH | 元素在Flex容器中，交叉轴方向拉伸填充。<br><!--Device-ARKUI_ITEM_ALIGNMENT_STRETCH--><!--Device-ARKUI_ITEM_ALIGNMENT_STRETCH-End--> |
| ARKUI_ITEM_ALIGNMENT_BASELINE | 元素在Flex容器中，交叉轴方向文本基线对齐。<br><!--Device-ARKUI_ITEM_ALIGNMENT_BASELINE--><!--Device-ARKUI_ITEM_ALIGNMENT_BASELINE-End--> |

### ArkUI_FlexAlignment

```c
enum ArkUI_FlexAlignment
```

**描述：**

定义垂直方向对齐方式。

<!--Device-enum ArkUI_FlexAlignment--><!--Device-enum ArkUI_FlexAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FLEX_ALIGNMENT_START = 1 | 主轴方向首端对齐，该值为默认值。<br><!--Device-ARKUI_FLEX_ALIGNMENT_START = 1--><!--Device-ARKUI_FLEX_ALIGNMENT_START = 1-End--> |
| ARKUI_FLEX_ALIGNMENT_CENTER = 2 | 主轴方向中心对齐。<br><!--Device-ARKUI_FLEX_ALIGNMENT_CENTER = 2--><!--Device-ARKUI_FLEX_ALIGNMENT_CENTER = 2-End--> |
| ARKUI_FLEX_ALIGNMENT_END = 3 | 主轴方向尾部对齐。<br><!--Device-ARKUI_FLEX_ALIGNMENT_END = 3--><!--Device-ARKUI_FLEX_ALIGNMENT_END = 3-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6 | Flex主轴方向均匀分配弹性元素，相邻元素之间距离相同，第一个元素行首对齐，最后的元素行尾对齐。<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_BETWEEN = 6-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7 | Flex主轴方向均匀分配弹性元素，相邻元素之间距离相同，第一个元素到行首的距离是相邻元素间距离的一半。<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_AROUND = 7-End--> |
| ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8 | Flex主轴方向均匀分配弹性元素，相邻元素之间距离、第一个元素到行首的距离和最后的元素到行尾的距离均相等。<br><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8--><!--Device-ARKUI_FLEX_ALIGNMENT_SPACE_EVENLY = 8-End--> |

### ArkUI_FlexDirection

```c
enum ArkUI_FlexDirection
```

**描述：**

定义Flex容器的主轴方向。

<!--Device-enum ArkUI_FlexDirection--><!--Device-enum ArkUI_FlexDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FLEX_DIRECTION_ROW = 0 | 主轴与行方向一致，该值为默认值。<br><!--Device-ARKUI_FLEX_DIRECTION_ROW = 0--><!--Device-ARKUI_FLEX_DIRECTION_ROW = 0-End--> |
| ARKUI_FLEX_DIRECTION_COLUMN | 主轴与列方向一致。<br><!--Device-ARKUI_FLEX_DIRECTION_COLUMN--><!--Device-ARKUI_FLEX_DIRECTION_COLUMN-End--> |
| ARKUI_FLEX_DIRECTION_ROW_REVERSE | 主轴与行方向相反。<br><!--Device-ARKUI_FLEX_DIRECTION_ROW_REVERSE--><!--Device-ARKUI_FLEX_DIRECTION_ROW_REVERSE-End--> |
| ARKUI_FLEX_DIRECTION_COLUMN_REVERSE | 主轴与列方向相反。<br><!--Device-ARKUI_FLEX_DIRECTION_COLUMN_REVERSE--><!--Device-ARKUI_FLEX_DIRECTION_COLUMN_REVERSE-End--> |

### ArkUI_FlexWrap

```c
enum ArkUI_FlexWrap
```

**描述：**

定义Flex行列布局模式。

<!--Device-enum ArkUI_FlexWrap--><!--Device-enum ArkUI_FlexWrap-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_FLEX_WRAP_NO_WRAP = 0 | 单行/单列布局，子项不能超出容器，该值为默认值。<br><!--Device-ARKUI_FLEX_WRAP_NO_WRAP = 0--><!--Device-ARKUI_FLEX_WRAP_NO_WRAP = 0-End--> |
| ARKUI_FLEX_WRAP_WRAP | 多行/多列布局，子项允许超出容器。<br><!--Device-ARKUI_FLEX_WRAP_WRAP--><!--Device-ARKUI_FLEX_WRAP_WRAP-End--> |
| ARKUI_FLEX_WRAP_WRAP_REVERSE | 反向多行/多列布局，子项允许超出容器。<br><!--Device-ARKUI_FLEX_WRAP_WRAP_REVERSE--><!--Device-ARKUI_FLEX_WRAP_WRAP_REVERSE-End--> |

### ArkUI_Direction

```c
enum ArkUI_Direction
```

**描述：**

设置容器元素内主轴方向上的布局枚举值。

<!--Device-enum ArkUI_Direction--><!--Device-enum ArkUI_Direction-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_DIRECTION_LTR = 0 | 元素从左到右布局，该值为默认值。<br><!--Device-ARKUI_DIRECTION_LTR = 0--><!--Device-ARKUI_DIRECTION_LTR = 0-End--> |
| ARKUI_DIRECTION_RTL | 元素从右到左布局。<br><!--Device-ARKUI_DIRECTION_RTL--><!--Device-ARKUI_DIRECTION_RTL-End--> |
| ARKUI_DIRECTION_AUTO = 3 | 使用系统布局方向。<br><!--Device-ARKUI_DIRECTION_AUTO = 3--><!--Device-ARKUI_DIRECTION_AUTO = 3-End--> |

### ArkUI_Axis

```c
enum ArkUI_Axis
```

**描述：**

定义方向或List组件排列方向枚举值。

<!--Device-enum ArkUI_Axis--><!--Device-enum ArkUI_Axis-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_AXIS_VERTICAL = 0 | 竖直方向，或者仅支持竖直方向滚动，该值为默认值。<br><!--Device-ARKUI_AXIS_VERTICAL = 0--><!--Device-ARKUI_AXIS_VERTICAL = 0-End--> |
| ARKUI_AXIS_HORIZONTAL | 水平方向，或者仅支持水平方向滚动。<br><!--Device-ARKUI_AXIS_HORIZONTAL--><!--Device-ARKUI_AXIS_HORIZONTAL-End--> |

### ArkUI_VerticalAlignment

```c
enum ArkUI_VerticalAlignment
```

**描述：**

定义垂直对齐方式。

<!--Device-enum ArkUI_VerticalAlignment--><!--Device-enum ArkUI_VerticalAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_VERTICAL_ALIGNMENT_TOP = 0 | 顶部对齐。<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_TOP = 0--><!--Device-ARKUI_VERTICAL_ALIGNMENT_TOP = 0-End--> |
| ARKUI_VERTICAL_ALIGNMENT_CENTER | 居中对齐，默认对齐方式。<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_CENTER--><!--Device-ARKUI_VERTICAL_ALIGNMENT_CENTER-End--> |
| ARKUI_VERTICAL_ALIGNMENT_BOTTOM | 底部对齐。<br><!--Device-ARKUI_VERTICAL_ALIGNMENT_BOTTOM--><!--Device-ARKUI_VERTICAL_ALIGNMENT_BOTTOM-End--> |

### ArkUI_HorizontalAlignment

```c
enum ArkUI_HorizontalAlignment
```

**描述：**

定义语言方向对齐方式。

<!--Device-enum ArkUI_HorizontalAlignment--><!--Device-enum ArkUI_HorizontalAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_HORIZONTAL_ALIGNMENT_START = 0 | 按照语言方向起始端对齐。<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_START = 0--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_START = 0-End--> |
| ARKUI_HORIZONTAL_ALIGNMENT_CENTER | 居中对齐，默认对齐方式。<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_CENTER--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_CENTER-End--> |
| ARKUI_HORIZONTAL_ALIGNMENT_END | 按照语言方向末端对齐。<br><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_END--><!--Device-ARKUI_HORIZONTAL_ALIGNMENT_END-End--> |

### ArkUI_BarrierDirection

```c
enum ArkUI_BarrierDirection
```

**描述：**

定义屏障线的方向。

<!--Device-enum ArkUI_BarrierDirection--><!--Device-enum ArkUI_BarrierDirection-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_BARRIER_DIRECTION_START = 0 | 屏障在其所有referencedId的最左侧。<br><!--Device-ARKUI_BARRIER_DIRECTION_START = 0--><!--Device-ARKUI_BARRIER_DIRECTION_START = 0-End--> |
| ARKUI_BARRIER_DIRECTION_END | 屏障在其所有referencedId的最右侧。<br><!--Device-ARKUI_BARRIER_DIRECTION_END--><!--Device-ARKUI_BARRIER_DIRECTION_END-End--> |
| ARKUI_BARRIER_DIRECTION_TOP | 屏障在其所有referencedId的最上方。<br><!--Device-ARKUI_BARRIER_DIRECTION_TOP--><!--Device-ARKUI_BARRIER_DIRECTION_TOP-End--> |
| ARKUI_BARRIER_DIRECTION_BOTTOM | 屏障在其所有referencedId的最下方。<br><!--Device-ARKUI_BARRIER_DIRECTION_BOTTOM--><!--Device-ARKUI_BARRIER_DIRECTION_BOTTOM-End--> |

### ArkUI_RelativeLayoutChainStyle

```c
enum ArkUI_RelativeLayoutChainStyle
```

**描述：**

定义链的风格。

<!--Device-enum ArkUI_RelativeLayoutChainStyle--><!--Device-enum ArkUI_RelativeLayoutChainStyle-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0 | 组件在约束锚点间均匀分布，该值为默认值。<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD = 0-End--> |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE | 除首尾2个子组件的其他组件在约束锚点间均匀分布。<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_SPREAD_INSIDE-End--> |
| ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED | 链内子组件无间隙。<br><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED--><!--Device-ARKUI_RELATIVE_LAYOUT_CHAIN_STYLE_PACKED-End--> |

### ArkUI_SafeAreaEdge

```c
enum ArkUI_SafeAreaEdge
```

**描述：**

定义扩展安全区域的方向的枚举值。

<!--Device-enum ArkUI_SafeAreaEdge--><!--Device-enum ArkUI_SafeAreaEdge-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_SAFE_AREA_EDGE_TOP = 1 | 上方区域，该值为默认值。<br><!--Device-ARKUI_SAFE_AREA_EDGE_TOP = 1--><!--Device-ARKUI_SAFE_AREA_EDGE_TOP = 1-End--> |
| ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1 | 下方区域。<br><!--Device-ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1--><!--Device-ARKUI_SAFE_AREA_EDGE_BOTTOM = 1 << 1-End--> |
| ARKUI_SAFE_AREA_EDGE_START = 1 << 2 | 前部区域。<br><!--Device-ARKUI_SAFE_AREA_EDGE_START = 1 << 2--><!--Device-ARKUI_SAFE_AREA_EDGE_START = 1 << 2-End--> |
| ARKUI_SAFE_AREA_EDGE_END = 1 << 3 | 尾部区域。<br><!--Device-ARKUI_SAFE_AREA_EDGE_END = 1 << 3--><!--Device-ARKUI_SAFE_AREA_EDGE_END = 1 << 3-End--> |

### ArkUI_LayoutSafeAreaType

```c
enum ArkUI_LayoutSafeAreaType
```

**描述：**

定义扩展安全区域的枚举值。

<!--Device-enum ArkUI_LayoutSafeAreaType--><!--Device-enum ArkUI_LayoutSafeAreaType-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1 | 系统默认非安全区域，包括状态栏、导航栏。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_TYPE_SYSTEM = 1-End--> |

### ArkUI_LayoutSafeAreaEdge

```c
enum ArkUI_LayoutSafeAreaEdge
```

**描述：**

定义扩展安全区域的方向的枚举值。

<!--Device-enum ArkUI_LayoutSafeAreaEdge--><!--Device-enum ArkUI_LayoutSafeAreaEdge-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1 | 上方区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP = 1-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1 | 下方区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM = 1 << 1-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2 | 前部区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_START = 1 << 2-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3 | 尾部区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_END = 1 << 3-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM | 垂直区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_TOP \| ARKUI_LAYOUT_SAFE_AREA_EDGE_BOTTOM-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END | 水平区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL = ARKUI_LAYOUT_SAFE_AREA_EDGE_START \| ARKUI_LAYOUT_SAFE_AREA_EDGE_END-End--> |
| ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL | 全部区域。<br><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL--><!--Device-ARKUI_LAYOUT_SAFE_AREA_EDGE_ALL = ARKUI_LAYOUT_SAFE_AREA_EDGE_VERTICAL \| ARKUI_LAYOUT_SAFE_AREA_EDGE_HORIZONTAL-End--> |

### ArkUI_LocalizedAlignment

```c
enum ArkUI_LocalizedAlignment
```

**描述：**

定义Stack容器中子组件的对齐规则。

<!--Device-enum ArkUI_LocalizedAlignment--><!--Device-enum ArkUI_LocalizedAlignment-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 23

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0 | 顶部起始。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_START = 0-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_TOP | 顶部居中。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_TOP_END | 顶部尾端。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_TOP_END-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_START | 起始端纵向居中。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_START--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_START-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_CENTER | 横向和纵向居中。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_CENTER--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_CENTER-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_END | 尾端纵向居中。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_END-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START | 底部起始端。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_START-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM | 底部横向居中。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM-End--> |
| ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END | 底部尾端。<br><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END--><!--Device-ARKUI_LOCALIZED_ALIGNMENT_BOTTOM_END-End--> |

### ArkUI_LayoutPolicy

```c
enum ArkUI_LayoutPolicy
```

**描述：**

布局策略枚举。

<!--Device-enum ArkUI_LayoutPolicy--><!--Device-enum ArkUI_LayoutPolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_LAYOUTPOLICY_MATCHPARENT = 0 | 组件自适应父组件布局。<br><!--Device-ARKUI_LAYOUTPOLICY_MATCHPARENT = 0--><!--Device-ARKUI_LAYOUTPOLICY_MATCHPARENT = 0-End--> |
| ARKUI_LAYOUTPOLICY_WRAPCONTENT | 组件自适应子组件（内容），且其大小受父组件内容区大小约束。<br><!--Device-ARKUI_LAYOUTPOLICY_WRAPCONTENT--><!--Device-ARKUI_LAYOUTPOLICY_WRAPCONTENT-End--> |
| ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE | 组件自适应子组件（内容），且其大小不受父组件内容区大小约束。<br><!--Device-ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE--><!--Device-ARKUI_LAYOUTPOLICY_FIXATIDEALSIZE-End--> |

### ArkUI_PixelRoundCalcPolicy

```c
enum ArkUI_PixelRoundCalcPolicy
```

**描述：**

定义像素取整计算策略枚举。

<!--Device-enum ArkUI_PixelRoundCalcPolicy--><!--Device-enum ArkUI_PixelRoundCalcPolicy-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

| 枚举项 | 描述 |
| -- | -- |
| ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0 | 非取整计算。<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_NOFORCEROUND = 0-End--> |
| ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL | 向上取整计算。<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCECEIL-End--> |
| ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR | 向下取整计算。<br><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR--><!--Device-ARKUI_PIXELROUNDCALCPOLICY_FORCEFLOOR-End--> |


## 函数说明

### OH_ArkUI_GuidelineOption_Create()

```c
ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)
```

**描述：**

创建RelativeContainer容器内的辅助线信息。

<!--Device-ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)--><!--Device-ArkUI_GuidelineOption* OH_ArkUI_GuidelineOption_Create(int32_t size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t size | 辅助线数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_GuidelineOption\* | 辅助线信息。 |

### OH_ArkUI_GuidelineOption_Dispose()

```c
void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)
```

**描述：**

销毁辅助线信息。

<!--Device-void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)--><!--Device-void OH_ArkUI_GuidelineOption_Dispose(ArkUI_GuidelineOption* guideline)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |

### OH_ArkUI_GuidelineOption_SetId()

```c
void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)
```

**描述：**

设置辅助线的Id。

<!--Device-void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetId(ArkUI_GuidelineOption* guideline, const char* value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| const char\* value | id，必须是唯一的并且不可与容器内组件重名。 |
| int32_t index | 辅助线索引值。 |

### OH_ArkUI_GuidelineOption_SetDirection()

```c
void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)
```

**描述：**

设置辅助线的方向。

<!--Device-void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetDirection(ArkUI_GuidelineOption* guideline, ArkUI_Axis value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| [ArkUI_Axis](capi-layout-h.md#arkui_axis) value | 方向。 |
| int32_t index | 辅助线索引值。 |

### OH_ArkUI_GuidelineOption_SetPositionStart()

```c
void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)
```

**描述：**

设置距离容器左侧或者顶部的距离。

<!--Device-void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetPositionStart(ArkUI_GuidelineOption* guideline, float value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| float value | 距离容器左侧或者顶部的距离。 |
| int32_t index | 辅助线索引值。 |

### OH_ArkUI_GuidelineOption_SetPositionEnd()

```c
void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)
```

**描述：**

设置距离容器右侧或者底部的距离。

<!--Device-void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)--><!--Device-void OH_ArkUI_GuidelineOption_SetPositionEnd(ArkUI_GuidelineOption* guideline, float value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| float value | 距离容器右侧或者底部的距离。 |
| int32_t index | 辅助线索引值。 |

### OH_ArkUI_GuidelineOption_GetId()

```c
const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)
```

**描述：**

获取辅助线的Id。

<!--Device-const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-const char* OH_ArkUI_GuidelineOption_GetId(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| int32_t index | 辅助线索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | Id。 |

### OH_ArkUI_GuidelineOption_GetDirection()

```c
ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)
```

**描述：**

获取辅助线的方向。

<!--Device-ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-ArkUI_Axis OH_ArkUI_GuidelineOption_GetDirection(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| int32_t index | 辅助线索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_Axis](capi-layout-h.md#arkui_axis) | 方向。 |

### OH_ArkUI_GuidelineOption_GetPositionStart()

```c
float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)
```

**描述：**

获取辅助线距离容器左侧或者顶部的距离。

<!--Device-float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-float OH_ArkUI_GuidelineOption_GetPositionStart(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| int32_t index | 辅助线索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 辅助线距离容器左侧或者顶部的距离。单位为vp。 |

### OH_ArkUI_GuidelineOption_GetPositionEnd()

```c
float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)
```

**描述：**

获取辅助线距离容器右侧或者底部的距离。

<!--Device-float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)--><!--Device-float OH_ArkUI_GuidelineOption_GetPositionEnd(ArkUI_GuidelineOption* guideline, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_GuidelineOption\* guideline | 辅助线信息。 |
| int32_t index | 辅助线索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 辅助线距离容器右侧或者底部的距离。单位为vp。 |

### OH_ArkUI_BarrierOption_Create()

```c
ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)
```

**描述：**

创建RelativeContainer容器内的屏障信息。

<!--Device-ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)--><!--Device-ArkUI_BarrierOption* OH_ArkUI_BarrierOption_Create(int32_t size)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t size | 屏障数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_BarrierOption\* | 屏障信息。 |

### OH_ArkUI_BarrierOption_Dispose()

```c
void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)
```

**描述：**

销毁屏障信息。

<!--Device-void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)--><!--Device-void OH_ArkUI_BarrierOption_Dispose(ArkUI_BarrierOption* barrierStyle)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |

### OH_ArkUI_BarrierOption_SetId()

```c
void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)
```

**描述：**

设置屏障的Id。

<!--Device-void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| const char\* value | id，必须是唯一的并且不可与容器内组件重名。 |
| int32_t index | 屏障索引值。 |

### OH_ArkUI_BarrierOption_SetDirection()

```c
void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)
```

**描述：**

设置屏障的方向。

<!--Device-void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetDirection(ArkUI_BarrierOption* barrierStyle, ArkUI_BarrierDirection value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| [ArkUI_BarrierDirection](capi-layout-h.md#arkui_barrierdirection) value | 方向。 |
| int32_t index | 屏障索引值。 |

### OH_ArkUI_BarrierOption_SetReferencedId()

```c
void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)
```

**描述：**

设置屏障的依赖的组件。

<!--Device-void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)--><!--Device-void OH_ArkUI_BarrierOption_SetReferencedId(ArkUI_BarrierOption* barrierStyle, const char* value, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| const char\* value | 依赖的组件的Id。 |
| int32_t index | 屏障索引值。 |

### OH_ArkUI_BarrierOption_GetId()

```c
const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**描述：**

获取屏障的Id。

<!--Device-const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-const char* OH_ArkUI_BarrierOption_GetId(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| int32_t index | 屏障索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 屏障的Id。 |

### OH_ArkUI_BarrierOption_GetDirection()

```c
ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**描述：**

获取屏障的方向。

<!--Device-ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-ArkUI_BarrierDirection OH_ArkUI_BarrierOption_GetDirection(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| int32_t index | 屏障索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_BarrierDirection](capi-layout-h.md#arkui_barrierdirection) | 屏障的方向。 |

### OH_ArkUI_BarrierOption_GetReferencedId()

```c
const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)
```

**描述：**

获取屏障的依赖的组件。

<!--Device-const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)--><!--Device-const char* OH_ArkUI_BarrierOption_GetReferencedId(ArkUI_BarrierOption* barrierStyle, int32_t index, int32_t referencedIndex)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| int32_t index | 屏障索引值。 |
| int32_t referencedIndex | 依赖的组件Id索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 屏障的依赖的组件。 |

### OH_ArkUI_BarrierOption_GetReferencedIdSize()

```c
int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)
```

**描述：**

获取屏障的依赖的组件的个数。

<!--Device-int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)--><!--Device-int32_t OH_ArkUI_BarrierOption_GetReferencedIdSize(ArkUI_BarrierOption* barrierStyle, int32_t index)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_BarrierOption\* barrierStyle | 屏障信息。 |
| int32_t index | 屏障索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 屏障的依赖的组件的个数。 |

### OH_ArkUI_AlignmentRuleOption_Create()

```c
ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()
```

**描述：**

创建相对容器中子组件的对齐规则信息。

<!--Device-ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()--><!--Device-ArkUI_AlignmentRuleOption* OH_ArkUI_AlignmentRuleOption_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* | 对齐规则信息。 |

### OH_ArkUI_AlignmentRuleOption_Dispose()

```c
void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)
```

**描述：**

销毁相对容器中子组件的对齐规则信息。

<!--Device-void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)--><!--Device-void OH_ArkUI_AlignmentRuleOption_Dispose(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

### OH_ArkUI_AlignmentRuleOption_SetStart()

```c
void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**描述：**

设置相对布局的左对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetStart(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 左对齐锚点的组件的id值。 |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetEnd()

```c
void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**描述：**

设置相对布局的右对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetEnd(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 右对齐锚点的组件的id值。 |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal()

```c
void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)
```

**描述：**

设置相对布局的横向居中对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterHorizontal(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_HorizontalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 横向居中锚点的组件的id值。 |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetTop()

```c
void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**描述：**

设置相对布局的顶部对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetTop(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 顶部对齐锚点的组件的id值。 |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetBottom()

```c
void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**描述：**

设置相对布局的底部对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBottom(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 底部对齐锚点的组件的id值。 |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetCenterVertical()

```c
void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)
```

**描述：**

设置相对布局的纵向居中对齐方式。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetCenterVertical(ArkUI_AlignmentRuleOption* option, const char* id, ArkUI_VerticalAlignment alignment)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| const char\* id | 纵向居中锚点的组件的id值。 |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) alignment | 相对于锚点组件的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal()

```c
void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)
```

**描述：**

设置组件在锚点约束下的水平方向上偏移参数。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasHorizontal(ArkUI_AlignmentRuleOption* option, float horizontal)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| float horizontal | 水平方向上的bias值。 |

### OH_ArkUI_AlignmentRuleOption_SetBiasVertical()

```c
void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)
```

**描述：**

设置组件在锚点约束下的垂直方向上偏移参数。

<!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)--><!--Device-void OH_ArkUI_AlignmentRuleOption_SetBiasVertical(ArkUI_AlignmentRuleOption* option, float vertical)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |
| float vertical | 垂直方向上的bias值。 |

### OH_ArkUI_AlignmentRuleOption_GetStartId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取左对齐参数的Id。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetStartId(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 锚点的组件的id值。 |

### OH_ArkUI_AlignmentRuleOption_GetStartAlignment()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取左对齐参数的对齐方式。

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetStartAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | 参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetEndId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取右对齐参数。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetEndId(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 右对齐参数id。 |

### OH_ArkUI_AlignmentRuleOption_GetEndAlignment()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取右对齐参数。

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetEndAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | 右对齐参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取横向居中对齐方式的参数。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 横向居中对齐方式的参数的id。 |

### OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal()

```c
ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取横向居中对齐方式的参数。

<!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_HorizontalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_HorizontalAlignment](capi-layout-h.md#arkui_horizontalalignment) | 横向居中对齐方式的参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetTopId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取顶部对齐的参数。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetTopId(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 顶部对齐的参数id。 |

### OH_ArkUI_AlignmentRuleOption_GetTopAlignment()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取顶部对齐的参数。

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetTopAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | 顶部对齐的参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetBottomId()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取底部对齐的参数。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetBottomId(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 底部对齐的参数的id。 |

### OH_ArkUI_AlignmentRuleOption_GetBottomAlignment()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取底部对齐的参数。

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetBottomAlignment(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | 底部对齐的参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical()

```c
const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取纵向居中对齐方式的参数。

<!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-const char* OH_ArkUI_AlignmentRuleOption_GetCenterIdVertical(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char\* | 纵向居中对齐方式的参数的id。 |

### OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical()

```c
ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取纵向居中对齐方式的参数。

<!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-ArkUI_VerticalAlignment OH_ArkUI_AlignmentRuleOption_GetCenterAlignmentVertical(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_VerticalAlignment](capi-layout-h.md#arkui_verticalalignment) | 纵向居中对齐方式的参数的对齐方式。 |

### OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal()

```c
float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取水平方向上的bias值。

<!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)--><!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasHorizontal(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 水平方向上的bias值。 |

### OH_ArkUI_AlignmentRuleOption_GetBiasVertical()

```c
float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)
```

**描述：**

获取垂直方向上的bias值。

<!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)--><!--Device-float OH_ArkUI_AlignmentRuleOption_GetBiasVertical(ArkUI_AlignmentRuleOption* option)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_AlignmentRuleOption\* option | 相对容器中子组件的对齐规则信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| float | 垂直方向上的bias值。 |

### OH_ArkUI_PositionEdges_Create()

```c
ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()
```

**描述：**

创建PositionEdges属性对象。

<!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()--><!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_PositionEdges\*](capi-arkui-nativemodule-arkui-positionedges.md) | 指向PositionEdges对象的指针。 |

### OH_ArkUI_PositionEdges_Copy()

```c
ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)
```

**描述：**

深拷贝PositionEdges属性对象。

<!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)--><!--Device-ArkUI_PositionEdges* OH_ArkUI_PositionEdges_Copy(const ArkUI_PositionEdges* edges)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_PositionEdges\*](capi-arkui-nativemodule-arkui-positionedges.md) | 指向新PositionEdges对象的指针。 |

### OH_ArkUI_PositionEdges_Dispose()

```c
void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)
```

**描述：**

销毁PositionEdges属性对象。

<!--Device-void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)--><!--Device-void OH_ArkUI_PositionEdges_Dispose(ArkUI_PositionEdges* edges)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |

### OH_ArkUI_PositionEdges_SetTop()

```c
void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)
```

**描述：**

设置PositionEdges属性对象的上方向值。

<!--Device-void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetTop(ArkUI_PositionEdges* edges, float value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float value | PositionEdges对应方向的值，单位vp。 |

### OH_ArkUI_PositionEdges_GetTop()

```c
int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)
```

**描述：**

获取PositionEdges属性对象的上方向值。

<!--Device-int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetTop(ArkUI_PositionEdges* edges, float* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float\* value | PositionEdges对应方向的值，单位vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PositionEdges_SetLeft()

```c
void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)
```

**描述：**

设置PositionEdges属性对象的左方向值。

<!--Device-void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetLeft(ArkUI_PositionEdges* edges, float value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float value | PositionEdges对应方向的值，单位vp。 |

### OH_ArkUI_PositionEdges_GetLeft()

```c
int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)
```

**描述：**

获取PositionEdges属性对象的左方向值。

<!--Device-int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetLeft(ArkUI_PositionEdges* edges, float* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float\* value | PositionEdges对应方向的值，单位vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PositionEdges_SetBottom()

```c
void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)
```

**描述：**

设置PositionEdges属性对象的下方向值。

<!--Device-void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetBottom(ArkUI_PositionEdges* edges, float value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float value | PositionEdges对应方向的值，单位vp。 |

### OH_ArkUI_PositionEdges_GetBottom()

```c
int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)
```

**描述：**

获取PositionEdges属性对象的下方向值。

<!--Device-int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetBottom(ArkUI_PositionEdges* edges, float* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float\* value | PositionEdges对应方向的值，单位vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PositionEdges_SetRight()

```c
void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)
```

**描述：**

设置PositionEdges属性对象的右方向值。

<!--Device-void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)--><!--Device-void OH_ArkUI_PositionEdges_SetRight(ArkUI_PositionEdges* edges, float value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float value | PositionEdges对应方向的值，单位vp。 |

### OH_ArkUI_PositionEdges_GetRight()

```c
int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)
```

**描述：**

获取PositionEdges属性对象的右方向值。

<!--Device-int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)--><!--Device-int32_t OH_ArkUI_PositionEdges_GetRight(ArkUI_PositionEdges* edges, float* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PositionEdges](capi-arkui-nativemodule-arkui-positionedges.md)\* edges | 指向PositionEdges对象的指针。 |
| float\* value | PositionEdges对应方向的值，单位vp。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PixelRoundPolicy_Create()

```c
ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()
```

**描述：**

创建PixelRoundPolicy属性对象。

<!--Device-ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()--><!--Device-ArkUI_PixelRoundPolicy* OH_ArkUI_PixelRoundPolicy_Create()-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_PixelRoundPolicy\*](capi-arkui-nativemodule-arkui-pixelroundpolicy.md) | 指向PixelRoundPolicy对象的指针。 |

### OH_ArkUI_PixelRoundPolicy_Dispose()

```c
void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)
```

**描述：**

释放PixelRoundPolicy属性对象。

<!--Device-void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)--><!--Device-void OH_ArkUI_PixelRoundPolicy_Dispose(ArkUI_PixelRoundPolicy* policy)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向要释放的PixelRoundPolicy对象的指针。 |

### OH_ArkUI_PixelRoundPolicy_SetTop()

```c
void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**描述：**

设置PixelRoundPolicy属性对象的上部方向值。

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | PixelRoundPolicy对应方向的取整策略。 |

### OH_ArkUI_PixelRoundPolicy_GetTop()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**描述：**

获取PixelRoundPolicy属性对象的上部方向值。

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetTop(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | PixelRoundPolicy对应方向的取整策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PixelRoundPolicy_SetStart()

```c
void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**描述：**

设置PixelRoundPolicy属性对象的前部方向值。

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | PixelRoundPolicy对应方向的取整策略。 |

### OH_ArkUI_PixelRoundPolicy_GetStart()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**描述：**

获取PixelRoundPolicy属性对象的前部方向值。

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetStart(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | PixelRoundPolicy对应方向的取整策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PixelRoundPolicy_SetBottom()

```c
void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**描述：**

设置PixelRoundPolicy属性对象的下部方向值。

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | PixelRoundPolicy对应方向的取整策略。 |

### OH_ArkUI_PixelRoundPolicy_GetBottom()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**描述：**

获取PixelRoundPolicy属性对象的下部方向值。

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetBottom(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | PixelRoundPolicy对应方向的取整策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |

### OH_ArkUI_PixelRoundPolicy_SetEnd()

```c
void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)
```

**描述：**

设置PixelRoundPolicy属性对象的尾部方向值。

<!--Device-void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)--><!--Device-void OH_ArkUI_PixelRoundPolicy_SetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy) value | PixelRoundPolicy对应方向的取整策略。 |

### OH_ArkUI_PixelRoundPolicy_GetEnd()

```c
int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)
```

**描述：**

获取PixelRoundPolicy属性对象的尾部方向值。

<!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)--><!--Device-int32_t OH_ArkUI_PixelRoundPolicy_GetEnd(ArkUI_PixelRoundPolicy* policy, ArkUI_PixelRoundCalcPolicy* value)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_PixelRoundPolicy](capi-arkui-nativemodule-arkui-pixelroundpolicy.md)\* policy | 指向PixelRoundPolicy对象的指针。 |
| [ArkUI_PixelRoundCalcPolicy](capi-layout-h.md#arkui_pixelroundcalcpolicy)\* value | PixelRoundPolicy对应方向的取整策略。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回错误码。返回 [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 表示操作成功。返回 [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 表示参数无效。 |


