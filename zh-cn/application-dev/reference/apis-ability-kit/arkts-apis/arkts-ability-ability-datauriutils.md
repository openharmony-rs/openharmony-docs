# @ohos.ability.dataUriUtils(DataUriUtils模块)

DataUriUtils模块提供用于处理uri对象的能力，包括获取、绑定、删除和更新指定uri对象的路径末尾的ID。

**起始版本：** 7

**废弃版本：** 9

**替代接口：** [dataUriUtils/dataUriUtils](arkts-ability-app-ability-datauriutils.md)

<!--Device-unnamed-declare namespace dataUriUtils--><!--Device-unnamed-declare namespace dataUriUtils-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { dataUriUtils } from '@ohos.ability.dataUriUtils';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| attachId | 将ID附加到uri的路径末尾。 |
| deleteId | 删除指定uri路径末尾的ID。 |
| getId | 获取指定uri路径末尾的ID。 |
| updateId | 更新指定uri中的ID。 |
