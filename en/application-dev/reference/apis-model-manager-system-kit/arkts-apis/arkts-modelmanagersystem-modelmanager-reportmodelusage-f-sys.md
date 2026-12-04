# reportModelUsage (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## reportModelUsage

```TypeScript
export function reportModelUsage(modelName: string): Promise<void>
```

Reports the usage behavior of a specified model. After the server verifies that the model name is valid, the server records the latest timestamp of the model. Use Promise asynchronous callback.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function reportModelUsage(modelName: string): Promise<void>--><!--Device-modelManager-export function reportModelUsage(modelName: string): Promise<void>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelName | string | Yes | Indicates the model name. For details about the value, see. [modelName](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelname). <br>The value contains a maximum of 256 bytes and cannot be empty. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |
