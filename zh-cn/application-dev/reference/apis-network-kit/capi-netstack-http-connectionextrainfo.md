# OH_Http_ConnectionExtraInfo
<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
```c
typedef struct OH_Http_ConnectionExtraInfo {
    char networkProtocolName[32];
    int32_t tlsVersion;
    char cipherSuite[64];
    char localAddress[48];
    char remoteAddress[48];
    int32_t localPort;
    int32_t remotePort;
    int32_t isReusedConnection;
    int32_t isProxyConnection;
    int32_t isCacheHit;
    int32_t redirectCount;
} OH_Http_ConnectionExtraInfo;
```

## 概述

定义HTTP响应的扩展连接信息，包括网络协议、TLS版本、加密套件、IP地址和端口、连接复用、代理及重定向等信息。可通过[OH_Http_GetResponseConnectionExtraInfo](capi-net-http-interceptor-h.md#oh_http_getresponseconnectionextrainfo)接口在拦截器处理函数回调中获取。发生重定向时，上述连接信息为最终一跳连接的信息。

**起始版本：** 26.1.0

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [http_interceptor_type.h](capi-net-http-interceptor-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char networkProtocolName[32] | 网络协议名称，例如HTTP/1.1、HTTP/2、HTTP/3或Unknown/Non-HTTP。 |
| int32_t tlsVersion | TLS版本，详情请参考[OH_netstack_TlsVersion](capi-net-http-interceptor-type-h.md#oh_netstack_tlsversion)枚举定义。明文HTTP连接时为[OH_NETSTACK_TLS_VERSION_DEFAULT](capi-net-http-interceptor-type-h.md#oh_netstack_tlsversion)。 |
| char cipherSuite[64] | 协商的加密套件的IANA标准名称（例如“TLS_AES_128_GCM_SHA256”）。明文HTTP连接时为空字符串。 |
| char localAddress[48] | 本地IP地址，无法连接时为空字符串。 |
| char remoteAddress[48] | 远端IP地址，无法连接时为空字符串。使用代理连接时，该字段返回代理服务器的IP地址，可结合isProxyConnection判断。 |
| int32_t localPort | 本地端口，无法连接时为-1。 |
| int32_t remotePort | 远端端口，无法连接时为-1。 |
| int32_t isReusedConnection | 连接是否复用。1表示复用，0表示未复用。 |
| int32_t isProxyConnection | 是否使用代理连接。1表示使用代理，0表示未使用代理。 |
| int32_t isCacheHit | 响应是否命中缓存。1表示命中缓存，0表示未命中缓存。由于缓存命中的响应不会被拦截，当前该字段固定为0。 |
| int32_t redirectCount | 请求的重定向次数。 |
