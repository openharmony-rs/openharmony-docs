# WebDevicePermissionDelegate

```TypeScript
class WebDevicePermissionDelegate
```

Web device permission delegation class, which is used to process device permission interaction between ArkWeb and applications. The delegation method is executed synchronously in the UI thread. The application must respond in time. Do not perform time-consuming operations.

**Since:** 26.1.0

<!--Device-webview-class WebDevicePermissionDelegate--><!--Device-webview-class WebDevicePermissionDelegate-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## onDeviceListUpdate

```TypeScript
onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void
```

This interface is invoked by the ArkWeb when the device list needs to be updated.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionDelegate-onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void--><!--Device-WebDevicePermissionDelegate-onDeviceListUpdate(event: Callback<WebDeviceListUpdateEvent>): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| event | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDeviceListUpdateEvent](arkts-arkweb-webview-webdevicelistupdateevent-i.md)&gt; | Yes | Indicates the device list update event. |

## onDevicePermissionRevoke

```TypeScript
onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void
```

This interface is invoked by the ArkWeb when the device permission needs to be revoked.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionDelegate-onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void--><!--Device-WebDevicePermissionDelegate-onDevicePermissionRevoke(event: Callback<WebDevicePermissionRevokeEvent>): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| event | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionRevokeEvent](arkts-arkweb-webview-webdevicepermissionrevokeevent-i.md)&gt; | Yes | Permission revocation event. |

## onDeviceSelect

```TypeScript
onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void
```

This API is invoked when the ArkWeb requests the user to authorize the device.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionDelegate-onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void--><!--Device-WebDevicePermissionDelegate-onDeviceSelect(request: Callback<WebDevicePermissionRequest>): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| request | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionRequest](arkts-arkweb-webview-webdevicepermissionrequest-i.md)&gt; | Yes | This time, the device is authorized. |

## onQueryDevicePermission

```TypeScript
onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void
```

This interface is invoked when the ArkWeb needs to obtain the complete device permission configuration.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionDelegate-onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void--><!--Device-WebDevicePermissionDelegate-onQueryDevicePermission(query: Callback<WebDevicePermissionQuery>): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| query | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[WebDevicePermissionQuery](arkts-arkweb-webview-webdevicepermissionquery-i.md)&gt; | Yes | Indicates the device permission configuration to be queried. |
