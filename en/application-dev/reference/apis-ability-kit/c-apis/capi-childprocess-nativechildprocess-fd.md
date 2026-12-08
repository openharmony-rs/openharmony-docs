# NativeChildProcess_Fd

```c
typedef struct NativeChildProcess_Fd {...} NativeChildProcess_Fd
```

## Overview

The struct describes the information about the file descriptor passed to the child process.

<!--Device-struct NativeChildProcess_Fd {...}--><!--Device-struct NativeChildProcess_Fd {...}-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 13

**Related module**: [ChildProcess](capi-ability-kit-childprocess.md)

**Header file**: [native_child_process.h](capi-native-child-process-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char\* fdName | Pointer to the name of the file descriptor. It contains a maximum of 20 characters.<br>**Since**: 13<br><!--Device-char* fdName--><!--Device-char* fdName-End--> |
| int32_t fd | Value of the file descriptor.<br>**Since**: 13<br><!--Device-int32_t fd--><!--Device-int32_t fd-End--> |
| [struct NativeChildProcess_Fd\*](capi-childprocess-nativechildprocess-fd.md) next | Pointer to the next file descriptor.<br>**Since**: 13<br><!--Device-struct NativeChildProcess_Fd* next--><!--Device-struct NativeChildProcess_Fd* next-End--> |


