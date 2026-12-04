# updatePolicyFile (System API)

## Modules to Import

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## updatePolicyFile

```TypeScript
function updatePolicyFile(policyFile: PolicyFile): Promise<void>
```

Update the policy file.

**Since:** 12

**Required permissions:** ohos.permission.MANAGE_SECURITY_GUARD_CONFIG

<!--Device-securityGuard-function updatePolicyFile(policyFile: PolicyFile): Promise<void>--><!--Device-securityGuard-function updatePolicyFile(policyFile: PolicyFile): Promise<void>-End-->

**System capability:** SystemCapability.Security.SecurityGuard

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policyFile | [PolicyFile](arkts-securityguardsystem-securityguard-policyfile-i-sys.md) | Yes | Indicates the policy file information. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | the promise returned by the function. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | check permission fail. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | non-system application uses the system API. |
| [401](../../errorcode-universal.md#401-parameter-check-failed) | invalid parameters. Possible causes:     1. Mandatory parameters are left unspecified.     2. Incorrect parameter types.     3. Parameter verification failed. |
