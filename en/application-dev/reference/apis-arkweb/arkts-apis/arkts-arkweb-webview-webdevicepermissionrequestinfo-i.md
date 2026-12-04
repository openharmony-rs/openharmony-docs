# WebDevicePermissionRequestInfo

```TypeScript
interface WebDevicePermissionRequestInfo
```

Basic information about device authorization.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionRequestInfo--><!--Device-webview-interface WebDevicePermissionRequestInfo-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

Hardware device type authorized by the device.

**Type:** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequestInfo-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionRequestInfo-hardwareType: WebHardwareType-End-->

**System capability:** SystemCapability.Web.Webview.Core

## incognito

```TypeScript
incognito: boolean
```

Indicates whether the device authorization is from traceless mode.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequestInfo-incognito: boolean--><!--Device-WebDevicePermissionRequestInfo-incognito: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

Top-level website that triggers device authorization. Complies with RFC 6454. The maximum length is 512 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionRequestInfo-origin: string--><!--Device-WebDevicePermissionRequestInfo-origin: string-End-->

**System capability:** SystemCapability.Web.Webview.Core
