# Http_HeaderEntry

```c
typedef struct Http_HeaderEntry {...} Http_HeaderEntry
```

## 概述

请求或者响应的标头的所有键值对。

<!--Device-struct Http_HeaderEntry {...}--><!--Device-struct Http_HeaderEntry {...}-End-->

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 20

**相关模块：** [netstack](capi-network-kit-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*key | 请求或者响应的标头中的键。<br><!--Device-char *key--><!--Device-char *key-End--> |
| [Http_HeaderValue](capi-netstack-http-headervalue.md) \*value | 请求或者响应的标头中的键对应的值，参考[Http_HeaderValue](capi-netstack-http-headervalue.md)。<br><!--Device-Http_HeaderValue *value--><!--Device-Http_HeaderValue *value-End--> |
| [struct Http_HeaderEntry](capi-netstack-http-headerentry.md) \*next | 链式存储。指向下一个Http_HeaderEntry。<br><!--Device-struct Http_HeaderEntry *next--><!--Device-struct Http_HeaderEntry *next-End--> |


