# OH_Drawing_FontGenericInfo

```c
typedef struct OH_Drawing_FontGenericInfo {...} OH_Drawing_FontGenericInfo
```

## 概述

系统所支持的通用字体集信息结构体。

<!--Device-struct OH_Drawing_FontGenericInfo {...}--><!--Device-struct OH_Drawing_FontGenericInfo {...}-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**相关模块：** [Drawing](capi-arkgraphics2d-drawing.md)

**所在头文件：** [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char\* familyName | 字体家族名。<br><!--Device-char* familyName--><!--Device-char* familyName-End--> |
| size_t aliasInfoSize | 别名字体列表的数量。<br><!--Device-size_t aliasInfoSize--><!--Device-size_t aliasInfoSize-End--> |
| size_t adjustInfoSize | 字重映射列表的数量。<br><!--Device-size_t adjustInfoSize--><!--Device-size_t adjustInfoSize-End--> |
| [OH_Drawing_FontAliasInfo\*](capi-drawing-oh-drawing-fontaliasinfo.md) aliasInfoSet | 别名字体列表。<br><!--Device-OH_Drawing_FontAliasInfo* aliasInfoSet--><!--Device-OH_Drawing_FontAliasInfo* aliasInfoSet-End--> |
| [OH_Drawing_FontAdjustInfo\*](capi-drawing-oh-drawing-fontadjustinfo.md) adjustInfoSet | 字重映射列表。<br><!--Device-OH_Drawing_FontAdjustInfo* adjustInfoSet--><!--Device-OH_Drawing_FontAdjustInfo* adjustInfoSet-End--> |


