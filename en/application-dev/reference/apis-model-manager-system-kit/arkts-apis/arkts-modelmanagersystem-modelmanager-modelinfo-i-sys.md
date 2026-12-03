# ModelInfo (System API)

```TypeScript
export interface ModelInfo
```

Basic information about a model.

**Since:** 26.1.0

<!--Device-modelManager-export interface ModelInfo--><!--Device-modelManager-export interface ModelInfo-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## extParam

```TypeScript
extParam?: string
```

Model extended parameter, which is defined by developers and has no fixed format requirements. The server does not parse its meaning and returns the original value in the status callback. The maximum length is 4096 bytes. Default value: ""

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelInfo-extParam?: string--><!--Device-ModelInfo-extParam?: string-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## modelName

```TypeScript
modelName: string
```

Model name, which uniquely identifies a model. The value contains a maximum of 256 bytes and cannot be empty.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelInfo-modelName: string--><!--Device-ModelInfo-modelName: string-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## modelPath

```TypeScript
modelPath?: string
```

Absolute path of the model installation directory, which is written by the server after the model is installed and is used only for query result return. The server does not parse this parameter when the update check, download, pause, resume, or cancel interface is invoked. The maximum length is 1024 bytes. Default value: ""

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelInfo-modelPath?: string--><!--Device-ModelInfo-modelPath?: string-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## modelSize

```TypeScript
modelSize?: number
```

Model size. The value range is [0, 2 ^ 63 - 1]. The unit is byte. The value must be an integer. Default value: 0.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelInfo-modelSize?: int--><!--Device-ModelInfo-modelSize?: int-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.

## modelVersion

```TypeScript
modelVersion?: string
```

Model version, which contains a maximum of 64 bytes and has no fixed format requirements. Default value: ""

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ModelInfo-modelVersion?: string--><!--Device-ModelInfo-modelVersion?: string-End-->

**System capability:** SystemCapability.DistributedDataManager.ModelManager

**System API:** This is a system API.
