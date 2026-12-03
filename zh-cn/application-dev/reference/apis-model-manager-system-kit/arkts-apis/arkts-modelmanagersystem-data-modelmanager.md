# @ohos.data.modelManager(模型管理)

为系统应用提供模型管理能力，如管理系统AI模型。模型接入模型管理后可实现更新检查、下载、暂停、恢复、取消、状态信息查询、下载授权结果通知与模型状态订阅。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-unnamed-declare namespace modelManager--><!--Device-unnamed-declare namespace modelManager-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## 汇总

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [cancelDownload](arkts-modelmanagersystem-modelmanager-canceldownload-f-sys.md#canceldownload-1) | 取消指定模型的下载。使用Promise异步回调。 |
| [checkModelUpdate](arkts-modelmanagersystem-modelmanager-checkmodelupdate-f-sys.md#checkmodelupdate-1) | 检查指定模型是否有可用更新的版本。本接口仅检查更新，不触发下载。使用Promise异步回调。 |
| [downloadModel](arkts-modelmanagersystem-modelmanager-downloadmodel-f-sys.md#downloadmodel-1) | 下载指定模型。使用Promise异步回调。 |
| [downloadWithAuthorization](arkts-modelmanagersystem-modelmanager-downloadwithauthorization-f-sys.md#downloadwithauthorization-1) | 系统应用自身获得用户明确授权后启动下载。使用Promise异步回调。 |
| [getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md#getinstallmodelinfo-1) | 查询指定模型的状态信息。使用Promise异步回调。 |
| [offModelStatusChange](arkts-modelmanagersystem-modelmanager-offmodelstatuschange-f-sys.md#offmodelstatuschange-1) | 取消订阅指定模型的状态变化事件。 |
| [onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md#onmodelstatuschange-1) | 订阅指定模型的状态变化的监听事件。 |
| [pauseDownload](arkts-modelmanagersystem-modelmanager-pausedownload-f-sys.md#pausedownload-1) | 暂停指定模型的下载。使用Promise异步回调。 |
| [reportModelUsage](arkts-modelmanagersystem-modelmanager-reportmodelusage-f-sys.md#reportmodelusage-1) | 上报指定模型的使用行为。服务端校验模型名称合法后，持久化记录该模型最近使用时间戳。使用Promise异步回调。 |
| [resumeDownload](arkts-modelmanagersystem-modelmanager-resumedownload-f-sys.md#resumedownload-1) | 恢复指定模型的下载。使用Promise异步回调。 |
<!--DelEnd-->

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | 模型的基本信息。 |
| [ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md) | 模型的状态信息，可通过[getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md)查询获取，也可通过[onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md)回调上报。 |
<!--DelEnd-->

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [DownloadAuthResult](arkts-modelmanagersystem-modelmanager-downloadauthresult-e-sys.md) | 用户下载授权结果的枚举。 |
| [ModelStatus](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md) | 模型状态枚举。 |
<!--DelEnd-->
