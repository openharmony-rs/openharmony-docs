# onModelStatusChange (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## onModelStatusChange

```TypeScript
export function onModelStatusChange(modelName: string, callback: Callback<ModelStatusInfo>): void
```

Subscribes to the listening event of the status change of a specified model.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function onModelStatusChange(modelName: string, callback: Callback<ModelStatusInfo>): void--><!--Device-modelManager-export function onModelStatusChange(modelName: string, callback: Callback<ModelStatusInfo>): void-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelName | string | Yes | Indicates the model name. For details about the value, see. [modelName](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelname). <br>The value contains a maximum of 256 bytes and cannot be empty. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md)&gt; | Yes | Callback function, which returns the model status information. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002003 | Model not supported. |
