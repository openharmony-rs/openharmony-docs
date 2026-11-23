# @ohos.data.modelManager (模型管理)(系统接口)
<!--Kit: ModelManagerSystemKit-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @xxx-->
<!--Designer: @xxx-->
<!--Tester: @xxx-->
<!--Adviser: @xxx-->

模型管理模块为系统应用提供设备端AI模型的全生命周期管理能力，包括模型更新检查、模型下载与控制（下载、暂停、恢复、取消）、模型安装信息查询、模型状态变化订阅、下载授权结果回传以及模型使用上报等。

当系统应用需要接入设备端AI模型的下载、更新与状态管理能力时，使用本模块接口。

**起始版本：** 26.1.0

> **说明：**
>
> - 本模块接口为系统接口。
> - 设备未声明系统能力SystemCapability.DistributedDataManager.ModelManager.Core时，本模块接口不可用，建议使用canIUse预判设备是否支持。

## 导入模块

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## ModelInfo

模型信息，定义模型的基本属性，作为模型操作接口（如[下载](#modelmanagerdownloadmodel)、[更新检查](#modelmanagercheckmodelupdate)）的入参，用于指定目标模型。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.DistributedDataManager.ModelManager.Core

**系统接口：** 此接口为系统接口。

| 名称         | 类型   | 只读 | 可选 | 说明 |
| ------------ | ------ | ---- | ---- | ---- |
| modelName    | string | 否   | 否   | 模型名称，唯一标识一个模型，长度为1-256字节。 |
| modelVersion | string | 否   | 是   | 模型版本，如**1.0.0**，长度为0-64字节。调用[modelManager.downloadModel](#modelmanagerdownloadmodel)或[modelManager.checkModelUpdate](#modelmanagercheckmodelupdate)时若留空，表示使用服务端最新版本或已安装版本。 |
| modelPath    | string | 否   | 是   | 模型安装路径，长度为0-1024字节。下载场景下该字段被忽略，实际安装路径由服务分配，并通过[ModelStatusInfo](#modelstatusinfo)的modelPath字段返回。 |
| modelSize    | int    | 否   | 是   | 模型大小，单位为MB。仅在授权弹窗场景（[modelManager.downloadWithAuthorization](#modelmanagerdownloadwithauthorization)）下有效，用于授权弹窗展示。 |
| extParam     | string | 否   | 是   | 模型扩展参数，长度为0-4096字节。 |

## ModelStatusInfo

模型状态信息，继承自[ModelInfo](#modelinfo)的全部字段，由[modelManager.getInstallModelInfo](#modelmanagergetinstallmodelinfo)查询结果和[modelManager.onModelStatusChange](#modelmanageronmodelstatuschange)事件回调返回。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.DistributedDataManager.ModelManager.Core

**系统接口：** 此接口为系统接口。

| 名称      | 类型                        | 只读 | 可选 | 说明 |
| --------- | --------------------------- | ---- | ---- | ---- |
| status    | [ModelStatus](#modelstatus) | 否   | 否   | 当前模型状态。部署场景下，状态按UNDOWNLOADED或NEED_UPDATE → DOWNLOADING → COPYING → INSTALLING → COMPILING → READY的路径迁移。 |
| progress  | int                         | 否   | 否   | 下载进度，取值范围0-100。[modelManager.getInstallModelInfo](#modelmanagergetinstallmodelinfo)查询场景下当前恒为0。 |
| isEnabled | boolean                     | 否   | 否   | 模型是否启用。 |
| errorCode | int                         | 否   | 是   | 与状态一同送达的错误码。用户拒绝下载授权时为**99904002**；用户同意下载授权时为**99904003**（信息性通知，送达后下载继续）。仅在事件回调中存在。 |

## ModelStatus

表示模型部署状态的枚举。运行态状态不通过本API暴露。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.DistributedDataManager.ModelManager.Core

**系统接口：** 此接口为系统接口。

| 名称            | 值 | 说明 |
| --------------- | -- | ---- |
| UNKNOWN         | 0  | 模型状态未知，例如服务未完成初始化。 |
| READY           | 1  | 模型已安装就绪，为下载安装成功后的终态。 |
| UNDOWNLOADED    | 2  | 模型未下载。 |
| DOWNLOADING     | 3  | 模型下载中。 |
| DOWNLOAD_FAILED | 4  | 模型下载失败。 |
| DOWNLOAD_PAUSED | 5  | 模型下载已暂停，可调用[modelManager.resumeDownload](#modelmanagerresumedownload)恢复下载。 |
| NEED_UPDATE     | 6  | 模型有新版本可用。 |
| COPYING         | 7  | 模型包正在从OTA分区拷贝。 |
| COPY_FAILED     | 8  | 模型包拷贝失败。 |
| INSTALLING      | 9  | 模型安装中，包括校验、解压和兼容性检查。 |
| INSTALL_FAILED  | 10 | 模型安装失败。 |
| COMPILING       | 11 | 模型编译中，例如针对设备进行转换或优化。 |
| COMPILE_FAILED  | 12 | 模型编译失败。 |
| WAITING_AUTH    | 13 | 保留值：等待用户授权下载。当前实现中该条件通过错误码**99904001**上报（而非状态迁移），授权结果返回前模型状态保持不变。 |

## DownloadAuthResult

表示下载授权结果的枚举，由处理下载授权的应用（如授权弹窗应用）通过[modelManager.downloadWithAuthorization](#modelmanagerdownloadwithauthorization)上报。枚举值与服务端保持一致，不可调换。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.DistributedDataManager.ModelManager.Core

**系统接口：** 此接口为系统接口。

| 名称       | 值 | 说明 |
| ---------- | -- | ---- |
| DENIED     | 0  | 用户拒绝下载授权。 |
| AUTHORIZED | 1  | 用户同意下载授权。 |

## modelManager.checkModelUpdate

checkModelUpdate(modelInfo: ModelInfo): Promise&lt;boolean&gt;

检查指定模型是否存在可用更新，使用Promise异步回调。本接口仅进行检查，不触发下载。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 模型信息，仅modelName为必填字段。若modelVersion留空，表示使用已安装版本进行检查。 |

**返回值：**

| 类型                   | 说明 |
| ---------------------- | ---- |
| Promise&lt;boolean&gt; | Promise对象。返回true表示存在可用更新；返回false表示无可用更新。|

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901002     | Model processing failed. |
| 99902001     | The model is not found in the configuration. |
| 99902002     | The model is not preinstalled. |
| 99903004     | The network is unavailable. |
| 99903006     | WLAN is unavailable. |
| 99903007     | The WLAN auto-download switch is turned off. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.checkModelUpdate(modelInfo).then((isUpdateAvailable: boolean) => {
    if (isUpdateAvailable) {
      console.info('Update available, ready to download.');
    } else {
      console.info('No update available.');
    }
  }).catch((err: BusinessError) => {
    console.error(`Failed to check model update. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.getInstallModelInfo

getInstallModelInfo(modelName: string): Promise&lt;ModelStatusInfo&gt;

查询指定模型的安装信息，包括模型版本、状态、启用标志与安装路径，使用Promise异步回调。

> **说明：**
>
> 当前底层实现仅填充modelName、modelVersion、status、isEnabled和modelPath字段，progress和modelSize的值恒为0。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| modelName | string | 是   | 模型名称，唯一标识一个模型，长度为1-256字节。 |

**返回值：**

| 类型                                                        | 说明 |
| ----------------------------------------------------------- | ---- |
| Promise&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | Promise对象，返回模型状态信息。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901002     | Model processing failed. |
| 99902001     | The model is not found in the configuration. |
| 99902002     | The model is not preinstalled. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName = 'sample_model';
try {
  modelManager.getInstallModelInfo(modelName).then((info: modelManager.ModelStatusInfo) => {
    console.info(`Model name: ${info.modelName}, version: ${info.modelVersion}, status: ${info.status}, enabled: ${info.isEnabled}, path: ${info.modelPath}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to get install model info. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.downloadModel

downloadModel(modelInfo: ModelInfo): Promise&lt;void&gt;

下载或更新指定模型，使用Promise异步回调。Promise解析仅表示下载请求已被服务接受，不代表下载完成；下载进度与结果可通过[modelManager.onModelStatusChange](#modelmanageronmodelstatuschange)或[modelManager.getInstallModelInfo](#modelmanagergetinstallmodelinfo)观察。

> **说明：**
>
> - 必须存在可下载的版本（首次下载或更新）。若模型已是最新版本，返回错误码**99902004**。
> - 对于允许使用蜂窝网络下载的模型，若未获取用户授权，返回错误码**99904001**，同时系统自动拉起授权弹窗。
> - 若该模型已存在正在运行的下载任务，本接口仅将请求入队，Promise立即解析。
> - 未通过[modelManager.onModelStatusChange](#modelmanageronmodelstatuschange)注册回调时，状态变化事件不会通知。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 模型信息，仅modelName为必填字段。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901002     | Model processing failed. |
| 99902003     | The model is not supported. |
| 99902004     | No new version is available. |
| 99903001     | The current model status does not allow the operation. |
| 99903003     | The model is installing. |
| 99903004     | The network is unavailable. |
| 99903006     | WLAN is unavailable. |
| 99903007     | The WLAN auto-download switch is turned off. |
| 99904001     | The download is waiting for user authorization. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.downloadModel(modelInfo).then(() => {
    console.info('Download request accepted, progress is delivered via onModelStatusChange.');
  }).catch((err: BusinessError) => {
    if (err.code === 99904001) {
      console.info('Waiting for user authorization, the authorization dialog is displayed.');
    } else {
      console.error(`Failed to download model. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.pauseDownload

pauseDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

暂停指定模型的下载任务，使用Promise异步回调。

> **说明：**
>
> - 若模型不在DOWNLOADING状态，本接口为无操作，Promise正常解析。暂停成功后模型状态变为DOWNLOAD_PAUSED，可通过[modelManager.resumeDownload](#modelmanagerresumedownload)恢复下载。
> - 模型处于COPYING、INSTALLING或COMPILING状态时不可暂停，返回错误码**99903003**。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 模型信息，仅modelName为必填字段。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error.  |
| 99901002     | Model processing failed. |
| 99902003     | The model is not supported. |
| 99903003     | The model is installing. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.pauseDownload(modelInfo).then(() => {
    console.info('Pause request accepted.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to pause download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.resumeDownload

resumeDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

从断点恢复指定模型的下载任务，使用Promise异步回调。本接口不创建新的下载任务。

> **说明：**
>
> - 仅DOWNLOAD_PAUSED、DOWNLOAD_FAILED、COPY_FAILED、INSTALL_FAILED状态的模型可恢复；其他状态返回错误。
> - 恢复后模型状态变为DOWNLOADING，重新进入下载队列。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 模型信息，仅modelName为必填字段。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901002     | Model processing failed. |
| 99902003     | The model is not supported. |
| 99903001     | The current model status does not allow the operation. |
| 99903003     | The model is installing. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.resumeDownload(modelInfo).then(() => {
    console.info('Resume request accepted.');
  }).catch((err: BusinessError) => {
    if (err.code === 99903001) {
      console.error('Model is not in a resumable status (READY, UNDOWNLOADED or DOWNLOADING).');
    } else {
      console.error(`Failed to resume download. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.cancelDownload

cancelDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

取消指定模型的下载任务，使用Promise异步回调。取消成功后，模型状态恢复为READY（此前已安装过版本）或UNDOWNLOADED（从未安装）。

> **说明：**
>
> - 取消路径不保证事件通知。
> - 已取消的任务不可恢复，如需再次下载，请重新调用[modelManager.downloadModel](#modelmanagerdownloadmodel)。
> - 取消操作会同时清除该模型的下载授权记录（授权一次性）。
> - 模型只有处于DOWNLOADING、DOWNLOAD_PAUSED、DOWNLOAD_FAILED状态才可取消；处于WAITING_AUTH状态会拒绝取消并返回错误，其余状态无操作，接口正常返回。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 模型信息，仅modelName为必填字段。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901002     | Model processing failed. |
| 99902003     | The model is not supported. |
| 99903003     | The model is installing. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.cancelDownload(modelInfo).then(() => {
    console.info('Cancel request accepted.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to cancel download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.onModelStatusChange

onModelStatusChange(modelName: string, callback: Callback&lt;ModelStatusInfo&gt;): void

订阅指定模型的状态变化事件。订阅成功后，模型状态变化通过callback送达。调用失败时同步抛出BusinessError异常。

> **说明：**
> - 同一模型重复注册相同callback为幂等操作，事件不会重复送达；同一模型的不同callback可共存，各自独立接收事件。
> - 回调中应避免耗时操作。
> - 组件销毁前需调用[modelManager.offModelStatusChange](#modelmanageroffmodelstatuschange)取消订阅，避免引用泄漏。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                                                        | 必填 | 说明 |
| --------- | ----------------------------------------------------------- | ---- | ---- |
| modelName | string                                                      | 是   | 模型名称，唯一标识一个模型，长度为1-256字节。 |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | 是   | 用于接收模型状态信息的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99902003     | The model is not supported. |


**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status changed. Status: ${info.status}, progress: ${info.progress}`);
  if (info.errorCode !== undefined) {
    console.info(`Model status change carries errorCode: ${info.errorCode}`);
  }
};
try {
  modelManager.onModelStatusChange('sample_model', callback);
  console.info('Succeeded in subscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to subscribe model status change. Code: ${error.code}, message: ${error.message}`);
}

```

## modelManager.offModelStatusChange

offModelStatusChange(modelName?: string, callback?: Callback&lt;ModelStatusInfo&gt;): void

取消订阅指定模型的状态变化事件。调用失败时同步抛出BusinessError异常。

> **说明：**
>
> - 不填callback时，移除modelName对应模型的全部回调。
> - 不填modelName时，移除当前应用的全部订阅。
> - 取消订阅仅影响本应用自身的订阅，不会影响其他应用或者其他订阅方对该模型的状态监听。
> - 无匹配订阅时，本接口为无操作，调用成功。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型                                                        | 必填 | 说明 |
| --------- | ----------------------------------------------------------- | ---- | ---- |
| modelName | string                                                      | 否   | 模型名称，长度为1-256字节。不填时移除全部订阅。 |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | 否   | 需要取消注册的回调函数。不填时移除modelName对应模型的全部回调。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status changed. Status: ${info.status}`);
};
try {
  modelManager.onModelStatusChange('sample_model', callback);
  modelManager.offModelStatusChange('sample_model', callback);
  console.info('Succeeded in unsubscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to unsubscribe model status change. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.downloadWithAuthorization

downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise&lt;void&gt;

根据授权结果继续或终止指定模型的挂起下载，使用Promise异步回调。本接口由处理下载授权的应用（如授权弹窗应用）在用户或系统授权完成后调用。authResult为AUTHORIZED时启动下载；为DENIED时不启动下载。

> **说明：**
>
> - 用户拒绝授权时，拒绝结果通过该模型的事件回调送达，本Promise正常解析。
> - 无等待授权的下载请求时，本接口幂等，Promise正常解析。
> - 授权一次性：下载成功或取消后授权记录即被清除，下次版本更新需重新授权。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.AUTH_MODEL_DOWNLOAD

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名     | 类型                                          | 必填 | 说明 |
| ---------- | --------------------------------------------- | ---- | ---- |
| modelInfo  | [ModelInfo](#modelinfo)                       | 是   | 模型信息，仅modelName为必填字段。 |
| authResult | [DownloadAuthResult](#downloadauthresult)     | 是   | 授权结果。仅支持DENIED(0)与AUTHORIZED(1)。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes, or the value of authResult is not 0 or 1. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 在授权弹窗应用内，用户点击"允许"后调用
let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.downloadWithAuthorization(modelInfo, modelManager.DownloadAuthResult.AUTHORIZED).then(() => {
    console.info('Authorization result accepted.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to report authorization result. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.reportModelUsage

reportModelUsage(modelName: string): Promise&lt;void&gt;

上报指定模型的使用事件，更新该模型在模型管理服务中的最近使用时间，使用Promise异步回调。该时间戳用于使用统计与资源回收策略（如清理长期未使用的模型）。

> **说明：**
>
> - 重复调用幂等，每次调用都会刷新最近使用时间。
> - 本接口不触发状态变化事件，不改变模型的部署状态。
> - 模型必须存在于模型配置中且已安装在设备上。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager.Core

**参数：**

| 参数名    | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| modelName | string | 是   | 模型名称，唯一标识一个模型，长度为1-256字节。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[模型管理错误码](errorcode-modelManager.md)和[通用错误码](../errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| ------------ | ------------ |
| 201          | Permission verification failed. The application does not have the permission required to call the API. |
| 202          | Permission verification failed. A non-system application calls a system API. |
| 401          | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter format or range error, for example, the model name is empty or exceeds 256 bytes. |
| 801          | Capability not supported. The current device does not support SystemCapability.DistributedDataManager.ModelManager.Core. |
| 99901001     | Internal service error. |
| 99901003     | The request has timed out. |
| 99902001     | The model is not found in the configuration. |
| 99902002     | The model is not preinstalled. |


**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName = 'sample_model';
try {
  modelManager.reportModelUsage(modelName).then(() => {
    console.info('Succeeded in reporting model usage.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to report model usage. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```
