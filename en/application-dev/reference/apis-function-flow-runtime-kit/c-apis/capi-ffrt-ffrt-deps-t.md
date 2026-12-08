# ffrt_deps_t

```c
typedef struct ffrt_deps_t {...} ffrt_deps_t
```

## Overview

Defines the dependency structure, used to hold a list of dependencies for a task.

<!--Device-typedef struct ffrt_deps_t {...} ffrt_deps_t--><!--Device-typedef struct ffrt_deps_t {...} ffrt_deps_t-End-->

**System capability**: SystemCapability.Resourceschedule.Ffrt.Core

**Since**: 10

**Related module**: [FFRT](capi-function-flow-runtime-kit-ffrt.md)

**Header file**: [type_def.h](capi-type-def-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t len | Number of dependencies.<br><!--Device-uint32_t len--><!--Device-uint32_t len-End--> |
| [const ffrt_dependence_t\*](capi-ffrt-ffrt-dependence-t.md) items | Dependency data array.<br><!--Device-const ffrt_dependence_t* items--><!--Device-const ffrt_dependence_t* items-End--> |


