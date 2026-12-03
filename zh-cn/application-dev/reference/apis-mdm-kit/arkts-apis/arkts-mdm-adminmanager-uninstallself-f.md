# uninstallSelf

## 导入模块

```TypeScript
import { adminManager } from '@kit.MDMKit';
```

## uninstallSelf

```TypeScript
function uninstallSelf(): Promise<void>
```

解除激活当前设备管理应用并卸载自身。卸载前会清除该应用下发的全部设备管理策略，应用分身随主应用一并卸载。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_DEACTIVATE_DEVICE_ADMIN

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-adminManager-function uninstallSelf(): Promise<void>--><!--Device-adminManager-function uninstallSelf(): Promise<void>-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200005](../errorcode-enterpriseDeviceManager.md#9200005-解除激活设备管理器失败) | Failed to deactivate the administrator application of the device. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| 9200027 | Failed to uninstall the device management application. |
