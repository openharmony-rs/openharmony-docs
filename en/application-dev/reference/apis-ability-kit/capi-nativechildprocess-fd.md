# NativeChildProcess_Fd

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @SKY2001-->
<!--Designer: @yzkp-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=b33c416f2dabc1fc4149b71a7ef553e301b3c3cc translatedAt=2026-12-07T02:25:43.186Z pushedAt=2026-12-08T06:28:06.346Z nl=1 -->

```c
typedef struct {...} NativeChildProcess_Fd
```

## Overview

The struct describes the information about the file descriptor passed to the child process.

**Since**: 13

**Related module**: [ChildProcess](capi-childprocess.md)

**Header file**: [native_child_process.h](capi-native-child-process-h.md)

## Summary

### Member Variables

| Name                                    | Description|
|----------------------------------------| -- |
| char* fdName                           | Pointer to the name of the file descriptor. It contains a maximum of 20 characters.|
| int32_t fd                             | Value of the file descriptor.|
| struct [NativeChildProcess_Fd](capi-nativechildprocess-fd.md)* next | Pointer to the next file descriptor struct. |
