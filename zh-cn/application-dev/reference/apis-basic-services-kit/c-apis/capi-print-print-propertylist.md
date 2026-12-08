# Print_PropertyList

```c
typedef struct Print_PropertyList {...} Print_PropertyList
```

## 概述

打印机属性列表，用于存储和管理打印机属性，支持通过属性数量和属性数组的指针对打印机属性进行批量访问和操作。其中count表示属性数量，list为指向属性数组的指针，两者配合表示一组完整的打印机属性， 适用于需要查询或设置打印机多项属性信息的场景。

<!--Device-typedef struct Print_PropertyList {...} Print_PropertyList--><!--Device-typedef struct Print_PropertyList {...} Print_PropertyList-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**起始版本：** 12

**相关模块：** [Print](capi-basic-services-kit-print.md)

**所在头文件：** [ohprint.h](capi-ohprint-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t count | 属性数量。与list指向的属性数组实际元素数一致。<br><!--Device-uint32_t count--><!--Device-uint32_t count-End--> |
| [Print_Property](capi-print-print-property.md) \*list | 指向属性数组的指针，用于存储打印机属性信息。须与count配合使用，数组长度由count指定。<br><!--Device-Print_Property *list--><!--Device-Print_Property *list-End--> |


