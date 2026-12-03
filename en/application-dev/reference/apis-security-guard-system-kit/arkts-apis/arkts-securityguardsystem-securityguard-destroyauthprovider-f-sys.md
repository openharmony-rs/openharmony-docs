# destroyAuthProvider (System API)

## Modules to Import

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## destroyAuthProvider

```TypeScript
function destroyAuthProvider(provider: AuthProvider): void
```

Destroys an **AuthProvider** session.

**Since:** 26.1.0

**Required permissions:** ohos.permission.AUTH_SERVICE_ACCESS

**Model restriction:** This API can be used only in the stage model.

<!--Device-securityGuard-function destroyAuthProvider(provider: AuthProvider): void--><!--Device-securityGuard-function destroyAuthProvider(provider: AuthProvider): void-End-->

**System capability:** SystemCapability.Security.SecurityGuard

**System API:** This is a system API.

**See also:** [createAuthProvider](arkts-securityguardsystem-securityguard-createauthprovider-f-sys.md) for creating an **AuthProvider** session.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| provider | [AuthProvider](arkts-securityguardsystem-securityguard-authprovider-i-sys.md) | Yes | **AuthProvider** instance to be destroyed. It cannot be used after being destroyed. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 27000001 | Internal system error. <br>The possible causes are as follows: <br>1. The inter-process IPC call fails. <br>2. The system service process is faulty. |
