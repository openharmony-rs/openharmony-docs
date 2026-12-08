# net_connection_type.h

## Overview

Defines the data structures for the C APIs of the network connection module.

**Library**: libnet_connection.so

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Related module**: [NetConnection](capi-network-kit-netconnection.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) | NetConn_NetHandle | Defines network handles for network IDs. |
| [NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md) | NetConn_NetCapabilities | Defines network capability sets. |
| [NetConn_NetAddr](capi-netconnection-netconn-netaddr.md) | NetConn_NetAddr | Defines network addresses. |
| [NetConn_Route](capi-netconnection-netconn-route.md) | NetConn_Route | Defines the route configuration. |
| [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) | NetConn_HttpProxy | Defines the proxy configuration. |
| [NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md) | NetConn_ConnectionProperties | Defines the network connection properties. |
| [NetConn_NetHandleList](capi-netconnection-netconn-nethandlelist.md) | NetConn_NetHandleList | Defines the network list. |
| [NetConn_NetSpecifier](capi-netconnection-netconn-netspecifier.md) | NetConn_NetSpecifier | Defines network feature sets. |
| [NetConn_NetConnCallback](capi-netconnection-netconn-netconncallback.md) | NetConn_NetConnCallback | Defines a struct for the network status listener callback collection. All callback events must be registered; those not requiring attention can be set to empty. |
| [NetConn_ProbeResultInfo](capi-netconnection-netconn-proberesultinfo.md) | NetConn_ProbeResultInfo | Defines the probe result. |
| [NetConn_TraceRouteOption](capi-netconnection-netconn-tracerouteoption.md) | NetConn_TraceRouteOption | Defines the network trace route options. |
| [NetConn_TraceRouteInfo](capi-netconnection-netconn-tracerouteinfo.md) | NetConn_TraceRouteInfo | Defines the trace route information. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [NetConn_NetCap](#netconn_netcap) | NetConn_NetCap | Enumerates the network capabilities. |
| [NetConn_NetBearerType](#netconn_netbearertype) | NetConn_NetBearerType | Enumerates the network carrier types. |
| [NetConn_ErrorCode](#netconn_errorcode) | NetConn_ErrorCode | Enumerates network connection error codes. |
| [NetConn_PacketsType](#netconn_packetstype) | NetConn_PacketsType | Enumerates trace route packet types. |

### Macros

| Name | Description |
| -- | -- |
| NETCONN_MAX_NET_SIZE 32 | Length of the **netHandles** array of the [NetConn_NetHandleList](capi-netconnection-netconn-nethandlelist.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_BEARER_TYPE_SIZE 32 | Length of the **bearerTypes** array of the [NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_CAP_SIZE 32 | Length of the **netCaps** array of the [NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_ADDR_SIZE 32 | Length of the **netAddrList** and **dnsList** arrays of the [NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_ROUTE_SIZE 64 | Length of **routeList** array of [NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_EXCLUSION_SIZE 256 | Length of the **exclusionList** array of [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_STR_LEN 256 | Length of the **host** array of [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) member variable.<br>**Since**: 11 |
| NETCONN_MAX_RTT_NUM 4 | Length of the **rtt** array, which is a member variable of [NetConn_ProbeResultInfo](capi-netconnection-netconn-proberesultinfo.md).<br>**Since**: 20 |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef int (\*OH_NetConn_CustomDnsResolver)(const char \*host, const char \*serv, const struct addrinfo \*hint, struct addrinfo \*\*res)](#oh_netconn_customdnsresolver) | OH_NetConn_CustomDnsResolver | Defines the pointer to the custom DNS resolver. |
| [typedef void (\*OH_NetConn_AppHttpProxyChange)(NetConn_HttpProxy \*proxy)](#oh_netconn_apphttpproxychange) | OH_NetConn_AppHttpProxyChange | Defines the callback invoked when the HTTP proxy information of the application changes. |
| [typedef void (\*OH_NetConn_GlobalHttpProxyRefreshCallback)(int32_t result, const NetConn_HttpProxy \*proxy, void \*userContext)](#oh_netconn_globalhttpproxyrefreshcallback) | OH_NetConn_GlobalHttpProxyRefreshCallback | Triggered for the result of global HTTP proxy re-authentication. |
| [typedef void (\*OH_NetConn_NetworkAvailable)(NetConn_NetHandle \*netHandle)](#oh_netconn_networkavailable) | OH_NetConn_NetworkAvailable | Defines the callback invoked when the network is available. |
| [typedef void (\*OH_NetConn_NetCapabilitiesChange)(NetConn_NetHandle \*netHandle, NetConn_NetCapabilities \*netCapabilities)](#oh_netconn_netcapabilitieschange) | OH_NetConn_NetCapabilitiesChange | Defines the callback invoked when the network capabilities change. |
| [typedef void (\*OH_NetConn_NetConnectionPropertiesChange)(NetConn_NetHandle \*netHandle, NetConn_ConnectionProperties \*connConnetionProperties)](#oh_netconn_netconnectionpropertieschange) | OH_NetConn_NetConnectionPropertiesChange | Defines the callback invoked when network connection properties change. |
| [typedef void (\*OH_NetConn_NetLost)(NetConn_NetHandle \*netHandle)](#oh_netconn_netlost) | OH_NetConn_NetLost | Defines the callback invoked when the network is disconnected. |
| [typedef void (\*OH_NetConn_NetUnavailable)(void)](#oh_netconn_netunavailable) | OH_NetConn_NetUnavailable | Defines the callback invoked when the network is unavailable. This callback is triggered when the network is not activated within the specified timeout interval. If the timeout interval is not set, this callback is not triggered. |
| [typedef void (\*OH_NetConn_NetBlockStatusChange)(NetConn_NetHandle \*netHandle, bool blocked)](#oh_netconn_netblockstatuschange) | OH_NetConn_NetBlockStatusChange | Defines the callback invoked when the network blocking status changes. |

## Enum type description

### NetConn_NetCap

```c
enum NetConn_NetCap
```

**Description**

Enumerates the network capabilities.

<!--Device-enum NetConn_NetCap--><!--Device-enum NetConn_NetCap-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| NETCONN_NET_CAPABILITY_MMS = 0 | MMS.<br><!--Device-NETCONN_NET_CAPABILITY_MMS = 0--><!--Device-NETCONN_NET_CAPABILITY_MMS = 0-End--> |
| NETCONN_NET_CAPABILITY_NOT_METERED = 11 | Non-metered network.<br><!--Device-NETCONN_NET_CAPABILITY_NOT_METERED = 11--><!--Device-NETCONN_NET_CAPABILITY_NOT_METERED = 11-End--> |
| NETCONN_NET_CAPABILITY_INTERNET = 12 | Internet.<br><!--Device-NETCONN_NET_CAPABILITY_INTERNET = 12--><!--Device-NETCONN_NET_CAPABILITY_INTERNET = 12-End--> |
| NETCONN_NET_CAPABILITY_NOT_VPN = 15 | Non-VPN.<br><!--Device-NETCONN_NET_CAPABILITY_NOT_VPN = 15--><!--Device-NETCONN_NET_CAPABILITY_NOT_VPN = 15-End--> |
| NETCONN_NET_CAPABILITY_VALIDATED = 16 | Verified.<br><!--Device-NETCONN_NET_CAPABILITY_VALIDATED = 16--><!--Device-NETCONN_NET_CAPABILITY_VALIDATED = 16-End--> |
| NETCONN_NET_CAPABILITY_PORTAL = 17 | Portal.<br>**Since**: 12<br><!--Device-NETCONN_NET_CAPABILITY_PORTAL = 17--><!--Device-NETCONN_NET_CAPABILITY_PORTAL = 17-End--> |
| NETCONN_NET_CAPABILITY_CHECKING_CONNECTIVITY = 31 | Connectivity check.<br>**Since**: 12<br><!--Device-NETCONN_NET_CAPABILITY_CHECKING_CONNECTIVITY = 31--><!--Device-NETCONN_NET_CAPABILITY_CHECKING_CONNECTIVITY = 31-End--> |

### NetConn_NetBearerType

```c
enum NetConn_NetBearerType
```

**Description**

Enumerates the network carrier types.

<!--Device-enum NetConn_NetBearerType--><!--Device-enum NetConn_NetBearerType-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

| Enum item | Description |
| -- | -- |
| NETCONN_BEARER_CELLULAR = 0 | Cellular network.<br><!--Device-NETCONN_BEARER_CELLULAR = 0--><!--Device-NETCONN_BEARER_CELLULAR = 0-End--> |
| NETCONN_BEARER_WIFI = 1 | Wi-Fi<br><!--Device-NETCONN_BEARER_WIFI = 1--><!--Device-NETCONN_BEARER_WIFI = 1-End--> |
| NETCONN_BEARER_BLUETOOTH = 2 | Bluetooth.<br>**Since**: 12<br><!--Device-NETCONN_BEARER_BLUETOOTH = 2--><!--Device-NETCONN_BEARER_BLUETOOTH = 2-End--> |
| NETCONN_BEARER_ETHERNET = 3 | Ethernet.<br><!--Device-NETCONN_BEARER_ETHERNET = 3--><!--Device-NETCONN_BEARER_ETHERNET = 3-End--> |
| NETCONN_BEARER_VPN = 4 | VPN.<br>**Since**: 12<br><!--Device-NETCONN_BEARER_VPN = 4--><!--Device-NETCONN_BEARER_VPN = 4-End--> |

### NetConn_ErrorCode

```c
enum NetConn_ErrorCode
```

**Description**

Enumerates network connection error codes.

<!--Device-enum NetConn_ErrorCode--><!--Device-enum NetConn_ErrorCode-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 15

| Enum item | Description |
| -- | -- |
| NETCONN_SUCCESS = 0 | Success.<br><!--Device-NETCONN_SUCCESS = 0--><!--Device-NETCONN_SUCCESS = 0-End--> |
| NETCONN_PERMISSION_DENIED = 201 | Permission denied.<br><!--Device-NETCONN_PERMISSION_DENIED = 201--><!--Device-NETCONN_PERMISSION_DENIED = 201-End--> |
| NETCONN_PARAMETER_ERROR = 401 | Invalid parameter.<br><!--Device-NETCONN_PARAMETER_ERROR = 401--><!--Device-NETCONN_PARAMETER_ERROR = 401-End--> |
| NETCONN_OPERATION_FAILED = 2100002 | Service connection failure.<br><!--Device-NETCONN_OPERATION_FAILED = 2100002--><!--Device-NETCONN_OPERATION_FAILED = 2100002-End--> |
| NETCONN_INTERNAL_ERROR = 2100003 | Internal error. 1. Memory exception, for example, insufficient memory or memory copy failure. 2. Null pointer, for example, accessing a pointer to released memory.<br><!--Device-NETCONN_INTERNAL_ERROR = 2100003--><!--Device-NETCONN_INTERNAL_ERROR = 2100003-End--> |

### NetConn_PacketsType

```c
enum NetConn_PacketsType
```

**Description**

Enumerates trace route packet types.

<!--Device-enum NetConn_PacketsType--><!--Device-enum NetConn_PacketsType-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 20

| Enum item | Description |
| -- | -- |
| NETCONN_PACKETS_ICMP = 0 | Internet Control Message Protocol.<br><!--Device-NETCONN_PACKETS_ICMP = 0--><!--Device-NETCONN_PACKETS_ICMP = 0-End--> |
| NETCONN_PACKETS_UDP = 1 | User Datagram Protocol.<br><!--Device-NETCONN_PACKETS_UDP = 1--><!--Device-NETCONN_PACKETS_UDP = 1-End--> |


## Function description

### OH_NetConn_CustomDnsResolver()

```c
typedef int (*OH_NetConn_CustomDnsResolver)(const char *host, const char *serv, const struct addrinfo *hint, struct addrinfo **res)
```

**Description**

Defines the pointer to the custom DNS resolver.

<!--Device-typedef int (*OH_NetConn_CustomDnsResolver)(const char *host, const char *serv, const struct addrinfo *hint, struct addrinfo **res)--><!--Device-typedef int (*OH_NetConn_CustomDnsResolver)(const char *host, const char *serv, const struct addrinfo *hint, struct addrinfo **res)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*host | Host name. |
| const char \*serv | Service name. |
| const struct addrinfo \*hint | Pointer to the addrinfo structure. |
| struct addrinfo \*\*res | DNS query result, which is in the format of linked lists. |

### OH_NetConn_AppHttpProxyChange()

```c
typedef void (*OH_NetConn_AppHttpProxyChange)(NetConn_HttpProxy *proxy)
```

**Description**

Defines the callback invoked when the HTTP proxy information of the application changes.

<!--Device-typedef void (*OH_NetConn_AppHttpProxyChange)(NetConn_HttpProxy *proxy)--><!--Device-typedef void (*OH_NetConn_AppHttpProxyChange)(NetConn_HttpProxy *proxy)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) \*proxy | Changed proxy information, which may be a null pointer. |

### OH_NetConn_GlobalHttpProxyRefreshCallback()

```c
typedef void (*OH_NetConn_GlobalHttpProxyRefreshCallback)(int32_t result, const NetConn_HttpProxy *proxy, void *userContext)
```

**Description**

Triggered for the result of global HTTP proxy re-authentication.

<!--Device-typedef void (*OH_NetConn_GlobalHttpProxyRefreshCallback)(int32_t result, const NetConn_HttpProxy *proxy, void *userContext)--><!--Device-typedef void (*OH_NetConn_GlobalHttpProxyRefreshCallback)(int32_t result, const NetConn_HttpProxy *proxy, void *userContext)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t result | Re-authentication result. **0** indicates success, and other values indicate failure. |
| [const NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) \*proxy | When re-authentication succeeds (**result** is **0**), indicates the refreshed global HTTP proxy information. When re-authentication fails (**result** is not **0**), **proxy** is **NULL**. This **proxy**<br>object is held by the system and is valid only within this callback function. The caller must not release or modify it. If the caller needs to continue using the proxy information after the callback returns, a deep copy must be made. |
| void \*userContext | User-defined data. The system does not access, copy, or release this data. |

### OH_NetConn_NetworkAvailable()

```c
typedef void (*OH_NetConn_NetworkAvailable)(NetConn_NetHandle *netHandle)
```

**Description**

Defines the callback invoked when the network is available.

<!--Device-typedef void (*OH_NetConn_NetworkAvailable)(NetConn_NetHandle *netHandle)--><!--Device-typedef void (*OH_NetConn_NetworkAvailable)(NetConn_NetHandle *netHandle)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network handle. |

### OH_NetConn_NetCapabilitiesChange()

```c
typedef void (*OH_NetConn_NetCapabilitiesChange)(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)
```

**Description**

Defines the callback invoked when the network capabilities change.

<!--Device-typedef void (*OH_NetConn_NetCapabilitiesChange)(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)--><!--Device-typedef void (*OH_NetConn_NetCapabilitiesChange)(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network handle. |
| [NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md) \*netCapabilities | Network capability set. |

### OH_NetConn_NetConnectionPropertiesChange()

```c
typedef void (*OH_NetConn_NetConnectionPropertiesChange)(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *connConnetionProperties)
```

**Description**

Defines the callback invoked when network connection properties change.

<!--Device-typedef void (*OH_NetConn_NetConnectionPropertiesChange)(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *connConnetionProperties)--><!--Device-typedef void (*OH_NetConn_NetConnectionPropertiesChange)(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *connConnetionProperties)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network handle. |
| [NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md) \*connConnetionProperties | Network connection properties. |

### OH_NetConn_NetLost()

```c
typedef void (*OH_NetConn_NetLost)(NetConn_NetHandle *netHandle)
```

**Description**

Defines the callback invoked when the network is disconnected.

<!--Device-typedef void (*OH_NetConn_NetLost)(NetConn_NetHandle *netHandle)--><!--Device-typedef void (*OH_NetConn_NetLost)(NetConn_NetHandle *netHandle)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network handle. |

### OH_NetConn_NetUnavailable()

```c
typedef void (*OH_NetConn_NetUnavailable)(void)
```

**Description**

Defines the callback invoked when the network is unavailable. This callback is triggered when the network is not activated within the specified timeout interval. If the timeout interval is not set, this callback is not triggered.

<!--Device-typedef void (*OH_NetConn_NetUnavailable)(void)--><!--Device-typedef void (*OH_NetConn_NetUnavailable)(void)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

### OH_NetConn_NetBlockStatusChange()

```c
typedef void (*OH_NetConn_NetBlockStatusChange)(NetConn_NetHandle *netHandle, bool blocked)
```

**Description**

Defines the callback invoked when the network blocking status changes.

<!--Device-typedef void (*OH_NetConn_NetBlockStatusChange)(NetConn_NetHandle *netHandle, bool blocked)--><!--Device-typedef void (*OH_NetConn_NetBlockStatusChange)(NetConn_NetHandle *netHandle, bool blocked)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network handle. |
| bool blocked | Whether the network is blocked. The value true indicates that the network is blocked, and the value false indicates the opposite. |


