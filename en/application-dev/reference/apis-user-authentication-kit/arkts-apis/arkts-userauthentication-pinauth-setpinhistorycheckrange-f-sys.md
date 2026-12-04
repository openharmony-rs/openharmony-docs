# setPinHistoryCheckRange (System API)

## Modules to Import

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## setPinHistoryCheckRange

```TypeScript
function setPinHistoryCheckRange(historyRange: number, userId?: number): void
```

Sets the number of recent history PINs to check when changing PINs. After the policy is set, users cannot reuse the specified number of recent history PINs when changing PINs.

**Since:** 26.1.0

**Required permissions:** ohos.permission.USE_USER_ACCESS_MANAGER

**Model restriction:** This API can be used only in the stage model.

<!--Device-pinAuth-function setPinHistoryCheckRange(historyRange: int, userId?: int): void--><!--Device-pinAuth-function setPinHistoryCheckRange(historyRange: int, userId?: int): void-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| historyRange | number | Yes | The number of recent history PINs to check. The value ranges from 1 to 5. <br>The value must be an integer. |
| userId | number | No | User ID. If this parameter is not specified, the global configuration is used. Otherwise, the configuration is for the individual of the specified user. Individual configuration takes precedence over global configuration; If no individual configuration exists, the global configuration is used. <br>The value must be an integer. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
