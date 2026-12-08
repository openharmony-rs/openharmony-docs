# OH_Drawing_StrutStyle

```c
typedef struct OH_Drawing_StrutStyle {...} OH_Drawing_StrutStyle
```

## 概述

用于描述支柱样式的结构体。支柱样式用于控制绘制文本时行之间的间距、基线对齐方式以及其他与行高相关的属性。

<!--Device-typedef struct OH_Drawing_StrutStyle {...} OH_Drawing_StrutStyle--><!--Device-typedef struct OH_Drawing_StrutStyle {...} OH_Drawing_StrutStyle-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**相关模块：** [Drawing](capi-arkgraphics2d-drawing.md)

**所在头文件：** [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [OH_Drawing_FontWeight](capi-drawing-text-typography-h.md#oh_drawing_fontweight) weight | 计算支柱时使用的字体粗细。<br><!--Device-OH_Drawing_FontWeight weight--><!--Device-OH_Drawing_FontWeight weight-End--> |
| [OH_Drawing_FontStyle](capi-drawing-text-typography-h.md#oh_drawing_fontstyle) style | 计算支柱时使用的字体样式。<br><!--Device-OH_Drawing_FontStyle style--><!--Device-OH_Drawing_FontStyle style-End--> |
| double size | 逻辑像素中的上升加下降的大小。<br><!--Device-double size--><!--Device-double size-End--> |
| double heightScale | 行高缩放系数。<br><!--Device-double heightScale--><!--Device-double heightScale-End--> |
| bool heightOverride | 是否启用高度覆盖。true表示启用，false表示不启用。<br><!--Device-bool heightOverride--><!--Device-bool heightOverride-End--> |
| bool halfLeading | 半行距是否启用。true表示启用，false表示不启用。<br><!--Device-bool halfLeading--><!--Device-bool halfLeading-End--> |
| double leading | 以自定义行距应用于支柱的行距。<br><!--Device-double leading--><!--Device-double leading-End--> |
| bool forceStrutHeight | 是否所有行都将使用支柱的高度。true表示使用，false表示不使用。<br><!--Device-bool forceStrutHeight--><!--Device-bool forceStrutHeight-End--> |
| size_t familiesSize | 字体家族的数量。<br><!--Device-size_t familiesSize--><!--Device-size_t familiesSize-End--> |
| char\*\* families | 计算支柱时使用的字体名称。<br><!--Device-char** families--><!--Device-char** families-End--> |


