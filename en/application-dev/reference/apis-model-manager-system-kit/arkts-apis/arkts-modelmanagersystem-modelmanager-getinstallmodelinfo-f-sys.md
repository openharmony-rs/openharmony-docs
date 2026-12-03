# getInstallModelInfo (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## getInstallModelInfo

```TypeScript
export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>
```

Queries the status of a specified model. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>--><!--Device-modelManager-export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelName | string | Yes | Indicates the model name. For details about the value, see. [modelName](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelname). <br>The value contains a maximum of 256 bytes and cannot be empty. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md)&gt; | Promise object, which returns the model status information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |
