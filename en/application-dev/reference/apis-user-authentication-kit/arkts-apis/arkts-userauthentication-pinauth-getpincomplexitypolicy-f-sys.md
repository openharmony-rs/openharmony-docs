# getPinComplexityPolicy (System API)

## Modules to Import

```TypeScript
import { pinAuth } from '@kit.UserAuthenticationKit';
```

## getPinComplexityPolicy

```TypeScript
function getPinComplexityPolicy(userId?: number): PinComplexityPolicy | undefined
```

Obtains the PIN complexity check policy and description. If the individual configuration of the specified user exists, the individual configuration is returned. Otherwise, the global configuration is returned.

**Since:** 26.1.0

**Required permissions:** ohos.permission.USE_USER_ACCESS_MANAGER

**Model restriction:** This API can be used only in the stage model.

<!--Device-pinAuth-function getPinComplexityPolicy(userId?: int): PinComplexityPolicy | undefined--><!--Device-pinAuth-function getPinComplexityPolicy(userId?: int): PinComplexityPolicy | undefined-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| userId | number | No | User ID. If this parameter is not specified, the global configuration is queried. Otherwise, query the individual configuration of the specified user. Individual configuration takes precedence over global configuration; If no individual configuration exists, the global configuration is used. <br>The value must be an integer. |

**Return value:**

| Type | Description |
| --- | --- |
| [PinComplexityPolicy](arkts-userauthentication-pinauth-pincomplexitypolicy-i-sys.md) &#124; undefined | PIN complexity check policy and description. If neither the individual configuration nor the global configuration is set, undefined is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [12500002](../errorcode-useriam.md#12500002-common-error-code-of-the-identity-authentication-system) | General operation error. |
| [12500008](../errorcode-useriam.md#12500008-parameter-verification-failed) | The parameter is out of range. |
