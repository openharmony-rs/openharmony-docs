# WebDevicePermissionConfig

```TypeScript
interface WebDevicePermissionConfig
```

Complete device permission configuration for a single hardware type.

**Since:** 26.1.0

<!--Device-webview-interface WebDevicePermissionConfig--><!--Device-webview-interface WebDevicePermissionConfig-End-->

**System capability:** SystemCapability.Web.Webview.Core

## Modules to Import

```TypeScript
import { webview } from '@kit.ArkWeb';
```

## guard

```TypeScript
guard: WebDeviceGuardConfig
```

Protection policy configuration of the hardware type.

**Type:** [WebDeviceGuardConfig](arkts-arkweb-webview-webdeviceguardconfig-i.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionConfig-guard: WebDeviceGuardConfig--><!--Device-WebDevicePermissionConfig-guard: WebDeviceGuardConfig-End-->

**System capability:** SystemCapability.Web.Webview.Core

## hardwareType

```TypeScript
hardwareType: WebHardwareType
```

Hardware device type. The same hardware type can be used only once. If the enumerated value is invalid, this configuration item is ignored.

**Type:** [WebHardwareType](arkts-arkweb-webview-webhardwaretype-e.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionConfig-hardwareType: WebHardwareType--><!--Device-WebDevicePermissionConfig-hardwareType: WebHardwareType-End-->

**System capability:** SystemCapability.Web.Webview.Core

## permissionList

```TypeScript
permissionList: Array<WebDevicePermissionItem>
```

List of authorization records of the hardware type. The value contains a maximum of 1024 characters.

**Type:** Array&lt;[WebDevicePermissionItem](arkts-arkweb-webview-webdevicepermissionitem-i.md)&gt;

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-WebDevicePermissionConfig-permissionList: Array<WebDevicePermissionItem>--><!--Device-WebDevicePermissionConfig-permissionList: Array<WebDevicePermissionItem>-End-->

**System capability:** SystemCapability.Web.Webview.Core
