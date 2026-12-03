# renewDhcp

## Modules to Import

```TypeScript
import { connection } from '@kit.NetworkKit';
```

## renewDhcp

```TypeScript
function renewDhcp(netHandle: NetHandle): void
```

Re-apply for the IP address of the specified network from the DHCP server.

> **Note: * *
> 
> - Currently, only Wi-Fi and Ethernet networks are supported. The error code 2100001 is returned when this API is invoked on other types of networks.
> - The error code 2100003 is returned when the network corresponding to the handle does not exist or is disconnected.
> - If the interface is invoked successfully, the renewal request has been delivered. The IP address update result needs to be monitored by the network status change, for example, [on('netAvailable')](arkts-network-connection-netconnection-i.md#onnetavailable)or query [getConnectionProperties()](arkts-network-connection-getconnectionproperties-f.md#getconnectionproperties-2)again to obtain the value. If the value returned by the interface does not indicate that the renewal is complete.
> - During IP address update, the terminal re-requests an IP address from the DHCP server, and the DHCP server may assign a new IP address.and interrupt existing connections on the network. Do not call this API when the persistent connection service is running.
> - This interface triggers an IPv4 address update at the same time. An IPv6 address update is triggered when an IPv6 link is established on the network.

**Since:** 26.1.0

**Required permissions:** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**Model restriction:** This API can be used only in the stage model.

<!--Device-connection-function renewDhcp(netHandle: NetHandle): void--><!--Device-connection-function renewDhcp(netHandle: NetHandle): void-End-->

**System capability:** SystemCapability.Communication.NetManager.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| netHandle | [NetHandle](arkts-network-connection-nethandle-i.md) | Yes | Network handle. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [2100001](../errorcode-net-connection.md#2100001-invalid-parameter-value) | Invalid parameter value. |
| [2100002](../errorcode-net-connection.md#2100002-service-connection-failure) | Failed to connect to the service. |
| [2100003](../errorcode-net-connection.md#2100003-system-internal-error) | System internal error. |
