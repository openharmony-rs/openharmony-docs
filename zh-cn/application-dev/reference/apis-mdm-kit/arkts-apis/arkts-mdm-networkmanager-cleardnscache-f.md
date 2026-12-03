# clearDnsCache

## 导入模块

```TypeScript
import { networkManager } from '@kit.MDMKit';
```

## clearDnsCache

```TypeScript
function clearDnsCache(netId: number): void
```

清空当前用户指定网络的DNS缓存。缓存清空后，访问网络时需要再次进行域名解析，可能出现轻微延迟现象。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-networkManager-function clearDnsCache(netId: number): void--><!--Device-networkManager-function clearDnsCache(netId: number): void-End-->

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netId | number | 是 | 待清空DNS缓存的网络ID，取值范围：大于等于0。netId可以通过@ohos.net.connection获取的NetHandle对象中的netId字段来获得。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [9200001](../errorcode-enterpriseDeviceManager.md#9200001-应用没有激活成设备管理器) | The application is not an administrator application of the device. |
| [9200002](../errorcode-enterpriseDeviceManager.md#9200002-设备管理器权限不够) | The administrator application does not have permission to manage the device. |
| [9200012](../errorcode-enterpriseDeviceManager.md#9200012-参数校验失败) | Parameter verification failed. |
| [9200016](../errorcode-enterpriseDeviceManager.md#9200016-服务超时) | Service timeout. |
| [9201065](../errorcode-enterpriseDeviceManager.md#9201065-dns缓存不存在) | DNS cache does not exist. |
