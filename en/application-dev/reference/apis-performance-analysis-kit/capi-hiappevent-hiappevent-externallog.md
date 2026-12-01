# OH_HiAppEvent_ExternalLog

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @liujiaxing2024-->
<!--Designer: @jiangwenhao-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=cd8d7c80e214eec0c28814e8db1d37ffcbef77fe translatedAt=2026-12-01T02:19:48.140Z pushedAt=2026-12-01T11:39:42.338Z nl=1 -->

```c
typedef struct OH_HiAppEvent_ExternalLog {...} OH_HiAppEvent_ExternalLog
```

## Overview

The **OH_HiAppEvent_ExternalLog** struct describes the **external_log** fault file information, including the file path, file generation timestamp, file size, and system event type.

**Since:** 26.0.1

**Related module**: [HiAppEvent](capi-hiappevent.md)

**Header file**: [hiappevent.h](capi-hiappevent-h.md)

## Summary

### Member Variables

| Name | Description |
| -- | -- |
| const char* filePath | Fault file path. |
| long long generationTs | Fault file generation timestamp. |
| long fileSize | Fault file size, in KB. |
| [OH_HiAppEvent_SysEvent](./capi-hiappevent-h.md#oh_hiappevent_sysevent) event | System event type. |
<!--no_check-->