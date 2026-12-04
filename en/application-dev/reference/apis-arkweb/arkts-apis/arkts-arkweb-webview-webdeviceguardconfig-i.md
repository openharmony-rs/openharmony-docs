# WebDeviceGuardConfig

```TypeScript
interface WebDeviceGuardConfig
```

Protection policy configuration for a single hardware type.

**Since:** 26.1.0

<!--Device-webview-interface WebDeviceGuardConfig--><!--Device-webview-interface WebDeviceGuardConfig-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## globalPolicy

```TypeScript
globalPolicy: WebDeviceGuardPolicy
```

Indicates the global protection policy. Only Ask or Block can be selected. When the default value is obtained, the value of this parameter is as follows:

**Type:** [WebDeviceGuardPolicy](arkts-arkweb-webview-webdeviceguardpolicy-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceGuardConfig-globalPolicy: WebDeviceGuardPolicy--><!--Device-WebDeviceGuardConfig-globalPolicy: WebDeviceGuardPolicy-End-->

**System capability:** SystemCapability.Web.Webview.Core

## sitePolicies

```TypeScript
sitePolicies: Array<WebDeviceSiteGuardPolicy>
```

List of website-level coverage policies. The value contains a maximum of 256 characters. The same origin can appear only once. Only the first one is used when repeating.

**Type:** Array&lt;[WebDeviceSiteGuardPolicy](arkts-arkweb-webview-webdevicesiteguardpolicy-i.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceGuardConfig-sitePolicies: Array<WebDeviceSiteGuardPolicy>--><!--Device-WebDeviceGuardConfig-sitePolicies: Array<WebDeviceSiteGuardPolicy>-End-->

**System capability:** SystemCapability.Web.Webview.Core
