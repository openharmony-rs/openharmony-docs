# addUserExtendCredential

## 导入模块

```TypeScript
import { securityManager } from '@kit.MDMKit';
```

## addUserExtendCredential

```TypeScript
function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>
```

添加扩展用户认证凭据

**起始版本：** 26.0.1

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SECURITY

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-securityManager-function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>--><!--Device-securityManager-function addUserExtendCredential(info: AddCredentialInfo, accountId: number): Promise<Uint8Array>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [AddCredentialInfo](arkts-mdm-securitymanager-addcredentialinfo-i.md) | 是 | 添加用户凭据所需信息。 |
| accountId | number | 是 | 系统账号ID。<br>取值范围:[0, +∞) @returns { Promise<Uint8Array> } Promise用于返回凭证ID。 @throws { BusinessError } 201 - Permission verification failed. The application does not have the permission required to call the API. @throws { BusinessError } 801 - Capability not supported. Failed to call the API due to limited device capabilities. @throws { BusinessError } 9200001 - The application is not an administrator application of the device. @throws { BusinessError } 9200002 - The administrator application does not have permission to manage the device. @throws { BusinessError } 9200012 - Parameter verification failed. @throws { BusinessError } 9200016 - Service timeout. @throws { BusinessError } 9201052 - USB key session timed out. @syscap SystemCapability.Customization.EnterpriseDeviceManager @stagemodelonly @since 26.0.1 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) |  |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) |  |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) |  |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) |  |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) |  |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) |  |
| [9201052](../errorcode-enterpriseDeviceManager.md#9201052-会话超期) |  |

**示例**

```TypeScript
import { securityManager } from '@kit.MDMKit';
import { BusinessError } from '@kit.BasicServicesKit';

let accountId: number = 100;
let info: securityManager.AddCredentialInfo = {
  pluginInfo: 'com.example.ukey_plugin'
};
securityManager.addUserExtendCredential(info, accountId).then((credentialId: Uint8Array) => {
  console.info(`Succeeded in adding credential, credentialId: ${JSON.stringify(credentialId)}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to add credential. Code: ${err.code}, message: ${err.message}`);
});
```
