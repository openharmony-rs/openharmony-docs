# setUnlockPolicy

## Modules to Import

```TypeScript
import { securityManager } from '@kit.MDMKit';
```

## setUnlockPolicy

```TypeScript
function setUnlockPolicy(policy: UnlockPolicy, accountId: number): void
```

Sets the unlock policy.

**Since:** 26.0.1

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SECURITY

**Model restriction:** This API can be used only in the stage model.

<!--Device-securityManager-function setUnlockPolicy(policy: UnlockPolicy, accountId: number): void--><!--Device-securityManager-function setUnlockPolicy(policy: UnlockPolicy, accountId: number): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| policy | [UnlockPolicy](arkts-mdm-securitymanager-unlockpolicy-e.md) | Yes | policy indicates the unlock policy. |
| accountId | number | Yes | accountId indicates the ID of OS account. <br>Value range:[0, +∞). @throws { BusinessError } 201 - Permission verification failed. The application does not have the permission required to call the API. @throws { BusinessError } 801 - Capability not supported. Failed to call the API due to limited device capabilities. @throws { BusinessError } 9200001 - The application is not an administrator application of the device. @throws { BusinessError } 9200002 - The administrator application does not have permission to manage the device. @throws { BusinessError } 9200012 - Parameter verification failed. @throws { BusinessError } 9200016 - Service timeout. @syscap SystemCapability.Customization.EnterpriseDeviceManager @stagemodelonly @since 26.0.1 |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) |  |
| [801](../../errorcode-universal.md#801-api-not-supported) |  |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) |  |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) |  |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) |  |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) |  |
