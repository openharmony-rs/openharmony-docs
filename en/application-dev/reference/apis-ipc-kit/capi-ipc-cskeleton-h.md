# ipc_cskeleton.h
<!--Kit: IPC Kit-->
<!--Subsystem: Communication-->
<!--Owner: @xdx19211@luodonghui0157-->
<!--Designer: @zhaopeng_gitee-->
<!--Tester: @maxiaorong-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=6d108e397c74727d774e36758b7c4bc31a28c651 translatedAt=2026-11-25T13:22:09.420Z pushedAt=2026-11-26T12:24:23.337Z nl=1 -->

## Overview

Provides C APIs for the IPC framework, including TokenId, credentials, PID/UID, and thread pool configuration, for context management and thread management in inter-process communication.

**File to include**: <IPCKit/ipc_cskeleton.h>

**Library**: libipc_capi.so

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCSkeleton](capi-ohipcskeleton.md)

## Summary

### Function

| Name| Description|
| ---- | ---- |
| [void OH_IPCSkeleton_JoinWorkThread(void)](#oh_ipcskeleton_joinworkthread) | Adds the current thread to the IPC worker thread pool so that it can participate in processing IPC requests. This is applicable to scenarios where a custom IPC request processing thread is required, for example, manually adding worker threads when the IPC concurrent processing capability needs to be extended, and using dedicated threads to process IPC requests to improve response speed in specific business scenarios. |
| [void OH_IPCSkeleton_StopWorkThread(void)](#oh_ipcskeleton_stopworkthread) | Removes the current thread from the IPC worker thread pool so that it no longer participates in processing IPC requests. After this function is called, the current thread is removed from the IPC worker thread pool and is no longer assigned tasks for processing IPC requests, and the thread can perform other operations. |
| [uint64_t OH_IPCSkeleton_GetCallingTokenId(void)](#oh_ipcskeleton_getcallingtokenid) | Obtains the TokenId of the caller. This is applicable to scenarios such as permission verification and identity identification on the IPC server side, where identity-based access control can be implemented through the TokenId. This interface requires being called in the IPC context; otherwise, it returns the TokenId of the current process. |
| [uint64_t OH_IPCSkeleton_GetFirstTokenId(void)](#oh_ipcskeleton_getfirsttokenid) | Obtains the TokenId of the first caller in the IPC call chain. This API needs to be called in the IPC context; otherwise, it returns the TokenId of the current process. This is applicable to permission tracing and security audit scenarios in multi-level service calls, for example, tracing the identity of the original caller rather than the intermediate proxy service in permission auditing, and confirming the original permission source in cross-process permission inheritance verification. |
| [uint64_t OH_IPCSkeleton_GetSelfTokenId(void)](#oh_ipcskeleton_getselftokenid) | Obtains the TokenId identifier of the current process itself. This is applicable to scenarios of process self-identity verification and permission status confirmation, for example, verifying the permission status of the process at service startup, confirming whether the process has the permission to access specific resources in permission checks, and identifying the current process identity in security audits. This API can be called in any context and does not depend on the IPC context. |
| [uint64_t OH_IPCSkeleton_GetCallingPid(void)](#oh_ipcskeleton_getcallingpid) | Obtains the process ID of the caller. This is applicable to process-level permission control and security audit scenarios, for example, checking whether the caller process is in the allowed list in trustlist verification, recording the caller process information in audit logs for security tracing, and making permission decisions based on the process ID in cross-process access control. This interface requires being called in the IPC context; otherwise, it returns the current process ID. |
| [uint64_t OH_IPCSkeleton_GetCallingUid(void)](#oh_ipcskeleton_getcallinguid) | Obtains the user ID of the caller. This is applicable to user-level permission control and identity identification scenarios in multi-user environments, for example, determining access permissions based on the user ID in permission management, isolating data access of different users in multi-user systems, and recording the user identity in security audits for behavior tracing. This interface requires being called in the IPC context; otherwise, it returns the current user ID. |
| [int OH_IPCSkeleton_IsLocalCalling(void)](#oh_ipcskeleton_islocalcalling) | Determines whether the current IPC call is a local call. It is commonly used to adopt different processing policies according to the call type. This API needs to be called in the IPC context. |
| [int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)](#oh_ipcskeleton_setmaxworkthreadnum) | Sets the maximum number of threads in the IPC worker thread pool to control the concurrent request processing capability. |
| [int OH_IPCSkeleton_ResetCallingIdentity(char **identity, int32_t *len, OH_IPC_MemAllocator allocator)](#oh_ipcskeleton_resetcallingidentity) | Resets the caller identity credential to the identity credential of its own process (including TokenId, UID, and PID information), and returns the credential information of the caller. This is applicable to scenarios where temporary privilege elevation or operation as the service process identity is required, for example, temporarily switching to the service identity when access to protected resources is required in system services, and performing privileged operations on behalf of the service identity in permission proxy scenarios. |
| [int OH_IPCSkeleton_SetCallingIdentity(const char *identity)](#oh_ipcskeleton_setcallingidentity) | Restores the caller credential information to the IPC context. The identity credential of the IPC context is restored to the credential of the original caller. This function must be called in the IPC request processing context. This is applicable to scenarios where normal permissions are restored after a temporary privilege elevation operation is completed, for example, restoring the caller identity after the server completes access to protected resources, and restoring the caller's permission state after a permission proxy operation is completed. |
| [int OH_IPCSkeleton_IsHandlingTransaction(void)](#oh_ipcskeleton_ishandlingtransaction) | Checks whether an IPC request is being processed. This is applicable to scenarios where conditional judgment is required based on the current IPC processing state, such as avoiding re-entry and state checking. |

## Function Description

### OH_IPCSkeleton_JoinWorkThread()

```C
void OH_IPCSkeleton_JoinWorkThread(void)
```

**Description**

Adds the current thread to the IPC worker thread pool so that it can participate in processing IPC requests. This is applicable to scenarios where custom IPC request processing threads are required, for example, manually adding worker threads when the IPC concurrent processing capability needs to be extended, and using dedicated threads to process IPC requests to improve response speed in specific business scenarios.

- Call this function only in scenarios where IPC request processing is required.
- After calling this function, the current thread is registered as an IPC worker thread and participates in processing IPC requests from other processes.
- It is recommended to use this function together with [OH_IPCSkeleton_StopWorkThread()](#oh_ipcskeleton_stopworkthread) to properly exit the thread pool.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

### OH_IPCSkeleton_StopWorkThread()

```C
void OH_IPCSkeleton_StopWorkThread(void)
```

**Description**

The current thread exits the IPC worker thread pool and no longer participates in processing IPC requests. After this function is called, the current thread is removed from the IPC worker thread pool, is no longer assigned tasks for processing IPC requests, and can perform other operations.

- Call this function when IPC request processing is no longer needed.
- Before calling this function, ensure that the current thread has joined the thread pool through [OH_IPCSkeleton_JoinWorkThread()](#oh_ipcskeleton_joinworkthread).
- Ensure that all IPC transactions are completed before the thread exits.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

### OH_IPCSkeleton_GetCallingTokenId()

```C
uint64_t OH_IPCSkeleton_GetCallingTokenId(void)
```

**Description**

Obtains the token ID of the caller. This is applicable to scenarios such as permission verification and identity identification on the IPC server side. Identity‑based access control can be implemented through the token ID. This API must be called in the IPC context. Otherwise, the local token ID is returned.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| uint64_t | Returns the caller token ID.|

### OH_IPCSkeleton_GetFirstTokenId()

```C
uint64_t OH_IPCSkeleton_GetFirstTokenId(void)
```

**Description**

Obtains the TokenId of the first caller in the IPC call chain. This API needs to be called in the IPC context; otherwise, it returns the TokenId of the current process. This is applicable to permission tracing and security audit scenarios in multi-level service calls, for example, tracing the original caller identity rather than the intermediate proxy service in permission audits, and confirming the most original permission source in cross-process permission inheritance verification.
- This API is meaningful only in multi-level IPC call scenarios.
- In single-level call scenarios, the return value of this function is the same as that of [OH_IPCSkeleton_GetCallingTokenId()](#oh_ipcskeleton_getcallingtokenid).

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| uint64_t | TokenId of the first client that initiates the IPC call. |

### OH_IPCSkeleton_GetSelfTokenId()

```C
uint64_t OH_IPCSkeleton_GetSelfTokenId(void)
```

**Description**

Obtains the TokenId identifier of the current process itself. This is applicable to scenarios of process self-identity verification and permission state confirmation, for example, verifying its own permission state at service startup, confirming whether it has permission to access a specific resource in permission checks, and identifying the current process identity in security audits. This API can be called in any context and does not depend on the IPC context.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| uint64_t | Returns the local token ID.|

### OH_IPCSkeleton_GetCallingPid()

```C
uint64_t OH_IPCSkeleton_GetCallingPid(void)
```

**Description**

Obtains the PID of the caller. This is applicable to process-level permission control and security audit scenarios, for example, checking whether the caller process is in the trustlist during trustlist verification, recording caller process information in audit logs for security tracing, and making permission decisions based on the PID in cross-process access control. This API must be called in the IPC context. Otherwise, the PID of the current process is returned.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| uint64_t | Returns the caller PID.|

### OH_IPCSkeleton_GetCallingUid()

```C
uint64_t OH_IPCSkeleton_GetCallingUid(void)
```

**Description**

Obtains the UID of the caller. This is applicable to user-level permission control and identity identification in multi-user environments, for example, determining access permissions based on the UID in permission management, isolating data access for different users in multi-user systems, and recording user identities in security audits for behavior tracing. This API must be called in the IPC context. Otherwise, the ID of the current user is returned.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| uint64_t | Returns the caller UID.|

### OH_IPCSkeleton_IsLocalCalling()

```C
int OH_IPCSkeleton_IsLocalCalling(void)
```

**Description**

Determines whether the current IPC call is a local call. It is commonly used to adopt different processing policies according to the call type. This API needs to be called in the IPC context.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| int | Returns **1** if a local calling is in progress; returns **0** otherwise.|

### OH_IPCSkeleton_SetMaxWorkThreadNum()

```C
int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)
```

**Description**

Sets the maximum number of threads in the IPC worker thread pool to control the concurrent request processing capability.

- It is recommended to call this function at app startup to avoid frequent modifications at runtime.
- This configuration should be completed before calling [OH_IPCSkeleton_JoinWorkThread()](#oh_ipcskeleton_joinworkthread) to join the worker thread pool, to ensure that the thread pool works at the configured size.
- After calling this function, the IPC framework manages worker threads according to the set maximum number of threads. When the number of concurrent IPC requests exceeds the number of threads, the requests are queued and wait.
- This configuration affects the capacity control of threads added to the thread pool later. Unless there is a special requirement, it is not recommended that users change the maximum number of threads.
- This value needs to be set reasonably according to the actual service scenario and device capability. Too many threads increase system resource consumption, while too few may affect the IPC concurrent processing performance.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**

  | Name| Description|
  | ------ | ---- |
  | const int maxThreadNum   | Maximum number of worker threads. Unit: thread. Range: [1, 32]. The default maximum number of worker threads is 16. |

**Returns**

| Type| Description|
| ---- | ---- |
| int | Returns [OH_IPC_ErrorCode#OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.<br> Returns [OH_IPC_ErrorCode#OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the parameters are incorrect.<br> Returns [OH_IPC_ErrorCode#OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. |

### OH_IPCSkeleton_ResetCallingIdentity()

```C
int OH_IPCSkeleton_ResetCallingIdentity(char **identity, int32_t *len, OH_IPC_MemAllocator allocator)
```

**Description**

Resets the caller identity credential to the identity credential of its own process (including TokenId, UID, and PID information), and returns the credential information of the caller. This function is applicable to scenarios where temporary privilege elevation is required or operations are performed as the service process identity. For example, it temporarily switches to the service identity when access to protected resources is required in system services, and performs privileged operations on behalf of the service identity in permission proxy scenarios.

- This function must be called in the IPC request processing context.
- After calling this function, the identity credential of the current IPC context is switched to the credential of its own process, and the credential information of the original caller is returned for subsequent restoration.
- The returned credential information must be properly managed by the caller and released after use.
- This function must be used in pair with [OH_IPCSkeleton_SetCallingIdentity()](#oh_ipcskeleton_setcallingidentity) to restore the original credential after the operation is completed.
- Avoid maintaining the reset state for a long time, as it may affect permission verification.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**

| Name| Description|
| ------ | ---- |
| char **identity | Memory address used to store the caller credential, which contains identity information such as the TokenId, UID, and PID of the caller. The memory is allocated by the user-provided allocator, and the user must release it after use. Cannot be empty. |
| int32_t *len | Length (in bytes) of the data written to identity, used to inform the caller of the actual size of the credential data for subsequent correct use and release of the memory. Cannot be empty. |
| [OH_IPC_MemAllocator](capi-ipc-cparcel-h.md#oh_ipc_memallocator) allocator | Memory allocator specified by the user, used to allocate memory for identity. A custom allocator can be used to control the memory allocation policy (for example, shared memory or heap memory). Cannot be empty. |

**Returns**

| Type| Description|
| ---- | ---- |
| int | Returns [OH_IPC_ErrorCode#OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) on success;<br> Returns [OH_IPC_ErrorCode#OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the parameter is incorrect;<br> Returns [OH_IPC_ErrorCode#OH_IPC_MEM_ALLOCATOR_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if buffer allocation fails;<br> Returns [OH_IPC_ErrorCode#OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. |

### OH_IPCSkeleton_SetCallingIdentity()

```C
int OH_IPCSkeleton_SetCallingIdentity(const char *identity)
```

**Description**

Restores the caller credential information to the IPC context. This function restores the identity credential in the IPC context to the original caller credential. It must be called in the IPC request processing context. This is applicable to scenarios where normal permissions are restored after temporary privilege escalation operations, for example, restoring the caller identity after accessing protected resources on the server side, and restoring the caller permission state after permission proxy operations are completed.

- After this function is called, the identity credential of the IPC context is restored to the caller credential previously saved through [OH_IPCSkeleton_ResetCallingIdentity()](#oh_ipcskeleton_resetcallingidentity).
- Call this function immediately after completing operations that require the server identity.
- Identity credentials should be properly managed to prevent credential leakage.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**

| Name| Description|
| ------ | ---- |
| const char *identity | Caller credential, which cannot be empty. It is the return value of [OH_IPCSkeleton_ResetCallingIdentity()](#oh_ipcskeleton_resetcallingidentity) and must be used in pairs with [OH_IPCSkeleton_ResetCallingIdentity()](#oh_ipcskeleton_resetcallingidentity). |

**Returns**

| Type| Description|
| ---- | ---- |
| int | Returns [OH_IPC_ErrorCode#OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.<br> Returns [OH_IPC_ErrorCode#OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the parameters are incorrect.<br> Returns [OH_IPC_ErrorCode#OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases.|

### OH_IPCSkeleton_IsHandlingTransaction()

```C
int OH_IPCSkeleton_IsHandlingTransaction(void)
```

**Description**

Checks whether an IPC request is being processed. This is applicable to scenarios where conditional judgment is needed based on the current IPC processing status, such as avoiding re-entry and status checks.

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**

| Type| Description|
| ---- | ---- |
| int | 1 indicates that an IPC request is currently being processed; 0 indicates that no IPC request is being processed. |
