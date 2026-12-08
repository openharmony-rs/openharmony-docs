# JSVM_CallbackStruct

```c
typedef struct JSVM_CallbackStruct {...} JSVM_CallbackStruct
```

## 概述

用户提供的native回调函数的指针和数据，这些函数通过JSVM-API接口暴露给JavaScript。

<!--Device-typedef struct JSVM_CallbackStruct {...} JSVM_CallbackStruct--><!--Device-typedef struct JSVM_CallbackStruct {...} JSVM_CallbackStruct-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

**相关模块：** [JSVM](capi-arkts-jsvm.md)

**所在头文件：** [jsvm_types.h](capi-jsvm-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| JSVM_Value(JSVM_CDECL\* callback)(JSVM_Env env,<br> JSVM_CallbackInfo info) | 用户提供的native回调函数的指针。<br><!--Device-JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env, JSVM_CallbackInfo info)--><!--Device-JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env, JSVM_CallbackInfo info)-End--> |
| void\* data | 用户提供的native回调函数的数据。<br><!--Device-void* data--><!--Device-void* data-End--> |


### 成员函数

| 名称 | 描述 |
| -- | -- |
| [JSVM_Value(JSVM_CDECL\* callback)(JSVM_Env env,JSVM_CallbackInfo info)](#callback) | 用户提供的native回调函数的指针。 |

## 成员函数说明

### callback()

```c
JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env,JSVM_CallbackInfo info)
```

**描述：**

用户提供的native回调函数的指针。

<!--Device-JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env, JSVM_CallbackInfo info)--><!--Device-JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env, JSVM_CallbackInfo info)-End-->


