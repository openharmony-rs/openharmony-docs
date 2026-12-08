# oh_preferences_value.h

## 概述

提供访问Preferences值（PreferencesValue）对象的接口、枚举类型与数据结构。

**库：** libohpreferences.so

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**相关模块：** [Preferences](capi-arkdata-preferences.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) | OH_PreferencesPair | 定义Preferences使用的KV数据对象类型。 |
| [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) | OH_PreferencesValue | 定义PreferencesValue对象类型。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [Preference_ValueType](#preference_valuetype) | Preference_ValueType | 定义PreferencesValue的数据类型。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [const char \*OH_PreferencesPair_GetKey(const OH_PreferencesPair \*pairs, uint32_t index)](#oh_preferencespair_getkey) | 获取键值对数据中索引对应数据的键。 |
| [const OH_PreferencesValue \*OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair \*pairs, uint32_t index)](#oh_preferencespair_getpreferencesvalue) | 获取键值对数据数组中索引对应的值。 |
| [void OH_PreferencesPair_Destroy(OH_PreferencesPair \*pairs, uint32_t count)](#oh_preferencespair_destroy) | 销毁一个[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)实例。 |
| [Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue \*object)](#oh_preferencesvalue_getvaluetype) | 获取PreferencesValue对象的数据类型。 |
| [int OH_PreferencesValue_GetInt(const OH_PreferencesValue \*object, int \*value)](#oh_preferencesvalue_getint) | 从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取一个整型值。 |
| [int OH_PreferencesValue_GetBool(const OH_PreferencesValue \*object, bool \*value)](#oh_preferencesvalue_getbool) | 从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取一个布尔值。 |
| [int OH_PreferencesValue_GetString(const OH_PreferencesValue \*object, char \*\*value, uint32_t \*valueLen)](#oh_preferencesvalue_getstring) | 从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取字符串。 |
| [OH_PreferencesValue\* OH_PreferencesValue_Create(void)](#oh_preferencesvalue_create) | 创建一个[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例。 |
| [void OH_PreferencesValue_Destroy(OH_PreferencesValue \*value)](#oh_preferencesvalue_destroy) | 销毁一个[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例。 |
| [int OH_PreferencesValue_SetInt(const OH_PreferencesValue \*object, int value)](#oh_preferencesvalue_setint) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置整型值。 |
| [int OH_PreferencesValue_SetBool(const OH_PreferencesValue \*object, bool value)](#oh_preferencesvalue_setbool) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置布尔值。 |
| [int OH_PreferencesValue_SetString(const OH_PreferencesValue \*object, const char \*value)](#oh_preferencesvalue_setstring) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置字符串值。 |
| [int OH_PreferencesValue_SetInt64(const OH_PreferencesValue \*object, int64_t value)](#oh_preferencesvalue_setint64) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置int64值。 |
| [int OH_PreferencesValue_GetInt64(const OH_PreferencesValue \*object, int64_t \*value)](#oh_preferencesvalue_getint64) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的int64值。 |
| [int OH_PreferencesValue_SetDouble(const OH_PreferencesValue \*object, double value)](#oh_preferencesvalue_setdouble) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置double值。 |
| [int OH_PreferencesValue_GetDouble(const OH_PreferencesValue \*object, double \*value)](#oh_preferencesvalue_getdouble) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的double值。 |
| [int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue \*object, const int \*value, uint32_t count)](#oh_preferencesvalue_setintarray) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置整型数组值。 |
| [int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue \*object, int \*\*value, uint32_t \*count)](#oh_preferencesvalue_getintarray) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的整型数组值。 |
| [int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue \*object, const bool \*value, uint32_t count)](#oh_preferencesvalue_setboolarray) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置布尔数组值。 |
| [int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue \*object, bool \*\*value, uint32_t \*count)](#oh_preferencesvalue_getboolarray) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的布尔数组值。 |
| [int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue \*object, const char \*\*value, uint32_t count)](#oh_preferencesvalue_setstringarray) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置字符串数组值。 |
| [int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue \*object, char \*\*\*value, uint32_t \*count)](#oh_preferencesvalue_getstringarray) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的字符串数组值。 |
| [int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue \*object, const int64_t \*value, uint32_t count)](#oh_preferencesvalue_setint64array) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置int64数组值。 |
| [int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue \*object, int64_t \*\*value, uint32_t \*count)](#oh_preferencesvalue_getint64array) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的int64数组值。 |
| [int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue \*object, const double \*value, uint32_t count)](#oh_preferencesvalue_setdoublearray) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置double数组值。 |
| [int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue \*object, double \*\*value, uint32_t \*count)](#oh_preferencesvalue_getdoublearray) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的double数组值。 |
| [int OH_PreferencesValue_SetBlob(const OH_PreferencesValue \*object, const uint8_t \*value, uint32_t count)](#oh_preferencesvalue_setblob) | 为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置二进制值。 |
| [int OH_PreferencesValue_GetBlob(const OH_PreferencesValue \*object, uint8_t \*\*value, uint32_t \*count)](#oh_preferencesvalue_getblob) | 获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的二进制值。 |

## 枚举类型说明

### Preference_ValueType

```c
enum Preference_ValueType
```

**描述：**

定义PreferencesValue的数据类型。

<!--Device-enum Preference_ValueType--><!--Device-enum Preference_ValueType-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

| 枚举项 | 描述 |
| -- | -- |
| PREFERENCE_TYPE_NULL = 0 | 空类型。<br><!--Device-PREFERENCE_TYPE_NULL = 0--><!--Device-PREFERENCE_TYPE_NULL = 0-End--> |
| PREFERENCE_TYPE_INT | 整型类型。<br><!--Device-PREFERENCE_TYPE_INT--><!--Device-PREFERENCE_TYPE_INT-End--> |
| PREFERENCE_TYPE_BOOL | 布尔类型。<br><!--Device-PREFERENCE_TYPE_BOOL--><!--Device-PREFERENCE_TYPE_BOOL-End--> |
| PREFERENCE_TYPE_STRING | 字符串类型。<br><!--Device-PREFERENCE_TYPE_STRING--><!--Device-PREFERENCE_TYPE_STRING-End--> |
| PREFERENCE_TYPE_INT64 | 64位整型类型。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_INT64--><!--Device-PREFERENCE_TYPE_INT64-End--> |
| PREFERENCE_TYPE_DOUBLE | 浮点型类型。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_DOUBLE--><!--Device-PREFERENCE_TYPE_DOUBLE-End--> |
| PREFERENCE_TYPE_INT_ARRAY | 整型数组。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_INT_ARRAY--><!--Device-PREFERENCE_TYPE_INT_ARRAY-End--> |
| PREFERENCE_TYPE_BOOL_ARRAY | 布尔数组。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_BOOL_ARRAY--><!--Device-PREFERENCE_TYPE_BOOL_ARRAY-End--> |
| PREFERENCE_TYPE_STRING_ARRAY | 字符串数组。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_STRING_ARRAY--><!--Device-PREFERENCE_TYPE_STRING_ARRAY-End--> |
| PREFERENCE_TYPE_INT64_ARRAY | 64位整型数组。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_INT64_ARRAY--><!--Device-PREFERENCE_TYPE_INT64_ARRAY-End--> |
| PREFERENCE_TYPE_DOUBLE_ARRAY | 浮点型数组。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_DOUBLE_ARRAY--><!--Device-PREFERENCE_TYPE_DOUBLE_ARRAY-End--> |
| PREFERENCE_TYPE_BLOB | 二进制数据。<br>**起始版本：** 23<br><!--Device-PREFERENCE_TYPE_BLOB--><!--Device-PREFERENCE_TYPE_BLOB-End--> |
| PREFERENCE_TYPE_BUTT | 结束类型。<br><!--Device-PREFERENCE_TYPE_BUTT--><!--Device-PREFERENCE_TYPE_BUTT-End--> |


## 函数说明

### OH_PreferencesPair_GetKey()

```c
const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)
```

**描述：**

获取键值对数据中索引对应数据的键。

<!--Device-const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)--><!--Device-const char *OH_PreferencesPair_GetKey(const OH_PreferencesPair *pairs, uint32_t index)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | 目标键值对数据[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)的指针。 |
| uint32_t index | 目标键值对数据[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)的索引值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| const char \* | 如果操作成功，返回获取到的键的指针。操作失败或传参不合法返回空指针。 |

**参考：**

OH_PreferencesPair


### OH_PreferencesPair_GetPreferencesValue()

```c
const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)
```

**描述：**

获取键值对数据数组中索引对应的值。

<!--Device-const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)--><!--Device-const OH_PreferencesValue *OH_PreferencesPair_GetPreferencesValue(const OH_PreferencesPair *pairs, uint32_t index)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | 目标键值对数据[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)的指针。 |
| uint32_t index | 目标键值对数据[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)的索引值，取值范围[0, count-1]（count为pairs数组长度）。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [const OH_PreferencesValue \*](capi-preferences-oh-preferencesvalue.md) | 如果操作成功，返回获取到的值对象的指针。操作失败或传参不合法返回空指针。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesPair_Destroy()

```c
void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)
```

**描述：**

销毁一个[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)实例。

<!--Device-void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)--><!--Device-void OH_PreferencesPair_Destroy(OH_PreferencesPair *pairs, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PreferencesPair](capi-preferences-oh-preferencespair.md) \*pairs | 指向目标[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)实例的指针。 |
| uint32_t count | 需要销毁的KV数组大小。 |

**参考：**

OH_PreferencesPair


### OH_PreferencesValue_GetValueType()

```c
Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)
```

**描述：**

获取PreferencesValue对象的数据类型。

<!--Device-Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)--><!--Device-Preference_ValueType OH_PreferencesValue_GetValueType(const OH_PreferencesValue *object)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [Preference_ValueType](capi-oh-preferences-value-h.md#preference_valuetype) | 返回获取到的数据类型枚举。若返回数据类型枚举为PREFERENCE_TYPE_NULL，代表传参不合法。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetInt()

```c
int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)
```

**描述：**

从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取一个整型值。

<!--Device-int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)--><!--Device-int OH_PreferencesValue_GetInt(const OH_PreferencesValue *object, int *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)的指针。 |
| int \*value | 该参数作为出参使用，表示指向获取到的整型值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetBool()

```c
int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)
```

**描述：**

从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取一个布尔值。

<!--Device-int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)--><!--Device-int OH_PreferencesValue_GetBool(const OH_PreferencesValue *object, bool *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)的指针。 |
| bool \*value | 该参数作为出参使用，表示指向获取到的布尔值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetString()

```c
int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)
```

**描述：**

从PreferencesValue对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)中获取字符串。

<!--Device-int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)--><!--Device-int OH_PreferencesValue_GetString(const OH_PreferencesValue *object, char **value, uint32_t *valueLen)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 对象[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)的指针。 |
| char \*\*value | 该参数作为出参使用，表示指向获取到的字符串的二级指针，使用完毕后需要调用释放函数[OH_Preferences_FreeString](capi-oh-preferences-h.md#oh_preferences_freestring)释放内存。 |
| uint32_t \*valueLen | 该参数作为出参使用，表示指向获取到的字符串长度的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_Create()

```c
OH_PreferencesValue* OH_PreferencesValue_Create(void)
```

**描述：**

创建一个[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例。

<!--Device-OH_PreferencesValue* OH_PreferencesValue_Create(void)--><!--Device-OH_PreferencesValue* OH_PreferencesValue_Create(void)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_PreferencesValue\*](capi-preferences-oh-preferencesvalue.md) | 如果操作成功，返回指向[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)值对象的指针，否则返回nullptr。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_Destroy()

```c
void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)
```

**描述：**

销毁一个[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例。

<!--Device-void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)--><!--Device-void OH_PreferencesValue_Destroy(OH_PreferencesValue *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*value | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetInt()

```c
int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置整型值。

<!--Device-int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)--><!--Device-int OH_PreferencesValue_SetInt(const OH_PreferencesValue *object, int value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| int value | 需要设置的整型值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetBool()

```c
int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置布尔值。

<!--Device-int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)--><!--Device-int OH_PreferencesValue_SetBool(const OH_PreferencesValue *object, bool value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| bool value | 需要设置的布尔值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetString()

```c
int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置字符串值。

<!--Device-int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)--><!--Device-int OH_PreferencesValue_SetString(const OH_PreferencesValue *object, const char *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const char \*value | 需要设置的字符串值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetInt64()

```c
int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置int64值。

<!--Device-int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)--><!--Device-int OH_PreferencesValue_SetInt64(const OH_PreferencesValue *object, int64_t value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| int64_t value | 需要设置的int64值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetInt64()

```c
int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的int64值。

<!--Device-int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)--><!--Device-int OH_PreferencesValue_GetInt64(const OH_PreferencesValue *object, int64_t *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| int64_t \*value | 指向获取到的int64值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetDouble()

```c
int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置double值。

<!--Device-int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)--><!--Device-int OH_PreferencesValue_SetDouble(const OH_PreferencesValue *object, double value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| double value | 需要设置的double值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetDouble()

```c
int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的double值。

<!--Device-int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)--><!--Device-int OH_PreferencesValue_GetDouble(const OH_PreferencesValue *object, double *value)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| double \*value | 指向获取到的double值的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetIntArray()

```c
int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置整型数组值。

<!--Device-int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetIntArray(const OH_PreferencesValue *object, const int *value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const int \*value | 需要设置的整型数组值。 |
| uint32_t count | 需要设置的数组大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetIntArray()

```c
int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的整型数组值。

<!--Device-int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetIntArray(const OH_PreferencesValue *object, int **value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| int \*\*value | 指向获取到的整型数组值的二级指针。 |
| uint32_t \*count | 指向获取到的数组大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetBoolArray()

```c
int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置布尔数组值。

<!--Device-int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetBoolArray(const OH_PreferencesValue *object, const bool *value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const bool \*value | 需要设置的布尔数组值。 |
| uint32_t count | 需要设置的数组大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetBoolArray()

```c
int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的布尔数组值。

<!--Device-int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetBoolArray(const OH_PreferencesValue *object, bool **value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| bool \*\*value | 指向获取到的布尔数组值的二级指针。 |
| uint32_t \*count | 指向获取到的数组大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetStringArray()

```c
int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置字符串数组值。

<!--Device-int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetStringArray(const OH_PreferencesValue *object, const char **value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const char \*\*value | 需要设置的字符串数组值。 |
| uint32_t count | 需要设置的数组大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetStringArray()

```c
int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的字符串数组值。

<!--Device-int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetStringArray(const OH_PreferencesValue *object, char ***value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| char \*\*\*value | 指向获取到的字符串数组值的三级指针。 |
| uint32_t \*count | 指向获取到的数组大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetInt64Array()

```c
int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置int64数组值。

<!--Device-int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetInt64Array(const OH_PreferencesValue *object, const int64_t *value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const int64_t \*value | 需要设置的int64数组值。 |
| uint32_t count | 需要设置的数组大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetInt64Array()

```c
int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的int64数组值。

<!--Device-int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetInt64Array(const OH_PreferencesValue *object, int64_t **value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| int64_t \*\*value | 指向获取到的int64数组值的二级指针。 |
| uint32_t \*count | 指向获取到的数组大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetDoubleArray()

```c
int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置double数组值。

<!--Device-int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetDoubleArray(const OH_PreferencesValue *object, const double *value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const double \*value | 需要设置的double数组值。 |
| uint32_t count | 需要设置的数组大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetDoubleArray()

```c
int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的double数组值。

<!--Device-int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetDoubleArray(const OH_PreferencesValue *object, double **value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| double \*\*value | 指向获取到的double数组值的二级指针。 |
| uint32_t \*count | 指向获取到的数组大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_SetBlob()

```c
int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)
```

**描述：**

为[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例设置二进制值。

<!--Device-int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)--><!--Device-int OH_PreferencesValue_SetBlob(const OH_PreferencesValue *object, const uint8_t *value, uint32_t count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| const uint8_t \*value | 需要设置的二进制值。 |
| uint32_t count | 指向需要设置的二进制数据大小。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue


### OH_PreferencesValue_GetBlob()

```c
int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)
```

**描述：**

获取[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的二进制值。

<!--Device-int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)--><!--Device-int OH_PreferencesValue_GetBlob(const OH_PreferencesValue *object, uint8_t **value, uint32_t *count)-End-->

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md) \*object | 指向目标[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)实例的指针。 |
| uint8_t \*\*value | 指向获取到的二进制值的二级指针。 |
| uint32_t \*count | 指向获取到的二进制大小的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回执行的错误码。<br>若错误码为PREFERENCES_OK，表示操作成功。<br>若错误码为PREFERENCES_ERROR_INVALID_PARAM，表示参数不合法。<br>若错误码为PREFERENCES_ERROR_STORAGE，表示存储异常。<br>若错误码为PREFERENCES_ERROR_MALLOC，表示内存分配失败。 |

**参考：**

OH_PreferencesValue



