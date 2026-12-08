# trace.h

## Overview

Defines APIs of the **HiTraceMeter** and **HiTraceChain** modules for performance tracing and distributed tracing. The vertical bar (\\|) is used as the separator in user-mode trace format. Therefore, the string parameters passed by the HiTraceMeter APIs must exclude this character to avoid trace parsing exceptions. The maximum length of a user-mode trace is 512 characters. Excess characters will be truncated.

**Library**: libhitrace_ndk.z.so

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

**Related module**: [HiTrace](capi-performance-analysis-kit-hitrace.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) | HiTraceId | Defines a **HiTraceId** instance. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [HiTraceId_Valid](#hitraceid_valid) | HiTraceId_Valid | Enumerates whether a **HiTraceId** instance is valid. |
| [HiTrace_Version](#hitrace_version) | HiTrace_Version | Enumerates the HiTrace versions. |
| [HiTrace_Flag](#hitrace_flag) | HiTrace_Flag | Enumerates the HiTrace flags. |
| [HiTrace_Tracepoint_Type](#hitrace_tracepoint_type) | HiTrace_Tracepoint_Type | Enumerates the trace point types. |
| [HiTrace_Communication_Mode](#hitrace_communication_mode) | HiTrace_Communication_Mode | Enumerates the trace communication types. |
| [HiTrace_Output_Level](#hitrace_output_level) | HiTrace_Output_Level | Enumerates the HiTrace output levels. The trace output level lower than the threshold does not take effect. The threshold for the log version is [HITRACE_LEVEL_INFO](capi-trace-h.md#hitrace_output_level), and that for the no-log version is [HITRACE_LEVEL_COMMERCIAL](capi-trace-h.md#hitrace_output_level). |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_HiTrace_TraceEventListener)(bool traceStatus)](#oh_hitrace_traceeventlistener) | OH_HiTrace_TraceEventListener | Defines a callback to listen for whether the trace capture is enabled. |
| [HiTraceId OH_HiTrace_BeginChain(const char \*name, int flags)](#oh_hitrace_beginchain) | - | Starts tracing. If the current thread's TLS does not contain a valid HiTrace ID, this function generates one, stores it in TLS, and returns it. If the current thread's TLS already contains a valid HiTrace ID, this function does not start tracing and returns an invalid HiTrace ID with all property values being 0. |
| [void OH_HiTrace_EndChain()](#oh_hitrace_endchain) | - | Stops tracing. Stops tracing and sets the HiTrace ID in the TLS of the current thread to invalid. |
| [HiTraceId OH_HiTrace_GetId()](#oh_hitrace_getid) | - | Obtains the [HiTraceId](capi-hitrace-hitraceid.md) in the TLS of the current thread. |
| [void OH_HiTrace_SetId(const HiTraceId \*id)](#oh_hitrace_setid) | - | Sets the given [HiTraceId](capi-hitrace-hitraceid.md) to the TLS of the current thread. If the input parameter is invalid, no operation is performed. |
| [void OH_HiTrace_ClearId(void)](#oh_hitrace_clearid) | - | Sets the [HiTraceId](capi-hitrace-hitraceid.md) in the TLS of the current thread to invalid. |
| [HiTraceId OH_HiTrace_CreateSpan(void)](#oh_hitrace_createspan) | - | Creates a trace span. Creates a [HiTraceId](capi-hitrace-hitraceid.md), uses the **chainId** and **spanId** in the TLS of the current thread to initialize its **chainId** and **parentSpanId**, and generates a new **spanId** for it. |
| [void OH_HiTrace_Tracepoint(HiTrace_Communication_Mode mode, HiTrace_Tracepoint_Type type, const HiTraceId \*id, const char \*fmt, ...)](#oh_hitrace_tracepoint) | - | Adds a trace point for the HiTraceMeter logging. When **type** is set to [HITRACE_TP_CS](capi-trace-h.md#hitrace_tracepoint_type) (client sending) or [HITRACE_TP_SR](capi-trace-h.md#hitrace_tracepoint_type) (server receiving), the synchronous HiTraceMeter logging starts. When type is set to [HITRACE_TP_CR](capi-trace-h.md#hitrace_tracepoint_type) (client receiving) or [HITRACE_TP_SS](capi-trace-h.md#hitrace_tracepoint_type) (server sending), the synchronous HiTraceMeter logging ends. When **type** is set to [HITRACE_TP_GENERAL](capi-trace-h.md#hitrace_tracepoint_type), HiTraceMeter logging is not performed. The trace points must be used in pairs: [HITRACE_TP_CS](capi-trace-h.md#hitrace_tracepoint_type) with [HITRACE_TP_CR](capi-trace-h.md#hitrace_tracepoint_type), and [HITRACE_TP_SR](capi-trace-h.md#hitrace_tracepoint_type) with [HITRACE_TP_SS](capi-trace-h.md#hitrace_tracepoint_type). Otherwise, the start and end trace points of HiTraceMeter cannot match each other. |
| [void OH_HiTrace_InitId(HiTraceId \*id)](#oh_hitrace_initid) | - | Initializes a [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_IdFromBytes(HiTraceId \*id, const uint8_t \*pIdArray, int len)](#oh_hitrace_idfrombytes) | - | Creates a [HiTraceId](capi-hitrace-hitraceid.md) based on a byte array. |
| [bool OH_HiTrace_IsIdValid(const HiTraceId \*id)](#oh_hitrace_isidvalid) | - | Checks whether a [HiTraceId](capi-hitrace-hitraceid.md) is valid. |
| [bool OH_HiTrace_IsFlagEnabled(const HiTraceId \*id, HiTrace_Flag flag)](#oh_hitrace_isflagenabled) | - | Checks whether a trace flag is enabled for a [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_EnableFlag(const HiTraceId \*id, HiTrace_Flag flag)](#oh_hitrace_enableflag) | - | Enables the trace flag specified in [HiTraceId](capi-hitrace-hitraceid.md). |
| [int OH_HiTrace_GetFlags(const HiTraceId \*id)](#oh_hitrace_getflags) | - | Obtains the trace flag set in [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_SetFlags(HiTraceId \*id, int flags)](#oh_hitrace_setflags) | - | Sets the trace flag to [HiTraceId](capi-hitrace-hitraceid.md). |
| [uint64_t OH_HiTrace_GetChainId(const HiTraceId \*id)](#oh_hitrace_getchainid) | - | Obtains the trace chain ID from [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_SetChainId(HiTraceId \*id, uint64_t chainId)](#oh_hitrace_setchainid) | - | Sets the trace chain ID to [HiTraceId](capi-hitrace-hitraceid.md). |
| [uint64_t OH_HiTrace_GetSpanId(const HiTraceId \*id)](#oh_hitrace_getspanid) | - | Obtains the span ID from the current [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_SetSpanId(HiTraceId \*id, uint64_t spanId)](#oh_hitrace_setspanid) | - | Sets the span ID to [HiTraceId](capi-hitrace-hitraceid.md). |
| [uint64_t OH_HiTrace_GetParentSpanId(const HiTraceId \*id)](#oh_hitrace_getparentspanid) | - | Obtains the parent span ID from the current [HiTraceId](capi-hitrace-hitraceid.md). |
| [void OH_HiTrace_SetParentSpanId(HiTraceId \*id, uint64_t parentSpanId)](#oh_hitrace_setparentspanid) | - | Sets the **parentSpanId** field in the [HiTraceId](capi-hitrace-hitraceid.md) struct. |
| [int OH_HiTrace_IdToBytes(const HiTraceId\* id, uint8_t\* pIdArray, int len)](#oh_hitrace_idtobytes) | - | Converts a [HiTraceId](capi-hitrace-hitraceid.md) to a byte array for caching or communication. |
| [void OH_HiTrace_StartTrace(const char \*name)](#oh_hitrace_starttrace) | - | Marks the start of a synchronous trace. The synchronous tracing APIs [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) and [OH_HiTrace_FinishTrace](capi-trace-h.md#oh_hitrace_finishtrace) must be used in pairs. The [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) and [OH_HiTrace_FinishTrace](capi-trace-h.md#oh_hitrace_finishtrace) function pairs can be nested. During tracing and parsing, the stack data structure is used for matching. Since API version 19, you are advised to use the [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) API to specify the trace output level. |
| [void OH_HiTrace_FinishTrace(void)](#oh_hitrace_finishtrace) | - | Marks the end of a synchronous trace. This function must be used together with [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace). During trace parsing, this function matches the latest [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) in the implementation process. Since API version 19, you are advised to use [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) to control trace output by level. |
| [void OH_HiTrace_StartAsyncTrace(const char \*name, int32_t taskId)](#oh_hitrace_startasynctrace) | - | Marks the start of an asynchronous trace. This API is used to start tracing before an asynchronous operation. The start and end of an asynchronous trace do not occur in sequence. Therefore, a unique task ID is required to identify them. It must be used with [OH_HiTrace_FinishAsyncTrace](capi-trace-h.md#oh_hitrace_finishasynctrace) in pairs. The start and end identified by the same name and task ID constitute an asynchronous trace task. If multiple trace tasks with the same name need to be performed at the same time or a trace task needs to be performed multiple times concurrently, different task IDs must be specified. If the trace tasks with the same name are not performed at the same time, the same **taskId** can be used. Since API version 19, you are advised to use [OH_HiTrace_StartAsyncTraceEx](capi-trace-h.md#oh_hitrace_startasynctraceex) to control trace output and clustering by level. |
| [void OH_HiTrace_FinishAsyncTrace(const char \*name, int32_t taskId)](#oh_hitrace_finishasynctrace) | - | Marks the end of an asynchronous trace. This API is called in the callback function after an asynchronous trace is complete. It is used with [OH_HiTrace_StartAsyncTrace](capi-trace-h.md#oh_hitrace_startasynctrace) in pairs. The **name** and **taskId** must be the same as those of the **OH_HiTrace_StartAsyncTrace** API. Since API version 19, you are advised to use [OH_HiTrace_FinishAsyncTraceEx](capi-trace-h.md#oh_hitrace_finishasynctraceex) to control trace output by level. |
| [void OH_HiTrace_CountTrace(const char \*name, int64_t count)](#oh_hitrace_counttrace) | - | Traces the value change of an integer variable based on its name. This API can be executed for multiple times to trace the value change of a given integer variable at different time points. Since API version 19, you are advised to use [OH_HiTrace_CountTraceEx](capi-trace-h.md#oh_hitrace_counttraceex) to control the trace output by level. |
| [void OH_HiTrace_StartTraceEx(HiTrace_Output_Level level, const char\* name, const char\* customArgs)](#oh_hitrace_starttraceex) | - | Marks the start of a synchronous trace task with the trace output level specified. The synchronous tracing APIs [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) and [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) must be used in pairs. The [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) and [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) function pairs can be nested. During tracing and parsing, the stack data structure is used for matching. |
| [void OH_HiTrace_FinishTraceEx(HiTrace_Output_Level level)](#oh_hitrace_finishtraceex) | - | Marks the end of a synchronous trace task with the trace output level specified. It must be used in pair with [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex). The **level** parameter must be the same as that of [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex). During trace data parsing, this function matches the latest [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) in the implementation process. |
| [void OH_HiTrace_StartAsyncTraceEx(HiTrace_Output_Level level, const char\* name, int32_t taskId, const char\* customCategory, const char\* customArgs)](#oh_hitrace_startasynctraceex) | - | Marks the start of an asynchronous trace task with the trace output level specified. This API is used to start tracing before an asynchronous operation. The start and end of an asynchronous trace do not occur in sequence. Therefore, a unique task ID is required to identify them. It is used with [OH_HiTrace_FinishAsyncTraceEx](capi-trace-h.md#oh_hitrace_finishasynctraceex) in pairs. The start and end identified by the same name and task ID constitute an asynchronous trace task. If multiple trace tasks with the same name need to be performed at the same time or a trace task needs to be performed multiple times concurrently, different task IDs must be specified. If the trace tasks with the same name are not performed at the same time, the same **taskId** can be used. Task IDs of different processes does not interfere with each other. |
| [void OH_HiTrace_FinishAsyncTraceEx(HiTrace_Output_Level level, const char\* name, int32_t taskId)](#oh_hitrace_finishasynctraceex) | - | Marks the end of an asynchronous trace task with the trace output level specified. This API is used to stop tracing after an asynchronous operation is complete, for example, in a callback function. It is used with [OH_HiTrace_StartAsyncTraceEx](capi-trace-h.md#oh_hitrace_startasynctraceex) in pairs. The **level**, **name**, and **taskId**<br>parameters must be the same as those of the **OH_HiTrace_StartAsyncTraceEx** API. |
| [void OH_HiTrace_CountTraceEx(HiTrace_Output_Level level, const char\* name, int64_t count)](#oh_hitrace_counttraceex) | - | Marks an integer variable trace task with the trace output level specified. |
| [bool OH_HiTrace_IsTraceEnabled(void)](#oh_hitrace_istraceenabled) | - | Checks whether trace capture is enabled for an application. |
| [int32_t OH_HiTrace_RegisterTraceListener(OH_HiTrace_TraceEventListener callback)](#oh_hitrace_registertracelistener) | - | Registers a callback to notify whether the application trace capture is enabled. This API uses an asynchronous callback to return the result. After the registration is successful, the callback is executed immediately. Subsequent callbacks are executed when the application trace capture status changes. Callbacks are stored in the application process. A maximum of 10 callbacks can be registered in a process. If the callback contains time-consuming operations, the registration or unregistration will be blocked (waiting for the callback execution to complete) when the callback is executed. Therefore, you are advised not to register or unregister callbacks containing time-consuming operations in the main thread of the application to avoid application freeze. |
| [int32_t OH_HiTrace_UnregisterTraceListener(int32_t index)](#oh_hitrace_unregistertracelistener) | - | Unregisters the callback used to notify whether the application trace capture is enabled. You can use this function to unregister the callback function associated with the callback index returned by [OH_HiTrace_RegisterTraceListener](capi-trace-h.md#oh_hitrace_registertracelistener). |

## Enum type description

### HiTraceId_Valid

```c
enum HiTraceId_Valid
```

**Description**

Enumerates whether a **HiTraceId** instance is valid.

<!--Device-enum HiTraceId_Valid--><!--Device-enum HiTraceId_Valid-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

| Enum item | Description |
| -- | -- |
| HITRACE_ID_INVALID = 0 | Invalid **HiTraceId**.<br>**Since**: 12<br><!--Device-HITRACE_ID_INVALID = 0--><!--Device-HITRACE_ID_INVALID = 0-End--> |
| HITRACE_ID_VALID = 1 | Valid **HiTraceId**.<br>**Since**: 12<br><!--Device-HITRACE_ID_VALID = 1--><!--Device-HITRACE_ID_VALID = 1-End--> |

### HiTrace_Version

```c
enum HiTrace_Version
```

**Description**

Enumerates the HiTrace versions.

<!--Device-enum HiTrace_Version--><!--Device-enum HiTrace_Version-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

| Enum item | Description |
| -- | -- |
| HITRACE_VER_1 = 0 | Version 1.<br>**Since**: 12<br><!--Device-HITRACE_VER_1 = 0--><!--Device-HITRACE_VER_1 = 0-End--> |

### HiTrace_Flag

```c
enum HiTrace_Flag
```

**Description**

Enumerates the HiTrace flags.

<!--Device-enum HiTrace_Flag--><!--Device-enum HiTrace_Flag-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

| Enum item | Description |
| -- | -- |
| HITRACE_FLAG_DEFAULT = 0 | Default flag.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_DEFAULT = 0--><!--Device-HITRACE_FLAG_DEFAULT = 0-End--> |
| HITRACE_FLAG_INCLUDE_ASYNC = 1 << 0 | Asynchronous call flag. When this flag is set, both synchronous and asynchronous calls are traced. By default, only synchronous calls are traced.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_INCLUDE_ASYNC = 1 << 0--><!--Device-HITRACE_FLAG_INCLUDE_ASYNC = 1 << 0-End--> |
| HITRACE_FLAG_DONOT_CREATE_SPAN = 1 << 1 | No span flag. When this flag is set, no span information is created. By default, span information is created.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_DONOT_CREATE_SPAN = 1 << 1--><!--Device-HITRACE_FLAG_DONOT_CREATE_SPAN = 1 << 1-End--> |
| HITRACE_FLAG_TP_INFO = 1 << 2 | Trace point flag. When this flag is set in the debugging scenario, the HiLog logs about the trace point are printed when the [OH_HiTrace_Tracepoint](capi-trace-h.md#oh_hitrace_tracepoint) API is called. By default, the HiLog logs about the trace point are not printed.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_TP_INFO = 1 << 2--><!--Device-HITRACE_FLAG_TP_INFO = 1 << 2-End--> |
| HITRACE_FLAG_NO_BE_INFO = 1 << 3 | No begin and end flag. When this flag is set in the debugging scenario, the HiLog logs about the start and end of tracing are printed when the [OH_HiTrace_BeginChain](capi-trace-h.md#oh_hitrace_beginchain) and [OH_HiTrace_EndChain](capi-trace-h.md#oh_hitrace_endchain) APIs are called. By default, the HiLog logs about the start and end of tracing are not printed.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_NO_BE_INFO = 1 << 3--><!--Device-HITRACE_FLAG_NO_BE_INFO = 1 << 3-End--> |
| HITRACE_FLAG_DONOT_ENABLE_LOG = 1 << 4 | Log association flag. When this flag is set, the **HiTraceId** information is not added to the HiLog logs. By default, the **<br>HiTraceId** information is added to the HiLog logs.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_DONOT_ENABLE_LOG = 1 << 4--><!--Device-HITRACE_FLAG_DONOT_ENABLE_LOG = 1 << 4-End--> |
| HITRACE_FLAG_FAULT_TRIGGER = 1 << 5 | Failure trigger flag. This is a reserved flag.<br>**Since**: 12<br><!--Device-HITRACE_FLAG_FAULT_TRIGGER = 1 << 5--><!--Device-HITRACE_FLAG_FAULT_TRIGGER = 1 << 5-End--> |
| HITRACE_FLAG_D2D_TP_INFO = 1 << 6 | Device-to-device trace point flag. It is a subset of [HITRACE_FLAG_TP_INFO](capi-trace-h.md#hitrace_flag), which is used in debugging scenarios. When the [HITRACE_FLAG_TP_INFO](capi-trace-h.md#hitrace_flag) flag is set, the [HITRACE_FLAG_D2D_TP_INFO](capi-trace-h.md#hitrace_flag) flag does not take effect. When the [HITRACE_FLAG_TP_INFO](capi-trace-h.md#hitrace_flag) flag is not set, set the [HITRACE_FLAG_D2D_TP_INFO](capi-trace-h.md#hitrace_flag) flag. In this case, when the information tracing API [OH_HiTrace_Tracepoint](capi-trace-h.md#oh_hitrace_tracepoint) is called, the HiLog of the tracing point information is printed only when the **mode** parameter is set to [HITRACE_CM_DEVICE](capi-trace-h.md#hitrace_communication_mode).<br>**Since**: 12<br><!--Device-HITRACE_FLAG_D2D_TP_INFO = 1 << 6--><!--Device-HITRACE_FLAG_D2D_TP_INFO = 1 << 6-End--> |

### HiTrace_Tracepoint_Type

```c
enum HiTrace_Tracepoint_Type
```

**Description**

Enumerates the trace point types.

<!--Device-enum HiTrace_Tracepoint_Type--><!--Device-enum HiTrace_Tracepoint_Type-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

| Enum item | Description |
| -- | -- |
| HITRACE_TP_CS = 0 | CS trace point.<br>**Since**: 12<br><!--Device-HITRACE_TP_CS = 0--><!--Device-HITRACE_TP_CS = 0-End--> |
| HITRACE_TP_CR = 1 | CR trace point.<br>**Since**: 12<br><!--Device-HITRACE_TP_CR = 1--><!--Device-HITRACE_TP_CR = 1-End--> |
| HITRACE_TP_SS = 2 | SS trace point.<br>**Since**: 12<br><!--Device-HITRACE_TP_SS = 2--><!--Device-HITRACE_TP_SS = 2-End--> |
| HITRACE_TP_SR = 3 | SR trace point.<br>**Since**: 12<br><!--Device-HITRACE_TP_SR = 3--><!--Device-HITRACE_TP_SR = 3-End--> |
| HITRACE_TP_GENERAL = 4 | General type, which identifies the trace points except **HITRACE_TP_CS**, **HITRACE_TP_CR**, **<br>HITRACE_TP_SS**, and **HITRACE_TP_SR**.<br>**Since**: 12<br><!--Device-HITRACE_TP_GENERAL = 4--><!--Device-HITRACE_TP_GENERAL = 4-End--> |

### HiTrace_Communication_Mode

```c
enum HiTrace_Communication_Mode
```

**Description**

Enumerates the trace communication types.

<!--Device-enum HiTrace_Communication_Mode--><!--Device-enum HiTrace_Communication_Mode-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

| Enum item | Description |
| -- | -- |
| HITRACE_CM_DEFAULT = 0 | Default communication.<br>**Since**: 12<br><!--Device-HITRACE_CM_DEFAULT = 0--><!--Device-HITRACE_CM_DEFAULT = 0-End--> |
| HITRACE_CM_THREAD = 1 | Inter-thread communication.<br>**Since**: 12<br><!--Device-HITRACE_CM_THREAD = 1--><!--Device-HITRACE_CM_THREAD = 1-End--> |
| HITRACE_CM_PROCESS = 2 | Inter-process communication (IPC).<br>**Since**: 12<br><!--Device-HITRACE_CM_PROCESS = 2--><!--Device-HITRACE_CM_PROCESS = 2-End--> |
| HITRACE_CM_DEVICE = 3 | Inter-device communication.<br>**Since**: 12<br><!--Device-HITRACE_CM_DEVICE = 3--><!--Device-HITRACE_CM_DEVICE = 3-End--> |

### HiTrace_Output_Level

```c
enum HiTrace_Output_Level
```

**Description**

Enumerates the HiTrace output levels. The trace output level lower than the threshold does not take effect. The threshold for the log version is [HITRACE_LEVEL_INFO](capi-trace-h.md#hitrace_output_level), and that for the no-log version is [HITRACE_LEVEL_COMMERCIAL](capi-trace-h.md#hitrace_output_level).

<!--Device-enum HiTrace_Output_Level--><!--Device-enum HiTrace_Output_Level-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

| Enum item | Description |
| -- | -- |
| HITRACE_LEVEL_DEBUG = 0 | Level used only for debugging, which has the lowest priority.<br>**Since**: 19<br><!--Device-HITRACE_LEVEL_DEBUG = 0--><!--Device-HITRACE_LEVEL_DEBUG = 0-End--> |
| HITRACE_LEVEL_INFO = 1 | Level for the log version.<br>**Since**: 19<br><!--Device-HITRACE_LEVEL_INFO = 1--><!--Device-HITRACE_LEVEL_INFO = 1-End--> |
| HITRACE_LEVEL_CRITICAL = 2 | Level for the log version, which has a higher priority than **INFO**.<br>**Since**: 19<br><!--Device-HITRACE_LEVEL_CRITICAL = 2--><!--Device-HITRACE_LEVEL_CRITICAL = 2-End--> |
| HITRACE_LEVEL_COMMERCIAL = 3 | Level for the nolog version, which has the highest priority.<br>**Since**: 19<br><!--Device-HITRACE_LEVEL_COMMERCIAL = 3--><!--Device-HITRACE_LEVEL_COMMERCIAL = 3-End--> |
| HITRACE_LEVEL_MAX = HITRACE_LEVEL_COMMERCIAL | The maximum output level.<br>**Since**: 19<br><!--Device-HITRACE_LEVEL_MAX = HITRACE_LEVEL_COMMERCIAL--><!--Device-HITRACE_LEVEL_MAX = HITRACE_LEVEL_COMMERCIAL-End--> |


## Function description

### OH_HiTrace_TraceEventListener()

```c
typedef void (*OH_HiTrace_TraceEventListener)(bool traceStatus)
```

**Description**

Defines a callback to listen for whether the trace capture is enabled.

<!--Device-typedef void (*OH_HiTrace_TraceEventListener)(bool traceStatus)--><!--Device-typedef void (*OH_HiTrace_TraceEventListener)(bool traceStatus)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| bool traceStatus | Whether the trace capture is enabled for the current application. The value **true** indicates that the trace capture is enabled, and **false** indicates the opposite. |

### OH_HiTrace_BeginChain()

```c
HiTraceId OH_HiTrace_BeginChain(const char *name, int flags)
```

**Description**

Starts tracing. If the current thread's TLS does not contain a valid HiTrace ID, this function generates one, stores it in TLS, and returns it. If the current thread's TLS already contains a valid HiTrace ID, this function does not start tracing and returns an invalid HiTrace ID with all property values being 0.

<!--Device-HiTraceId OH_HiTrace_BeginChain(const char *name, int flags)--><!--Device-HiTraceId OH_HiTrace_BeginChain(const char *name, int flags)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*name | Name of the traced service. |
| int flags | Trace flags. For details, see [HiTrace_Flag](capi-trace-h.md#hitrace_flag). |

**Returns**:

| Type | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) | The [HiTraceId](capi-hitrace-hitraceid.md) struct. |

### OH_HiTrace_EndChain()

```c
void OH_HiTrace_EndChain()
```

**Description**

Stops tracing. Stops tracing and sets the HiTrace ID in the TLS of the current thread to invalid.

<!--Device-void OH_HiTrace_EndChain()--><!--Device-void OH_HiTrace_EndChain()-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

### OH_HiTrace_GetId()

```c
HiTraceId OH_HiTrace_GetId()
```

**Description**

Obtains the [HiTraceId](capi-hitrace-hitraceid.md) in the TLS of the current thread.

<!--Device-HiTraceId OH_HiTrace_GetId()--><!--Device-HiTraceId OH_HiTrace_GetId()-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) | The [HiTraceId](capi-hitrace-hitraceid.md) struct. |

### OH_HiTrace_SetId()

```c
void OH_HiTrace_SetId(const HiTraceId *id)
```

**Description**

Sets the given [HiTraceId](capi-hitrace-hitraceid.md) to the TLS of the current thread. If the input parameter is invalid, no operation is performed.

<!--Device-void OH_HiTrace_SetId(const HiTraceId *id)--><!--Device-void OH_HiTrace_SetId(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to set. |

### OH_HiTrace_ClearId()

```c
void OH_HiTrace_ClearId(void)
```

**Description**

Sets the [HiTraceId](capi-hitrace-hitraceid.md) in the TLS of the current thread to invalid.

<!--Device-void OH_HiTrace_ClearId(void)--><!--Device-void OH_HiTrace_ClearId(void)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

### OH_HiTrace_CreateSpan()

```c
HiTraceId OH_HiTrace_CreateSpan(void)
```

**Description**

Creates a trace span. Creates a [HiTraceId](capi-hitrace-hitraceid.md), uses the **chainId** and **spanId** in the TLS of the current thread to initialize its **chainId** and **parentSpanId**, and generates a new **spanId** for it.

<!--Device-HiTraceId OH_HiTrace_CreateSpan(void)--><!--Device-HiTraceId OH_HiTrace_CreateSpan(void)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) | The [HiTraceId](capi-hitrace-hitraceid.md) struct. |

### OH_HiTrace_Tracepoint()

```c
void OH_HiTrace_Tracepoint(HiTrace_Communication_Mode mode, HiTrace_Tracepoint_Type type, const HiTraceId *id, const char *fmt, ...)
```

**Description**

Adds a trace point for the HiTraceMeter logging. When **type** is set to [HITRACE_TP_CS](capi-trace-h.md#hitrace_tracepoint_type) (client sending) or [HITRACE_TP_SR](capi-trace-h.md#hitrace_tracepoint_type) (server receiving), the synchronous HiTraceMeter logging starts. When type is set to [HITRACE_TP_CR](capi-trace-h.md#hitrace_tracepoint_type) (client receiving) or [HITRACE_TP_SS](capi-trace-h.md#hitrace_tracepoint_type) (server sending), the synchronous HiTraceMeter logging ends. When **type** is set to [HITRACE_TP_GENERAL](capi-trace-h.md#hitrace_tracepoint_type), HiTraceMeter logging is not performed. The trace points must be used in pairs: [HITRACE_TP_CS](capi-trace-h.md#hitrace_tracepoint_type) with [HITRACE_TP_CR](capi-trace-h.md#hitrace_tracepoint_type), and [HITRACE_TP_SR](capi-trace-h.md#hitrace_tracepoint_type) with [HITRACE_TP_SS](capi-trace-h.md#hitrace_tracepoint_type). Otherwise, the start and end trace points of HiTraceMeter cannot match each other.

<!--Device-void OH_HiTrace_Tracepoint(HiTrace_Communication_Mode mode, HiTrace_Tracepoint_Type type, const HiTraceId *id, const char *fmt, ...)--><!--Device-void OH_HiTrace_Tracepoint(HiTrace_Communication_Mode mode, HiTrace_Tracepoint_Type type, const HiTraceId *id, const char *fmt, ...)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Communication_Mode](capi-trace-h.md#hitrace_communication_mode) mode | Trace communication mode. For details, see [HiTrace_Communication_Mode](capi-trace-h.md#hitrace_communication_mode). |
| [HiTrace_Tracepoint_Type](capi-trace-h.md#hitrace_tracepoint_type) type | Trace information type. For details, see [HiTrace_Tracepoint_Type](capi-trace-h.md#hitrace_tracepoint_type). |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for implementing trace points. |
| const char \*fmt | Formatted string of the trace description information passed by the HiTraceMeter logging. |

### OH_HiTrace_InitId()

```c
void OH_HiTrace_InitId(HiTraceId *id)
```

**Description**

Initializes a [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-void OH_HiTrace_InitId(HiTraceId *id)--><!--Device-void OH_HiTrace_InitId(HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to initialize. |

### OH_HiTrace_IdFromBytes()

```c
void OH_HiTrace_IdFromBytes(HiTraceId *id, const uint8_t *pIdArray, int len)
```

**Description**

Creates a [HiTraceId](capi-hitrace-hitraceid.md) based on a byte array.

<!--Device-void OH_HiTrace_IdFromBytes(HiTraceId *id, const uint8_t *pIdArray, int len)--><!--Device-void OH_HiTrace_IdFromBytes(HiTraceId *id, const uint8_t *pIdArray, int len)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to create. |
| const uint8_t \*pIdArray | Byte array. |
| int len | Length of the byte array. |

### OH_HiTrace_IsIdValid()

```c
bool OH_HiTrace_IsIdValid(const HiTraceId *id)
```

**Description**

Checks whether a [HiTraceId](capi-hitrace-hitraceid.md) is valid.

<!--Device-bool OH_HiTrace_IsIdValid(const HiTraceId *id)--><!--Device-bool OH_HiTrace_IsIdValid(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to check. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | The value **true** indicates that [HiTraceId](capi-hitrace-hitraceid.md) is valid, and **false** indicates the opposite. |

### OH_HiTrace_IsFlagEnabled()

```c
bool OH_HiTrace_IsFlagEnabled(const HiTraceId *id, HiTrace_Flag flag)
```

**Description**

Checks whether a trace flag is enabled for a [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-bool OH_HiTrace_IsFlagEnabled(const HiTraceId *id, HiTrace_Flag flag)--><!--Device-bool OH_HiTrace_IsFlagEnabled(const HiTraceId *id, HiTrace_Flag flag)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to check. |
| [HiTrace_Flag](capi-trace-h.md#hitrace_flag) flag | Trace flag. For details, see [HiTrace_Flag](capi-trace-h.md#hitrace_flag). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | The value **true** indicates that the flag is enabled for the [HiTraceId](capi-hitrace-hitraceid.md), and **false** indicates the opposite. |

### OH_HiTrace_EnableFlag()

```c
void OH_HiTrace_EnableFlag(const HiTraceId *id, HiTrace_Flag flag)
```

**Description**

Enables the trace flag specified in [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-void OH_HiTrace_EnableFlag(const HiTraceId *id, HiTrace_Flag flag)--><!--Device-void OH_HiTrace_EnableFlag(const HiTraceId *id, HiTrace_Flag flag)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for which the trace flag is enabled. |
| [HiTrace_Flag](capi-trace-h.md#hitrace_flag) flag | Trace flag. For details, see [HiTrace_Flag](capi-trace-h.md#hitrace_flag). |

### OH_HiTrace_GetFlags()

```c
int OH_HiTrace_GetFlags(const HiTraceId *id)
```

**Description**

Obtains the trace flag set in [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-int OH_HiTrace_GetFlags(const HiTraceId *id)--><!--Device-int OH_HiTrace_GetFlags(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for which the trace flag is obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Trace flag set in [HiTraceId](capi-hitrace-hitraceid.md). |

### OH_HiTrace_SetFlags()

```c
void OH_HiTrace_SetFlags(HiTraceId *id, int flags)
```

**Description**

Sets the trace flag to [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-void OH_HiTrace_SetFlags(HiTraceId *id, int flags)--><!--Device-void OH_HiTrace_SetFlags(HiTraceId *id, int flags)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to which the trace flag is set. |
| int flags | Trace flag. For details, see [HiTrace_Flag](capi-trace-h.md#hitrace_flag). |

### OH_HiTrace_GetChainId()

```c
uint64_t OH_HiTrace_GetChainId(const HiTraceId *id)
```

**Description**

Obtains the trace chain ID from [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-uint64_t OH_HiTrace_GetChainId(const HiTraceId *id)--><!--Device-uint64_t OH_HiTrace_GetChainId(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for which the trace chain ID is obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | Trace chain ID. |

### OH_HiTrace_SetChainId()

```c
void OH_HiTrace_SetChainId(HiTraceId *id, uint64_t chainId)
```

**Description**

Sets the trace chain ID to [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-void OH_HiTrace_SetChainId(HiTraceId *id, uint64_t chainId)--><!--Device-void OH_HiTrace_SetChainId(HiTraceId *id, uint64_t chainId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to which the trace chain ID is to be set. |
| uint64_t chainId | Trace chain ID to set. |

### OH_HiTrace_GetSpanId()

```c
uint64_t OH_HiTrace_GetSpanId(const HiTraceId *id)
```

**Description**

Obtains the span ID from the current [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-uint64_t OH_HiTrace_GetSpanId(const HiTraceId *id)--><!--Device-uint64_t OH_HiTrace_GetSpanId(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for which span ID is obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | Span ID set in [HiTraceId](capi-hitrace-hitraceid.md). |

### OH_HiTrace_SetSpanId()

```c
void OH_HiTrace_SetSpanId(HiTraceId *id, uint64_t spanId)
```

**Description**

Sets the span ID to [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-void OH_HiTrace_SetSpanId(HiTraceId *id, uint64_t spanId)--><!--Device-void OH_HiTrace_SetSpanId(HiTraceId *id, uint64_t spanId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to which the span ID is set. |
| uint64_t spanId | Span ID to set. |

### OH_HiTrace_GetParentSpanId()

```c
uint64_t OH_HiTrace_GetParentSpanId(const HiTraceId *id)
```

**Description**

Obtains the parent span ID from the current [HiTraceId](capi-hitrace-hitraceid.md).

<!--Device-uint64_t OH_HiTrace_GetParentSpanId(const HiTraceId *id)--><!--Device-uint64_t OH_HiTrace_GetParentSpanId(const HiTraceId *id)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) for which the parent span ID is obtained. |

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | Parent span ID set in [HiTraceId](capi-hitrace-hitraceid.md). |

### OH_HiTrace_SetParentSpanId()

```c
void OH_HiTrace_SetParentSpanId(HiTraceId *id, uint64_t parentSpanId)
```

**Description**

Sets the **parentSpanId** field in the [HiTraceId](capi-hitrace-hitraceid.md) struct.

<!--Device-void OH_HiTrace_SetParentSpanId(HiTraceId *id, uint64_t parentSpanId)--><!--Device-void OH_HiTrace_SetParentSpanId(HiTraceId *id, uint64_t parentSpanId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTraceId](capi-hitrace-hitraceid.md) \*id | [HiTraceId](capi-hitrace-hitraceid.md) to which the parent span ID is set. |
| uint64_t parentSpanId | Parent span ID to set. |

### OH_HiTrace_IdToBytes()

```c
int OH_HiTrace_IdToBytes(const HiTraceId* id, uint8_t* pIdArray, int len)
```

**Description**

Converts a [HiTraceId](capi-hitrace-hitraceid.md) to a byte array for caching or communication.

<!--Device-int OH_HiTrace_IdToBytes(const HiTraceId* id, uint8_t* pIdArray, int len)--><!--Device-int OH_HiTrace_IdToBytes(const HiTraceId* id, uint8_t* pIdArray, int len)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const HiTraceId](capi-hitrace-hitraceid.md)\* id | [HiTraceId](capi-hitrace-hitraceid.md) to convert. |
| uint8_t\* pIdArray | Byte array. |
| int len | Length of the byte array. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the length of the byte array after conversion. |

### OH_HiTrace_StartTrace()

```c
void OH_HiTrace_StartTrace(const char *name)
```

**Description**

Marks the start of a synchronous trace. The synchronous tracing APIs [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) and [OH_HiTrace_FinishTrace](capi-trace-h.md#oh_hitrace_finishtrace) must be used in pairs. The [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) and [OH_HiTrace_FinishTrace](capi-trace-h.md#oh_hitrace_finishtrace) function pairs can be nested. During tracing and parsing, the stack data structure is used for matching. Since API version 19, you are advised to use the [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) API to specify the trace output level.

<!--Device-void OH_HiTrace_StartTrace(const char *name)--><!--Device-void OH_HiTrace_StartTrace(const char *name)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*name | Name of a synchronous trace. |

### OH_HiTrace_FinishTrace()

```c
void OH_HiTrace_FinishTrace(void)
```

**Description**

Marks the end of a synchronous trace. This function must be used together with [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace). During trace parsing, this function matches the latest [OH_HiTrace_StartTrace](capi-trace-h.md#oh_hitrace_starttrace) in the implementation process. Since API version 19, you are advised to use [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) to control trace output by level.

<!--Device-void OH_HiTrace_FinishTrace(void)--><!--Device-void OH_HiTrace_FinishTrace(void)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

### OH_HiTrace_StartAsyncTrace()

```c
void OH_HiTrace_StartAsyncTrace(const char *name, int32_t taskId)
```

**Description**

Marks the start of an asynchronous trace. This API is used to start tracing before an asynchronous operation. The start and end of an asynchronous trace do not occur in sequence. Therefore, a unique task ID is required to identify them. It must be used with [OH_HiTrace_FinishAsyncTrace](capi-trace-h.md#oh_hitrace_finishasynctrace) in pairs. The start and end identified by the same name and task ID constitute an asynchronous trace task. If multiple trace tasks with the same name need to be performed at the same time or a trace task needs to be performed multiple times concurrently, different task IDs must be specified. If the trace tasks with the same name are not performed at the same time, the same **taskId** can be used. Since API version 19, you are advised to use [OH_HiTrace_StartAsyncTraceEx](capi-trace-h.md#oh_hitrace_startasynctraceex) to control trace output and clustering by level.

<!--Device-void OH_HiTrace_StartAsyncTrace(const char *name, int32_t taskId)--><!--Device-void OH_HiTrace_StartAsyncTrace(const char *name, int32_t taskId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*name | Name of the asynchronous trace. |
| int32_t taskId | ID of the asynchronous trace. The start and end of an asynchronous trace do not occur in sequence. Therefore, the start and end of an asynchronous trace need to be matched based on the task name and the unique task ID together. |

### OH_HiTrace_FinishAsyncTrace()

```c
void OH_HiTrace_FinishAsyncTrace(const char *name, int32_t taskId)
```

**Description**

Marks the end of an asynchronous trace. This API is called in the callback function after an asynchronous trace is complete. It is used with [OH_HiTrace_StartAsyncTrace](capi-trace-h.md#oh_hitrace_startasynctrace) in pairs. The **name** and **taskId** must be the same as those of the **OH_HiTrace_StartAsyncTrace** API. Since API version 19, you are advised to use [OH_HiTrace_FinishAsyncTraceEx](capi-trace-h.md#oh_hitrace_finishasynctraceex) to control trace output by level.

<!--Device-void OH_HiTrace_FinishAsyncTrace(const char *name, int32_t taskId)--><!--Device-void OH_HiTrace_FinishAsyncTrace(const char *name, int32_t taskId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*name | Name of the asynchronous trace. |
| int32_t taskId | ID of the asynchronous trace. The start and end of an asynchronous trace do not occur in sequence. Therefore, the start and end of an asynchronous trace need to be matched based on the task name and the unique task ID together. |

### OH_HiTrace_CountTrace()

```c
void OH_HiTrace_CountTrace(const char *name, int64_t count)
```

**Description**

Traces the value change of an integer variable based on its name. This API can be executed for multiple times to trace the value change of a given integer variable at different time points. Since API version 19, you are advised to use [OH_HiTrace_CountTraceEx](capi-trace-h.md#oh_hitrace_counttraceex) to control the trace output by level.

<!--Device-void OH_HiTrace_CountTrace(const char *name, int64_t count)--><!--Device-void OH_HiTrace_CountTrace(const char *name, int64_t count)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 10

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*name | Name of the integer variable. It does not need to be the same as the real variable name. |
| int64_t count | Integer value. |

### OH_HiTrace_StartTraceEx()

```c
void OH_HiTrace_StartTraceEx(HiTrace_Output_Level level, const char* name, const char* customArgs)
```

**Description**

Marks the start of a synchronous trace task with the trace output level specified. The synchronous tracing APIs [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) and [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) must be used in pairs. The [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) and [OH_HiTrace_FinishTraceEx](capi-trace-h.md#oh_hitrace_finishtraceex) function pairs can be nested. During tracing and parsing, the stack data structure is used for matching.

<!--Device-void OH_HiTrace_StartTraceEx(HiTrace_Output_Level level, const char* name, const char* customArgs)--><!--Device-void OH_HiTrace_StartTraceEx(HiTrace_Output_Level level, const char* name, const char* customArgs)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Output_Level](capi-trace-h.md#hitrace_output_level) level | Trace output level. |
| const char\* name | Name of a synchronous trace. |
| const char\* customArgs | Key-value pair. Use commas (,) to separate multiple key-value pairs, for example, **"key1=value1, key2=value2"**. |

### OH_HiTrace_FinishTraceEx()

```c
void OH_HiTrace_FinishTraceEx(HiTrace_Output_Level level)
```

**Description**

Marks the end of a synchronous trace task with the trace output level specified. It must be used in pair with [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex). The **level** parameter must be the same as that of [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex). During trace data parsing, this function matches the latest [OH_HiTrace_StartTraceEx](capi-trace-h.md#oh_hitrace_starttraceex) in the implementation process.

<!--Device-void OH_HiTrace_FinishTraceEx(HiTrace_Output_Level level)--><!--Device-void OH_HiTrace_FinishTraceEx(HiTrace_Output_Level level)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Output_Level](capi-trace-h.md#hitrace_output_level) level | Trace output level. |

### OH_HiTrace_StartAsyncTraceEx()

```c
void OH_HiTrace_StartAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId, const char* customCategory, const char* customArgs)
```

**Description**

Marks the start of an asynchronous trace task with the trace output level specified. This API is used to start tracing before an asynchronous operation. The start and end of an asynchronous trace do not occur in sequence. Therefore, a unique task ID is required to identify them. It is used with [OH_HiTrace_FinishAsyncTraceEx](capi-trace-h.md#oh_hitrace_finishasynctraceex) in pairs. The start and end identified by the same name and task ID constitute an asynchronous trace task. If multiple trace tasks with the same name need to be performed at the same time or a trace task needs to be performed multiple times concurrently, different task IDs must be specified. If the trace tasks with the same name are not performed at the same time, the same **taskId** can be used. Task IDs of different processes does not interfere with each other.

<!--Device-void OH_HiTrace_StartAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId, const char* customCategory, const char* customArgs)--><!--Device-void OH_HiTrace_StartAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId, const char* customCategory, const char* customArgs)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Output_Level](capi-trace-h.md#hitrace_output_level) level | Trace output level. |
| const char\* name | Name of the asynchronous trace. |
| int32_t taskId | ID of the asynchronous trace. |
| const char\* customCategory | Custom category name, which is used to collect asynchronous trace data of the same type. |
| const char\* customArgs | Key-value pair. Use commas (,) to separate multiple key-value pairs, for example, **"key1=value1, key2=value2"**. |

### OH_HiTrace_FinishAsyncTraceEx()

```c
void OH_HiTrace_FinishAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId)
```

**Description**

Marks the end of an asynchronous trace task with the trace output level specified. This API is used to stop tracing after an asynchronous operation is complete, for example, in a callback function. It is used with [OH_HiTrace_StartAsyncTraceEx](capi-trace-h.md#oh_hitrace_startasynctraceex) in pairs. The **level**, **name**, and **taskId**<br>parameters must be the same as those of the **OH_HiTrace_StartAsyncTraceEx** API.

<!--Device-void OH_HiTrace_FinishAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId)--><!--Device-void OH_HiTrace_FinishAsyncTraceEx(HiTrace_Output_Level level, const char* name, int32_t taskId)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Output_Level](capi-trace-h.md#hitrace_output_level) level | Trace output level. |
| const char\* name | Name of the asynchronous trace. |
| int32_t taskId | ID of the asynchronous trace. |

### OH_HiTrace_CountTraceEx()

```c
void OH_HiTrace_CountTraceEx(HiTrace_Output_Level level, const char* name, int64_t count)
```

**Description**

Marks an integer variable trace task with the trace output level specified.

<!--Device-void OH_HiTrace_CountTraceEx(HiTrace_Output_Level level, const char* name, int64_t count)--><!--Device-void OH_HiTrace_CountTraceEx(HiTrace_Output_Level level, const char* name, int64_t count)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Parameters**:

| Parameter | Description |
| -- | -- |
| [HiTrace_Output_Level](capi-trace-h.md#hitrace_output_level) level | Trace output level. |
| const char\* name | Name of the integer variable. It does not need to be the same as the actual variable name. |
| int64_t count | Integer value. |

### OH_HiTrace_IsTraceEnabled()

```c
bool OH_HiTrace_IsTraceEnabled(void)
```

**Description**

Checks whether trace capture is enabled for an application.

<!--Device-bool OH_HiTrace_IsTraceEnabled(void)--><!--Device-bool OH_HiTrace_IsTraceEnabled(void)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 19

**Returns**:

| Type | Description |
| -- | -- |
| bool | When it is enabled, **true** is returned; when it is disabled or stopped, **false** is returned. In this case, calling the HiTraceMeter API does not take effect. |

### OH_HiTrace_RegisterTraceListener()

```c
int32_t OH_HiTrace_RegisterTraceListener(OH_HiTrace_TraceEventListener callback)
```

**Description**

Registers a callback to notify whether the application trace capture is enabled. This API uses an asynchronous callback to return the result. After the registration is successful, the callback is executed immediately. Subsequent callbacks are executed when the application trace capture status changes. Callbacks are stored in the application process. A maximum of 10 callbacks can be registered in a process. If the callback contains time-consuming operations, the registration or unregistration will be blocked (waiting for the callback execution to complete) when the callback is executed. Therefore, you are advised not to register or unregister callbacks containing time-consuming operations in the main thread of the application to avoid application freeze.

<!--Device-int32_t OH_HiTrace_RegisterTraceListener(OH_HiTrace_TraceEventListener callback)--><!--Device-int32_t OH_HiTrace_RegisterTraceListener(OH_HiTrace_TraceEventListener callback)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_HiTrace_TraceEventListener](capi-trace-h.md#oh_hitrace_traceeventlistener) callback | Registered callback. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Callback registration status. >= **0**: The registration is successful. The callback index for unregistration is returned. The index ranges from 0 to 9. **-1**: The maximum number of callbacks has been reached. **-2**: Invalid parameter. The parameter is not of the [OH_HiTrace_TraceEventListener](capi-trace-h.md#oh_hitrace_traceeventlistener) type. |

### OH_HiTrace_UnregisterTraceListener()

```c
int32_t OH_HiTrace_UnregisterTraceListener(int32_t index)
```

**Description**

Unregisters the callback used to notify whether the application trace capture is enabled. You can use this function to unregister the callback function associated with the callback index returned by [OH_HiTrace_RegisterTraceListener](capi-trace-h.md#oh_hitrace_registertracelistener).

<!--Device-int32_t OH_HiTrace_UnregisterTraceListener(int32_t index)--><!--Device-int32_t OH_HiTrace_UnregisterTraceListener(int32_t index)-End-->

**System capability**: SystemCapability.HiviewDFX.HiTrace

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t index | Index of the registered callback. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Callback unregistration status. **0**: Unregistration succeeded. **-1**: The callback corresponding to the index is not registered. **-2**: Invalid index. The index value is not within the range of 0 to 9. |


