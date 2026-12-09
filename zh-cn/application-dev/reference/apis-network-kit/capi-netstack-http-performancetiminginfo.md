# OH_Http_PerformanceTimingInfo
<!--Kit: Network Kit-->
<!--Subsystem: Communication-->
<!--Owner: @wmyao_mm-->
<!--Designer: @guo-min_net-->
<!--Tester: @tongxilin-->
<!--Adviser: @zhang_yixin13-->
```c
typedef struct OH_Http_PerformanceTimingInfo {
    double dnsTiming;
    double tcpTiming;
    double tlsTiming;
    double firstSendTiming;
    double firstReceiveTiming;
    double totalFinishTiming;
    double redirectTiming;
    double responseHeaderTiming;
    double responseBodyTiming;
    double totalTiming;
} OH_Http_PerformanceTimingInfo;
```

## 概述

定义HTTP响应各阶段的性能时间信息，时间单位为毫秒（ms）。可通过[OH_Http_GetResponsePerformanceTimingInfo](capi-net-http-interceptor-h.md#oh_http_getresponseperformancetiminginfo)接口在拦截器处理函数回调中获取。<br>取值范围：所有成员变量的类型均为double，时间单位为毫秒（ms），取值范围为大于等于0的实数，实际取值取决于请求耗时。

**起始版本：** 26.1.0

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [http_interceptor_type.h](capi-net-http-interceptor-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| double dnsTiming | 从request函数请求开始到DNS解析完成的耗时。 |
| double tcpTiming | 从request函数请求开始到TCP连接完成的耗时。 |
| double tlsTiming | 从request函数请求开始到TLS握手完成的耗时。 |
| double firstSendTiming | 从request函数请求开始到即将开始传输数据的耗时。 |
| double firstReceiveTiming | 从request函数请求开始到接收到第一个字节的耗时。 |
| double totalFinishTiming | 从request函数请求开始到HTTP传输完成的耗时。 |
| double redirectTiming | 从request函数请求开始到所有重定向步骤完成的耗时。 |
| double responseHeaderTiming | 从request函数请求开始到响应头接收完成的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。 |
| double responseBodyTiming | 从request函数请求开始到响应体接收完成的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。 |
| double totalTiming | 从request函数请求开始到拦截器获取响应快照时的时间点的耗时，由Network Kit在回调时自行计时；未在请求发起时启用响应拦截器时为0。 |
