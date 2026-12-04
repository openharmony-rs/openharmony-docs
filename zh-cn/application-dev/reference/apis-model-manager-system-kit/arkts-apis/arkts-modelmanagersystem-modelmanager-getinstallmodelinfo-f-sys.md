# getInstallModelInfo（系统接口）

## 导入模块

```TypeScript
import { modelManager } from '@kit.ModelManagerSystemKit';
```

## getInstallModelInfo

```TypeScript
export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>
```

查询指定模型的状态信息。使用Promise异步回调。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.DCAS_OTA_PERMISSION

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-modelManager-export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>--><!--Device-modelManager-export function getInstallModelInfo(modelName: string): Promise<ModelStatusInfo>-End-->

**系统能力：** SystemCapability.DistributedDataManager.ModelManager

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modelName | string | 是 | 表示模型名称，取值见[modelName](arkts-modelmanagersystem-modelmanager-modelinfo-i-sys.md#modelname)。<br>最大长度为256字节且不能为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;[ModelStatusInfo](arkts-modelmanagersystem-modelmanager-modelstatusinfo-i-sys.md)&gt; | Promise对象，返回模型状态信息。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [37001001](../errorcode-modelManager.md#37001001-内部服务错误) | Internal service error. |
| [37001002](../errorcode-modelManager.md#37001002-模型处理失败) | Model processing failed. |
| [37002001](../errorcode-modelManager.md#37002001-模型不存在) | Model not found. |
| [37002002](../errorcode-modelManager.md#37002002-模型未安装) | Model not installed. |
