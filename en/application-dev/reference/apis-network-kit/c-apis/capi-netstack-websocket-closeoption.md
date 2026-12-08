# WebSocket_CloseOption

```c
struct WebSocket_CloseOption {...}
```

## Overview

Defines the parameters for the proactive connection closure initiated by the WebSocket client.

<!--Device-struct WebSocket_CloseOption {...}--><!--Device-struct WebSocket_CloseOption {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 11

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [net_websocket_type.h](capi-net-websocket-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| uint32_t code | Error code.<br><!--Device-uint32_t code--><!--Device-uint32_t code-End--> |
| const char \*reason | Error cause.<br><!--Device-const char *reason--><!--Device-const char *reason-End--> |


