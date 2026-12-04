# WebDeviceListUpdateEvent

```TypeScript
interface WebDeviceListUpdateEvent
```

Event data for device list updates during permission picker display.

**Since:** 26.1.0

<!--Device-webview-interface WebDeviceListUpdateEvent--><!--Device-webview-interface WebDeviceListUpdateEvent-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## action

```TypeScript
action: WebDeviceListUpdateAction
```

Update action type.

**Type:** [WebDeviceListUpdateAction](arkts-arkweb-webview-webdevicelistupdateaction-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceListUpdateEvent-action: WebDeviceListUpdateAction--><!--Device-WebDeviceListUpdateEvent-action: WebDeviceListUpdateAction-End-->

**System capability:** SystemCapability.Web.Webview.Core

## devices

```TypeScript
devices: Array<WebDeviceIdentifier>
```

Incremental device list. The maximum length of the array is 256.

**Type:** Array&lt;[WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceListUpdateEvent-devices: Array<WebDeviceIdentifier>--><!--Device-WebDeviceListUpdateEvent-devices: Array<WebDeviceIdentifier>-End-->

**System capability:** SystemCapability.Web.Webview.Core

## requestId

```TypeScript
requestId: string
```

Unique request ID matching the device picker request. The maximum length is 63.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceListUpdateEvent-requestId: string--><!--Device-WebDeviceListUpdateEvent-requestId: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
