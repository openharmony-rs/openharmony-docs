# launch_service.h

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @jsjzju-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

## 概述

声明独立二进制进程使用的LaunchService API，用于向系统发布LaunchService并接收系统下发的连接与断开连接生命周期回调，适用于二进制进程作为LaunchService服务端的场景。

**引用文件：** <AbilityKit/ability_runtime/launch_service.h>

**库：** libability_runtime.so

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**起始版本：** 26.1.0

**相关模块：** [AbilityRuntime](capi-abilityruntime.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) | OH_AbilityRuntime_LaunchService | 表示一个可发布至系统的LaunchService服务端实例，由[OH_AbilityRuntime_LaunchService_Create](capi-launch-service-h.md#oh_abilityruntime_launchservice_create)创建并返回。 |
| [OH_AbilityRuntime_LaunchService*](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) | OH_AbilityRuntime_LaunchServiceHandle | 定义指向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)的指针。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef OHIPCRemoteStub* (\*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_onconnectfunc) | OH_AbilityRuntime_LaunchService_OnConnectFunc | 客户端连接到已发布的LaunchService时触发的回调函数类型。 |
| [typedef void (\*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_ondisconnectfunc) | OH_AbilityRuntime_LaunchService_OnDisconnectFunc | 所有客户端与LaunchService的连接均断开时触发的回调函数类型。 |
| [OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)](#oh_abilityruntime_launchservice_create) | - | 创建LaunchService句柄。 |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)](#oh_abilityruntime_launchservice_registeronconnectfunc) | - | 向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)注册[OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc)回调函数。 |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)](#oh_abilityruntime_launchservice_registerondisconnectfunc) | - | 向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)注册[OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc)回调函数。 |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_publish) | - | 将LaunchService发布至系统，使客户端能够将连接请求路由至该服务。 |

## 函数说明

### OH_AbilityRuntime_LaunchService

```c
typedef struct OH_AbilityRuntime_LaunchService OH_AbilityRuntime_LaunchService
```

**描述**

定义LaunchService结构体，表示一个可发布至系统的服务端实例。

**起始版本：** 26.1.0

### OH_AbilityRuntime_LaunchServiceHandle

```c
typedef OH_AbilityRuntime_LaunchService* OH_AbilityRuntime_LaunchServiceHandle
```

**描述**

定义指向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)的句柄指针类型。

**起始版本：** 26.1.0

### OH_AbilityRuntime_LaunchService_OnConnectFunc()

```c
typedef OHIPCRemoteStub* (*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)
```

**描述**

客户端连接到已发布的LaunchService时触发的回调函数，需返回OHIPCRemoteStub对象以提供跨进程通信服务。系统持有回调返回的[OHIPCRemoteStub](../apis-ipc-kit/capi-ohipcparcel-ohipcremotestub.md)所对应的OHIPCRemoteProxy对象，直至所有客户端断开连接。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) service | 指向已发布的[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OHIPCRemoteStub](../apis-ipc-kit/capi-ohipcparcel-ohipcremotestub.md)* | 返回指向[OHIPCRemoteStub](../apis-ipc-kit/capi-ohipcparcel-ohipcremotestub.md)的指针，供与客户端通信使用；返回NULL表示连接失败。 |

### OH_AbilityRuntime_LaunchService_OnDisconnectFunc()

```c
typedef void (*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)
```

**描述**

所有客户端与LaunchService的连接均断开时触发的回调函数。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) service | 指向已发布的[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例。 |

### OH_AbilityRuntime_LaunchService_Create()

```c
OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)
```

**描述**

创建LaunchService句柄。返回的句柄初始状态为未发布，且未注册任何回调。请先通过[OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc)和[OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc)注册生命周期回调，再调用[OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish)发布该服务。

LaunchService应在进程初始化阶段创建并发布一次，并在进程整个生命周期内保持有效，因此不提供显式释放接口。

**起始版本：** 26.1.0

**返回：**

| 类型 | 说明 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) | 若操作成功，返回指向新创建的[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例的指针；否则返回NULL（例如内存不足时）。 |

### OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)
```

**描述**

向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)注册[OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc)回调函数。

须在调用[OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish)之前注册该回调；否则服务无法向已连接的客户端返回远程对象。重复注册将覆盖此前注册的回调。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) service | 指向一个[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例。 |
| [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) onConnectFunc | 表示待注册的onConnect回调函数，不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | 返回特定的错误码。<br>         [ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 接口调用成功。<br>         [ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 参数校验失败，service或onConnectFunc为空。 |

### OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)
```

**描述**

向[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)注册[OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc)回调函数。

须在调用[OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish)之前注册该回调。重复注册将覆盖此前注册的回调。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) service | 指向一个[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例。 |
| [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) onDisconnectFunc | 表示待注册的onDisconnect回调函数，不能为空。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | 返回特定的错误码。<br>         [ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 接口调用成功。<br>         [ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 参数校验失败，service或onDisconnectFunc为空。 |

### OH_AbilityRuntime_LaunchService_Publish()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)
```

**描述**

将LaunchService发布至系统，使客户端能够将连接请求路由至该服务。

调用本接口的进程必须为LaunchService进程，且该进程module.json5中声明的服务必须将provideIpcService配置为true。

调用前，必须通过[OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc)和[OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc)注册连接和断开回调；若未注册onConnect回调，客户端连接将失败。

发布成功后，当客户端首次连接该服务时，系统将触发已注册的[OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc)回调，并将回调返回的[OHIPCRemoteStub](../apis-ipc-kit/capi-ohipcparcel-ohipcremotestub.md)所对应的OHIPCRemoteProxy对象返回给客户端。系统会缓存该OHIPCRemoteProxy对象，后续客户端连接时将直接返回缓存对象，不再触发onConnect回调。当所有客户端均断开连接时，系统将触发[OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc)回调。

LaunchService通常仅在进程初始化阶段发布一次。

**起始版本：** 26.1.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_AbilityRuntime_LaunchServiceHandle](capi-abilityruntime-oh-abilityruntime-launchservice8h.md) service | 指向一个[OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md)实例。 |

**返回：**

| 类型 | 说明 |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | 返回特定的错误码。<br>         [ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 接口调用成功。<br>         [ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 参数校验失败，service为空。<br>         [ABILITY_RUNTIME_ERROR_CODE_INTERNAL](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 连接系统服务失败。<br>         [ABILITY_RUNTIME_ERROR_CODE_ALREADY_PUBLISHED](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 指定的服务已发布。<br>         [ABILITY_RUNTIME_ERROR_CODE_INVALID_SERVICE](capi-ability-runtime-common-h.md#abilityruntime_errorcode) 指定的服务无效。 |

