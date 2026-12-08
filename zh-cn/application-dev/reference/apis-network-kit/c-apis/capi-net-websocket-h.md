# net_websocket.h

## 概述

定义WebSocket客户端模块的接口。

**库：** libnet_websocket.so

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-network-kit-netstack.md)

## 汇总

### 函数

| 名称 | 描述 |
| -- | -- |
| [struct WebSocket \*OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)](#oh_websocketclient_constructor) | WebSocket客户端的构造函数。 |
| [int OH_WebSocketClient_AddHeader(struct WebSocket \*client, struct WebSocket_Header header)](#oh_websocketclient_addheader) | 将header头信息添加到client客户端request中。 |
| [int OH_WebSocketClient_Connect(struct WebSocket \*client, const char \*url, struct WebSocket_RequestOptions options)](#oh_websocketclient_connect) | 客户端连接服务端。 |
| [int OH_WebSocketClient_Send(struct WebSocket \*client, char \*data, size_t length)](#oh_websocketclient_send) | 客户端向服务端发送数据。 |
| [int OH_WebSocketClient_Close(struct WebSocket \*client, struct WebSocket_CloseOption options)](#oh_websocketclient_close) | Closes the connection on the 客户端。 |
| [int OH_WebSocketClient_Destroy(struct WebSocket \*client)](#oh_websocketclient_destroy) | 释放WebSocket连接上下文和资源。<br> **注意**<br>- 调用WebSocket_OnCloseCallback订阅WebSocket连接关闭事件，并在该回调函数中调用OH_WebSocketClient_Destroy方法。 - 调用OH_WebSocketClient_Close关闭WebSocket连接。 - 确保触发WebSocket_OnCloseCallback回调后再调用该接口，否则系统内存资源被释放后可能出现socket泄露以及连接未关闭的情况。 |

## 函数说明

### OH_WebSocketClient_Constructor()

```c
struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)
```

**描述：**

WebSocket客户端的构造函数。

<!--Device-struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)--><!--Device-struct WebSocket *OH_WebSocketClient_Constructor(WebSocket_OnOpenCallback onOpen, WebSocket_OnMessageCallback onMessage, WebSocket_OnErrorCallback onError, WebSocket_OnCloseCallback onclose)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [WebSocket_OnOpenCallback](capi-net-websocket-type-h.md#websocket_onopencallback) onOpen | 客户端定义的建立连接消息的回调函数。 |
| [WebSocket_OnMessageCallback](capi-net-websocket-type-h.md#websocket_onmessagecallback) onMessage | 客户端定义的接收消息的回调函数。 |
| [WebSocket_OnErrorCallback](capi-net-websocket-type-h.md#websocket_onerrorcallback) onError | 客户端定义的错误消息的回调函数。 |
| [WebSocket_OnCloseCallback](capi-net-websocket-type-h.md#websocket_onclosecallback) onclose | 客户端定义的关闭消息的回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [struct WebSocket \*](capi-netstack-websocket.md) | 成功返回客户端指针，失败返回为NULL。 |

### OH_WebSocketClient_AddHeader()

```c
int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)
```

**描述：**

将header头信息添加到client客户端request中。

<!--Device-int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)--><!--Device-int OH_WebSocketClient_AddHeader(struct WebSocket *client, struct WebSocket_Header header)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | 客户端指针。 |
| [struct WebSocket_Header](capi-netstack-websocket-header.md) header | Header头信息。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回值为0表示执行成功，返回值不为0表示失败。返回值详细信息可以查看OH_Websocket_ErrCode。 |

### OH_WebSocketClient_Connect()

```c
int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)
```

**描述：**

客户端连接服务端。

<!--Device-int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)--><!--Device-int OH_WebSocketClient_Connect(struct WebSocket *client, const char *url, struct WebSocket_RequestOptions options)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | 客户端指针。 |
| const char \*url | 客户端要连接到服务端的地址。 |
| [struct WebSocket_RequestOptions](capi-netstack-websocket-requestoptions.md) options | 发起连接的可选参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回值为0表示执行成功，返回值不为0表示失败。返回值详细信息可以查看OH_Websocket_ErrCode。 |

### OH_WebSocketClient_Send()

```c
int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)
```

**描述：**

客户端向服务端发送数据。

<!--Device-int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)--><!--Device-int OH_WebSocketClient_Send(struct WebSocket *client, char *data, size_t length)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | 客户端。 |
| char \*data | Data sent by the 客户端。 |
| size_t length | Length of the data sent by the 客户端。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回值为0表示执行成功，返回值不为0表示失败。返回值详细信息可以查看OH_Websocket_ErrCode。 |

### OH_WebSocketClient_Close()

```c
int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)
```

**描述：**

Closes the connection on the 客户端。

<!--Device-int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)--><!--Device-int OH_WebSocketClient_Close(struct WebSocket *client, struct WebSocket_CloseOption options)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | 客户端。 |
| [struct WebSocket_CloseOption](capi-netstack-websocket-closeoption.md) options | 发起关闭连接的可选参数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回值为0表示执行成功，返回值不为0表示失败。返回值详细信息可以查看OH_Websocket_ErrCode。 |

### OH_WebSocketClient_Destroy()

```c
int OH_WebSocketClient_Destroy(struct WebSocket *client)
```

**描述：**

释放WebSocket连接上下文和资源。<br> **注意**

- 调用WebSocket_OnCloseCallback订阅WebSocket连接关闭事件，并在该回调函数中调用OH_WebSocketClient_Destroy方法。
- 调用OH_WebSocketClient_Close关闭WebSocket连接。
- 确保触发WebSocket_OnCloseCallback回调后再调用该接口，否则系统内存资源被释放后可能出现socket泄露以及连接未关闭的情况。

<!--Device-int OH_WebSocketClient_Destroy(struct WebSocket *client)--><!--Device-int OH_WebSocketClient_Destroy(struct WebSocket *client)-End-->

**系统能力：** SystemCapability.Communication.NetStack

**需要权限：** ohos.permission.INTERNET

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [struct WebSocket](capi-netstack-websocket.md) \*client | 客户端。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int | 返回值为0表示执行成功，返回值不为0表示失败。返回值详细信息可以查看OH_Websocket_ErrCode。 |


