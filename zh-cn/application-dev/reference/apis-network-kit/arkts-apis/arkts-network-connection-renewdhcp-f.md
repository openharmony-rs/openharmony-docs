# renewDhcp

## 导入模块

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## renewDhcp

```TypeScript
function renewDhcp(netHandle: NetHandle): void
```

重新向DHCP服务器申请指定网络的IP地址。

> **说明：** 
> 
> - 当前仅支持Wi-Fi和以太网网络，其他网络类型调用本接口返回错误码2100001。
> - 当句柄对应的网络不存在或已断开时返回错误码2100003。
> - 调用成功后仅表示续租请求已下发，IP地址的更新结果需通过监听网络状态变化如[on('netAvailable')](arkts-network-connection-netconnection-i.md#onnetavailable)或重新查询[getConnectionProperties()](arkts-network-connection-getconnectionproperties-f.md#getconnectionproperties-2)获取，接口返回不代表续租已完成。
> - 更新IP地址过程中终端会向DHCP服务器重新请求地址，服务器可能分配新的IP地址并导致该网络上已有连接中断，请勿在有长连接业务运行时调用本接口。
> - 本接口同时触发IPv4地址更新；当网络已建立IPv6链路时同时触发IPv6地址更新。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-connection-function renewDhcp(netHandle: NetHandle): void--><!--Device-connection-function renewDhcp(netHandle: NetHandle): void-End-->

**系统能力：** SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](arkts-network-connection-nethandle-i.md) | 是 | 网络句柄。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [2100001](../errorcode-net-connection.md#2100001-非法参数值) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-连接服务失败) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-系统内部错误) | System internal error. |
