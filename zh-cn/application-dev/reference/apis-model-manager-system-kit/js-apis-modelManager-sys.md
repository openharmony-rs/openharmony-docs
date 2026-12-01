# @ohos.data.modelManager (模型管理)(系统接口)
<!--Kit: ModelManagerSystemKit-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @sonder66-->
<!--Designer: @sonder66-->
<!--Tester: @logic42-->
<!--Adviser: @ge-yafang-->

为系统应用提供模型管理能力，如管理系统AI模型。模型接入模型管理后可实现更新检查、下载、暂停、恢复、取消、状态信息查询、下载授权结果通知与模型状态订阅。

> **说明：**
>
> - 本模块接口为系统接口。
> - 设备未声明系统能力SystemCapability.DistributedDataManager.ModelManager时，本模块接口不可用，建议使用canIUse预判设备是否支持。

**起始版本：** 26.1.0

## 导入模块

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## ModelInfo

模型的基本信息。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

| 名称         | 类型   | 只读 | 可选 | 说明 |
| ------------ | ------ | ---- | ---- | ---- |
| modelName    | string | 否   | 否   | 模型名称，是模型的唯一标识。<br>最大长度为256字节且不能为空。 |
| modelVersion | string | 否   | 是   | 模型版本。<br>最大长度为64字节，无固定格式要求。默认值：""。 |
| modelPath    | string | 否   | 是   | 模型安装目录的绝对路径，由服务端在模型安装完成后写入，仅用于查询结果返回；调用更新检查、下载、暂停、恢复、取消接口时服务端不解析该参数。<br>最大长度为1024字节。默认值：""。 |
| modelSize    | number | 否   | 是   | 模型大小。<br>取值范围为[0,2^53-1]。单位为字节。取值限定为整数。默认值：0。 |
| extParam     | string | 否   | 是   | 模型扩展参数，内容由开发者自定义，无固定格式要求，服务端不解析其含义，并在状态回调中原样回传。<br>最大长度为4096字节。默认值：""。 |

## ModelStatusInfo

