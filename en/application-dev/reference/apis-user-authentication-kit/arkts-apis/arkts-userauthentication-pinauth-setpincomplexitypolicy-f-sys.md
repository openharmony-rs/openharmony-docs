# setPinComplexityPolicy (System API)

## Modules to Import

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## setPinComplexityPolicy

```TypeScript
function setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: number): void
```

Set the PIN complexity check policy and description. After the policy is set, the new registered and modified PINs must match the specified complexity regular expression.

**Since:** 26.1.0

**Required permissions:** ohos.permission.USE_USER_ACCESS_MANAGER

**Model restriction:** This API can be used only in the stage model.

<!--Device-pinAuth-function setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: int): void--><!--Device-pinAuth-function setPinComplexityPolicy(policy: PinComplexityPolicy, userId?: int): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [PinComplexityPolicy](arkts-userauthentication-pinauth-pincomplexitypolicy-i-sys.md) | Yes | PIN complexity check policy and description. ComplexityReg and policyDescription in policy cannot be empty. |
| userId | number | No | User ID. If this parameter is not specified, the global configuration is used. Otherwise, it is configured for the individual of the specified user. Individual configuration takes precedence over global configuration; If no individual configuration exists, the global configuration is used. <br>The value must be an integer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
