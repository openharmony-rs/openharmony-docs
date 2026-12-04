# uninstallSelf

## Modules to Import

```TypeScript
import { adminManager } from '@kit.MDMKit';
```

## uninstallSelf

```TypeScript
function uninstallSelf(): Promise<void>
```

Deactivate the current device management application and uninstall itself. Before uninstallation, all device management policies delivered by the app will be deleted. The twin app will be uninstalled along with the main app.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_DEACTIVATE_DEVICE_ADMIN

**Model restriction:** This API can be used only in the stage model.

<!--Device-adminManager-function uninstallSelf(): Promise<void>--><!--Device-adminManager-function uninstallSelf(): Promise<void>-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200005](../errorcode-enterpriseDeviceManager.md#9200005-failed-to-disable-the-device-administrator-application) | Failed to deactivate the administrator application of the device. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9200027 | Failed to uninstall the device management application. |
