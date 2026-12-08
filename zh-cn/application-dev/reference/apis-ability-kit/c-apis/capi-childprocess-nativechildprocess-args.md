# NativeChildProcess_Args

```c
typedef struct NativeChildProcess_Args {...} NativeChildProcess_Args
```

## 概述

传递给子进程的参数。

<!--Device-struct NativeChildProcess_Args {...}--><!--Device-struct NativeChildProcess_Args {...}-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**起始版本：** 13

**相关模块：** [ChildProcess](capi-ability-kit-childprocess.md)

**所在头文件：** [native_child_process.h](capi-native-child-process-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char\* entryParams | 入口参数，大小不能超过150KB。<br><!--Device-char* entryParams--><!--Device-char* entryParams-End--> |
| [struct NativeChildProcess_FdList](capi-childprocess-nativechildprocess-fdlist.md) fdList | 传递给子进程的文件描述符信息列表。<br><!--Device-struct NativeChildProcess_FdList fdList--><!--Device-struct NativeChildProcess_FdList fdList-End--> |


