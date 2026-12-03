# ModelInfo（系统接口）

```TypeScript
export interface ModelInfo
```

模型的基本信息。

**起始版本：** 26.1.0

<!--Device-modelManager-export interface ModelInfo--><!--Device-modelManager-export interface ModelInfo-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## extParam

```TypeScript
extParam?: string
```

模型扩展参数，内容由开发者自定义，无固定格式要求，服务端不解析其含义，并在状态回调中原样回传。最大长度为4096字节。默认值：""。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelInfo-extParam?: string--><!--Device-ModelInfo-extParam?: string-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## modelName

```TypeScript
modelName: string
```

模型名称，是模型的唯一标识。最大长度为256字节且不能为空。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelInfo-modelName: string--><!--Device-ModelInfo-modelName: string-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## modelPath

```TypeScript
modelPath?: string
```

模型安装目录的绝对路径，由服务端在模型安装完成后写入，仅用于查询结果返回；调用更新检查、下载、暂停、恢复、取消接口时服务端不解析该参数。最大长度为1024字节。默认值：""。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelInfo-modelPath?: string--><!--Device-ModelInfo-modelPath?: string-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## modelSize

```TypeScript
modelSize?: number
```

模型大小。取值范围为[0,2^63-1]。单位为：字节。取值限定为整数。默认值：0。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelInfo-modelSize?: int--><!--Device-ModelInfo-modelSize?: int-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## modelVersion

```TypeScript
modelVersion?: string
```

模型版本。最大长度为64字节，无固定格式要求。默认值：""。

**类型：** string

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelInfo-modelVersion?: string--><!--Device-ModelInfo-modelVersion?: string-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。
