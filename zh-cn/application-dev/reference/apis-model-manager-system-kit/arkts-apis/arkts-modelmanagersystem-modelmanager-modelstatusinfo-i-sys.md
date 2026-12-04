# ModelStatusInfo（系统接口）

```TypeScript
export interface ModelStatusInfo extends ModelInfo
```

模型的状态信息，可通过[getInstallModelInfo](arkts-modelmanagersystem-modelmanager-getinstallmodelinfo-f-sys.md)查询获取，也可通过[onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md)回调上报。

**继承/实现关系：** ModelStatusInfo extends [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md)

**起始版本：** 26.1.0

<!--Device-modelManager-export interface ModelStatusInfo extends ModelInfo--><!--Device-modelManager-export interface ModelStatusInfo extends ModelInfo-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## errorCode

```TypeScript
errorCode?: number
```

随状态下发的错误码，仅在事件回调中有效。等待用户授权时为37004001，用户拒绝下载授权时为37004002，用户同意下载授权时为37004003；模型文件解压过程中设备磁盘空间不足时为37003005；模型下载、拷贝或安装因其他原因失败时为37001002。取值限定为整数。默认值：undefined。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelStatusInfo-errorCode?: int--><!--Device-ModelStatusInfo-errorCode?: int-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## isEnabled

```TypeScript
isEnabled: boolean
```

模型是否启用。true表示模型已启用；false表示模型未启用。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelStatusInfo-isEnabled: boolean--><!--Device-ModelStatusInfo-isEnabled: boolean-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## progress

```TypeScript
progress: number
```

下载模型的进度，取值为整数，显示为百分比，取值范围为[0,100]。取值限定为整数。

**类型：** number

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelStatusInfo-progress: int--><!--Device-ModelStatusInfo-progress: int-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

## status

```TypeScript
status: ModelStatus
```

模型当前状态。

**类型：** [ModelStatus](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ModelStatusInfo-status: ModelStatus--><!--Device-ModelStatusInfo-status: ModelStatus-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。
