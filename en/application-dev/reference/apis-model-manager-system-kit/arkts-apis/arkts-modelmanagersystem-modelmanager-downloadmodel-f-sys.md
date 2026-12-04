# downloadModel (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## downloadModel

```TypeScript
export function downloadModel(modelInfo: ModelInfo): Promise<void>
```

Download a specified model. Use Promise asynchronous callbacks.

> **Note: * *
> 
> - A downloadable version must exist; If the model is of the latest version, the error code 37002004 is returned.
> 
> - For models that allow cellular network download, this interface may trigger a system authorization pop-up window without user authorization. The server automatically starts the download task after the authorization is successful.
> 
> - If the model has a download task, this interface only enqueues the request, and Promise parses the request immediately.
> 
> - If the [onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md) registration callback is not passed,the status change and download progress will not be delivered.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function downloadModel(modelInfo: ModelInfo): Promise<void>--><!--Device-modelManager-export function downloadModel(modelInfo: ModelInfo): Promise<void>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | Yes | Indicates model information. |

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
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37002004 | No new version available. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003005 | Insufficient disk space. |
| 37003006 | WLAN unavailable. |
