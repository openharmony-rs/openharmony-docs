# NativeChildProcess_Args

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @SKY2001-->
<!--Designer: @yzkp-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=2f4b89223ea807a0581c60a9a81b8de70ba28fa9 translatedAt=2026-12-07T02:25:21.594Z pushedAt=2026-12-07T03:26:21.537Z nl=1 -->

```c
typedef struct {...} NativeChildProcess_Args
```

## Overview

The struct describes the parameters passed to the child process.

**Since**: 13

**Related module**: [ChildProcess](capi-childprocess.md)

**Header file**: [native_child_process.h](capi-native-child-process-h.md)

## Summary

### Member Variables

| Name                                         | Description|
|---------------------------------------------| -- |
| char* entryParams                           | String of parameters passed to the entry function of the child process. entryParams is transmitted over IPC, and the maximum amount of data transmitted over IPC is 200 KB (for details, see [Constraints](../../ipc/ipc-rpc-overview.md#constraints)). Part of this amount is occupied by the system. It is recommended that the amount of data passed in entryParams not exceed 150 KB; otherwise, the child process may fail to be created. |
| struct [NativeChildProcess_FdList](capi-nativechildprocess-fdlist.md) fdList | List of file descriptor information passed to the child process. The number of file descriptor records cannot exceed 16. The child process can communicate with the main process through these file descriptors. |
