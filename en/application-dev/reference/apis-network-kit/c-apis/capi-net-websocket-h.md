# net_websocket.h

## Overview

Defines the APIs for the websocket client module.

**Library**: libnet_websocket.so

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Related module**: [netstack](capi-network-kit-netstack.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [struct WebSocket \*OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)](#oh_websocketclient_constructor) | Constructor used to create a WebSocket client. |
| [int OH_WebSocketClient_AddHeader(struct WebSocket \*client, struct WebSocket_Header header)](#oh_websocketclient_addheader) | Adds the header information to the client request. |
| [int OH_WebSocketClient_Connect(struct WebSocket \*client, const char \*url, struct WebSocket_RequestOptions options)](#oh_websocketclient_connect) | Connects the WebSocket client to the server. |
| [int OH_WebSocketClient_Send(struct WebSocket \*client, char \*data, size_t length)](#oh_websocketclient_send) | Sends data from the WebSocket client to the server. |
| [int OH_WebSocketClient_Close(struct WebSocket \*client, struct WebSocket_CloseOption options)](#oh_websocketclient_close) | Closes the connection on the WebSocket client. |
| [int OH_WebSocketClient_Destroy(struct WebSocket \*client)](#oh_websocketclient_destroy) | Releases the WebSocket connection context and resources.<br> Usage: 1. Call [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) to subscribe to the WebSocket connection close event, and call the [OH_WebSocketClient_Destroy](capi-net-websocket-h.md#oh_websocketclient_destroy) method in the callback. 2. Call [OH_WebSocketClient_Close](capi-net-websocket-h.md#oh_websocketclient_close) to close the WebSocket connection.<br> > **NOTE**<br>> > Ensure that this API is called after the [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) callback is triggered. Otherwise, > socket leaks may occur and the connection may not be closed after the system memory resources are released. |

## Function description

### OH_WebSocketClient_Constructor()

```c
struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)
```

**Description**

Constructor used to create a WebSocket client.

<!--Device-struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)--><!--Device-struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [WebSocket_OnOpenCallback](capi-net-websocket-type-h.md#websocket_onopencallback) onOpen | Callback invoked when the WebSocket client receives an **open** message. |
| [WebSocket_OnMessageCallback](capi-net-websocket-type-h.md#websocket_onmessagecallback) onMessage | Callback invoked when the WebSocket client receives a **Message** message. |
| [WebSocket_OnErrorCallback](capi-net-websocket-type-h.md#websocket_onerrorcallback) onError | Callback invoked when the WebSocket client receives an **error** message. |
| [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) onclose | Callback invoked when the WebSocket client receives a **close** message. |

**Returns**:

| Type | Description |
| -- | -- |
| [struct WebSocket \*](capi-netstack-websocket.md) | Pointer to the WebSocket client if the operation is successful; **NULL** otherwise. |

### OH_WebSocketClient_AddHeader()

```c
int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)
```

**Description**

Adds the header information to the client request.

<!--Device-int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)--><!--Device-int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | Pointer to the WebSocket client. |
| [struct WebSocket_Header](capi-netstack-websocket-header.md) header | Header information. |

**Returns**:

| Type | Description |
| -- | -- |
| int | **0** if the operation is successful; a non-0 value otherwise. For details about the return values, see ** OH_Websocket_ErrCode**. |

### OH_WebSocketClient_Connect()

```c
int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)
```

**Description**

Connects the WebSocket client to the server.

<!--Device-int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)--><!--Device-int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | Pointer to the WebSocket client. |
| const char \*url | IP address for the WebSocket client to connect to the server. |
| [struct WebSocket_RequestOptions](capi-netstack-websocket-requestoptions.md) options | Optional parameters for connection establishment. |

**Returns**:

| Type | Description |
| -- | -- |
| int | **0** if the operation is successful; a non-0 value otherwise. For details about the return values, see ** OH_Websocket_ErrCode**. |

### OH_WebSocketClient_Send()

```c
int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)
```

**Description**

Sends data from the WebSocket client to the server.

<!--Device-int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)--><!--Device-int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | WebSocket client. |
| char \*data | Data sent by the WebSocket client. |
| size_t length | Length of the data sent by the WebSocket client. |

**Returns**:

| Type | Description |
| -- | -- |
| int | **0** if the operation is successful; a non-0 value otherwise. For details about the return values, see ** OH_Websocket_ErrCode**. |

### OH_WebSocketClient_Close()

```c
int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)
```

**Description**

Closes the connection on the WebSocket client.

<!--Device-int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)--><!--Device-int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | WebSocket client. |
| [struct WebSocket_CloseOption](capi-netstack-websocket-closeoption.md) options | Optional parameters for connection closure. |

**Returns**:

| Type | Description |
| -- | -- |
| int | **0** if the operation is successful; a non-0 value otherwise. For details about the return values, see ** OH_Websocket_ErrCode**. |

### OH_WebSocketClient_Destroy()

```c
int OH_WebSocketClient_Destroy(struct WebSocket *client)
```

**Description**

Releases the WebSocket connection context and resources.<br> Usage:
1. Call [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) to subscribe to the WebSocket connection close event, and call the [OH_WebSocketClient_Destroy](capi-net-websocket-h.md#oh_websocketclient_destroy) method in the callback.
2. Call [OH_WebSocketClient_Close](capi-net-websocket-h.md#oh_websocketclient_close) to close the WebSocket connection.<br>

> **NOTE**
>
> Ensure that this API is called after the [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) callback is triggered. Otherwise,
> socket leaks may occur and the connection may not be closed after the system memory resources are released.

<!--Device-int OH_WebSocketClient_Destroy(struct WebSocket *client)--><!--Device-int OH_WebSocketClient_Destroy(struct WebSocket *client)-End-->

**System capability**: SystemCapability.Communication.NetStack

**Required permission**: ohos.permission.INTERNET

**Since**: 11

**Parameters**:

| Parameter | Description |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | WebSocket client. |

**Returns**:

| Type | Description |
| -- | -- |
| int | If the return value is 0, the execution is successful. If the return value is not 0, the execution fails. For details about the returned value, see [WebSocket_ErrCode](capi-net-websocket-type-h.md#websocket_errcode). |


