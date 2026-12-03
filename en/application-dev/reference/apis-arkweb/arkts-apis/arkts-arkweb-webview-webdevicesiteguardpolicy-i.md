# WebDeviceSiteGuardPolicy

```TypeScript
interface WebDeviceSiteGuardPolicy
```

Website-level protection policy.

**Since:** 26.1.0

<!--Device-webview-interface WebDeviceSiteGuardPolicy--><!--Device-webview-interface WebDeviceSiteGuardPolicy-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## incognito

```TypeScript
incognito?: boolean
```

Whether it is in traceless mode. Default value: false.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceSiteGuardPolicy-incognito?: boolean--><!--Device-WebDeviceSiteGuardPolicy-incognito?: boolean-End-->

**System capability:** SystemCapability.Web.Webview.Core

## origin

```TypeScript
origin: string
```

Website. The value must comply with RFC 6454 and contains a maximum of 512 characters. If the policy is invalid or the length exceeds the upper limit, the policy is ignored.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceSiteGuardPolicy-origin: string--><!--Device-WebDeviceSiteGuardPolicy-origin: string-End-->

**System capability:** SystemCapability.Web.Webview.Core

## policy

```TypeScript
policy: WebDeviceGuardPolicy
```

Protection policy of the website. Default indicates that the website configuration follows the global configuration in real time.

**Type:** [WebDeviceGuardPolicy](arkts-arkweb-webview-webdeviceguardpolicy-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceSiteGuardPolicy-policy: WebDeviceGuardPolicy--><!--Device-WebDeviceSiteGuardPolicy-policy: WebDeviceGuardPolicy-End-->

**System capability:** SystemCapability.Web.Webview.Core
