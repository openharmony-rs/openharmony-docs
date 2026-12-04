# WebDevicePermissionRevokeEvent

```TypeScript
interface WebDevicePermissionRevokeEvent
```

Indicates the event data when the device permission is revoked.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionRevokeEvent--><!--Device-webview-interface WebDevicePermissionRevokeEvent-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## device

```TypeScript
device: WebDeviceIdentifier
```

ID of the device whose permission is revoked.

**Type:** [WebDeviceIdentifier](arkts-arkweb-webview-webdeviceidentifier-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRevokeEvent-device: WebDeviceIdentifier--><!--Device-WebDevicePermissionRevokeEvent-device: WebDeviceIdentifier-End-->

**System capability:** SystemCapability.Web.Webview.Core

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

Hardware device type.

**Type:** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRevokeEvent-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionRevokeEvent-hardwareType: WebHardwareType-End-->

**System capability:** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito: boolean
```

Whether it is in traceless mode.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRevokeEvent-incognito: boolean--><!--Device-WebDevicePermissionRevokeEvent-incognito: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

Website whose permission is revoked. The maximum length is 512 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRevokeEvent-origin: string--><!--Device-WebDevicePermissionRevokeEvent-origin: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
