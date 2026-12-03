# offModelStatusChange (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## offModelStatusChange

```TypeScript
export function offModelStatusChange(modelName?: string, callback?: Callback<ModelStatusInfo>): void
```

This API is used to unsubscribe from status change events of a specified model.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function offModelStatusChange(modelName?: string, callback?: Callback<ModelStatusInfo>): void--><!--Device-modelManager-export function offModelStatusChange(modelName?: string, callback?: Callback<ModelStatusInfo>): void-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelName | string | No | Indicates the model name. For details about the value, see. [modelName](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelname). <br>The value contains a maximum of 256 bytes and cannot be empty. Default value: Unsubscribe from all models of the current application. |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md)&gt; | No | Represents the callback to remove. <br>Default value: Remove all callbacks if this parameter is not transferred. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
