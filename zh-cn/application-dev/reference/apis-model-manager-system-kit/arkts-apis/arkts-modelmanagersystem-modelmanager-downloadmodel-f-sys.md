# downloadModel（系统接口）

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## downloadModel

```TypeScript
export function downloadModel(modelInfo: ModelInfo): Promise<void>
```

下载指定模型。使用Promise异步回调。

> **说明：** 
> 
> - 必须存在可下载的版本；若模型已是最新版本，将返回错误码37002004。
> 
> - 对于允许蜂窝网络下载的模型，该接口可能在未获得用户授权时触发系统授权弹窗。服务端在授权通过时自行启动下载任务。
> 
> - 若该模型已有下载任务，本接口仅入队请求，Promise立即解析。
> 
> - 若未通过[onModelStatusChange](arkts-modelmanagersystem-modelmanager-onmodelstatuschange-f-sys.md)注册回调，状态变化及下载进度不会送达。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.DCAS_OTA_PERMISSION

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-modelManager-export function downloadModel(modelInfo: ModelInfo): Promise<void>--><!--Device-modelManager-export function downloadModel(modelInfo: ModelInfo): Promise<void>-End-->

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
| [37002004](../errorcode-modelManager.md#37002004-无可用新版本) | No new version available. |
| [37003001](../errorcode-modelManager.md#37003001-当前模型状态不允许操作) | Operation not allowed in current state. |
| [37003002](../errorcode-modelManager.md#37003002-下载任务不存在) | Download task not found. |
| [37003003](../errorcode-modelManager.md#37003003-wlan自动下载关闭) | WLAN auto download disabled. |
| [37003004](../errorcode-modelManager.md#37003004-网络不可用) | Network unavailable. |
| [37003005](../errorcode-modelManager.md#37003005-磁盘空间不足) | Insufficient disk space. |
| [37003006](../errorcode-modelManager.md#37003006-wlan不可用) | WLAN unavailable. |
