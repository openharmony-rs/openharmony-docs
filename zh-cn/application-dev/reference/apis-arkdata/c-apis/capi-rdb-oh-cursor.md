# OH_Cursor

```c
typedef struct OH_Cursor {...} OH_Cursor
```

## 概述

表示结果集。提供通过查询数据库生成的数据库结果集的访问方法。

<!--Device-typedef struct OH_Cursor {...} OH_Cursor--><!--Device-typedef struct OH_Cursor {...} OH_Cursor-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 10

**相关模块：** [RDB](capi-arkdata-rdb.md)

**所在头文件：** [oh_cursor.h](capi-oh-cursor-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int64_t id | OH_Cursor结构体的唯一标识符。<br><!--Device-int64_t id--><!--Device-int64_t id-End--> |


### 成员函数

| 名称 | 描述 |
| -- | -- |
| [int (\*getColumnCount)(OH_Cursor \*cursor, int \*count)](#getcolumncount) | 函数指针，获取结果集中的列数。 |
| [int (\*getColumnType)(OH_Cursor \*cursor, int32_t columnIndex, OH_ColumnType \*columnType)](#getcolumntype) | 函数指针，根据指定的列索引获取列类型。 |
| [int (\*getColumnIndex)(OH_Cursor \*cursor, const char \*name, int \*columnIndex)](#getcolumnindex) | 函数指针，根据指定的列名获取列索引。 |
| [int (\*getColumnName)(OH_Cursor \*cursor, int32_t columnIndex, char \*name, int length)](#getcolumnname) | 函数指针，根据指定的列索引获取列名。 |
| [int (\*getRowCount)(OH_Cursor \*cursor, int \*count)](#getrowcount) | 函数指针，获取结果集中的行数。 |
| [int (\*goToNextRow)(OH_Cursor \*cursor)](#gotonextrow) | 函数指针，转到结果集的下一行。 |
| [int (\*getSize)(OH_Cursor \*cursor, int32_t columnIndex, size_t \*size)](#getsize) | 函数指针，当结果集中列的数据类型是BLOB或者TEXT时，获取其值所需的内存。 |
| [int (\*getText)(OH_Cursor \*cursor, int32_t columnIndex, char \*value, int length)](#gettext) | 函数指针，以字符串形式获取当前行中指定列的值。 |
| [int (\*getInt64)(OH_Cursor \*cursor, int32_t columnIndex, int64_t \*value)](#getint64) | 函数指针，以int64_t形式获取当前行中指定列的值。 |
| [int (\*getReal)(OH_Cursor \*cursor, int32_t columnIndex, double \*value)](#getreal) | 函数指针，以double形式获取当前行中指定列的值。 |
| [int (\*getBlob)(OH_Cursor \*cursor, int32_t columnIndex, unsigned char \*value, int length)](#getblob) | 函数指针，以字节数组的形式获取当前行中指定列的值。 |
| [int (\*isNull)(OH_Cursor \*cursor, int32_t columnIndex, bool \*isNull)](#isnull) | 函数指针，检查当前行中指定列的值是否为null。 |
| [int (\*destroy)(OH_Cursor \*cursor)](#destroy) | 函数指针，关闭结果集。 |
| [int (\*getAsset)(OH_Cursor \*cursor, int32_t columnIndex, Data_Asset \*value)](#getasset) | 函数指针，以资产的形式获取当前行中指定列的值。 |
| [int (\*getAssets)(OH_Cursor \*cursor, int32_t columnIndex, Data_Asset \*\*value, uint32_t \*length)](#getassets) | 函数指针，以资产数组的形式获取当前行中指定列的值。 |

## 成员函数说明

### getColumnCount()

```c
int (*getColumnCount)(OH_Cursor *cursor, int *count)
```

**描述：**

函数指针，获取结果集中的列数。

<!--Device-int (*getColumnCount)(OH_Cursor *cursor, int *count)--><!--Device-int (*getColumnCount)(OH_Cursor *cursor, int *count)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int \*count | 该参数是输出参数，列数写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getColumnType()

```c
int (*getColumnType)(OH_Cursor *cursor, int32_t columnIndex, OH_ColumnType *columnType)
```

**描述：**

函数指针，根据指定的列索引获取列类型。

<!--Device-int (*getColumnType)(OH_Cursor *cursor, int32_t columnIndex, OH_ColumnType *columnType)--><!--Device-int (*getColumnType)(OH_Cursor *cursor, int32_t columnIndex, OH_ColumnType *columnType)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| [OH_ColumnType](capi-oh-data-value-h.md#oh_columntype) \*columnType | 该参数是输出参数，列值类型写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

OH_Cursor, OH_ColumnType


### getColumnIndex()

```c
int (*getColumnIndex)(OH_Cursor *cursor, const char *name, int *columnIndex)
```

**描述：**

函数指针，根据指定的列名获取列索引。

<!--Device-int (*getColumnIndex)(OH_Cursor *cursor, const char *name, int *columnIndex)--><!--Device-int (*getColumnIndex)(OH_Cursor *cursor, const char *name, int *columnIndex)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| const char \*name | 表示列名。 |
| int \*columnIndex | 该参数是输出参数，给定列的索引写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getColumnName()

```c
int (*getColumnName)(OH_Cursor *cursor, int32_t columnIndex, char *name, int length)
```

**描述：**

函数指针，根据指定的列索引获取列名。

<!--Device-int (*getColumnName)(OH_Cursor *cursor, int32_t columnIndex, char *name, int length)--><!--Device-int (*getColumnName)(OH_Cursor *cursor, int32_t columnIndex, char *name, int length)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| char \*name | 该参数是输出参数，给定索引的列名写入此变量。 |
| int length | 该参数为输入参数，表示开发者传入的包括终止符在内的列名字符串的总长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getRowCount()

```c
int (*getRowCount)(OH_Cursor *cursor, int *count)
```

**描述：**

函数指针，获取结果集中的行数。

<!--Device-int (*getRowCount)(OH_Cursor *cursor, int *count)--><!--Device-int (*getRowCount)(OH_Cursor *cursor, int *count)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int \*count | 该参数是输出参数，结果集中的行数写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### goToNextRow()

```c
int (*goToNextRow)(OH_Cursor *cursor)
```

**描述：**

函数指针，转到结果集的下一行。

<!--Device-int (*goToNextRow)(OH_Cursor *cursor)--><!--Device-int (*goToNextRow)(OH_Cursor *cursor)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getSize()

```c
int (*getSize)(OH_Cursor *cursor, int32_t columnIndex, size_t *size)
```

**描述：**

函数指针，当结果集中列的数据类型是BLOB或者TEXT时，获取其值所需的内存。

<!--Device-int (*getSize)(OH_Cursor *cursor, int32_t columnIndex, size_t *size)--><!--Device-int (*getSize)(OH_Cursor *cursor, int32_t columnIndex, size_t *size)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| size_t \*size | 该参数是输出参数，请求列的值大小写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getText()

```c
int (*getText)(OH_Cursor *cursor, int32_t columnIndex, char *value, int length)
```

**描述：**

函数指针，以字符串形式获取当前行中指定列的值。

<!--Device-int (*getText)(OH_Cursor *cursor, int32_t columnIndex, char *value, int length)--><!--Device-int (*getText)(OH_Cursor *cursor, int32_t columnIndex, char *value, int length)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| char \*value | 该参数是输出参数，请求列的值以char *形式写入此变量。 |
| int length | 该参数是输入参数，表示value的长度，该值可通过getSize获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getInt64()

```c
int (*getInt64)(OH_Cursor *cursor, int32_t columnIndex, int64_t *value)
```

**描述：**

函数指针，以int64_t形式获取当前行中指定列的值。

<!--Device-int (*getInt64)(OH_Cursor *cursor, int32_t columnIndex, int64_t *value)--><!--Device-int (*getInt64)(OH_Cursor *cursor, int32_t columnIndex, int64_t *value)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| int64_t \*value | 该参数是输出参数，请求列的值以int64_t形式写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getReal()

```c
int (*getReal)(OH_Cursor *cursor, int32_t columnIndex, double *value)
```

**描述：**

函数指针，以double形式获取当前行中指定列的值。

<!--Device-int (*getReal)(OH_Cursor *cursor, int32_t columnIndex, double *value)--><!--Device-int (*getReal)(OH_Cursor *cursor, int32_t columnIndex, double *value)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| double \*value | 该参数是输出参数，请求列的值以double形式写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getBlob()

```c
int (*getBlob)(OH_Cursor *cursor, int32_t columnIndex, unsigned char *value, int length)
```

**描述：**

函数指针，以字节数组的形式获取当前行中指定列的值。

<!--Device-int (*getBlob)(OH_Cursor *cursor, int32_t columnIndex, unsigned char *value, int length)--><!--Device-int (*getBlob)(OH_Cursor *cursor, int32_t columnIndex, unsigned char *value, int length)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| unsigned char \*value | 该参数是输出参数，请求列的值以字节数组形式写入此变量。 |
| int length | 该参数为输入参数，表示传入的value的长度，该值可通过getSize获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### isNull()

```c
int (*isNull)(OH_Cursor *cursor, int32_t columnIndex, bool *isNull)
```

**描述：**

函数指针，检查当前行中指定列的值是否为null。

<!--Device-int (*isNull)(OH_Cursor *cursor, int32_t columnIndex, bool *isNull)--><!--Device-int (*isNull)(OH_Cursor *cursor, int32_t columnIndex, bool *isNull)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| bool \*isNull | 该参数是输出参数，列值是否为null写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### destroy()

```c
int (*destroy)(OH_Cursor *cursor)
```

**描述：**

函数指针，关闭结果集。

<!--Device-int (*destroy)(OH_Cursor *cursor)--><!--Device-int (*destroy)(OH_Cursor *cursor)-End-->

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getAsset()

```c
int (*getAsset)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset *value)
```

**描述：**

函数指针，以资产的形式获取当前行中指定列的值。

<!--Device-int (*getAsset)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset *value)--><!--Device-int (*getAsset)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset *value)-End-->

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| [Data_Asset](capi-rdb-data-asset.md) \*value | 该参数是输出参数，请求列的值以[Data_Asset](capi-rdb-data-asset.md)实例写入此变量。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)


### getAssets()

```c
int (*getAssets)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset **value, uint32_t *length)
```

**描述：**

函数指针，以资产数组的形式获取当前行中指定列的值。

<!--Device-int (*getAssets)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset **value, uint32_t *length)--><!--Device-int (*getAssets)(OH_Cursor *cursor, int32_t columnIndex, Data_Asset **value, uint32_t *length)-End-->

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_Cursor](capi-rdb-oh-cursor.md) \*cursor | 表示指向[OH_Cursor](capi-rdb-oh-cursor.md)实例的指针。 |
| int32_t columnIndex | 表示结果集中指定列的索引，索引值从0开始。 |
| [Data_Asset](capi-rdb-data-asset.md) \*\*value | 该参数是输出参数，请求列的值以[Data_Asset](capi-rdb-data-asset.md)实例写入此变量。 |
| uint32_t \*length | 既是入参又是出参：作为入参，需要开发者传入一个uint32_t类型的变量，表示输入缓冲区的大小； <br>作为出参，表示函数执行后，length指向的变量会被更新为实际返回的资产数组的长度。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回操作是否成功，出错时返回对应的错误码。 |

**参考：**

[OH_Cursor](capi-rdb-oh-cursor.md)



