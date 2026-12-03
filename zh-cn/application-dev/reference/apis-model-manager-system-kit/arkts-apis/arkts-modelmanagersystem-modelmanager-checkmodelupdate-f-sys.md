# checkModelUpdate（系统接口）

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## checkModelUpdate

```TypeScript
export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>
```

检查指定模型是否有可用更新的版本。本接口仅检查更新，不触发下载。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.DCAS_OTA_PERMISSION

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-modelManager-export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>--><!--Device-modelManager-export function checkModelUpdate(modelInfo: ModelInfo): Promise<boolean>-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modelInfo | [ModelInfo](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md) | 是 | 表示模型信息。若不传[modelVersion](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelversion)，则基于已安装版本进行检查。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;boolean&gt; | Promise对象。返回true表示存在可用更新的版本；返回false表示无可用更新的版本。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-内部服务错误) | Internal service error. |
| [37001002](../errorcode-modelManager.md#37001002-模型处理失败) | Model processing failed. |
| [37002001](../errorcode-modelManager.md#37002001-模型不存在) | Model not found. |
| [37003003](../errorcode-modelManager.md#37003003-wlan自动下载关闭) | WLAN auto download disabled. |
| [37003004](../errorcode-modelManager.md#37003004-网络不可用) | Network unavailable. |
| [37003006](../errorcode-modelManager.md#37003006-wlan不可用) | WLAN unavailable. |
