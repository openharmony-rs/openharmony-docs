# WebDevicePermissionQuery

```TypeScript
interface WebDevicePermissionQuery
```

Query object used to obtain the complete device permission configuration.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionQuery--><!--Device-webview-interface WebDevicePermissionQuery-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

Cancel the configuration query. This parameter is mutually exclusive with reply. The first invoking is the final decision. After the invoking, the query ends and the next invoking is ignored.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionQuery-cancel(): void--><!--Device-WebDevicePermissionQuery-cancel(): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

## reply

```TypeScript
reply(config: Array<WebDevicePermissionConfig>): void
```

Provides complete device permission configuration. This parameter is mutually exclusive with cancel. The first invoking is the final decision. After the invoking, the query ends and the next invoking is ignored.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionQuery-reply(config: Array<WebDevicePermissionConfig>): void--><!--Device-WebDevicePermissionQuery-reply(config: Array<WebDevicePermissionConfig>): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| config | Array&lt;[WebDevicePermissionConfig](arkts-arkweb-webview-webdevicepermissionconfig-i.md)&gt; | Yes | Complete device permission configuration. <br>The maximum length of the array is the enumerated number of WebHardwareTypes. |
