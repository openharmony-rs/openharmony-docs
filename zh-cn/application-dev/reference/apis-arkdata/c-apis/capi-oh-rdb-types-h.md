# oh_rdb_types.h

## 概述

提供与数据值相关的类型定义。

**引用文件：** database/rdb/oh_rdb_types.h

**库：** libnative_rdb_ndk.z.so

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**相关模块：** [RDB](capi-arkdata-rdb.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) | OH_RDB_ReturningContext | returning相关接口的上下文。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Rdb_ConflictResolution](#rdb_conflictresolution) | Rdb_ConflictResolution | 表示冲突解决策略的枚举。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext \*OH_RDB_CreateReturningContext(void)](#oh_rdb_createreturningcontext) | 创建[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)的实例对象。 |
| [void OH_RDB_DestroyReturningContext(OH_RDB_ReturningContext \*context)](#oh_rdb_destroyreturningcontext) | 销毁[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例对象。 |
| [int OH_RDB_SetReturningFields(OH_RDB_ReturningContext \*context, const char \*const fields[], int32_t len)](#oh_rdb_setreturningfields) | 设置结果集中返回的字段。 |
| [int OH_RDB_SetMaxReturningCount(OH_RDB_ReturningContext \*context, int32_t count)](#oh_rdb_setmaxreturningcount) | 设置返回结果集的最大行数量。 |
| [OH_Cursor \*OH_RDB_GetReturningValues(OH_RDB_ReturningContext \*context)](#oh_rdb_getreturningvalues) | 获取数据变化的游标，默认包含1024行。 |
| [int64_t OH_RDB_GetChangedCount(OH_RDB_ReturningContext \*context)](#oh_rdb_getchangedcount) | 获取受此操作影响的数据行的数量。 |

## 枚举类型说明

### Rdb_ConflictResolution

```c
enum Rdb_ConflictResolution
```

**描述：**

表示冲突解决策略的枚举。

<!--Device-enum Rdb_ConflictResolution--><!--Device-enum Rdb_ConflictResolution-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| RDB_CONFLICT_NONE = 1 | 发生冲突时不执行任何操作。<br><!--Device-RDB_CONFLICT_NONE = 1--><!--Device-RDB_CONFLICT_NONE = 1-End--> |
| RDB_CONFLICT_ROLLBACK | 发生冲突时抛出错误码，同时回滚本次事务。<br><!--Device-RDB_CONFLICT_ROLLBACK--><!--Device-RDB_CONFLICT_ROLLBACK-End--> |
| RDB_CONFLICT_ABORT | 发生冲突时抛出错误码，同时回滚本次修改。<br><!--Device-RDB_CONFLICT_ABORT--><!--Device-RDB_CONFLICT_ABORT-End--> |
| RDB_CONFLICT_FAIL | 发生冲突时抛出错误码，不回滚冲突前的修改同时终止本次修改。<br><!--Device-RDB_CONFLICT_FAIL--><!--Device-RDB_CONFLICT_FAIL-End--> |
| RDB_CONFLICT_IGNORE | 发生冲突时忽略冲突的数据，继续执行后续修改。<br><!--Device-RDB_CONFLICT_IGNORE--><!--Device-RDB_CONFLICT_IGNORE-End--> |
| RDB_CONFLICT_REPLACE | 发生冲突时，尝试删除后插入，如果还是冲突则等同于RDB_CONFLICT_ABORT。<br><!--Device-RDB_CONFLICT_REPLACE--><!--Device-RDB_CONFLICT_REPLACE-End--> |


## 函数说明

### OH_RDB_CreateReturningContext()

```c
OH_RDB_ReturningContext *OH_RDB_CreateReturningContext(void)
```

**描述：**

创建[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)的实例对象。

<!--Device-OH_RDB_ReturningContext *OH_RDB_CreateReturningContext(void)--><!--Device-OH_RDB_ReturningContext *OH_RDB_CreateReturningContext(void)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_RDB_ReturningContext \*](capi-rdb-oh-rdb-returningcontext.md) | 执行成功时返回指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。<br>否则返回nullptr。使用完成后必须通过[OH_RDB_DestroyReturningContext](capi-oh-rdb-types-h.md#oh_rdb_destroyreturningcontext)接口释放内存。 |

**参考：**

OH_RDB_DestroyReturningContext


### OH_RDB_DestroyReturningContext()

```c
void OH_RDB_DestroyReturningContext(OH_RDB_ReturningContext *context)
```

**描述：**

销毁[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例对象。

<!--Device-void OH_RDB_DestroyReturningContext(OH_RDB_ReturningContext *context)--><!--Device-void OH_RDB_DestroyReturningContext(OH_RDB_ReturningContext *context)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) \*context | 指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。 |

### OH_RDB_SetReturningFields()

```c
int OH_RDB_SetReturningFields(OH_RDB_ReturningContext *context, const char *const fields[], int32_t len)
```

**描述：**

设置结果集中返回的字段。

<!--Device-int OH_RDB_SetReturningFields(OH_RDB_ReturningContext *context, const char *const fields[], int32_t len)--><!--Device-int OH_RDB_SetReturningFields(OH_RDB_ReturningContext *context, const char *const fields[], int32_t len)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) \*context | 指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。 |
| const char \*const fields[] | 要返回的字段名。 |
| int32_t len | 字段数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行结果。<br>执行成功返回RDB_OK。<br>输入参数无效返回RDB_E_INVALID_ARGS。 |

### OH_RDB_SetMaxReturningCount()

```c
int OH_RDB_SetMaxReturningCount(OH_RDB_ReturningContext *context, int32_t count)
```

**描述：**

设置返回结果集的最大行数量。

<!--Device-int OH_RDB_SetMaxReturningCount(OH_RDB_ReturningContext *context, int32_t count)--><!--Device-int OH_RDB_SetMaxReturningCount(OH_RDB_ReturningContext *context, int32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) \*context | 指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。 |
| int32_t count | 表示返回结果集的最大行数量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行结果。<br>执行成功返回RDB_OK。<br>输入参数无效返回RDB_E_INVALID_ARGS。 |

### OH_RDB_GetReturningValues()

```c
OH_Cursor *OH_RDB_GetReturningValues(OH_RDB_ReturningContext *context)
```

**描述：**

获取数据变化的游标，默认包含1024行。

<!--Device-OH_Cursor *OH_RDB_GetReturningValues(OH_RDB_ReturningContext *context)--><!--Device-OH_Cursor *OH_RDB_GetReturningValues(OH_RDB_ReturningContext *context)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) \*context | 指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_Cursor \*](capi-rdb-oh-cursor.md) | 返回指向[OH_Cursor](capi-rdb-oh-cursor.md)结构体实例的指针。<br>如果获取游标失败，则返回nullptr。使用[OH_RDB_DestroyReturningContext](capi-oh-rdb-types-h.md#oh_rdb_destroyreturningcontext)接口释放内存时会销毁游标，无需单独释放。 |

### OH_RDB_GetChangedCount()

```c
int64_t OH_RDB_GetChangedCount(OH_RDB_ReturningContext *context)
```

**描述：**

获取受此操作影响的数据行的数量。

<!--Device-int64_t OH_RDB_GetChangedCount(OH_RDB_ReturningContext *context)--><!--Device-int64_t OH_RDB_GetChangedCount(OH_RDB_ReturningContext *context)-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md) \*context | 指向[OH_RDB_ReturningContext](capi-rdb-oh-rdb-returningcontext.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int64_t | 返回已更改的条目数，如果获取变更失败则返回-1。 |


