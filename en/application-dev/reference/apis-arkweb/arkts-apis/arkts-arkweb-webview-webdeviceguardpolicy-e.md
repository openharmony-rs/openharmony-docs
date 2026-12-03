# WebDeviceGuardPolicy

```TypeScript
enum WebDeviceGuardPolicy
```

Device access protection policy.

**Since:** 26.1.0

<!--Device-webview-enum WebDeviceGuardPolicy--><!--Device-webview-enum WebDeviceGuardPolicy-End-->

**System capability:** SystemCapability.Web.Webview.Core

## ASK

```TypeScript
ASK = 0
```

Ask the user for comments on each device access request.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceGuardPolicy-ASK = 0--><!--Device-WebDeviceGuardPolicy-ASK = 0-End-->

**System capability:** SystemCapability.Web.Webview.Core

## BLOCK

```TypeScript
BLOCK = 1
```

Block device access without asking the user for advice.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceGuardPolicy-BLOCK = 1--><!--Device-WebDeviceGuardPolicy-BLOCK = 1-End-->

**System capability:** SystemCapability.Web.Webview.Core

## DEFAULT

```TypeScript
DEFAULT = 2
```

When configuring a website policy, follow the global policy in real time. Configuring a global policy is equivalent to configuring an Ask policy.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDeviceGuardPolicy-DEFAULT = 2--><!--Device-WebDeviceGuardPolicy-DEFAULT = 2-End-->

**System capability:** SystemCapability.Web.Webview.Core
