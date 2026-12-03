# setDeviceSecurityLevelPolicy

## 导入模块

```TypeScript
import { securityManager } from '@kit.MDMKit';
```

## setDeviceSecurityLevelPolicy

```TypeScript
function setDeviceSecurityLevelPolicy(level: DeviceSecurityLevelPolicy): void
```

设备DSL切换策略

**起始版本：** 26.0.1

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SECURITY

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-securityManager-function setDeviceSecurityLevelPolicy(level: DeviceSecurityLevelPolicy): void--><!--Device-securityManager-function setDeviceSecurityLevelPolicy(level: DeviceSecurityLevelPolicy): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [DeviceSecurityLevelPolicy](arkts-mdm-securitymanager-devicesecuritylevelpolicy-e.md) | 是 | DSL切换策略<br>Value range:[0, +∞) @throws { BusinessError } 201 - Permission verification failed. The application does not have the permission required to call the API. @throws { BusinessError } 801 - Capability not supported. Failed to call the API due to limited device capabilities. @throws { BusinessError } 9200001 - The application is not an administrator application of the device. @throws { BusinessError } 9200002 - The administrator application does not have permission to manage the device. @throws { BusinessError } 9200012 - Parameter verification failed. @throws { BusinessError } 9200016 - Service timeout. @syscap SystemCapability.Customization.EnterpriseDeviceManager @stagemodelonly @since 26.0.1 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) |  |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) |  |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) |  |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) |  |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) |  |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) |  |

**示例**

```TypeScript
import { common, securityManager } from '@kit.MDMKit';

// 调用本接口前，先查询设备是否支持设备安全等级特性
let isSupported: boolean = common.isFeatureSupported(common.ManagedFeature.DEVICE_SECURITY_LEVEL);
if (isSupported) {
  try {
    securityManager.setDeviceSecurityLevelPolicy(securityManager.DeviceSecurityLevelPolicy.ALLOW_BALANCED);
    console.info('setDeviceSecurityLevelPolicy success');
  } catch (err) {
    console.error('setDeviceSecurityLevelPolicy fail: ' + JSON.stringify(err));
  }
} else {
  console.info('The device security level feature is not supported.');
}
```
