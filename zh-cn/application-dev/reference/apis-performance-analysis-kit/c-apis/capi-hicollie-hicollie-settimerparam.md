# HiCollie_SetTimerParam

```c
typedef struct HiCollie_SetTimerParam {...} HiCollie_SetTimerParam
```

## 概述

定义OH_HiCollie_SetTimer函数的输入参数，用于设置定时器监控任务的名称、任务超时时间阈值、超时回调函数及执行动作标志。 使用场景：适用于需要监控任务执行时间的场景，帮助开发者监控和处理任务超时问题。

<!--Device-struct HiCollie_SetTimerParam {...}--><!--Device-struct HiCollie_SetTimerParam {...}-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

**相关模块：** [HiCollie](capi-performance-analysis-kit-hicollie.md)

**所在头文件：** [hicollie.h](capi-hicollie-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| const char \*name | timer任务名称。任务名称不可为空。<br><!--Device-const char *name--><!--Device-const char *name-End--> |
| unsigned int timeout | 任务超时时间阈值，单位：s，取值为大于0的正整数。当任务执行时间超过该阈值时，将触发超时处理机制。建议根据实际业务场景设置。<br><!--Device-unsigned int timeout--><!--Device-unsigned int timeout-End--> |
| [OH_HiCollie_Callback](capi-hicollie-h.md#oh_hicollie_callback) func | 超时发生时执行的回调函数。<br><!--Device-OH_HiCollie_Callback func--><!--Device-OH_HiCollie_Callback func-End--> |
| void \*arg | 回调函数的参数。<br><!--Device-void *arg--><!--Device-void *arg-End--> |
| [HiCollie_Flag](capi-hicollie-h.md#hicollie_flag) flag | 超时发生时执行的动作，参考[HiCollie_Flag](capi-hicollie-h.md#hicollie_flag)。<br><!--Device-HiCollie_Flag flag--><!--Device-HiCollie_Flag flag-End--> |


