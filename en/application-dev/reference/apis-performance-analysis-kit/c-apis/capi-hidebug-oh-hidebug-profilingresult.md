# OH_HiDebug_ProfilingResult

```c
typedef struct OH_HiDebug_ProfilingResult {...} OH_HiDebug_ProfilingResult
```

## Overview

Defines a struct for encapsulating the result of a single resource collection.

<!--Device-struct OH_HiDebug_ProfilingResult {...}--><!--Device-struct OH_HiDebug_ProfilingResult {...}-End-->

**System capability**: SystemCapability.HiviewDFX.HiProfiler.HiDebug

**Since**: 24

**Related module**: [HiDebug](capi-performance-analysis-kit-hidebug.md)

**Header file**: [hidebug_type.h](capi-hidebug-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [OH_HiDebug_ResourceType](capi-hidebug-type-h.md#oh_hidebug_resourcetype) resourceType | Profiled resource type.<br>**Since**: 24<br><!--Device-OH_HiDebug_ResourceType resourceType--><!--Device-OH_HiDebug_ResourceType resourceType-End--> |
| const char\* filePath | File path of the profiling result data. Null if the profiling fails.<br>**Since**: 24<br><!--Device-const char* filePath--><!--Device-const char* filePath-End--> |


