# hicollie.h

## 概述

HiCollie模块提供检测业务线程卡死卡顿以及上报卡死事件的能力。

**库：** libohhicollie.so

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**相关模块：** [HiCollie](capi-performance-analysis-kit-hicollie.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [HiCollie_DetectionParam](capi-hicollie-hicollie-detectionparam.md) | HiCollie_DetectionParam | 检测业务线程卡顿的相关参数，可用于应用线程卡顿检测与分析等场景。请注意，从API version 12及以上支持。 |
| [HiCollie_SetTimerParam](capi-hicollie-hicollie-settimerparam.md) | HiCollie_SetTimerParam | 定义OH_HiCollie_SetTimer函数的输入参数，用于设置定时器监控任务的名称、任务超时时间阈值、超时回调函数及执行动作标志。 使用场景：适用于需要监控任务执行时间的场景，帮助开发者监控和处理任务超时问题。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [HiCollie_ErrorCode](#hicollie_errorcode) | HiCollie_ErrorCode | 错误码定义。 |
| [HiCollie_Flag](#hicollie_flag) | HiCollie_Flag | 定义函数执行超时时发生的动作。 |
| [OH_HiCollie_Freeze_Type](#oh_hicollie_freeze_type) | OH_HiCollie_Freeze_Type | 定义FreezeCallback返回的冻屏事件类型。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (\*OH_HiCollie_Task)(void)](#oh_hicollie_task) | OH_HiCollie_Task | 在业务线程卡死检测中，通过实现该函数来检测业务线程是否卡住。 HiCollie将在业务线程中每3秒调用一次该函数。 例如：该函数可实现向业务线程发送消息，在业务线程接收到消息之后，设置一个标记，检查这个标记，确定业务线程是否卡住。 |
| [typedef void (\*OH_HiCollie_BeginFunc)(const char\* eventName)](#oh_hicollie_beginfunc) | OH_HiCollie_BeginFunc | 卡顿检测中，需要在业务线程处理事件前后各插入一个桩函数。该函数在每个事件处理前插入。 由HiCollie检查事件的执行时间。如果超过预设阈值，上报jank事件。 该函数在每个事件处理前插入。 |
| [typedef void (\*OH_HiCollie_EndFunc)(const char\* eventName)](#oh_hicollie_endfunc) | OH_HiCollie_EndFunc | 卡顿检测中，该函数用于记录业务线程处理事件的结束时间。该函数在每个事件处理后插入。 由HiCollie检查事件的执行时间。如果超过预设阈值，上报jank事件。 该函数在每个事件处理后插入。 |
| [HiCollie_ErrorCode OH_HiCollie_Init_StuckDetection(OH_HiCollie_Task task)](#oh_hicollie_init_stuckdetection) | - | 注册应用业务线程卡死的周期性检测任务。用户实现回调函数, 用于定时检测业务线程卡死情况。 默认检测时间：3s上报BUSSINESS_THREAD_BLOCK_3S告警事件，6s上报BUSSINESS_THREAD_BLOCK_6S卡死事件。 |
| [HiCollie_ErrorCode OH_HiCollie_Init_StuckDetectionWithTimeout(OH_HiCollie_Task task, uint32_t stuckTimeout)](#oh_hicollie_init_stuckdetectionwithtimeout) | - | 注册应用业务线程卡死的周期性检测任务。用户实现回调函数, 用于定时检测业务线程卡死情况。 开发者可以设置卡死检测时间，可设置的时间范围：[3, 15]，单位：秒。 |
| [HiCollie_ErrorCode OH_HiCollie_Init_JankDetection(OH_HiCollie_BeginFunc\* beginFunc, OH_HiCollie_EndFunc\* endFunc, HiCollie_DetectionParam param)](#oh_hicollie_init_jankdetection) | - | 注册应用业务线程卡顿检测的回调函数。 线程卡顿监控功能需要开发者实现两个卡顿检测回调函数, 分别放在业务线程处理事件的前后。作为插桩函数，监控业务线程处理事件执行情况。 |
| [HiCollie_ErrorCode OH_HiCollie_Report(bool\* isSixSecond)](#oh_hicollie_report) | - | 上报应用业务线程卡死事件，生成卡死故障日志，辅助定位应用卡死问题。 先调用OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口，初始化检测的task； 如果task任务超时，结合业务逻辑，调用OH_HiCollie_Report接口上报卡死事件。 |
| [HiCollie_ErrorCode OH_HiCollie_ReportInputBlock()](#oh_hicollie_reportinputblock) | - | 上报应用输入无响应事件，生成卡死故障日志，辅助定位应用卡死问题。如果在PC或平板设备上，还会弹窗提示用户继续等待或关闭应用，其他设备不会弹窗。建议如下两种方式使用该接口。 方式一（推荐）：配合OH_HiCollie_Report、OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口使用， 业务线程通过上述接口周期性检测自身卡死情况，当满足业务线程卡死且有输入事件（如屏幕点击、鼠标点击、键盘输入等）条件时再调用OH_HiCollie_ReportInputBlock接口。 方式二：业务线程不通过OH_HiCollie_Report、OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口也能检测自身卡死情况， 则应用结合业务线程卡死情况和输入事件再调用OH_HiCollie_ReportInputBlock接口。 |
| [typedef void (\*OH_HiCollie_Callback)(void\*)](#oh_hicollie_callback) | OH_HiCollie_Callback | 当用户调用[OH_HiCollie_SetTimer](capi-hicollie-h.md#oh_hicollie_settimer)后，未在其自定义的任务超时时间阈值内调用[OH_HiCollie_CancelTimer](capi-hicollie-h.md#oh_hicollie_canceltimer)，回调函数将被执行。 |
| [HiCollie_ErrorCode OH_HiCollie_SetTimer(HiCollie_SetTimerParam param, int \*id)](#oh_hicollie_settimer) | - | 注册定时器，用于检测函数或代码块执行是否超过自定义时间。 结合OH_HiCollie_CancelTimer接口配套使用，应在调用耗时的函数之前使用。 |
| [void OH_HiCollie_CancelTimer(int id)](#oh_hicollie_canceltimer) | - | 取消定时器。 结合OH_HiCollie_SetTimer接口配套使用，执行函数或代码块后使用，OH_HiCollie_CancelTimer通过id将该任务取消； 若未在自定义时间内取消，则执行回调函数，在特定自定义超时动作下，生成故障日志。 |
| [typedef size_t (\*OH_HiCollie_FreezeCallback)(OH_HiCollie_Freeze_Type type, void\* buffer, size_t size)](#oh_hicollie_freezecallback) | OH_HiCollie_FreezeCallback | 冻屏事件使用的回调。 |
| [void\* OH_HiCollie_SetFreezeCallback(OH_HiCollie_FreezeCallback callback)](#oh_hicollie_setfreezecallback) | - | 将冻屏回调设置进系统，系统将在冻屏事件发生时回调此函数。 |
| [HiCollie_ErrorCode OH_HiCollie_AssociateProcessReport(bool isFreezeEvent)](#oh_hicollie_associateprocessreport) | - | 报告一个进程的冻屏事件，此时会生成APP_HICOLLIE类型HiAppEvent事件。 |

## 枚举类型说明

### HiCollie_ErrorCode

```c
enum HiCollie_ErrorCode
```

**描述：**

错误码定义。

<!--Device-enum HiCollie_ErrorCode--><!--Device-enum HiCollie_ErrorCode-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| HICOLLIE_SUCCESS = 0 | 成功。<br>**起始版本：** 12<br><!--Device-HICOLLIE_SUCCESS = 0--><!--Device-HICOLLIE_SUCCESS = 0-End--> |
| HICOLLIE_INVALID_ARGUMENT = 401 | 无效参数。<br>**起始版本：** 12<br><!--Device-HICOLLIE_INVALID_ARGUMENT = 401--><!--Device-HICOLLIE_INVALID_ARGUMENT = 401-End--> |
| HICOLLIE_WRONG_THREAD_CONTEXT = 29800001 | 调用线程错误。<br>**起始版本：** 12<br><!--Device-HICOLLIE_WRONG_THREAD_CONTEXT = 29800001--><!--Device-HICOLLIE_WRONG_THREAD_CONTEXT = 29800001-End--> |
| HICOLLIE_REMOTE_FAILED = 29800002 | 远程调用错误。<br>**起始版本：** 12<br><!--Device-HICOLLIE_REMOTE_FAILED = 29800002--><!--Device-HICOLLIE_REMOTE_FAILED = 29800002-End--> |
| HICOLLIE_INVALID_TIMER_NAME = 29800003 | 无效的计时器名称。<br>**起始版本：** 18<br><!--Device-HICOLLIE_INVALID_TIMER_NAME = 29800003--><!--Device-HICOLLIE_INVALID_TIMER_NAME = 29800003-End--> |
| HICOLLIE_INVALID_TIMEOUT_VALUE = 29800004 | 无效的函数执行超时时间阈值。<br>**起始版本：** 18<br><!--Device-HICOLLIE_INVALID_TIMEOUT_VALUE = 29800004--><!--Device-HICOLLIE_INVALID_TIMEOUT_VALUE = 29800004-End--> |
| HICOLLIE_WRONG_PROCESS_CONTEXT = 29800005 | 函数执行超时检测接入进程错误。<br>**起始版本：** 18<br><!--Device-HICOLLIE_WRONG_PROCESS_CONTEXT = 29800005--><!--Device-HICOLLIE_WRONG_PROCESS_CONTEXT = 29800005-End--> |
| HICOLLIE_WRONG_TIMER_ID_OUTPUT_PARAM = 29800006 | 用于保存返回的计时器id的指针不应为NULL。<br>**起始版本：** 18<br><!--Device-HICOLLIE_WRONG_TIMER_ID_OUTPUT_PARAM = 29800006--><!--Device-HICOLLIE_WRONG_TIMER_ID_OUTPUT_PARAM = 29800006-End--> |
| OH_HICOLLIE_REACH_REPORT_LIMIT = 29800007 | 上报频率超过限制。<br>**起始版本：** 24<br><!--Device-OH_HICOLLIE_REACH_REPORT_LIMIT = 29800007--><!--Device-OH_HICOLLIE_REACH_REPORT_LIMIT = 29800007-End--> |

### HiCollie_Flag

```c
enum HiCollie_Flag
```

**描述：**

定义函数执行超时时发生的动作。

<!--Device-enum HiCollie_Flag--><!--Device-enum HiCollie_Flag-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| HICOLLIE_FLAG_DEFAULT = (~0) | 默认动作，生成日志及执行恢复动作。<br><!--Device-HICOLLIE_FLAG_DEFAULT = (~0)--><!--Device-HICOLLIE_FLAG_DEFAULT = (~0)-End--> |
| HICOLLIE_FLAG_NOOP = (0) | 仅执行回调函数。<br><!--Device-HICOLLIE_FLAG_NOOP = (0)--><!--Device-HICOLLIE_FLAG_NOOP = (0)-End--> |
| HICOLLIE_FLAG_LOG = (1 << 0) | 生成日志。<br><!--Device-HICOLLIE_FLAG_LOG = (1 << 0)--><!--Device-HICOLLIE_FLAG_LOG = (1 << 0)-End--> |
| HICOLLIE_FLAG_RECOVERY = (1 << 1) | 执行恢复动作。<br><!--Device-HICOLLIE_FLAG_RECOVERY = (1 << 1)--><!--Device-HICOLLIE_FLAG_RECOVERY = (1 << 1)-End--> |

### OH_HiCollie_Freeze_Type

```c
enum OH_HiCollie_Freeze_Type
```

**描述：**

定义FreezeCallback返回的冻屏事件类型。

<!--Device-enum OH_HiCollie_Freeze_Type--><!--Device-enum OH_HiCollie_Freeze_Type-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 24

| 枚举项 | 描述 |
| -- | -- |
| OH_THREAD_BLOCK_3S | 主线程超时一个周期。<br>**起始版本：** 24<br><!--Device-OH_THREAD_BLOCK_3S--><!--Device-OH_THREAD_BLOCK_3S-End--> |
| OH_THREAD_BLOCK_6S | 主线程超时两个周期。<br>**起始版本：** 24<br><!--Device-OH_THREAD_BLOCK_6S--><!--Device-OH_THREAD_BLOCK_6S-End--> |
| OH_LIFECYCLE_HALF_TIMEOUT | Ability生命周期超时一个周期。<br>**起始版本：** 24<br><!--Device-OH_LIFECYCLE_HALF_TIMEOUT--><!--Device-OH_LIFECYCLE_HALF_TIMEOUT-End--> |
| OH_LIFECYCLE_TIMEOUT | Ability生命周期超时两个周期。<br>**起始版本：** 24<br><!--Device-OH_LIFECYCLE_TIMEOUT--><!--Device-OH_LIFECYCLE_TIMEOUT-End--> |
| OH_APP_INPUT_BLOCK | 输入事件超时。<br>**起始版本：** 24<br><!--Device-OH_APP_INPUT_BLOCK--><!--Device-OH_APP_INPUT_BLOCK-End--> |
| OH_BUSINESS_THREAD_BLOCK_3S | 通过[OH_HiCollie_Report](capi-hicollie-h.md#oh_hicollie_report)上报3秒冻屏事件。<br>**起始版本：** 24<br><!--Device-OH_BUSINESS_THREAD_BLOCK_3S--><!--Device-OH_BUSINESS_THREAD_BLOCK_3S-End--> |
| OH_BUSINESS_THREAD_BLOCK_6S | 通过[OH_HiCollie_Report](capi-hicollie-h.md#oh_hicollie_report)上报6秒冻屏事件。<br>**起始版本：** 24<br><!--Device-OH_BUSINESS_THREAD_BLOCK_6S--><!--Device-OH_BUSINESS_THREAD_BLOCK_6S-End--> |
| OH_BUSINESS_INPUT_BLOCK | 通过[OH_HiCollie_ReportInputBlock](capi-hicollie-h.md#oh_hicollie_reportinputblock)上报冻屏事件。<br>**起始版本：** 24<br><!--Device-OH_BUSINESS_INPUT_BLOCK--><!--Device-OH_BUSINESS_INPUT_BLOCK-End--> |


## 函数说明

### OH_HiCollie_Task()

```c
typedef void (*OH_HiCollie_Task)(void)
```

**描述：**

在业务线程卡死检测中，通过实现该函数来检测业务线程是否卡住。 HiCollie将在业务线程中每3秒调用一次该函数。 例如：该函数可实现向业务线程发送消息，在业务线程接收到消息之后，设置一个标记，检查这个标记，确定业务线程是否卡住。

<!--Device-typedef void (*OH_HiCollie_Task)(void)--><!--Device-typedef void (*OH_HiCollie_Task)(void)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

### OH_HiCollie_BeginFunc()

```c
typedef void (*OH_HiCollie_BeginFunc)(const char* eventName)
```

**描述：**

卡顿检测中，需要在业务线程处理事件前后各插入一个桩函数。该函数在每个事件处理前插入。 由HiCollie检查事件的执行时间。如果超过预设阈值，上报jank事件。 该函数在每个事件处理前插入。

<!--Device-typedef void (*OH_HiCollie_BeginFunc)(const char* eventName)--><!--Device-typedef void (*OH_HiCollie_BeginFunc)(const char* eventName)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* eventName | 业务线程处理事件的名字。 |

### OH_HiCollie_EndFunc()

```c
typedef void (*OH_HiCollie_EndFunc)(const char* eventName)
```

**描述：**

卡顿检测中，该函数用于记录业务线程处理事件的结束时间。该函数在每个事件处理后插入。 由HiCollie检查事件的执行时间。如果超过预设阈值，上报jank事件。 该函数在每个事件处理后插入。

<!--Device-typedef void (*OH_HiCollie_EndFunc)(const char* eventName)--><!--Device-typedef void (*OH_HiCollie_EndFunc)(const char* eventName)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| const char\* eventName | 业务线程处理事件的名字。 |

### OH_HiCollie_Init_StuckDetection()

```c
HiCollie_ErrorCode OH_HiCollie_Init_StuckDetection(OH_HiCollie_Task task)
```

**描述：**

注册应用业务线程卡死的周期性检测任务。用户实现回调函数, 用于定时检测业务线程卡死情况。 默认检测时间：3s上报BUSSINESS_THREAD_BLOCK_3S告警事件，6s上报BUSSINESS_THREAD_BLOCK_6S卡死事件。

<!--Device-HiCollie_ErrorCode OH_HiCollie_Init_StuckDetection(OH_HiCollie_Task task)--><!--Device-HiCollie_ErrorCode OH_HiCollie_Init_StuckDetection(OH_HiCollie_Task task)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_HiCollie_Task](capi-hicollie-h.md#oh_hicollie_task) task | 每3秒执行一次的周期性检测任务，用于检测业务线程是否卡住。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_WRONG_THREAD_CONTEXT](capi-hicollie-h.md#hicollie_errorcode) 29800001 - 调用线程错误。仅能在非主线程中调用该函数。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_Init_StuckDetectionWithTimeout()

```c
HiCollie_ErrorCode OH_HiCollie_Init_StuckDetectionWithTimeout(OH_HiCollie_Task task, uint32_t stuckTimeout)
```

**描述：**

注册应用业务线程卡死的周期性检测任务。用户实现回调函数, 用于定时检测业务线程卡死情况。 开发者可以设置卡死检测时间，可设置的时间范围：[3, 15]，单位：秒。

<!--Device-HiCollie_ErrorCode OH_HiCollie_Init_StuckDetectionWithTimeout(OH_HiCollie_Task task, uint32_t stuckTimeout)--><!--Device-HiCollie_ErrorCode OH_HiCollie_Init_StuckDetectionWithTimeout(OH_HiCollie_Task task, uint32_t stuckTimeout)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_HiCollie_Task](capi-hicollie-h.md#oh_hicollie_task) task | 每stuckTimeout时间执行一次的周期性检测任务，用于检测业务线程是否卡住。 |
| uint32_t stuckTimeout | 检测业务线程卡死时间。任务执行超过stuckTimeout时间上报卡死告警事件；任务超过stuckTimeout * 2时间上报卡死事件。 单位：秒。规定：最大值15秒，最小值3秒。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_INVALID_ARGUMENT](capi-hicollie-h.md#hicollie_errorcode) 401 - 卡死检测时间设置错误。[HICOLLIE_WRONG_THREAD_CONTEXT](capi-hicollie-h.md#hicollie_errorcode) 29800001 - 调用线程错误。仅能在非主线程中调用该函数。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_Init_JankDetection()

```c
HiCollie_ErrorCode OH_HiCollie_Init_JankDetection(OH_HiCollie_BeginFunc* beginFunc, OH_HiCollie_EndFunc* endFunc, HiCollie_DetectionParam param)
```

**描述：**

注册应用业务线程卡顿检测的回调函数。 线程卡顿监控功能需要开发者实现两个卡顿检测回调函数, 分别放在业务线程处理事件的前后。作为插桩函数，监控业务线程处理事件执行情况。

<!--Device-HiCollie_ErrorCode OH_HiCollie_Init_JankDetection(OH_HiCollie_BeginFunc* beginFunc, OH_HiCollie_EndFunc* endFunc, HiCollie_DetectionParam param)--><!--Device-HiCollie_ErrorCode OH_HiCollie_Init_JankDetection(OH_HiCollie_BeginFunc* beginFunc, OH_HiCollie_EndFunc* endFunc, HiCollie_DetectionParam param)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_HiCollie_BeginFunc](capi-hicollie-h.md#oh_hicollie_beginfunc)\* beginFunc | 检测业务线程处理事件前的函数。 |
| [OH_HiCollie_EndFunc](capi-hicollie-h.md#oh_hicollie_endfunc)\* endFunc | 检测业务线程处理事件后的函数。 |
| [HiCollie_DetectionParam](capi-hicollie-hicollie-detectionparam.md) param | 扩展参数以供将来使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_INVALID_ARGUMENT](capi-hicollie-h.md#hicollie_errorcode) 401 - 开始函数和结束函数两者都必须有值或为空，否则将返回该错误值。[HICOLLIE_WRONG_THREAD_CONTEXT](capi-hicollie-h.md#hicollie_errorcode) 29800001 - 调用线程错误。仅能在非主线程中调用该函数。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_Report()

```c
HiCollie_ErrorCode OH_HiCollie_Report(bool* isSixSecond)
```

**描述：**

上报应用业务线程卡死事件，生成卡死故障日志，辅助定位应用卡死问题。 先调用OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口，初始化检测的task； 如果task任务超时，结合业务逻辑，调用OH_HiCollie_Report接口上报卡死事件。

<!--Device-HiCollie_ErrorCode OH_HiCollie_Report(bool* isSixSecond)--><!--Device-HiCollie_ErrorCode OH_HiCollie_Report(bool* isSixSecond)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool\* isSixSecond | 布尔指针。如果卡住6秒，则为true。如果卡住3秒，则为false。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_INVALID_ARGUMENT](capi-hicollie-h.md#hicollie_errorcode) 401 - 开始函数和结束函数两者都必须有值或为空，否则将返回该错误值。[HICOLLIE_WRONG_THREAD_CONTEXT](capi-hicollie-h.md#hicollie_errorcode) 29800001 - 调用线程错误。仅能在非主线程中调用该函数。[HICOLLIE_REMOTE_FAILED](capi-hicollie-h.md#hicollie_errorcode) 29800002 - 远程调用错误。请求IPC远程服务失败。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_ReportInputBlock()

```c
HiCollie_ErrorCode OH_HiCollie_ReportInputBlock()
```

**描述：**

上报应用输入无响应事件，生成卡死故障日志，辅助定位应用卡死问题。如果在PC或平板设备上，还会弹窗提示用户继续等待或关闭应用，其他设备不会弹窗。建议如下两种方式使用该接口。 方式一（推荐）：配合OH_HiCollie_Report、OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口使用， 业务线程通过上述接口周期性检测自身卡死情况，当满足业务线程卡死且有输入事件（如屏幕点击、鼠标点击、键盘输入等）条件时再调用OH_HiCollie_ReportInputBlock接口。 方式二：业务线程不通过OH_HiCollie_Report、OH_HiCollie_Init_StuckDetection或OH_HiCollie_Init_StuckDetectionWithTimeout接口也能检测自身卡死情况， 则应用结合业务线程卡死情况和输入事件再调用OH_HiCollie_ReportInputBlock接口。

<!--Device-HiCollie_ErrorCode OH_HiCollie_ReportInputBlock()--><!--Device-HiCollie_ErrorCode OH_HiCollie_ReportInputBlock()-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 24

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_REMOTE_FAILED](capi-hicollie-h.md#hicollie_errorcode) 29800002 - 远程调用错误。请求IPC远程服务失败。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_Callback()

```c
typedef void (*OH_HiCollie_Callback)(void*)
```

**描述：**

当用户调用[OH_HiCollie_SetTimer](capi-hicollie-h.md#oh_hicollie_settimer)后，未在其自定义的任务超时时间阈值内调用[OH_HiCollie_CancelTimer](capi-hicollie-h.md#oh_hicollie_canceltimer)，回调函数将被执行。

<!--Device-typedef void (*OH_HiCollie_Callback)(void*)--><!--Device-typedef void (*OH_HiCollie_Callback)(void*)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

### OH_HiCollie_SetTimer()

```c
HiCollie_ErrorCode OH_HiCollie_SetTimer(HiCollie_SetTimerParam param, int *id)
```

**描述：**

注册定时器，用于检测函数或代码块执行是否超过自定义时间。 结合OH_HiCollie_CancelTimer接口配套使用，应在调用耗时的函数之前使用。

<!--Device-HiCollie_ErrorCode OH_HiCollie_SetTimer(HiCollie_SetTimerParam param, int *id)--><!--Device-HiCollie_ErrorCode OH_HiCollie_SetTimer(HiCollie_SetTimerParam param, int *id)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [HiCollie_SetTimerParam](capi-hicollie-hicollie-settimerparam.md) param | 定义定时器的参数，参考[HiCollie_SetTimerParam](capi-hicollie-hicollie-settimerparam.md)输入参数。 |
| int \*id | 返回的计时器id的指针不应为NULL。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | [HICOLLIE_SUCCESS](capi-hicollie-h.md#hicollie_errorcode) 0 - 成功。[HICOLLIE_INVALID_TIMER_NAME](capi-hicollie-h.md#hicollie_errorcode) 29800003 - 无效的计时器名称，不应为NULL或空字符串。[HICOLLIE_INVALID_TIMEOUT_VALUE](capi-hicollie-h.md#hicollie_errorcode) 29800004 - 无效的超时值。[HICOLLIE_WRONG_PROCESS_CONTEXT](capi-hicollie-h.md#hicollie_errorcode) 29800005 - 无效的接入检测进程上下文，appspawn与nativespawn进程中不可调用。[HICOLLIE_WRONG_TIMER_ID_OUTPUT_PARAM](capi-hicollie-h.md#hicollie_errorcode) 29800006 - 用于保存返回的计时器id的指针，不应该为NULL。具体可参考[HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode)。 |

### OH_HiCollie_CancelTimer()

```c
void OH_HiCollie_CancelTimer(int id)
```

**描述：**

取消定时器。 结合OH_HiCollie_SetTimer接口配套使用，执行函数或代码块后使用，OH_HiCollie_CancelTimer通过id将该任务取消； 若未在自定义时间内取消，则执行回调函数，在特定自定义超时动作下，生成故障日志。

<!--Device-void OH_HiCollie_CancelTimer(int id)--><!--Device-void OH_HiCollie_CancelTimer(int id)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int id | 执行[OH_HiCollie_SetTimer](capi-hicollie-h.md#oh_hicollie_settimer)函数后更新的计时器id。 |

### OH_HiCollie_FreezeCallback()

```c
typedef size_t (*OH_HiCollie_FreezeCallback)(OH_HiCollie_Freeze_Type type, void* buffer, size_t size)
```

**描述：**

冻屏事件使用的回调。

<!--Device-typedef size_t (*OH_HiCollie_FreezeCallback)(OH_HiCollie_Freeze_Type type, void* buffer, size_t size)--><!--Device-typedef size_t (*OH_HiCollie_FreezeCallback)(OH_HiCollie_Freeze_Type type, void* buffer, size_t size)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_HiCollie_Freeze_Type](capi-hicollie-h.md#oh_hicollie_freeze_type) type | 冻屏事件类型。 |
| void\* buffer | 系统提供的日志缓冲区，其内容将被迁移到APP_FREEZE或APP_HICOLLIE事件中。 |
| size_t size | 可使用的缓冲区大小，最大值为64KB。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| size_t | 已使用的缓冲区大小，单位字节。 |

### OH_HiCollie_SetFreezeCallback()

```c
void* OH_HiCollie_SetFreezeCallback(OH_HiCollie_FreezeCallback callback)
```

**描述：**

将冻屏回调设置进系统，系统将在冻屏事件发生时回调此函数。

<!--Device-void* OH_HiCollie_SetFreezeCallback(OH_HiCollie_FreezeCallback callback)--><!--Device-void* OH_HiCollie_SetFreezeCallback(OH_HiCollie_FreezeCallback callback)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_HiCollie_FreezeCallback](capi-hicollie-h.md#oh_hicollie_freezecallback) callback | 回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| void\* | 本进程内上次传入的回调函数。 |

### OH_HiCollie_AssociateProcessReport()

```c
HiCollie_ErrorCode OH_HiCollie_AssociateProcessReport(bool isFreezeEvent)
```

**描述：**

报告一个进程的冻屏事件，此时会生成APP_HICOLLIE类型HiAppEvent事件。

<!--Device-HiCollie_ErrorCode OH_HiCollie_AssociateProcessReport(bool isFreezeEvent)--><!--Device-HiCollie_ErrorCode OH_HiCollie_AssociateProcessReport(bool isFreezeEvent)-End-->

**系统能力：** SystemCapability.HiviewDFX.HiCollie

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| -- | -- |
| bool isFreezeEvent | 上报事件类型。true：上报6秒冻屏事件。false：上报3秒冻屏事件。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [HiCollie_ErrorCode](capi-hicollie-h.md#hicollie_errorcode) | HICOLLIE_SUCCESS：0 - 成功。OH_HICOLLIE_REACH_REPORT_LIMIT：29800007 - 上报频率过高。 |


