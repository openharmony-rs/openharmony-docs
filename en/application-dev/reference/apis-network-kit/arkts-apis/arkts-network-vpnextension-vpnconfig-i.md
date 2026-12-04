# VpnConfig

```TypeScript
export interface VpnConfig
```

Defines the VPN configuration.

**Since:** 11

<!--Device-vpnExtension-export interface VpnConfig--><!--Device-vpnExtension-export interface VpnConfig-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## Modules to Import

```TypeScript
import { vpnExtension } from '@kit.NetworkKit';
```

## addresses

```TypeScript
addresses: Array<LinkAddress>
```

IP addresses of vNICs. Before API version 23, a maximum of 64 IP addresses are supported. Starting from API version 23, a maximum of 2000 IP addresses are supported.

**Type:** Array&lt;[LinkAddress](arkts-network-vpnextension-linkaddress-t.md)&gt;

**Since:** 11

<!--Device-VpnConfig-addresses: Array<LinkAddress>--><!--Device-VpnConfig-addresses: Array<LinkAddress>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## blockedApplications

```TypeScript
blockedApplications?: Array<string>
```

List of blocked applications, which are represented by bundle names of the string type. After such a list is configured, only applications that are not in the list can be proxied by the VPN according to the specified **routes**. Before API version 23, a maximum of 64 blocked application bundle names can be configured. Since API version 23, a maximum of 256 blocked application bundle names can be configured.

**Note:**  Configure either **trustedApplications** or **blockedApplications** as they are mutually exclusive.

**Type:** Array&lt;string&gt;

**Since:** 11

<!--Device-VpnConfig-blockedApplications?: Array<string>--><!--Device-VpnConfig-blockedApplications?: Array<string>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## dnsAddresses

```TypeScript
dnsAddresses?: Array<string>
```

DNS server address information. After the DNS server address is configured, the proxied applications use the configured DNS server for DNS queries when accessing the network while the VPN is started. A maximum of 64 DNS server addresses can be configured.

**Type:** Array&lt;string&gt;

**Since:** 11

<!--Device-VpnConfig-dnsAddresses?: Array<string>--><!--Device-VpnConfig-dnsAddresses?: Array<string>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## isBlocking

```TypeScript
isBlocking?: boolean
```

Whether the blocking mode is used. The value **true** indicates the blocking mode, and **false** indicates the non-blocking mode. The default value is **false**.

**Type:** boolean

**Since:** 11

<!--Device-VpnConfig-isBlocking?: boolean--><!--Device-VpnConfig-isBlocking?: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## isInternal

```TypeScript
isInternal?: boolean
```

Whether the built-in VPN is supported. The value **true** indicates support, and **false** indicates not supported. The default value is **false**.

**Type:** boolean

**Since:** 11

<!--Device-VpnConfig-isInternal?: boolean--><!--Device-VpnConfig-isInternal?: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## isIPv4Accepted

```TypeScript
isIPv4Accepted?: boolean
```

Whether IPv4 is supported. The value **true** indicates support, and **false** indicates not supported. The default value is **true**.

**Note:**  If IPv4 is supported, an IPv4 IP address must be configured in **addresses**.

**Type:** boolean

**Since:** 11

<!--Device-VpnConfig-isIPv4Accepted?: boolean--><!--Device-VpnConfig-isIPv4Accepted?: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## isIPv6Accepted

```TypeScript
isIPv6Accepted?: boolean
```

Whether IPv6 is supported. The value **true** indicates support, and **false** indicates not supported. The default value is **false**.

**Note:**  If IPv6 is supported, an IPv6 IP address must be configured in **addresses**.

**Type:** boolean

**Since:** 11

<!--Device-VpnConfig-isIPv6Accepted?: boolean--><!--Device-VpnConfig-isIPv6Accepted?: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## isLocalNetworkRouted

```TypeScript
isLocalNetworkRouted?: boolean
```

Whether to route local network (LAN) traffic to the VPN. When set to true, LAN traffic is allowed to be forwarded through the VPN. When set to false, LAN traffic bypasses the VPN and is sent directly over the physical network interface.

> **NOTE:** 
> 
> When set to true, the VPN application must configure **routes** that cover local network
> segments (for example, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, and fc00::/7);
> otherwise, LAN traffic will still be sent over the physical network. The default value is **false**.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-VpnConfig-isLocalNetworkRouted?: boolean--><!--Device-VpnConfig-isLocalNetworkRouted?: boolean-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## mtu

```TypeScript
mtu?: number
```

Maximum transmission unit (MTU) value, in bytes. Value range: [576, 1500].

**Type:** number

**Since:** 11

<!--Device-VpnConfig-mtu?: int--><!--Device-VpnConfig-mtu?: int-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## routes

```TypeScript
routes?: Array<RouteInfo>
```

Route information of the vNIC. Before API version 23, a maximum of 1024 routes can be configured. Starting from API version 23, a maximum of 10,000 routes can be configured.

**Type:** Array&lt;[RouteInfo](arkts-network-vpnextension-routeinfo-t.md)&gt;

**Since:** 11

<!--Device-VpnConfig-routes?: Array<RouteInfo>--><!--Device-VpnConfig-routes?: Array<RouteInfo>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## searchDomains

```TypeScript
searchDomains?: Array<string>
```

List of DNS search domains.

**Type:** Array&lt;string&gt;

**Since:** 11

<!--Device-VpnConfig-searchDomains?: Array<string>--><!--Device-VpnConfig-searchDomains?: Array<string>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## trustedApplications

```TypeScript
trustedApplications?: Array<string>
```

List of trusted applications, which are represented by bundle names of the string type. After such a list is configured, only the applications in the list can be proxied by the VPN according to the specified **routes**. Before API version 23, a maximum of 64 trusted application bundle names can be configured. Since API version 23, a maximum of 256 trusted application bundle names can be configured.

**Note:**  Configure either **trustedApplications** or **blockedApplications** as they are mutually exclusive.

**Type:** Array&lt;string&gt;

**Since:** 11

<!--Device-VpnConfig-trustedApplications?: Array<string>--><!--Device-VpnConfig-trustedApplications?: Array<string>-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn

## vpnId

```TypeScript
vpnId?: string
```

Unique VPN ID.

**Type:** string

**Since:** 20

<!--Device-VpnConfig-vpnId?: string--><!--Device-VpnConfig-vpnId?: string-End-->

**System capability:** SystemCapability.Communication.NetManager.Vpn
