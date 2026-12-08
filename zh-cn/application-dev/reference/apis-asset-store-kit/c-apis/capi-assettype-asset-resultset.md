# Asset_ResultSet

```c
typedef struct Asset_ResultSet {...} Asset_ResultSet
```

## 概述

多条关键资产的查询结果。

<!--Device-typedef struct Asset_ResultSet {...} Asset_ResultSet--><!--Device-typedef struct Asset_ResultSet {...} Asset_ResultSet-End-->

**系统能力：** SystemCapability.Security.Asset

**起始版本：** 11

**相关模块：** [AssetType](capi-asset-store-kit-assettype.md)

**所在头文件：** [asset_type.h](capi-asset-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t count | 关键资产的条数。<br><!--Device-uint32_t count--><!--Device-uint32_t count-End--> |
| [Asset_Result](capi-assettype-asset-result.md) \*results | 指向关键资产数组的指针。<br><!--Device-Asset_Result *results--><!--Device-Asset_Result *results-End--> |


