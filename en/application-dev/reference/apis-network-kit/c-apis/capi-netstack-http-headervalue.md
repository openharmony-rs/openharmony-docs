# Http_HeaderValue

```c
typedef struct Http_HeaderValue {...} Http_HeaderValue
```

## Overview

Defines the type of a mapped value in a request or response header.

<!--Device-struct Http_HeaderValue {...}--><!--Device-struct Http_HeaderValue {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 20

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [net_http_type.h](capi-net-http-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char \*value | Value of a key-value pair in the header.<br><!--Device-char *value--><!--Device-char *value-End--> |
| [struct Http_HeaderValue](capi-netstack-http-headervalue.md) \*next | Pointer to Pointer to the next **Http_HeaderValue**.<br><!--Device-struct Http_HeaderValue *next--><!--Device-struct Http_HeaderValue *next-End--> |