模型的状态信息，可通过[getInstallModelInfo](#modelmanagergetinstallmodelinfo)查询获取，也可通过[onModelStatusChange](#modelmanageronmodelstatuschange)回调上报。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

| 名称      | 类型                        | 只读 | 可选 | 说明 |
| --------- | --------------------------- | ---- | ---- | ---- |
| status    | [ModelStatus](#modelstatus) | 否   | 否   | 模型当前状态。 |
| progress  | number                      | 否   | 否   | 下载模型的进度，取值为整数，显示为百分比，取值范围为[0,100]。取值限定为整数。 |
| isEnabled | boolean                     | 否   | 否   | 模型是否启用。true表示模型已启用；false表示模型未启用。 |
| errorCode | number                      | 否   | 是   | 随状态下发的错误码，仅在事件回调中有效。<br>等待用户授权时为[37004001](errorcode-modelManager.md#37004001-等待下载授权)，用户拒绝下载授权时为[37004002](errorcode-modelManager.md#37004002-用户拒绝下载授权)，用户同意下载授权时为[37004003](errorcode-modelManager.md#37004003-用户同意下载授权)；模型文件解压过程中设备磁盘空间不足时为[37003005](errorcode-modelManager.md#37003005-磁盘空间不足)；模型下载、拷贝或安装因其他原因失败时为[37001002](errorcode-modelManager.md#37001002-模型处理失败)。<br>取值限定为整数。默认值：undefined。 |

## ModelStatus

模型状态枚举。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

| 名称            | 值 | 说明 |
| --------------- | -- | ---- |
| UNKNOWN         | 0  | 模型状态未知。 |
| READY           | 1  | 模型已部署且可用，是下载安装成功后的最终状态。 |
| UNDOWNLOADED    | 2  | 模型未下载。 |
| DOWNLOADING     | 3  | 模型正在下载。 |
| DOWNLOAD_FAILED | 4  | 模型下载失败。 |
| DOWNLOAD_PAUSED | 5  | 模型下载已暂停。 |
| NEED_UPDATE     | 6  | 模型存在可用的新版本。 |
| COPYING         | 7  | 正在拷贝模型包。 |
| COPY_FAILED     | 8  | 模型包拷贝失败。 |
| INSTALLING      | 9  | 模型正在安装。 |
| INSTALL_FAILED  | 10 | 模型安装失败。 |
| WAITING_AUTH    | 11 | 模型下载等待用户授权。 |

## DownloadAuthResult

用户下载授权结果的枚举。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

| 名称       | 值 | 说明 |
| ---------- | -- | ---- |
| DENIED     | 0  | 用户拒绝下载授权。 |
| AUTHORIZED | 1  | 用户同意下载授权。 |

## modelManager.checkModelUpdate

checkModelUpdate(modelInfo: ModelInfo): Promise&lt;boolean&gt;

检查指定模型是否有可用更新的版本。本接口仅检查更新，不触发下载。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。 |

**返回值：**

| 类型                   | 说明 |
| ---------------------- | ---- |
| Promise&lt;boolean&gt; | Promise对象。返回true表示存在可用更新的版本；返回false表示无可用更新的版本。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003006 | WLAN unavailable. |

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

查询指定模型的状态信息。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| modelName | string | 是   | 表示模型名称，取值见[ModelInfo](#modelinfo)的modelName。<br>最大长度为256字节且不能为空。 |

**返回值：**

| 类型                                 | 说明 |
| ------------------------------------ | ---- |
| Promise&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | Promise对象，返回模型状态信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
try {
  modelManager.getInstallModelInfo(modelName).then((info: modelManager.ModelStatusInfo) => {
    console.info(`Model name: ${info.modelName}, version: ${info.modelVersion}, status: ${info.status}`);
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

下载指定模型。使用Promise异步回调。

> **说明：**
>
> - 必须存在可下载的版本；若模型已是最新版本，将返回错误码[37002004](errorcode-modelManager.md#37002004-无可用新版本)。
> - 对于允许蜂窝网络下载的模型，该接口可能在未获得用户授权时触发系统授权弹窗。服务端在授权通过时自行启动下载任务。
> - 若该模型已有下载任务，本接口仅入队请求，Promise立即解析。
> - 若未通过[onModelStatusChange](#modelmanageronmodelstatuschange)注册回调，状态变化及下载进度不会送达。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37002004 | No new version available. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |
| 37003003 | WLAN auto download disabled. |
| 37003004 | Network unavailable. |
| 37003005 | Insufficient disk space. |
| 37003006 | WLAN unavailable. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.downloadModel(modelInfo).then(() => {
    console.info('Succeeded in downloading model.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to download model. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.pauseDownload

pauseDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

暂停指定模型的下载。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.pauseDownload(modelInfo).then(() => {
    console.info('Succeeded in pausing download.');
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

恢复指定模型的下载。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37002004 | No new version available. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |
| 37003004 | Network unavailable. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.resumeDownload(modelInfo).then(() => {
    console.info('Succeeded in resuming download.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to resume download. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.cancelDownload

cancelDownload(modelInfo: ModelInfo): Promise&lt;void&gt;

取消指定模型的下载。使用Promise异步回调。

> **说明：**
>
> - 若存在已安装版本，调用该接口取消成功后模型状态变为**READY**。
> - 若不存在已安装的版本，调用本接口取消成功后状态变为**UNDOWNLOADED**。
> - 已取消的任务不能恢复，如需重新下载请调用[downloadModel](#modelmanagerdownloadmodel)。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                    | 必填 | 说明 |
| --------- | ----------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37001002 | Model processing failed. |
| 37002003 | Model not supported. |
| 37003001 | Operation not allowed in current state. |
| 37003002 | Download task not found. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
try {
  modelManager.cancelDownload(modelInfo).then(() => {
    console.info('Succeeded in canceling download.');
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

订阅指定模型的状态变化的监听事件。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                                              | 必填 | 说明 |
| --------- | ------------------------------------------------- | ---- | ---- |
| modelName | string                                            | 是   | 表示模型名称，取值见[ModelInfo](#modelinfo)的modelName。<br>最大长度为256字节且不能为空。 |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | 是   | 回调函数，返回模型状态信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002003 | Model not supported. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status: ${info.status}, progress: ${info.progress}`);
};
try {
  modelManager.onModelStatusChange(modelName, callback);
  console.info('Succeeded in subscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to subscribe model status change. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.offModelStatusChange

offModelStatusChange(modelName?: string, callback?: Callback&lt;ModelStatusInfo&gt;): void

取消订阅指定模型的状态变化事件。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型                                              | 必填 | 说明 |
| --------- | ------------------------------------------------- | ---- | ---- |
| modelName | string                                            | 否   | 表示模型名称，取值见[ModelInfo](#modelinfo)的modelName。<br>最大长度为256字节且不能为空。默认值：退订当前应用的全部模型订阅。 |
| callback  | Callback&lt;[ModelStatusInfo](#modelstatusinfo)&gt; | 否   | 表示要移除的回调。<br>默认值：不传时移除全部回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
let callback = (info: modelManager.ModelStatusInfo) => {
  console.info(`Model ${info.modelName} status: ${info.status}`);
};
try {
  modelManager.onModelStatusChange(modelName, callback);
  modelManager.offModelStatusChange(modelName, callback);
  console.info('Succeeded in unsubscribing model status change.');
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to unsubscribe model status change. Code: ${error.code}, message: ${error.message}`);
}
```

## modelManager.downloadWithAuthorization

downloadWithAuthorization(modelInfo: ModelInfo, authResult: DownloadAuthResult): Promise&lt;void&gt;

系统应用自身获得用户明确授权后启动下载。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.AUTH_MODEL_DOWNLOAD

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名     | 类型                                      | 必填 | 说明 |
| ---------- | ----------------------------------------- | ---- | ---- |
| modelInfo | [ModelInfo](#modelinfo) | 是   | 表示模型信息。<br>若不传[ModelInfo](#modelinfo)的modelVersion，则基于已安装版本进行检查。 |
| authResult | [DownloadAuthResult](#downloadauthresult) | 是   | 表示授权结果。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelInfo: modelManager.ModelInfo = { modelName: 'sample_model' };
let authResult: modelManager.DownloadAuthResult = modelManager.DownloadAuthResult.AUTHORIZED;
try {
  modelManager.downloadWithAuthorization(modelInfo, authResult).then(() => {
    console.info('Succeeded in reporting authorization result.');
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

上报指定模型的使用行为。服务端校验模型名称合法后，持久化记录该模型最近使用时间戳。使用Promise异步回调。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口**：此接口为系统接口。

**需要权限**：ohos.permission.DCAS_OTA_PERMISSION

**系统能力**：SystemCapability.DistributedDataManager.ModelManager

**参数：**

| 参数名    | 类型   | 必填 | 说明 |
| --------- | ------ | ---- | ---- |
| modelName | string | 是   | 表示模型名称，取值见[ModelInfo](#modelinfo)的modelName。<br>最大长度为256字节且不能为空。 |

**返回值：**

| 类型                | 说明 |
| ------------------- | ---- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[模型管理错误码](errorcode-modelManager.md)。

| 错误码ID | 错误信息 |
| -------- | -------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| 37001001 | Internal service error. |
| 37002001 | Model not found. |
| 37002002 | Model not installed. |

**示例：**

```ts
import { modelManager } from '@kit.ModelManagerSystemKit';
import { BusinessError } from '@kit.BasicServicesKit';

let modelName: string = 'sample_model';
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
