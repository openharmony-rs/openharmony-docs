# WebSocket_OpenResult

```c
struct WebSocket_OpenResult {...}
```

## 概述

WebSocket客户端来自服务端连接成功的参数。

<!--Device-struct WebSocket_OpenResult {...}--><!--Device-struct WebSocket_OpenResult {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_websocket_type.h](capi-net-websocket-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t code | WebSocket客户端连接成功码。<br><!--Device-uint32_t code--><!--Device-uint32_t code-End--> |
| const char \*reason | WebSocket客户端连接成功原因。<br><!--Device-const char *reason--><!--Device-const char *reason-End--> |


