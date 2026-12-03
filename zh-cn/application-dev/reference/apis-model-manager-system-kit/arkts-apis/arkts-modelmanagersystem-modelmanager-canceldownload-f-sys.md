# cancelDownload（系统接口）

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## cancelDownload

```TypeScript
export function cancelDownload(modelInfo: ModelInfo): Promise<void>
```

取消指定模型的下载。使用Promise异步回调。

> **说明：** 

> - 若存在已安装版本，调用该接口取消成功后模型状态变为[READY](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md#ready)。
> 
> - 若不存在已安装的版本，调用本接口取消成功后状态变为[UNDOWNLOADED](arkts-modelmanagersystem-modelmanager-modelstatus-e-sys.md#undownloaded)。
> 
> - 已取消的任务不能恢复，如需重新下载请调用[downloadModel](arkts-modelmanagersystem-modelmanager-downloadmodel-f-sys.md)。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.DCAS_OTA_PERMISSION

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-modelManager-export function cancelDownload(modelInfo: ModelInfo): Promise<void>--><!--Device-modelManager-export function cancelDownload(modelInfo: ModelInfo): Promise<void>-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | 是 | 表示模型信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-内部服务错误) | Internal service error. |
| [37001002](../errorcode-modelManager.md#37001002-模型处理失败) | Model processing failed. |
| [37002003](../errorcode-modelManager.md#37002003-模型不支持) | Model not supported. |
| [37003001](../errorcode-modelManager.md#37003001-当前模型状态不允许操作) | Operation not allowed in current state. |
| [37003002](../errorcode-modelManager.md#37003002-下载任务不存在) | Download task not found. |
