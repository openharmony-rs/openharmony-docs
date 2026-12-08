# Rdb_ChangeInfo

```c
typedef struct Rdb_ChangeInfo {...} Rdb_ChangeInfo
```

## 概述

记录端云同步过程详情。

<!--Device-struct Rdb_ChangeInfo {...}--><!--Device-struct Rdb_ChangeInfo {...}-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 11

**相关模块：** [RDB](capi-arkdata-rdb.md)

**所在头文件：** [relational_store.h](capi-relational-store-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int version | 用于唯一标识Rdb_ChangeInfo结构体的版本。<br><!--Device-int version--><!--Device-int version-End--> |
| const char \*tableName | 表示发生变化的表的名称。<br><!--Device-const char *tableName--><!--Device-const char *tableName-End--> |
| int ChangeType | 表示发生变化的数据的类型，数据或者资产附件发生变化。<br><!--Device-int ChangeType--><!--Device-int ChangeType-End--> |
| [Rdb_KeyInfo](capi-rdb-rdb-keyinfo.md) inserted | 记录插入数据的位置，如果该表的主键是string类型，该值是主键的值，否则该值表示插入数据的行号。<br><!--Device-Rdb_KeyInfo inserted--><!--Device-Rdb_KeyInfo inserted-End--> |
| [Rdb_KeyInfo](capi-rdb-rdb-keyinfo.md) updated | 记录更新数据的位置，如果该表的主键是string类型，该值是主键的值，否则该值表示更新数据的行号。<br><!--Device-Rdb_KeyInfo updated--><!--Device-Rdb_KeyInfo updated-End--> |
| [Rdb_KeyInfo](capi-rdb-rdb-keyinfo.md) deleted | 记录删除数据的位置，如果该表的主键是string类型，该值是主键的值，否则该值表示删除数据的行号。<br><!--Device-Rdb_KeyInfo deleted--><!--Device-Rdb_KeyInfo deleted-End--> |


