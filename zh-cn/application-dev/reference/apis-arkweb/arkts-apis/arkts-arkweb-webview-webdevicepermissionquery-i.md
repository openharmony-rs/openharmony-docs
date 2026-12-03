# WebDevicePermissionQuery

```TypeScript
interface WebDevicePermissionQuery
```

用于获取完整设备权限配置的查询对象。

**起始版本：** 26.1.0

<!--Device-webview-interface WebDevicePermissionQuery--><!--Device-webview-interface WebDevicePermissionQuery-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## 导入模块

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

取消本次配置查询。与 reply 互斥，第一次调用即最终决策，调用后本次查询结束，再次调用被忽略。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionQuery-cancel(): void--><!--Device-WebDevicePermissionQuery-cancel(): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

## reply

```TypeScript
reply(config: Array<WebDevicePermissionConfig>): void
```

提供完整的设备权限配置。与 cancel 互斥，第一次调用即最终决策，调用后本次查询结束，再次调用被忽略。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-WebDevicePermissionQuery-reply(config: Array<WebDevicePermissionConfig>): void--><!--Device-WebDevicePermissionQuery-reply(config: Array<WebDevicePermissionConfig>): void-End-->

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| config | Array&lt;[WebDevicePermissionConfig](arkts-arkweb-webview-webdevicepermissionconfig-i.md)&gt; | 是 | 完整的设备权限配置。<br>数组最大长度为 WebHardwareType 枚举数量。 |
