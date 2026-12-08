# WebSocket_ErrorResult

```c
struct WebSocket_ErrorResult {...}
```

## 概述

WebSocket客户端来自服务端连接错误的参数。

<!--Device-struct WebSocket_ErrorResult {...}--><!--Device-struct WebSocket_ErrorResult {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_websocket_type.h](capi-net-websocket-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t errorCode | 错误值。<br><!--Device-uint32_t errorCode--><!--Device-uint32_t errorCode-End--> |
| const char \*errorMessage | 错误的消息。<br><!--Device-const char *errorMessage--><!--Device-const char *errorMessage-End--> |


