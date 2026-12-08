# launch_service.h

## Overview

Declares the LaunchService API used by an independent binary process. The API is used to release services and receive callbacks from the connection and disconnection lifecycle delivered by the system.

**File to Include**: <AbilityKit/ability_runtime/launch_service.h>

**Library**: libability_runtime.so

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Related module**: [AbilityRuntime](capi-ability-kit-abilityruntime.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) | OH_AbilityRuntime_LaunchService | Defines the LaunchService structure. This structure is returned by [OH_AbilityRuntime_LaunchService_Create](capi-launch-service-h.md#oh_abilityruntime_launchservice_create), indicating a server instance that can be published to the system. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef OHIPCRemoteStub \*(\*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_onconnectfunc) | OH_AbilityRuntime_LaunchService_OnConnectFunc | Callback triggered when a client connects to a published LaunchService. The system holds the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object corresponding to the [OHIPCRemoteStub](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) returned by the callback until all clients are disconnected. |
| [typedef void (\*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_ondisconnectfunc) | OH_AbilityRuntime_LaunchService_OnDisconnectFunc | Callback triggered when all clients are disconnected from LaunchService. |
| [OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)](#oh_abilityruntime_launchservice_create) | - | Create a LaunchService handle. The initial state of the returned handle is unpublished, and no callbacks are registered. Register lifecycle callback through [OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc) and [OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc), and then invoke [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) to release the service. The LaunchService should be created and released once during the process initialization phase and remain valid throughout the process life cycle. Therefore, no explicit release interface is provided. |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)](#oh_abilityruntime_launchservice_registeronconnectfunc) | - | Register the [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) callback with LaunchService. The callback must be registered before [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) is called. Otherwise, the service cannot return the remote object to the connected client. Repeated registration will overwrite the previously registered callback. |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)](#oh_abilityruntime_launchservice_registerondisconnectfunc) | - | Register the [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) callback with LaunchService. The callback must be registered before [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) is called. Repeated registration will overwrite the previously registered callback. |
| [AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)](#oh_abilityruntime_launchservice_publish) | - | Publish the LaunchService to the system so that clients can route connection requests to the service. The process that invokes this API must be a LaunchService process, and provideIpcService must be set to true for services declared in module.json5. Before calling, you must register the connection and disconnection callback through [OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc) and [OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc). If the onConnect callback is not registered, the client connection will fail. After the release is successful, when the client connects to the service for the first time, the system triggers the registered [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) callback and returns the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object corresponding to [OHIPCRemoteStub](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) returned by the callback to the client. The system caches the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object. When the client connects to the system, the cached object is directly returned and the OnConnect callback is not triggered. The [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) callback is triggered when all clients are disconnected. LaunchService is usually published only once during the process initialization phase. |

### Variables

| Name | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchService \*OH_AbilityRuntime_LaunchServiceHandle | Defines the handle pointer type to [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md).<br>**Since**: 26.1.0<br>**System capability**: SystemCapability.Ability.AbilityRuntime.Core<br><!--Device-OH_AbilityRuntime_LaunchService *OH_AbilityRuntime_LaunchServiceHandle--><!--Device-OH_AbilityRuntime_LaunchService *OH_AbilityRuntime_LaunchServiceHandle-End--> |

## Function description

### OH_AbilityRuntime_LaunchService_OnConnectFunc()

```c
typedef OHIPCRemoteStub *(*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)
```

**Description**

Callback triggered when a client connects to a published LaunchService. The system holds the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object corresponding to the [OHIPCRemoteStub](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) returned by the callback until all clients are disconnected.

<!--Device-typedef OHIPCRemoteStub *(*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)--><!--Device-typedef OHIPCRemoteStub *(*OH_AbilityRuntime_LaunchService_OnConnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle service | [in] Point to the published [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCRemoteStub \*](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) | Returns a pointer to [OHIPCRemoteStub](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) for communication with the client. If NULL is returned, the connection fails. |

### OH_AbilityRuntime_LaunchService_OnDisconnectFunc()

```c
typedef void (*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)
```

**Description**

Callback triggered when all clients are disconnected from LaunchService.

<!--Device-typedef void (*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)--><!--Device-typedef void (*OH_AbilityRuntime_LaunchService_OnDisconnectFunc)(OH_AbilityRuntime_LaunchServiceHandle service)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle service | [in] Point to the published [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance. |

### OH_AbilityRuntime_LaunchService_Create()

```c
OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)
```

**Description**

Create a LaunchService handle. The initial state of the returned handle is unpublished, and no callbacks are registered. Register lifecycle callback through [OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc) and [OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc), and then invoke [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) to release the service. The LaunchService should be created and released once during the process initialization phase and remain valid throughout the process life cycle. Therefore, no explicit release interface is provided.

<!--Device-OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)--><!--Device-OH_AbilityRuntime_LaunchServiceHandle OH_AbilityRuntime_LaunchService_Create(void)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Returns**:

| Type | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle | If the operation is successful, a pointer to the newly created [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance is returned. Otherwise, NULL is returned(for example, if the memory is low). |

### OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)
```

**Description**

Register the [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) callback with LaunchService. The callback must be registered before [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) is called. Otherwise, the service cannot return the remote object to the connected client. Repeated registration will overwrite the previously registered callback.

<!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)--><!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnConnectFunc onConnectFunc)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle service | [in] Point to a [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance. |
| [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) onConnectFunc | [in] onConnect callback function, which cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | <ul> <li>[ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) success.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if service or onConnectFunc is NULL.</li> </ul> |

### OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)
```

**Description**

Register the [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) callback with LaunchService. The callback must be registered before [OH_AbilityRuntime_LaunchService_Publish](capi-launch-service-h.md#oh_abilityruntime_launchservice_publish) is called. Repeated registration will overwrite the previously registered callback.

<!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)--><!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc(OH_AbilityRuntime_LaunchServiceHandle service, OH_AbilityRuntime_LaunchService_OnDisconnectFunc onDisconnectFunc)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle service | [in] Point to a [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance. |
| [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) onDisconnectFunc | [in] onDisconnect callback function, which cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | <ul> <li>[ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) success.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if service or onDisconnectFunc is NULL.</li> </ul> |

### OH_AbilityRuntime_LaunchService_Publish()

```c
AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)
```

**Description**

Publish the LaunchService to the system so that clients can route connection requests to the service. The process that invokes this API must be a LaunchService process, and provideIpcService must be set to true for services declared in module.json5. Before calling, you must register the connection and disconnection callback through [OH_AbilityRuntime_LaunchService_RegisterOnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registeronconnectfunc) and [OH_AbilityRuntime_LaunchService_RegisterOnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_registerondisconnectfunc). If the onConnect callback is not registered, the client connection will fail. After the release is successful, when the client connects to the service for the first time, the system triggers the registered [OH_AbilityRuntime_LaunchService_OnConnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_onconnectfunc) callback and returns the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object corresponding to [OHIPCRemoteStub](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremotestub.md) returned by the callback to the client. The system caches the [OHIPCRemoteProxy](../../apis-ipc-kit/c-apis/capi-ohipcparcel-ohipcremoteproxy.md) object. When the client connects to the system, the cached object is directly returned and the OnConnect callback is not triggered. The [OH_AbilityRuntime_LaunchService_OnDisconnectFunc](capi-launch-service-h.md#oh_abilityruntime_launchservice_ondisconnectfunc) callback is triggered when all clients are disconnected. LaunchService is usually published only once during the process initialization phase.

<!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)--><!--Device-AbilityRuntime_ErrorCode OH_AbilityRuntime_LaunchService_Publish(OH_AbilityRuntime_LaunchServiceHandle service)-End-->

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| OH_AbilityRuntime_LaunchServiceHandle service | [in] Point to a [OH_AbilityRuntime_LaunchService](capi-abilityruntime-oh-abilityruntime-launchservice.md) instance. |

**Returns**:

| Type | Description |
| -- | -- |
| [AbilityRuntime_ErrorCode](capi-ability-runtime-common-h.md#abilityruntime_errorcode) | <ul> <li>[ABILITY_RUNTIME_ERROR_CODE_NO_ERROR](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if the call is successful.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_PARAM_INVALID](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if service is NULL.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_INTERNAL](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if connecting to the system service fails.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_ALREADY_PUBLISHED](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if the service is already published.</li> <li>[ABILITY_RUNTIME_ERROR_CODE_INVALID_SERVICE](capi-ability-runtime-common-h.md#abilityruntime_errorcode) if the service is invalid.</li> </ul> |


