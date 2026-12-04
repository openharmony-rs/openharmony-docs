# WebDevicePermissionRequest

```TypeScript
interface WebDevicePermissionRequest
```

Represents device authorization from ArkWeb. The application can invoke the method on this object to submit the user selection result.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionRequest--><!--Device-webview-interface WebDevicePermissionRequest-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## cancel

```TypeScript
cancel(): void
```

Cancels the permission request, indicating the user dismissed the picker without selection.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequest-cancel(): void--><!--Device-WebDevicePermissionRequest-cancel(): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

## getDeviceList

```TypeScript
getDeviceList(): Array<WebDeviceIdentifier>
```

This interface is used to obtain the list of available devices.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequest-getDeviceList(): Array<WebDeviceIdentifier>--><!--Device-WebDevicePermissionRequest-getDeviceList(): Array<WebDeviceIdentifier>-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Return value:**

| Type | Description |
| --- | --- |
| Array&lt;[WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)&gt; | List of devices that can be authorized. <br>The maximum length of the array is 256. An empty array is returned when there is no device. |

## getRequestId

```TypeScript
getRequestId(): string
```

Gets the unique request ID, used to match subsequent device list updates.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequest-getRequestId(): string--><!--Device-WebDevicePermissionRequest-getRequestId(): string-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Return value:**

| Type | Description |
| --- | --- |
| string | Unique request identifier. |

## getRequestInfo

```TypeScript
getRequestInfo(): WebDevicePermissionRequestInfo
```

This interface is used to obtain basic information about device authorization.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequest-getRequestInfo(): WebDevicePermissionRequestInfo--><!--Device-WebDevicePermissionRequest-getRequestInfo(): WebDevicePermissionRequestInfo-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Return value:**

| Type | Description |
| --- | --- |
| [WebDevicePermissionRequestInfo](arkts-arkweb-webview-webdevicepermissionrequestinfo-i.md) | Basic information about device authorization. |

## select

```TypeScript
select(device: WebDeviceIdentifier): void
```

Grants permission to the selected device.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequest-select(device: WebDeviceIdentifier): void--><!--Device-WebDevicePermissionRequest-select(device: WebDeviceIdentifier): void-End-->

**System capability:** SystemCapability.Web.Webview.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| device | [WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md) | Yes | The device selected by the user. |
