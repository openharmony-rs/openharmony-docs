# Http_ClientCert

```c
typedef struct Http_ClientCert {...} Http_ClientCert
```

## Overview

Defines the client certificate sent to a remote server, which will be used by the server to verify the identity of the client.

<!--Device-struct Http_ClientCert {...}--><!--Device-struct Http_ClientCert {...}-End-->

**System capability**: SystemCapability.Communication.NetStack

**Since**: 20

**Related module**: [netstack](capi-network-kit-netstack.md)

**Header file**: [net_http_type.h](capi-net-http-type-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| char \*certPath | Path of the certificate file.<br><!--Device-char *certPath--><!--Device-char *certPath-End--> |
| [Http_CertType](capi-net-http-type-h.md#http_certtype) type | Certificate type. The default value is **PEM**. For details, see [Http_CertType](capi-net-http-type-h.md#http_certtype).<br><!--Device-Http_CertType type--><!--Device-Http_CertType type-End--> |
| char \*keyPath | Path of the certificate key file.<br><!--Device-char *keyPath--><!--Device-char *keyPath-End--> |
| char \*keyPassword | Password of the certificate key file.<br><!--Device-char *keyPassword--><!--Device-char *keyPassword-End--> |


