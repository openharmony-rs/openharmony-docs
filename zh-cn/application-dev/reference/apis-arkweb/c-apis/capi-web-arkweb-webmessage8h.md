# ArkWeb_WebMessage*

```c
typedef struct ArkWeb_WebMessage* ArkWeb_WebMessagePtr
```

## 概述

ArkWeb_WebMessage是用于跨上下文消息通信的Web消息结构体，定义了消息的基本格式和数据承载能力。该结构体是Web消息通信的基础数据单元，支持在Native代码和Web页面之间传递字符串和二进制数据。<br> **使用场景：**<br>用于在Native端和Web页面之间进行消息通信，例如：

- Native端向Web页面发送控制指令或数据。
- Web页面向Native端发送用户操作结果或请求数据。
- 跨上下文的异步消息传递和数据同步。

<!--Device-typedef struct ArkWeb_WebMessage* ArkWeb_WebMessagePtr--><!--Device-typedef struct ArkWeb_WebMessage* ArkWeb_WebMessagePtr-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**起始版本：** 12

**相关模块：** [Web](capi-arkweb-web.md)

**所在头文件：** [arkweb_type.h](capi-arkweb-type-h.md)

