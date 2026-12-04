# addUserExtendCredential

## Modules to Import

```TypeScript
import { securityManager } from '@kit.MDMKit';
```

## addUserExtendCredential

```TypeScript
function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>
```

Adds the extended user credential for an account.

**Since:** 26.0.1

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_SECURITY

**Model restriction:** This API can be used only in the stage model.

<!--Device-securityManager-function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>--><!--Device-securityManager-function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| info | [AddCredentialInfo](arkts-mdm-securitymanager-addcredentialinfo-i.md) | Yes | info indicates the the infomation required to add the credential. |
| accountId | number | Yes | accountId indicates the ID of OS account. <br>Value range:[0, +∞). @returns { Promise<Uint8Array> } Returns the credential ID. @throws { BusinessError } 201 - Permission verification failed. The application does not have the permission required to call the API. @throws { BusinessError } 801 - Capability not supported. Failed to call the API due to limited device capabilities. @throws { BusinessError } 9200001 - The application is not an administrator application of the device. @throws { BusinessError } 9200002 - The administrator application does not have permission to manage the device. @throws { BusinessError } 9200012 - Parameter verification failed. @throws { BusinessError } 9200016 - Service timeout. @throws { BusinessError } 9201052 - USB key session time out. @syscap SystemCapability.Customization.EnterpriseDeviceManager @stagemodelonly @since 26.0.1 |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) |  |
| [801](../../errorcode-universal.md#801-api-not-supported) |  |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) |  |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) |  |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) |  |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) |  |
| [9201052](../errorcode-enterpriseDeviceManager.md#9201052-session-timeout) |  |
