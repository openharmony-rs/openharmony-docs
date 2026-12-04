# @ohos.data.modelManager(Model Management)

Provides model management capabilities for system applications, such as managing AI models. After a model is connected to the model management module, you can check, download, suspend, resume, and cancel the model status, query the status information, notify the authorization result, and subscribe to the model status.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-unnamed-declare namespace modelManager--><!--Device-unnamed-declare namespace modelManager-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## Summary

<!--Del-->
### Functions(System API)

| Name | Description |
| --- | --- |
| [cancelDownload](arkts-modelmanagersystem-modelmanager-canceldownload-f-sys.md#canceldownload-1) | Cancels the download of a specified model. Use Promise asynchronous callbacks. |
| [checkModelUpdate](arkts-modelmanagersystem-modelmanager-checkmodelupdate-f-sys.md#checkmodelupdate-1) | Checks whether an updated version of the specified model is available. This interface only checks for updates and does not trigger download. Use Promise asynchronous callback. |
| [downloadModel](arkts-modelmanagersystem-modelmanager-downloadmodel-f-sys.md#downloadmodel-1) | Download a specified model. Use Promise asynchronous callbacks. |
| [downloadWithAuthorization](arkts-modelmanagersystem-modelmanager-downloadwithauthorization-f-sys.md#downloadwithauthorization-1) | The system application starts downloading after being authorized by the user. Use Promise asynchronous callbacks. |
| [getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md#getinstallmodelinfo-1) | Queries the status of a specified model. Use Promise asynchronous callbacks. |
| [offModelStatusChange](arkts-modelmanagersystem-modelmanager-offmodelstatuschange-f-sys.md#offmodelstatuschange-1) | This API is used to unsubscribe from status change events of a specified model. |
| [onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md#onmodelstatuschange-1) | Subscribes to the listening event of the status change of a specified model. |
| [pauseDownload](arkts-modelmanagersystem-modelmanager-pausedownload-f-sys.md#pausedownload-1) | Pauses the download of a specified model. Use Promise asynchronous callbacks. |
| [reportModelUsage](arkts-modelmanagersystem-modelmanager-reportmodelusage-f-sys.md#reportmodelusage-1) | Reports the usage behavior of a specified model. After the server verifies that the model name is valid, the server records the latest timestamp of the model. Use Promise asynchronous callback. |
| [resumeDownload](arkts-modelmanagersystem-modelmanager-resumedownload-f-sys.md#resumedownload-1) | Restores the download of the specified model. Use Promise asynchronous callbacks. |
<!--DelEnd-->

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | Basic information about a model. |
| [ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md) | Model status information, which can be obtained by calling [getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md) or reported by calling [onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md). |
<!--DelEnd-->

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [DownloadAuthResult](arkts-modelmanagersystem-modelmanager-downloadauthresult-e-sys.md) | Enumeration of user download authorization results. |
| [ModelStatus](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md) | Model status enumeration. |
<!--DelEnd-->
