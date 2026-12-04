# downloadWithAuthorization (System API)

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## downloadWithAuthorization

```TypeScript
export function downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise<void>
```

The system application starts downloading after being authorized by the user. Use Promise asynchronous callbacks.

**Since:** 26.1.0

**Required permissions:** ohos.permission.AUTH_MODEL_DOWNLOAD

**Model restriction:** This API can be used only in the stage model.

<!--Device-modelManager-export function downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise<void>--><!--Device-modelManager-export function downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise<void>-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | Yes | Indicates model information. |
| authResult | [DownloadAuthResult](arkts-modelmanagersystem-modelmanager-downloadauthresult-e-sys.md) | Yes | Indicates the authorization result. |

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
