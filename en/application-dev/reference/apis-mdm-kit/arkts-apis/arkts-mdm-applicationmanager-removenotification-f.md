# removeNotification

## Modules to Import

```TypeScript
import { applicationManager } from '@kit.MDMKit';
```

## removeNotification

```TypeScript
function removeNotification(hashcode: string): void
```

Removes a notification. This API can be called only by a super device administrator application, and only removes a notification that the management channel is allowed to delete.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_NOTIFICATION

**Model restriction:** This API can be used only in the stage model.

<!--Device-applicationManager-function removeNotification(hashcode: string): void--><!--Device-applicationManager-function removeNotification(hashcode: string): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| hashcode | string | Yes | Hash code of the notification to remove, which is the **hashCode** value obtained from the [onNotificationReceived](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md#onnotificationreceived) callback. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201066 | The system Live View cannot be deleted. |
| 9201067 | Only the user can delete this notification. |
| 9201068 | The notification does not exist. |
