# OH_HiAppEvent_ExternalLog

```c
typedef struct OH_HiAppEvent_ExternalLog {...} OH_HiAppEvent_ExternalLog
```

## 概述

该结构体用于描述外部日志信息，包括文件路径、生成时间戳、文件大小、系统事件类型。

<!--Device-struct OH_HiAppEvent_ExternalLog {...}--><!--Device-struct OH_HiAppEvent_ExternalLog {...}-End-->

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**起始版本：** 26.0.1

**相关模块：** [HiAppEvent](capi-performance-analysis-kit-hiappevent.md)

**所在头文件：** [hiappevent.h](capi-hiappevent-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| const char \*filePath | 日志文件路径。<br>**起始版本：** 26.0.1<br><!--Device-const char *filePath--><!--Device-const char *filePath-End--> |
| int64_t generationTs | 文件生成的时间戳，单位为ms。<br>**起始版本：** 26.0.1<br><!--Device-int64_t generationTs--><!--Device-int64_t generationTs-End--> |
| int64_t fileSize | 文件大小（以KB为单位）。<br>**起始版本：** 26.0.1<br><!--Device-int64_t fileSize--><!--Device-int64_t fileSize-End--> |
| [OH_HiAppEvent_SysEvent](capi-hiappevent-h.md#oh_hiappevent_sysevent) event | 系统事件类型。<br>**起始版本：** 26.0.1<br><!--Device-OH_HiAppEvent_SysEvent event--><!--Device-OH_HiAppEvent_SysEvent event-End--> |


