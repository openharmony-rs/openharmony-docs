# clearDnsCache

## Modules to Import

```TypeScript
import { networkManager } from '@kit.MDMKit';
```

## clearDnsCache

```TypeScript
function clearDnsCache(netId: number): void
```

Clears the DNS cache of the specified network of the current user. After the DNS cache is cleared, domain names need to be resolved again when networks are accessed, and a slight delay may occur.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**Model restriction:** This API can be used only in the stage model.

<!--Device-networkManager-function clearDnsCache(netId: number): void--><!--Device-networkManager-function clearDnsCache(netId: number): void-End-->

**System capability:** SystemCapability.Customization.EnterpriseDeviceManager

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| netId | number | Yes | ID of the network whose DNS cache is to be cleared. The value must be greater than or equal to 0. You can obtain the ID from the netId field of the NetHandle object obtained from @ohos.net.connection. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-deviceadmin-not-enabled) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-permission-denied) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-parameter-verification-failed) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-service-timeout) | Service timeout. |
| 9201065 | DNS cache does not exist. |
