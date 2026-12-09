# OH_TrafficFilter_RedirectRule

<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->

```c
typedef struct OH_TrafficFilter_RedirectRule {...} OH_TrafficFilter_RedirectRule
```

## 概述

流量重定向规则。定义TCP流量重定向规则，将匹配的流量重定向到指定的代理服务器。

初始化规则：调用[OH_TrafficFilter_AddRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule)之前，调用者必须将该结构体清零（例如使用memset），然后将[size](#成员变量)设置为调用者分配的结构体实际大小，通常为sizeof(OH_TrafficFilter_RedirectRule)。

二进制兼容规则（ABI，即应用程序二进制接口，保证新旧版本编译的代码能互相识别结构体布局）：系统通过[size](#成员变量)来确定哪些字段可以被安全读取。如果[size](#成员变量)小于当前接口所需的最小大小，接口将返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。如果[size](#成员变量)大于系统已知的大小，多余的字段将被忽略。

失败规则：如果[OH_TrafficFilter_AddRedirectRule](capi-net-trafficfilter-h.md#oh_trafficfilter_addredirectrule)返回错误，不保证规则已被添加或生效。调用者应在假设规则生效之前检查返回值。

**起始版本：** 26.0.0

**相关模块：** [TrafficFilter](capi-trafficfilter.md)

**所在头文件：** [net_trafficfilter_type.h](capi-net-trafficfilter-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| uint32_t size | 调用者分配的结构体实际大小。<br>**起始版本：** 26.0.0 |
| uint32_t priority | 优先级（数值越小优先级越高，规则与报文过滤器相同）。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint) hookPoint | 钩子点，指定规则在网络协议栈中生效的位置（仅支持PREROUTING和OUTPUT），参见[OH_TrafficFilter_HookPoint](capi-net-trafficfilter-type-h.md#oh_trafficfilter_hookpoint)。<br>**起始版本：** 26.0.0 |
| uint8_t protocol | 协议类型。在API版本26.1.0之前，固定为TCP=6；从API版本26.1.0开始，新增UDP=17。TCP规则必须填写proxyIp和proxyPort；UDP规则通过TPROXY透明代理实现流量重定向，无需填写proxyIp和proxyPort。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) srcIp | 源IP匹配条件。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) srcPort | 源端口匹配条件。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_IPMatch](capi-trafficfilter-oh-trafficfilter-ipmatch.md) dstIp | 目的IP匹配条件。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_PortMatch](capi-trafficfilter-oh-trafficfilter-portmatch.md) dstPort | 目的端口匹配条件。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) inInterface | 入接口匹配条件。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_InterfaceMatch](capi-trafficfilter-oh-trafficfilter-interfacematch.md) outInterface | 出接口匹配条件。<br>**起始版本：** 26.0.0 |
| uint32_t uidStart | 应用UID范围起始值，取值范围为[0, UINT32_MAX]（UINT32_MAX表示任意UID）。<br>**起始版本：** 26.0.0 |
| uint32_t uidEnd | 应用UID范围结束值，取值范围为[0, UINT32_MAX]（UINT32_MAX表示任意UID），通常需大于等于uidStart（应用UID范围起始值）。<br>**起始版本：** 26.0.0 |
| [OH_TrafficFilter_IPAddress](capi-trafficfilter-oh-trafficfilter-ipaddress.md) proxyIp | 代理服务器IP地址（支持IPv4和IPv6）。仅protocol为TCP的规则需要填写；protocol为UDP时通过TPROXY透明代理实现流量重定向，该字段无需填写，默认值为0。<br>**起始版本：** 26.0.0 |
| uint16_t proxyPort | 代理服务器端口。仅protocol为TCP的规则需要填写；protocol为UDP时通过TPROXY透明代理实现流量重定向，该字段无需填写，默认值为0。<br>**起始版本：** 26.0.0 |
| uint8_t srcMac[6] | 匹配源MAC地址，仅当srcMacEnabled非零时有效。<br>**起始版本：** 26.1.0 |
| uint8_t srcMacEnabled | 是否启用源MAC地址匹配。0表示禁用，非0表示启用。<br>**起始版本：** 26.1.0 |
| uint16_t tproxyLocalPort | TPROXY监听端口。取值范围[0, 65535]。默认值为0，表示由系统自动分配；自动分配时，可通过[OH_TrafficFilter_GetTproxyFd](capi-net-trafficfilter-h.md#oh_trafficfilter_gettproxyfd)获取fd后调用getsockname()查询实际端口。<br>**起始版本：** 26.1.0 |
| uint32_t tproxyMark | TPROXY防火墙标记（fwmark）。默认值为0，表示由系统自动分配；非0时必须为有效标记值N左移21位（N<<21，N取值范围[1, 255]），即取值在[0x00200000, 0x1FE00000]范围内，否则规则添加失败并返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0 |
| uint32_t tproxyTableId | TPROXY策略路由表ID。默认值为0，表示由系统自动分配；非0时取值范围为[900, 1155]，否则规则添加失败并返回[OH_TRAFFICFILTER_ERROR_INVALID_PARAM](capi-net-trafficfilter-type-h.md#oh_trafficfilter_errcode)。<br>**起始版本：** 26.1.0 |


