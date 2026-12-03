# setPinDeletionDisabledState (System API)

## Modules to Import

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## setPinDeletionDisabledState

```TypeScript
function setPinDeletionDisabledState(isDisabled: boolean, userId?: number): void
```

Disables the PIN deletion function. After the policy is set, the user cannot delete the PIN code when the feature is disabled.

**Since:** 26.1.0

**Required permissions:** ohos.permission.USE_USER_ACCESS_MANAGER

**Model restriction:** This API can be used only in the stage model.

<!--Device-pinAuth-function setPinDeletionDisabledState(isDisabled: boolean, userId?: int): void--><!--Device-pinAuth-function setPinDeletionDisabledState(isDisabled: boolean, userId?: int): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| isDisabled | boolean | Yes | Indicates whether to disable the PIN deletion function. The value true indicates that the function is disabled. |
| userId | number | No | User ID. If this parameter is not specified, the global configuration is used. Otherwise, it is configured for the individual of the specified user. Individual configuration takes precedence over global configuration; If no individual configuration exists, the global configuration is used. <br>The value must be an integer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
