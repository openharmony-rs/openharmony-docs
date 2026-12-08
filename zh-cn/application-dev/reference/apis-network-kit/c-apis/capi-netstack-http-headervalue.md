# Http_HeaderValue

```c
typedef struct Http_HeaderValue {...} Http_HeaderValue
```

## 概述

请求或者响应的标头映射的值类型。

<!--Device-struct Http_HeaderValue {...}--><!--Device-struct Http_HeaderValue {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 20

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*value | 标头键值对的值。<br><!--Device-char *value--><!--Device-char *value-End--> |
| [struct Http_HeaderValue](capi-netstack-http-headervalue.md) \*next | 链式存储。指向下一个Http_HeaderValue。<br><!--Device-struct Http_HeaderValue *next--><!--Device-struct Http_HeaderValue *next-End--> |


