# ModelStatusInfo (System API)

```TypeScript
export interface ModelStatusInfo extends ModelInfo
```

Model status information, which can be obtained by calling [getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md) or reported by calling [onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md).

**Inheritance/Implementation:** ModelStatusInfo extends [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md)

**Since:** 26.1.0

<!--Device-modelManager-export interface ModelStatusInfo extends ModelInfo--><!--Device-modelManager-export interface ModelStatusInfo extends ModelInfo-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## errorCode

```TypeScript
errorCode?: number
```

Error code delivered with the status. This parameter is valid only in event callback. When the user is waiting for authorization, the value is 37004001. When the user rejects the authorization, the value is 37004002. When the user agrees to the authorization, the value is 37004003. If the disk space of the device is insufficient during the decompression of the model file, the value is 37003005. 37001002 if the model download, copy, or installation fails for some other reason. The value must be an integer. Default value: undefined.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelStatusInfo-errorCode?: int--><!--Device-ModelStatusInfo-errorCode?: int-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## isEnabled

```TypeScript
isEnabled: boolean
```

Indicates whether a model is enabled. true indicates that the model is enabled. false indicates that the model is not enabled.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelStatusInfo-isEnabled: boolean--><!--Device-ModelStatusInfo-isEnabled: boolean-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## progress

```TypeScript
progress: number
```

Indicates the progress of downloading a model. The value is an integer in percentage. The value ranges from 0 to
100. The value must be an integer.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelStatusInfo-progress: int--><!--Device-ModelStatusInfo-progress: int-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## status

```TypeScript
status: ModelStatus
```

Current status of the model.

**Type:** [ModelStatus](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelStatusInfo-status: ModelStatus--><!--Device-ModelStatusInfo-status: ModelStatus-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.
