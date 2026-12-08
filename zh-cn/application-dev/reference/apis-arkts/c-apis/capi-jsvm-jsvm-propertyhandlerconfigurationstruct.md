# JSVM_PropertyHandlerConfigurationStruct

```c
typedef struct JSVM_PropertyHandlerConfigurationStruct {...} JSVM_PropertyHandlerConfigurationStruct
```

## 概述

当执行对象的getter、setter、deleter和enumerator操作时，该结构体中对应的函数回调将会触发。

<!--Device-typedef struct JSVM_PropertyHandlerConfigurationStruct {...} JSVM_PropertyHandlerConfigurationStruct--><!--Device-typedef struct JSVM_PropertyHandlerConfigurationStruct {...} JSVM_PropertyHandlerConfigurationStruct-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

**相关模块：** [JSVM](capi-arkts-jsvm.md)

**所在头文件：** [jsvm_types.h](capi-jsvm-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| JSVM_Value (JSVM_CDECL\* genericNamedPropertyGetterCallback)(JSVM_Env env,<br> JSVM_Value name,<br> JSVM_Value thisArg,<br> JSVM_Value namedPropertyData) | 通过获取实例对象的命名属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericNamedPropertySetterCallback)(JSVM_Env env,<br> JSVM_Value name,<br> JSVM_Value property,<br> JSVM_Value thisArg,<br> JSVM_Value namedPropertyData) | 通过设置实例对象的命名属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value property, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value property, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericNamedPropertyDeleterCallback)(JSVM_Env env,<br> JSVM_Value name,<br> JSVM_Value thisArg,<br> JSVM_Value namedPropertyData) | 通过删除实例对象的命名属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericNamedPropertyEnumeratorCallback)(JSVM_Env env,<br> JSVM_Value thisArg,<br> JSVM_Value namedPropertyData) | 通过获取对象上的所有命名属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericIndexedPropertyGetterCallback)(JSVM_Env env,<br> JSVM_Value index,<br> JSVM_Value thisArg,<br> JSVM_Value indexedPropertyData) | 通过获取实例对象的索引属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericIndexedPropertySetterCallback)(JSVM_Env env,<br> JSVM_Value index,<br> JSVM_Value property,<br> JSVM_Value thisArg,<br> JSVM_Value indexedPropertyData) | 通过设置实例对象的索引属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value property, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value property, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericIndexedPropertyDeleterCallback)(JSVM_Env env,<br> JSVM_Value index,<br> JSVM_Value thisArg,<br> JSVM_Value indexedPropertyData) | 通过删除实例对象的索引属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End--> |
| JSVM_Value (JSVM_CDECL\* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env,<br> JSVM_Value thisArg,<br> JSVM_Value indexedPropertyData) | 通过获取对象上的所有索引属性而触发的回调函数。<br><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End--> |
| [JSVM_Value](capi-jsvm-jsvm-value--8h.md) namedPropertyData | 命名属性回调使用的数据。<br><!--Device-JSVM_Value namedPropertyData--><!--Device-JSVM_Value namedPropertyData-End--> |
| [JSVM_Value](capi-jsvm-jsvm-value--8h.md) indexedPropertyData | 索引属性回调使用的数据。<br><!--Device-JSVM_Value indexedPropertyData--><!--Device-JSVM_Value indexedPropertyData-End--> |


### 成员函数

| 名称 | 描述 |
| -- | -- |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyGetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)](#genericnamedpropertygettercallback) | 通过获取实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertySetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value property,JSVM_Value thisArg,JSVM_Value namedPropertyData)](#genericnamedpropertysettercallback) | 通过设置实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)](#genericnamedpropertydeletercallback) | 通过删除实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value namedPropertyData)](#genericnamedpropertyenumeratorcallback) | 通过获取对象上的所有命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyGetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](#genericindexedpropertygettercallback) | 通过获取实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertySetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value property,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](#genericindexedpropertysettercallback) | 通过设置实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](#genericindexedpropertydeletercallback) | 通过删除实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](#genericindexedpropertyenumeratorcallback) | 通过获取对象上的所有索引属性而触发的回调函数。 |

## 成员函数说明

### genericNamedPropertyGetterCallback()

```c
JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述：**

通过获取实例对象的命名属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End-->

### genericNamedPropertySetterCallback()

```c
JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value property,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述：**

通过设置实例对象的命名属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value property, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value property, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End-->

### genericNamedPropertyDeleterCallback()

```c
JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述：**

通过删除实例对象的命名属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value name, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End-->

### genericNamedPropertyEnumeratorCallback()

```c
JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述：**

通过获取对象上的所有命名属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value namedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value namedPropertyData)-End-->

### genericIndexedPropertyGetterCallback()

```c
JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述：**

通过获取实例对象的索引属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End-->

### genericIndexedPropertySetterCallback()

```c
JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value property,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述：**

通过设置实例对象的索引属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value property, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value property, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End-->

### genericIndexedPropertyDeleterCallback()

```c
JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述：**

通过删除实例对象的索引属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env, JSVM_Value index, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End-->

### genericIndexedPropertyEnumeratorCallback()

```c
JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述：**

通过获取对象上的所有索引属性而触发的回调函数。

<!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value indexedPropertyData)--><!--Device-JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env, JSVM_Value thisArg, JSVM_Value indexedPropertyData)-End-->


