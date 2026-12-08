# net_connection.h

## Overview

Provide C interface for the data network connection module of network management.

**Library**: libnet_connection.so

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Related module**: [NetConnection](capi-network-kit-netconnection.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [int32_t OH_NetConn_HasDefaultNet(int32_t \*hasDefaultNet)](#oh_netconn_hasdefaultnet) | Checks whether a default activated data network is available. |
| [int32_t OH_NetConn_GetDefaultNet(NetConn_NetHandle \*netHandle)](#oh_netconn_getdefaultnet) | Obtains the default activated data network. |
| [int32_t OH_NetConn_IsDefaultNetMetered(int32_t \*isMetered)](#oh_netconn_isdefaultnetmetered) | Checks whether metering is enabled for the default data network. |
| [int32_t OH_NetConn_GetConnectionProperties(NetConn_NetHandle \*netHandle, NetConn_ConnectionProperties \*prop)](#oh_netconn_getconnectionproperties) | Obtains the link information of a data network. |
| [int32_t OH_NetConn_GetNetCapabilities(NetConn_NetHandle \*netHandle, NetConn_NetCapabilities \*netCapabilities)](#oh_netconn_getnetcapabilities) | Obtains the capabilities of a data network. |
| [int32_t OH_NetConn_GetDefaultHttpProxy(NetConn_HttpProxy \*httpProxy)](#oh_netconn_getdefaulthttpproxy) | Obtains the default network proxy. |
| [int32_t OH_NetConn_GetAddrInfo(char \*host, char \*serv, struct addrinfo \*hint, struct addrinfo \*\*res, int32_t netId)](#oh_netconn_getaddrinfo) | Obtains the DNS result based on the specified **netId**. |
| [int32_t OH_NetConn_FreeDnsResult(struct addrinfo \*res)](#oh_netconn_freednsresult) | Releases the DNS query result. |
| [int32_t OH_NetConn_GetAllNets(NetConn_NetHandleList \*netHandleList)](#oh_netconn_getallnets) | Obtains all activated data networks. |
| [int32_t OHOS_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)](#ohos_netconn_registerdnsresolver) | Registers a custom DNS resolver.(Deprecated) |
| [int32_t OHOS_NetConn_UnregisterDnsResolver(void)](#ohos_netconn_unregisterdnsresolver) | Unregisters a custom DNS resolver.(Deprecated) |
| [int32_t OH_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)](#oh_netconn_registerdnsresolver) | Registers a custom DNS resolver. When the custom DNS resolver is no longer needed, call [OH_NetConn_UnregisterDnsResolver](capi-net-connection-h.md#oh_netconn_unregisterdnsresolver) to unregister it.<br> It is recommended to use the [OH_NetConn_RegisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_registercustomdnsresolver) API for registration. When using [OH_NetConn_RegisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_registercustomdnsresolver), you need to use the [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) API to unregister the resolver.(Deprecated) |
| [int32_t OH_NetConn_UnregisterDnsResolver(void)](#oh_netconn_unregisterdnsresolver) | Unregisters a custom DNS resolver.(Deprecated) |
| [int32_t OH_NetConn_RegisterCustomDnsResolver(OH_NetConn_CustomDnsResolver resolver)](#oh_netconn_registercustomdnsresolver) | Registers a custom DNS resolver. After registration, system DNS resolution requests will preferentially call back this resolver, allowing you to return custom resolution results as needed. If no custom result is returned, the system default DNS resolution rules will continue to be used. Only one custom DNS resolver can be active globally at a time. To change the resolver, call [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) to unregister the existing resolver first, and then register a new one. Scope: Applicable to system DNS queries and DNS queries initiated by applications through the system network library. Not applicable to resolution requests through non-system DNS channels, such as HTTPDNS resolution or encrypted DNS resolution (e.g., DoH/DoT) implemented by the application itself. When the custom DNS resolver is no longer needed, call [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) to unregister it. |
| [int32_t OH_NetConn_UnregisterCustomDnsResolver(void)](#oh_netconn_unregistercustomdnsresolver) | Unregisters the custom DNS resolver. |
| [int32_t OH_NetConn_BindSocket(int32_t socketFd, NetConn_NetHandle \*netHandle)](#oh_netconn_bindsocket) | Binds a socket to the specified network. |
| [int32_t OH_NetConn_SetAppHttpProxy(NetConn_HttpProxy \*httpProxy)](#oh_netconn_setapphttpproxy) | Sets an HTTP proxy for the current application. |
| [int32_t OH_NetConn_RegisterAppHttpProxyCallback(OH_NetConn_AppHttpProxyChange appHttpProxyChange, uint32_t \*callbackId)](#oh_netconn_registerapphttpproxycallback) | Registers a callback for HTTP proxy changes of the application. |
| [void OH_NetConn_UnregisterAppHttpProxyCallback(uint32_t callbackId)](#oh_netconn_unregisterapphttpproxycallback) | Unregisters the callback for HTTP proxy changes of the application. |
| [int32_t OH_NetConn_RefreshGlobalHttpProxyWithCallback(OH_NetConn_GlobalHttpProxyRefreshCallback callback, void \*userContext)](#oh_netconn_refreshglobalhttpproxywithcallback) | Requests re-authentication of the global HTTP proxy. Calling this API triggers an asynchronous re-authentication request. After the authentication is complete, a callback is triggered once to notify the authentication result.<br>A return value of 0 indicates that the request has been accepted, not that the re-authentication has succeeded. The final authentication result is notified through the callback. If a non-zero value is returned, the callback will not be triggered.<br> |
| [int32_t OH_NetConn_RegisterNetConnCallback(NetConn_NetSpecifier \*specifier, NetConn_NetConnCallback \*netConnCallback, uint32_t timeout, uint32_t \*callbackId)](#oh_netconn_registernetconncallback) | Registers a callback for network status changes. |
| [int32_t OH_NetConn_RegisterDefaultNetConnCallback(NetConn_NetConnCallback \*netConnCallback, uint32_t \*callbackId)](#oh_netconn_registerdefaultnetconncallback) | Registers a callback for status changes of the default network. |
| [int32_t OH_NetConn_UnregisterNetConnCallback(uint32_t callBackId)](#oh_netconn_unregisternetconncallback) | Unregisters the callback for network status changes. |
| [NetConn_ErrorCode OH_NetConn_SetPacUrl(const char \*pacUrl)](#oh_netconn_setpacurl) | Sets the URL of the system-level Proxy Auto Config (PAC) script, for example, **http://127.0.0.1:21998/PacProxyScript.pac**. You can obtain the proxy information by parsing the URL. |
| [NetConn_ErrorCode OH_NetConn_GetPacUrl(char \*pacUrl)](#oh_netconn_getpacurl) | Obtains the URL of the system-level PAC script. |
| [int32_t OH_NetConn_QueryProbeResult(char \*destination, int32_t duration, NetConn_ProbeResultInfo \*probeResultInfo)](#oh_netconn_queryproberesult) | Queries network probe results. If an exception (for example, network disconnection) occurs and the request fails to be sent, the API immediately returns the result without performing subsequent probe. This API involves network operations. Do not call it in the main process. Otherwise, the UI may freeze. |
| [int32_t OH_NetConn_QueryTraceRoute(char \*destination, NetConn_TraceRouteOption \*option, NetConn_TraceRouteInfo \*traceRouteInfo)](#oh_netconn_querytraceroute) | Queries network trace route information. |

## Function description

### OH_NetConn_HasDefaultNet()

```c
int32_t OH_NetConn_HasDefaultNet(int32_t *hasDefaultNet)
```

**Description**

Checks whether a default activated data network is available.

<!--Device-int32_t OH_NetConn_HasDefaultNet(int32_t *hasDefaultNet)--><!--Device-int32_t OH_NetConn_HasDefaultNet(int32_t *hasDefaultNet)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t \*hasDefaultNet | Whether there is a default network. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetDefaultNet()

```c
int32_t OH_NetConn_GetDefaultNet(NetConn_NetHandle *netHandle)
```

**Description**

Obtains the default activated data network.

<!--Device-int32_t OH_NetConn_GetDefaultNet(NetConn_NetHandle *netHandle)--><!--Device-int32_t OH_NetConn_GetDefaultNet(NetConn_NetHandle *netHandle)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network ID. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_IsDefaultNetMetered()

```c
int32_t OH_NetConn_IsDefaultNetMetered(int32_t *isMetered)
```

**Description**

Checks whether metering is enabled for the default data network.

<!--Device-int32_t OH_NetConn_IsDefaultNetMetered(int32_t *isMetered)--><!--Device-int32_t OH_NetConn_IsDefaultNetMetered(int32_t *isMetered)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t \*isMetered | Whether metering is enabled. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetConnectionProperties()

```c
int32_t OH_NetConn_GetConnectionProperties(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *prop)
```

**Description**

Obtains the link information of a data network.

<!--Device-int32_t OH_NetConn_GetConnectionProperties(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *prop)--><!--Device-int32_t OH_NetConn_GetConnectionProperties(NetConn_NetHandle *netHandle, NetConn_ConnectionProperties *prop)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network ID. |
| [NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md) \*prop | Link information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetNetCapabilities()

```c
int32_t OH_NetConn_GetNetCapabilities(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)
```

**Description**

Obtains the capabilities of a data network.

<!--Device-int32_t OH_NetConn_GetNetCapabilities(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)--><!--Device-int32_t OH_NetConn_GetNetCapabilities(NetConn_NetHandle *netHandle, NetConn_NetCapabilities *netCapabilities)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Network ID. |
| [NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md) \*netCapabilities | Capability set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetDefaultHttpProxy()

```c
int32_t OH_NetConn_GetDefaultHttpProxy(NetConn_HttpProxy *httpProxy)
```

**Description**

Obtains the default network proxy.

<!--Device-int32_t OH_NetConn_GetDefaultHttpProxy(NetConn_HttpProxy *httpProxy)--><!--Device-int32_t OH_NetConn_GetDefaultHttpProxy(NetConn_HttpProxy *httpProxy)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) \*httpProxy | Proxy configuration. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetAddrInfo()

```c
int32_t OH_NetConn_GetAddrInfo(char *host, char *serv, struct addrinfo *hint, struct addrinfo **res, int32_t netId)
```

**Description**

Obtains the DNS result based on the specified **netId**.

<!--Device-int32_t OH_NetConn_GetAddrInfo(char *host, char *serv, struct addrinfo *hint, struct addrinfo **res, int32_t netId)--><!--Device-int32_t OH_NetConn_GetAddrInfo(char *host, char *serv, struct addrinfo *hint, struct addrinfo **res, int32_t netId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*host | Host name. |
| char \*serv | Service name. |
| struct addrinfo \*hint | Pointer to the addrinfo structure. |
| struct addrinfo \*\*res | DNS query result, which is in the format of linked lists. |
| int32_t netId | When **netId** is **0** for DNS query, the default **netId** is used for the query. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_FreeDnsResult()

```c
int32_t OH_NetConn_FreeDnsResult(struct addrinfo *res)
```

**Description**

Releases the DNS query result.

<!--Device-int32_t OH_NetConn_FreeDnsResult(struct addrinfo *res)--><!--Device-int32_t OH_NetConn_FreeDnsResult(struct addrinfo *res)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| struct addrinfo \*res | Header of the DNS query result, which is in the format of linked lists. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_GetAllNets()

```c
int32_t OH_NetConn_GetAllNets(NetConn_NetHandleList *netHandleList)
```

**Description**

Obtains all activated data networks.

<!--Device-int32_t OH_NetConn_GetAllNets(NetConn_NetHandleList *netHandleList)--><!--Device-int32_t OH_NetConn_GetAllNets(NetConn_NetHandleList *netHandleList)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetHandleList](capi-netconnection-netconn-nethandlelist.md) \*netHandleList | Network information list. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OHOS_NetConn_RegisterDnsResolver()

```c
int32_t OHOS_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)
```

**Description**

Registers a custom DNS resolver.

<!--Device-int32_t OHOS_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)--><!--Device-int32_t OHOS_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Deprecated**: 13

**Replaced by**: OH_NetConn_RegisterDnsResolver

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NetConn_CustomDnsResolver](capi-net-connection-type-h.md#oh_netconn_customdnsresolver) resolver | Pointer to the custom DNS resolver. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OHOS_NetConn_UnregisterDnsResolver()

```c
int32_t OHOS_NetConn_UnregisterDnsResolver(void)
```

**Description**

Unregisters a custom DNS resolver.

<!--Device-int32_t OHOS_NetConn_UnregisterDnsResolver(void)--><!--Device-int32_t OHOS_NetConn_UnregisterDnsResolver(void)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 11

**Deprecated**: 13

**Replaced by**: OH_NetConn_UnregisterDnsResolver

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_RegisterDnsResolver()

```c
int32_t OH_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)
```

**Description**

Registers a custom DNS resolver. When the custom DNS resolver is no longer needed, call [OH_NetConn_UnregisterDnsResolver](capi-net-connection-h.md#oh_netconn_unregisterdnsresolver) to unregister it.<br> It is recommended to use the [OH_NetConn_RegisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_registercustomdnsresolver) API for registration. When using [OH_NetConn_RegisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_registercustomdnsresolver), you need to use the [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) API to unregister the resolver.

<!--Device-int32_t OH_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)--><!--Device-int32_t OH_NetConn_RegisterDnsResolver(OH_NetConn_CustomDnsResolver resolver)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 13

**Deprecated**: 26.0.0

**Replaced by**: OH_NetConn_RegisterCustomDnsResolver

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NetConn_CustomDnsResolver](capi-net-connection-type-h.md#oh_netconn_customdnsresolver) resolver | Pointer to the custom DNS resolver. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <ul><li>**NETMANAGER_EXT_SUCCESS**: Operation success.</li> <li>**NETMANAGER_ERR_PARAMETER_ERROR**: Parameter error. Enter a correct parameter.</li></ul> |

### OH_NetConn_UnregisterDnsResolver()

```c
int32_t OH_NetConn_UnregisterDnsResolver(void)
```

**Description**

Unregisters a custom DNS resolver.

<!--Device-int32_t OH_NetConn_UnregisterDnsResolver(void)--><!--Device-int32_t OH_NetConn_UnregisterDnsResolver(void)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 13

**Deprecated**: 26.0.0

**Replaced by**: OH_NetConn_UnregisterCustomDnsResolver

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_RegisterCustomDnsResolver()

```c
int32_t OH_NetConn_RegisterCustomDnsResolver(OH_NetConn_CustomDnsResolver resolver)
```

**Description**

Registers a custom DNS resolver. After registration, system DNS resolution requests will preferentially call back this resolver, allowing you to return custom resolution results as needed. If no custom result is returned, the system default DNS resolution rules will continue to be used. Only one custom DNS resolver can be active globally at a time. To change the resolver, call [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) to unregister the existing resolver first, and then register a new one. Scope: Applicable to system DNS queries and DNS queries initiated by applications through the system network library. Not applicable to resolution requests through non-system DNS channels, such as HTTPDNS resolution or encrypted DNS resolution (e.g., DoH/DoT) implemented by the application itself. When the custom DNS resolver is no longer needed, call [OH_NetConn_UnregisterCustomDnsResolver](capi-net-connection-h.md#oh_netconn_unregistercustomdnsresolver) to unregister it.

<!--Device-int32_t OH_NetConn_RegisterCustomDnsResolver(OH_NetConn_CustomDnsResolver resolver)--><!--Device-int32_t OH_NetConn_RegisterCustomDnsResolver(OH_NetConn_CustomDnsResolver resolver)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NetConn_CustomDnsResolver](capi-net-connection-type-h.md#oh_netconn_customdnsresolver) resolver | Pointer to the custom DNS resolver. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li> <li>**2101008**: Resolver already exists.</li></ul> |

### OH_NetConn_UnregisterCustomDnsResolver()

```c
int32_t OH_NetConn_UnregisterCustomDnsResolver(void)
```

**Description**

Unregisters the custom DNS resolver.

<!--Device-int32_t OH_NetConn_UnregisterCustomDnsResolver(void)--><!--Device-int32_t OH_NetConn_UnregisterCustomDnsResolver(void)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 26.0.0

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_BindSocket()

```c
int32_t OH_NetConn_BindSocket(int32_t socketFd, NetConn_NetHandle *netHandle)
```

**Description**

Binds a socket to the specified network.

<!--Device-int32_t OH_NetConn_BindSocket(int32_t socketFd, NetConn_NetHandle *netHandle)--><!--Device-int32_t OH_NetConn_BindSocket(int32_t socketFd, NetConn_NetHandle *netHandle)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t socketFd | Socket constructed by the user. |
| [NetConn_NetHandle](capi-netconnection-netconn-nethandle.md) \*netHandle | Pointer to the network handle containing the network ID. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_SetAppHttpProxy()

```c
int32_t OH_NetConn_SetAppHttpProxy(NetConn_HttpProxy *httpProxy)
```

**Description**

Sets an HTTP proxy for the current application.

<!--Device-int32_t OH_NetConn_SetAppHttpProxy(NetConn_HttpProxy *httpProxy)--><!--Device-int32_t OH_NetConn_SetAppHttpProxy(NetConn_HttpProxy *httpProxy)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) \*httpProxy | HTTP proxy to set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li></ul> |

### OH_NetConn_RegisterAppHttpProxyCallback()

```c
int32_t OH_NetConn_RegisterAppHttpProxyCallback(OH_NetConn_AppHttpProxyChange appHttpProxyChange, uint32_t *callbackId)
```

**Description**

Registers a callback for HTTP proxy changes of the application.

<!--Device-int32_t OH_NetConn_RegisterAppHttpProxyCallback(OH_NetConn_AppHttpProxyChange appHttpProxyChange, uint32_t *callbackId)--><!--Device-int32_t OH_NetConn_RegisterAppHttpProxyCallback(OH_NetConn_AppHttpProxyChange appHttpProxyChange, uint32_t *callbackId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NetConn_AppHttpProxyChange](capi-net-connection-type-h.md#oh_netconn_apphttpproxychange) appHttpProxyChange | Callback to register. |
| uint32_t \*callbackId | ID generated after callback registration, associated with the registered callback. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**401**: Invalid parameter.</li></ul> |

### OH_NetConn_UnregisterAppHttpProxyCallback()

```c
void OH_NetConn_UnregisterAppHttpProxyCallback(uint32_t callbackId)
```

**Description**

Unregisters the callback for HTTP proxy changes of the application.

<!--Device-void OH_NetConn_UnregisterAppHttpProxyCallback(uint32_t callbackId)--><!--Device-void OH_NetConn_UnregisterAppHttpProxyCallback(uint32_t callbackId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t callbackId | ID of the callback to unregister. |

### OH_NetConn_RefreshGlobalHttpProxyWithCallback()

```c
int32_t OH_NetConn_RefreshGlobalHttpProxyWithCallback(OH_NetConn_GlobalHttpProxyRefreshCallback callback, void *userContext)
```

**Description**

Requests re-authentication of the global HTTP proxy. Calling this API triggers an asynchronous re-authentication request. After the authentication is complete, a callback is triggered once to notify the authentication result.<br>A return value of 0 indicates that the request has been accepted, not that the re-authentication has succeeded. The final authentication result is notified through the callback. If a non-zero value is returned, the callback will not be triggered.<br>

<!--Device-int32_t OH_NetConn_RefreshGlobalHttpProxyWithCallback(OH_NetConn_GlobalHttpProxyRefreshCallback callback, void *userContext)--><!--Device-int32_t OH_NetConn_RefreshGlobalHttpProxyWithCallback(OH_NetConn_GlobalHttpProxyRefreshCallback callback, void *userContext)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.INTERNET

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_NetConn_GlobalHttpProxyRefreshCallback](capi-net-connection-type-h.md#oh_netconn_globalhttpproxyrefreshcallback) callback | Callback invoked to return the re-authentication result. If this parameter is NULL, the API returns 401. |
| void \*userContext | User-defined data, which is returned to the caller through the callback. The system does not access, copy, or release this data. It can be set to NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li></ul> |

### OH_NetConn_RegisterNetConnCallback()

```c
int32_t OH_NetConn_RegisterNetConnCallback(NetConn_NetSpecifier *specifier, NetConn_NetConnCallback *netConnCallback, uint32_t timeout, uint32_t *callbackId)
```

**Description**

Registers a callback for network status changes.

<!--Device-int32_t OH_NetConn_RegisterNetConnCallback(NetConn_NetSpecifier *specifier, NetConn_NetConnCallback *netConnCallback, uint32_t timeout, uint32_t *callbackId)--><!--Device-int32_t OH_NetConn_RegisterNetConnCallback(NetConn_NetSpecifier *specifier, NetConn_NetConnCallback *netConnCallback, uint32_t timeout, uint32_t *callbackId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetSpecifier](capi-netconnection-netconn-netspecifier.md) \*specifier | Network specifier. |
| [NetConn_NetConnCallback](capi-netconnection-netconn-netconncallback.md) \*netConnCallback | Registered callback function set. |
| uint32_t timeout | Timeout duration, in milliseconds. The value **0** indicates infinite waiting. |
| uint32_t \*callbackId | Callback IDs. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li> <li>**2101008**: Callback already registered.</li> <li>**2101022**: Maximum number of requests exceeded.</li></ul> |

### OH_NetConn_RegisterDefaultNetConnCallback()

```c
int32_t OH_NetConn_RegisterDefaultNetConnCallback(NetConn_NetConnCallback *netConnCallback, uint32_t *callbackId)
```

**Description**

Registers a callback for status changes of the default network.

<!--Device-int32_t OH_NetConn_RegisterDefaultNetConnCallback(NetConn_NetConnCallback *netConnCallback, uint32_t *callbackId)--><!--Device-int32_t OH_NetConn_RegisterDefaultNetConnCallback(NetConn_NetConnCallback *netConnCallback, uint32_t *callbackId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [NetConn_NetConnCallback](capi-netconnection-netconn-netconncallback.md) \*netConnCallback | Set of registered callback functions. |
| uint32_t \*callbackId | Callback IDs. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li> <li>**2101008**: Callback already registered.</li> <li>**2101022**: Maximum number of requests exceeded.</li></ul> |

### OH_NetConn_UnregisterNetConnCallback()

```c
int32_t OH_NetConn_UnregisterNetConnCallback(uint32_t callBackId)
```

**Description**

Unregisters the callback for network status changes.

<!--Device-int32_t OH_NetConn_UnregisterNetConnCallback(uint32_t callBackId)--><!--Device-int32_t OH_NetConn_UnregisterNetConnCallback(uint32_t callBackId)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.GET_NETWORK_INFO

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t callBackId | ID of the callback to be unregistered. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100002**: Service connection failure.</li> <li>**2100003**: Internal error.</li> <li>**2101007**: Callback not exist.</li></ul> |

### OH_NetConn_SetPacUrl()

```c
NetConn_ErrorCode OH_NetConn_SetPacUrl(const char *pacUrl)
```

**Description**

Sets the URL of the system-level Proxy Auto Config (PAC) script, for example, **http://127.0.0.1:21998/PacProxyScript.pac**. You can obtain the proxy information by parsing the URL.

<!--Device-NetConn_ErrorCode OH_NetConn_SetPacUrl(const char *pacUrl)--><!--Device-NetConn_ErrorCode OH_NetConn_SetPacUrl(const char *pacUrl)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.SET_PAC_URL

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*pacUrl | Address of the PAC script. |

**Returns**:

| Type | Description |
| -- | -- |
| [NetConn_ErrorCode](capi-net-connection-type-h.md#netconn_errorcode) | Result code defined in [NetConn_ErrorCode](capi-net-connection-type-h.md#netconn_errorcode). <ul><li>[NETCONN_SUCCESS](capi-net-connection-type-h.md#netconn_errorcode): success.</li> <li>[NETCONN_PERMISSION_DENIED](capi-net-connection-type-h.md#netconn_errorcode): Permission denied.</li> <li>[NETCONN_PARAMETER_ERROR](capi-net-connection-type-h.md#netconn_errorcode): parameter error.</li> <li>[NETCONN_OPERATION_FAILED](capi-net-connection-type-h.md#netconn_errorcode): unable to connect to the service.</li> <li>[NETCONN_INTERNAL_ERROR](capi-net-connection-type-h.md#netconn_errorcode): internal error.</li></ul> |

### OH_NetConn_GetPacUrl()

```c
NetConn_ErrorCode OH_NetConn_GetPacUrl(char *pacUrl)
```

**Description**

Obtains the URL of the system-level PAC script.

<!--Device-NetConn_ErrorCode OH_NetConn_GetPacUrl(char *pacUrl)--><!--Device-NetConn_ErrorCode OH_NetConn_GetPacUrl(char *pacUrl)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*pacUrl | URL of the PAC script. |

**Returns**:

| Type | Description |
| -- | -- |
| [NetConn_ErrorCode](capi-net-connection-type-h.md#netconn_errorcode) | Result code defined in [NetConn_ErrorCode](capi-net-connection-type-h.md#netconn_errorcode). <ul><li>[NETCONN_SUCCESS](capi-net-connection-type-h.md#netconn_errorcode): success.</li> <li>[NETCONN_PARAMETER_ERROR](capi-net-connection-type-h.md#netconn_errorcode): parameter error.</li> <li>[NETCONN_OPERATION_FAILED](capi-net-connection-type-h.md#netconn_errorcode): unable to connect to the service.</li> <li>[NETCONN_INTERNAL_ERROR](capi-net-connection-type-h.md#netconn_errorcode): internal error.</li></ul> |

### OH_NetConn_QueryProbeResult()

```c
int32_t OH_NetConn_QueryProbeResult(char *destination, int32_t duration, NetConn_ProbeResultInfo *probeResultInfo)
```

**Description**

Queries network probe results. If an exception (for example, network disconnection) occurs and the request fails to be sent, the API immediately returns the result without performing subsequent probe. This API involves network operations. Do not call it in the main process. Otherwise, the UI may freeze.

<!--Device-int32_t OH_NetConn_QueryProbeResult(char *destination, int32_t duration, NetConn_ProbeResultInfo *probeResultInfo)--><!--Device-int32_t OH_NetConn_QueryProbeResult(char *destination, int32_t duration, NetConn_ProbeResultInfo *probeResultInfo)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.INTERNET

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*destination | Target domain name or IP address to be detected. For a domain name, the domain name is resolved to the target IP address before the probe, and then the probe is initiated. The domain name resolution time is not included in the probe duration indicated by duration. |
| int32_t duration | Probe duration. in seconds. The probe interval is 1 second. Therefore, you can use this field to control the number of probes. |
| [NetConn_ProbeResultInfo](capi-netconnection-netconn-proberesultinfo.md) \*probeResultInfo | Packet loss rate and round-trip time (RTT). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li> <li>**401**: Invalid parameter.</li> <li>**2100003**: Internal error.</li></ul> |

### OH_NetConn_QueryTraceRoute()

```c
int32_t OH_NetConn_QueryTraceRoute(char *destination, NetConn_TraceRouteOption *option, NetConn_TraceRouteInfo *traceRouteInfo)
```

**Description**

Queries network trace route information.

> **Note**:
>
> To call this API, the app needs to apply for the precise location permission. <!--RP1-->According to [Applying for Location Permissions (ArkTS)](../../device/location/location-permission-guidelines.md)<!--RP1End-->, the caller needs to apply for both ohos.permission.APPROXIMATELY_LOCATION and ohos.permission.LOCATION.

<!--Device-int32_t OH_NetConn_QueryTraceRoute(char *destination, NetConn_TraceRouteOption *option, NetConn_TraceRouteInfo *traceRouteInfo)--><!--Device-int32_t OH_NetConn_QueryTraceRoute(char *destination, NetConn_TraceRouteOption *option, NetConn_TraceRouteInfo *traceRouteInfo)-End-->

**System capability**: SystemCapability.Communication.NetManager.Core

**Required permission**: ohos.permission.INTERNET and ohos.permission.LOCATION and ohos.permission.ACCESS_NET_TRACE_INFO

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*destination | Destination address. |
| [NetConn_TraceRouteOption](capi-netconnection-netconn-tracerouteoption.md) \*option | Route options. |
| [NetConn_TraceRouteInfo](capi-netconnection-netconn-tracerouteinfo.md) \*traceRouteInfo | Route result. An array pointer needs to be passed. The array size indicates the number of route hops, which is **30** by default. If you customize the number of hops, ensure that the array size is the same as the value of **maxJumpNumber** in the **option** field. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul><li>**0**: Success.</li> <li>**201**: Permission denied.</li></ul> |


