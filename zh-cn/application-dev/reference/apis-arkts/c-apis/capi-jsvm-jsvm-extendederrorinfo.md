# JSVM_ExtendedErrorInfo

```c
typedef struct JSVM_ExtendedErrorInfo {...} JSVM_ExtendedErrorInfo
```

## 概述

扩展的异常信息。

<!--Device-typedef struct JSVM_ExtendedErrorInfo {...} JSVM_ExtendedErrorInfo--><!--Device-typedef struct JSVM_ExtendedErrorInfo {...} JSVM_ExtendedErrorInfo-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

**相关模块：** [JSVM](capi-arkts-jsvm.md)

**所在头文件：** [jsvm_types.h](capi-jsvm-types-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| const char\* errorMessage | UTF-8编码的字符串，包含异常信息描述。<br><!--Device-const char* errorMessage--><!--Device-const char* errorMessage-End--> |
| void\* engineReserved | 特定于VM的详细异常信息。目前尚未为任何VM实现此功能。<br><!--Device-void* engineReserved--><!--Device-void* engineReserved-End--> |
| uint32_t engineErrorCode | 特定于VM的异常代码。目前尚未为任何VM实现此功能。<br><!--Device-uint32_t engineErrorCode--><!--Device-uint32_t engineErrorCode-End--> |
| [JSVM_Status](capi-jsvm-types-h.md#jsvm_status) errorCode | 源自最后一个异常的JSVM-API状态代码。<br><!--Device-JSVM_Status errorCode--><!--Device-JSVM_Status errorCode-End--> |


