# NativeChildProcess_Args

```c
typedef struct NativeChildProcess_Args {...} NativeChildProcess_Args
```

## Overview

The struct describes the parameters passed to the child process.

<!--Device-struct NativeChildProcess_Args {...}--><!--Device-struct NativeChildProcess_Args {...}-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 13

**Related module**: [ChildProcess](capi-ability-kit-childprocess.md)

**Header file**: [native_child_process.h](capi-native-child-process-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char\* entryParams | Pointer to the entry parameters. The size cannot exceed 150 KB.<br>**Since**: 13<br><!--Device-char* entryParams--><!--Device-char* entryParams-End--> |
| [struct NativeChildProcess_FdList](capi-childprocess-nativechildprocess-fdlist.md) fdList | List of file descriptors passed to the child process.<br>**Since**: 13<br><!--Device-struct NativeChildProcess_FdList fdList--><!--Device-struct NativeChildProcess_FdList fdList-End--> |


