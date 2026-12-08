# Print_PageSize

```c
typedef struct Print_PageSize {...} Print_PageSize
```

## 概述

Print_PageSize用于表示打印任务中的纸张尺寸信息，包含纸张ID、名称、宽度与高度等关键属性，适用于需要在打印配置流程中指定或查询纸张规格的场景。

<!--Device-typedef struct Print_PageSize {...} Print_PageSize--><!--Device-typedef struct Print_PageSize {...} Print_PageSize-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**起始版本：** 12

**相关模块：** [Print](capi-basic-services-kit-print.md)

**所在头文件：** [ohprint.h](capi-ohprint-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*id | 纸张尺寸的唯一标识ID，用于区分不同标准纸张规格。<br><!--Device-char *id--><!--Device-char *id-End--> |
| char \*name | 纸张尺寸的名称，如"A4"、"Letter"等标准纸张规格。<br><!--Device-char *name--><!--Device-char *name-End--> |
| uint32_t width | 纸张宽度，单位：密尔（千分之一英寸）。取值原则：大于0。<br><!--Device-uint32_t width--><!--Device-uint32_t width-End--> |
| uint32_t height | 纸张高度，单位：密尔（千分之一英寸）。取值原则：大于0。<br><!--Device-uint32_t height--><!--Device-uint32_t height-End--> |


