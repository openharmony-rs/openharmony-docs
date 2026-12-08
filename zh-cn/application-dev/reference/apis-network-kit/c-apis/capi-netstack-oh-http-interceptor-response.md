# OH_Http_Interceptor_Response

```c
typedef struct OH_Http_Interceptor_Response {...} OH_Http_Interceptor_Response
```

## 概述

定义拦截器的HTTP响应数据包结构。

<!--Device-struct OH_Http_Interceptor_Response {...}--><!--Device-struct OH_Http_Interceptor_Response {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 24

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [http_interceptor_type.h](capi-http-interceptor-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [Http_Buffer](capi-netstack-http-buffer.md) body | 响应体内容，详情请参考[Http_Buffer](capi-netstack-http-buffer.md)定义。<br>**起始版本：** 24<br><!--Device-Http_Buffer body--><!--Device-Http_Buffer body-End--> |
| [Http_ResponseCode](capi-net-http-type-h.md#http_responsecode) responseCode | 响应状态码，详情请参考[Http_ResponseCode](capi-net-http-type-h.md#http_responsecode) 枚举定义。<br>**起始版本：** 24<br><!--Device-Http_ResponseCode responseCode--><!--Device-Http_ResponseCode responseCode-End--> |
| [OH_Http_Interceptor_Headers](capi-netstack-oh-http-interceptor-headers.md) \*headers | HTTP响应头信息，详情请参考[OH_Http_Interceptor_Headers](capi-netstack-oh-http-interceptor-headers.md)定义。<br>**起始版本：** 24<br><!--Device-OH_Http_Interceptor_Headers *headers--><!--Device-OH_Http_Interceptor_Headers *headers-End--> |
| [Http_PerformanceTiming](capi-netstack-http-performancetiming.md) performanceTiming | 响应性能信息，详情请参考[Http_PerformanceTiming](capi-netstack-http-performancetiming.md)定义。<br>**起始版本：** 24<br><!--Device-Http_PerformanceTiming performanceTiming--><!--Device-Http_PerformanceTiming performanceTiming-End--> |


