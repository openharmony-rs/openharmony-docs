# checkModelUpdate (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## checkModelUpdate

```TypeScript
export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>
```

Checks whether an updated version of the specified model is available. This interface only checks for updates and does not trigger download. Use Promise asynchronous callback.

**Since:** 26.1.0

**Required permissions:** ohos.permission.DCAS_OTA_PERMISSION

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>--><!--Device-modelManager-export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | Yes | Indicates model information. If [modelVersion](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelversion) is not transferred, the check is performed based on the installed version. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;boolean&gt; | Promise object. Returning true indicates that an updated version is available. Returns false to indicate that no updated version is available. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003006 | WLAN unavailable. |
