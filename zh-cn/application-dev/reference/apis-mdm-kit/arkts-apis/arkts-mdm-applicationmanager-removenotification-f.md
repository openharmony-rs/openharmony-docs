# removeNotification

## 导入模块

```TypeScript
import { applicationManager } from '@kit.MDMKit';
```

## removeNotification

```TypeScript
function removeNotification(hashcode: string): void
```

删除通知。仅超级设备管理员应用可调用，且只删除管控通道允许删除的通知。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NOTIFICATION

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-applicationManager-function removeNotification(hashcode: string): void--><!--Device-applicationManager-function removeNotification(hashcode: string): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| hashcode | string | 是 | 要删除的通知的唯一标识符，取自[onNotificationReceived](arkts-mdm-enterprise-enterpriseadminextensionability-enterpriseadminextensionability-c.md#onnotificationreceived)回调中的 **hashCode**。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201066](../errorcode-enterpriseDeviceManager.md#9201066-系统实况窗通知不允许移除) | The system Live View cannot be deleted. |
| [9201067](../errorcode-enterpriseDeviceManager.md#9201067-仅用户可删的通知不允许移除) | Only the user can delete this notification. |
| [9201068](../errorcode-enterpriseDeviceManager.md#9201068-通知不存在或已失效) | The notification does not exist. |
